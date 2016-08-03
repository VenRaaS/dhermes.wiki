## Overview
![](https://drive.google.com/uc?id=0B78KhWqVkVmtYURweEFEOWlWV0U)

## [Install Cloud GCE plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/2.3/cloud-gce.html)
### Installation
`bin/plugin install cloud-gce`

### Configure discovery
conf\elasticsearch.yml
```
network.host: _gce_

cloud:
  gce:
      project_id: <your-google-project-id>
      zone: <your-zone>
discovery:
      type: gce
      gce:
          tags: es        # filter by GCE tags
```

conf/logging.yml
```
discovery.gce: TRACE      # change log level for detail information
```

## Create Instance or Template
* Ensure the following flags are set

<img src="https://drive.google.com/uc?id=0B78KhWqVkVmtMGdnakpwdlFJTzA" width=200 />


## Refenece
* [GCE cloud plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/2.3/cloud-gce.html)
* [GCE Discovery](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-discovery-gce.html)
