# Backstage catalogs by Giant Swarm

This repository provides public Backstage catalogs for Giant Swarm customers.

Catalog files are stored in the [`catalogs`](https://github.com/giantswarm/backstage-catalogs/tree/main/catalogs) directory.

All entities in these catalogs use the `giantswarm` namespace.

## Catalogs

### Charts

File: [charts.yaml](https://github.com/giantswarm/backstage-catalogs/blob/main/catalogs/charts.yaml)

The charts catalog consist of charts published to the public OCI registry `oci.azurecr.io` by Giant Swarm, represented as `Component` entities. For each chart, only information on the latest release is included.

### Custom Resource Definitions (CRD)

File: [crds.yaml](https://github.com/giantswarm/backstage-catalogs/blob/main/catalogs/crds.yaml)

This catalog provides API entities representing Kubernetes CRDs maintained or used by Giant Swarm.

### Groups

File: [groups.yaml](https://github.com/giantswarm/backstage-catalogs/blob/main/catalogs/groups.yaml)

The groups catalog provides information on some Giant Swarm product engineering teams, in the form of `Group` entities. Components in the components catalog are usually associated with one of these teams to indicate the team responsible for the component. In some cases, the owner team named on the component no longer exists as a team at Giant Swarm. In this case you will not find a corresponding group entity in the groups catalog.

### Test users

File: [test-users.yaml](https://github.com/giantswarm/backstage-catalogs/blob/main/catalogs/test-users.yaml)

`User` entities for Giant Swarm test accounts, so that such an account can sign in to the Giant Swarm Dev Portal through the Giant Swarm GitHub connector. This file is written by hand: the catalog update workflow does not generate it and does not delete it. Every portal that reads `catalogs/*.yaml` lists these users. Remove an entry when its account is deleted.

### Templates

Folder: [templates](https://github.com/giantswarm/backstage-catalogs/tree/main/templates)

Scaffolder templates. Note: not all are functional.

## Usage

To have these catalogs read from your Backstage instance, configure your app config like this:

```yaml
catalog:
  locations:
    - type: url
      target: https://github.com/giantswarm/backstage-catalogs/blob/main/catalogs/charts.yaml
      rules:
        allow:
          - Component
    - type: url
      target: https://github.com/giantswarm/backstage-catalogs/blob/main/catalogs/crds.yaml
      rules:
        allow:
          - API
    - type: url
      target: https://github.com/giantswarm/backstage-catalogs/blob/main/catalogs/groups.yaml
      rules:
        allow:
          - Group
```
