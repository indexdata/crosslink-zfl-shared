# crosslink-zfl-shared
This repository contains sample kubernetes manifests describing how the zfl-dev namespace is configured.

## Installation and Requirements

### Charts
These helm repositories should be set up in your cluster to support the charts used in this namespace.
* [Bitnami helm repository](./helm-repos/idgithub-public.yaml)
* [Index Data public helm repository](./helm-repos/idgithub-public.yaml)
* [Okapi helm repository](./helm-repos/okapi.yaml)
Note that the charts for the broker, mock, and mod-any use [Okapi Hooks](https://github.com/indexdata/okapi-hooks) to handle enabling these modules on tenants. Okapi Hooks is configured to keep these modules up to date and automatically enable them on the configured tenants any time a new chart is published. 

### UI
The zfl-dev UI is built from [ReShare's UI monorepo](https://github.com/indexdata/reshare-ui). All UI code is in this repository. The specific platform used in the zfl-dev environment is available in the environments directory: https://github.com/indexdata/reshare-ui/tree/main/environments/platform-zfldev. 

### Installation order of operations
1. Add helm repositories to kubernetes (we use the flux-system namespace).
1. Deploy Okapi, and folio_modules manifests
1. Secure okapi
1. Create tenants
1. Deploy charts. Okapi hooks will enable them for the configured tenants.
1. Enable modules on tenants. See the reshare-ui [zfl-dev configuration](https://github.com/indexdata/reshare-ui/tree/main/environments/platform-zfldev) for an install.json file. 
1. Create admin users and assign permissions on all tenants.

## Additional resources
* MNLINK training documents: https://github.com/indexdata/platform-reshare-2/tree/main/doc/minitex-training
