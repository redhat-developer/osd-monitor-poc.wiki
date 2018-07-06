Some components of OSIO use [PCP](http://www.pcp.io/) components from this repo as a "hub" for metrics data.
It is a hub in the sense that data flows into it, is stored/organized centrally, and flows out again.
We discuss how these parts currently work and how to extend them.  We limit ourselves to the OSD side of OSIO,
rather than the in-development per-tenant metrics, though the latter use the same concepts.

# Metrics inflow

Metrics originate from several sources: nodes, pods, remote services.  They are absorbed into numerous local PCP `pmcd` daemons, located close to the data source.  These pmcds do not store or push metrics out on their own initiative.  They simply expose a large number of possible metrics for a remote client on a pull basis by opening a listening tcp port (`44321`).  These ports are for intra-cluster use only; they are neither HTTP nor routed to the public internet.
If there are multiple pmcds running in the same pod for some reason, they need distinct listening port numbers.

## Node sources

These are analogous to prometheus node_exporters, except that we're forced to run OSIO pcp
code in completely unprivileged mode.  This means they cannot expose a variety of real node/host-level
info or use PCP's trans-container metric collection modes.
https://github.com/redhat-developer/osd-monitor-poc/tree/master/pcp-node-collector

## Pod basic sources

Most OSIO OSD components have a background pmcd process in their payload pods.  k8s/openshift
limitations continue to preclude running these as pure "sidecar" containers, so instead they
are implanted straight into the containers.  See e.g. https://github.com/almighty/keycloak/commit/b810159179a742e2da26940bff124800a7d49f0b .
These pmcds can immediately gather process-level stats.

## Pod prometheus sources

PCP can also ingest prometheus-exporter data served by OSD processes.  To do this, one would configure a `pmdaprometheus` agent for the pmcd to launch, giving it a set of local URLs in a specially named/placed files.
Then all metrics in those exports will be available to PCP clients.  See e.g.
https://github.com/fabric8-services/fabric8-jenkins-proxy/blob/365d3cba8e9732a5bc7f965e0ed1c178d4959e3d/scripts/pcp/jenkins-proxy%2Bpmcd.sh

Custom metrics from OSD applications can be exported to PCP this way.  Other alternatives include MMV/Parfait/JSON or even more esoteric pcp pmdas.

## Remote services

Sometimes we need to gather data about a remote service like an AWS RDS copy of postgresql.  PCP's `pmdapostgresql`
agent can connect to these and extract their internal statistics.  Due to PCP limitations, only one remote postgresql server can be monitored at a time from a single pmda/pmcd combo, so in OSIO OSD we launch multiple copies of pmcd/pmdaprometheus, one per remote RDS instance.  Each takes its remote server name / authentication info from openshift secrets in environment variables.
https://github.com/redhat-developer/osd-monitor-poc/tree/master/pcp-postgresql-monitor

# Metrics centralization

Recall that the above collection sites just make PCP data available, but don't actively push or store it anywhere.  So we need something to do that.  PCP is flexible in this respect: it can attach to remote pmcds, fetch any requested metrics on any schedule; store values in archives and/or relay live values outward.  Any combination is just a matter of configuration.

## pmcd enumeration

To have a central configuration to govern storage / relay of metrics data, OSIO OSD runs a pod `osd-monitor`, which has a PCP [pmmgr](https://web.elastic.org/~fche/blog4/posts/blog-0661/) daemon at its core.  This daemon is configured to search out and connect to all the nearby pmcd data sources, clump them into a few groups, then apply storage/relay operations to them as a group. The searching is done with a mixture of `kubectl` calls (to locate all pods) and explicit hostnames (to locate pcp pmcds running in different openshift namespaces, so exported as Services with virtual dns names).

https://github.com/redhat-developer/osd-monitor-poc/tree/master/pcp-central-logger , especially the `pmmgr-FOO` subdirectories for per-pmcd-group configuration.

## metrics logging/storage

PCP normally stores historical time series from a given `pmcd` in a given set of [archive files](http://man7.org/linux/man-pages/man5/pcp-archive.5.html).  There is usually one directory per pmcd "hostid" (roughly, host name), containing archives from various time intervals in the past.  `pmmgr` manages aging, subsampling, corruption-management, disk space limitations, etc. of these directories.  They are under an openshift PV/PVC, mounted at `/var/log/pcp`.  This is only about 10GB in size; could be much larger if we wish longer retention or more intense data.  Could be smaller if https://github.com/redhat-developer/osd-monitor-poc/issues/15 is completed.

The set of metrics being collected, and their individual rates, are governed by configuration files for the `pmlogger` sub-daemons, which `pmmgr` starts & stops as appropriate.  The configuration files used in OSIO/OSD are sometimes hardcoded (named `/etc/pcp/pmmgr-FOO/config.pmlogger`), sometimes generated on the fly with `pmlogconf` (https://github.com/redhat-developer/osd-monitor-poc/tree/master/pcp-central-logger/pmmgr-pod/pmlogconf-groups).

NB: there are many more metrics available from a `pmcd` than normally logged by a `pmlogger`!

# Metrics outflow

### raw archive files

The PCP archive files that store metric time series may be accessible at a <strike>secret hidden</strike> URL, and may be downloaded via `oc rsync` too from the appropriate `osd-monitor` pod.  These files are self-contained, and can be processed by local PCP tools.  If you can get terminal access to the pod, you can run `pminfo` etc. commands straight against the files.

## pmwebapi

The PCP archive files are also exported to the web via PCP `pmwebd` across a [webapi](https://www.mankier.com/3/PMWEBAPI).  There is an [http proxy frontend](https://github.com/redhat-developer/osd-monitor-poc/tree/master/pcp-webapi-guard) that imposes <strike>secret hidden</strike> authentication, but otherwise passes the data through.

This webapi allows fetching of time series data from the same archive files that `pmmgr`'s `pmlogger`s are writing to, because the same PV/PVC are mounted there.  The main useful webapi protocol here is a **subset** of the `graphite` [render webapi](https://graphite.readthedocs.io/en/latest/render_api.html).  The subset currently excludes [analytical functions](https://github.com/performancecopilot/pcp/issues/122) of the time series, sorry about that.  But otherwise, both JSON and PNG formatted time series of any hostname (i.e., pod or node pmmgr-hostid), any metric, any instance of that metric may be generated on demand.  Response time varies from tens of milliseconds (referring to small amounts of recent data) to tens of seconds (referring to long timespans over many servers).

For example, to get fabric8-tenant pod filesystem fullness stats as a web page:
https://AUTH@osd-monitor-ETC/grafana/index.html#/dashboard/script/multichart.js?from=now-6h&to=now&span12s=12&height=150&target=f8tenant-*.filesys.full.*
As a JSON time series:
https://AUTH@osd-monitor-ETC/graphite/render?from=now-6h&until=now&target=f8tenant-*.filesys.full.*&format=json
As PNG:
https://AUTH@osd-monitor-ETC/graphite/render?from=now-6h&until=now&target=f8tenant-*.filesys.full.*

## zabbix

It is desirable to relay some PCP metric to a faraway Zabbix server.  Good idea, but a couple of complications:
* That zabbix server needs to run a plain "trapper" agent that PCP in OSIO can connect to.  (Configuring this, the zabbix firewall, is outside our scope.)
* The zabbix server needs to be configured to accept the metrics / hosts PCP's willing to send.  (Configuring this is outside our scope.)  In case the PCP metrics have instances, zabbix needs to be configured with metric 'templates' and pcp2zabbix would run with `--zabbix-lld`.  The OSIO gluster cluster monitoring code demonstrates this usage, but I know of no public link to paste here.
* The data rate must be moderate, because the transport protocols are inefficient.

One way of configuring these is by adding `pmmgr` configuration lines into `pmmgr-FOO/monitor`, like is done [for the nodes](https://github.com/redhat-developer/osd-monitor-poc/blob/master/pcp-central-logger/pmmgr-node/monitor).  Then `pmmgr` will automatically launch and keep running the `pcp2zabbix` outbound relay processes.  It is also possible to have per-hostid pcp2zabbix configurations.

## Custom outflow

It is also possible to configure an application pod to self-monitor via a local pcp relay processes/containers.  There is no obligation to rely on the `pcp-central-logger` service.

For example, one could include a container with a stripped-down configuration of `pmmgr` (no files in `/etc/pcp/pmmgr` except `/monitor`), to use `pcp2zabbix`, or `pcp2graphite`, or any other pcp-flavoured tool.  Then this copy of `pmmgr` would connect to the local `pmcd` only, and keep running the selected relay or reporting tool(s).