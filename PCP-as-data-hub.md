Some components of OSIO use [PCP](http://www.pcp.io/) components from this repo as a "hub" for metrics data.
It is a hub in the sense that data flows into it, is stored/organized centrally, and flows out again.
We discuss how these parts currently work and how to extend them.  We limit ourselves to the OSD side of OSIO,
rather than the in-development per-tenant metrics, though the latter use the same concepts.

## Metrics inflow

Metrics originate from several sources: nodes, pods, remote services.  They are absorbed into numerous local PCP `pmcd` daemons, located close to the data source.  These pmcds do not store or push metrics out on their own initiative.  They simply expose a large number of possible metrics for a remote client on a pull basis.

### Node sources

These are analogous to prometheus node_exporters, except that we're forced to run OSIO pcp
code in completely unprivileged mode.  This means they cannot expose a variety of real node/host-level
info or use PCP's trans-container metric collection modes.
https://github.com/redhat-developer/osd-monitor-poc/tree/master/pcp-node-collector

### Pod basic sources

Most OSIO OSD components have a background pmcd process in their payload pods.  k8s/openshift
limitations continue to preclude running these as pure "sidecar" containers, so instead they
are implanted straight into the containers.  See e.g. https://github.com/almighty/keycloak/commit/b810159179a742e2da26940bff124800a7d49f0b .
These pmcds can immediately gather process-level stats.

### Pod prometheus sources

PCP can also ingest prometheus-exporter data served by OSD processes.  To do this, one would configure a `pmdaprometheus` agent for the pmcd to launch, giving it a set of local URLs in a specially named/placed files.
Then all metrics in those exports will be available to PCP clients.  See e.g.
https://github.com/fabric8-services/fabric8-jenkins-proxy/blob/365d3cba8e9732a5bc7f965e0ed1c178d4959e3d/scripts/pcp/jenkins-proxy%2Bpmcd.sh

### Remote services

Sometimes we need to gather data about a remote service like an AWS RDS copy of postgresql.  PCP's `pmdapostgresql`
agent can connect to these and extract their internal statistics.  Due to PCP limitations, only one remote postgresql server can be monitored at a time from a single pmda/pmcd combo, so in OSIO OSD we launch multiple copies of pmcd/pmdaprometheus, one per remote RDS instance.  Each takes its remote server name / authentication info from openshift secrets in environment variables.
https://github.com/redhat-developer/osd-monitor-poc/tree/master/pcp-postgresql-monitor

## Metrics storage

PCP


## Metrics outflow

### 