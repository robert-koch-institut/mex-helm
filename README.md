# MEx helm

Helm charts for deploying MEx infrastructure.

[![cookiecutter](https://github.com/robert-koch-institut/mex-helm/actions/workflows/cookiecutter.yml/badge.svg)](https://github.com/robert-koch-institut/mex-template)
[![cve-scan](https://github.com/robert-koch-institut/mex-helm/actions/workflows/cve-scan.yml/badge.svg)](https://github.com/robert-koch-institut/mex-helm/actions/workflows/cve-scan.yml)
[![linting](https://github.com/robert-koch-institut/mex-helm/actions/workflows/linting.yml/badge.svg)](https://github.com/robert-koch-institut/mex-helm/actions/workflows/linting.yml)
[![opencode](https://github.com/robert-koch-institut/mex-helm/actions/workflows/opencode.yml/badge.svg)](https://gitlab.opencode.de/robert-koch-institut/mex/mex-helm)

## Project

The Metadata Exchange (MEx) project is committed to improve the retrieval of RKI
research data and projects. How? By focusing on metadata: instead of providing the
actual research data directly, the MEx metadata catalog captures descriptive information
about research data and activities. On this basis, we want to make the data FAIR[^1] so
that it can be shared with others.

Via MEx, metadata will be made findable, accessible and shareable, as well as available
for further research. The goal is to get an overview of what research data is available,
understand its context, and know what needs to be considered for subsequent use.

RKI cooperated with D4L data4life gGmbH for a pilot phase where the vision of a
FAIR metadata catalog was explored and concepts and prototypes were developed.
The partnership has ended with the successful conclusion of the pilot phase.

After an internal launch, the metadata will also be made publicly available and thus be
available to external researchers as well as the interested (professional) public to
find research data from the RKI.

For further details, please consult our
[project page](https://www.rki.de/DE/Aktuelles/Publikationen/Forschungsdaten/MEx/metadata-exchange-plattform-mex-node.html).

[^1]: FAIR is referencing the so-called
[FAIR data principles](https://www.go-fair.org/fair-principles/) – guidelines to make
data Findable, Accessible, Interoperable and Reusable.

**Contact** \
For more information, please feel free to email us at [mex@rki.de](mailto:mex@rki.de).

### Publisher

**Robert Koch-Institut** \
Nordufer 20 \
13353 Berlin \
Germany

## Package

This repository contains the Helm charts used to deploy the MEx ecosystem onto
Kubernetes. It bundles chart definitions, default values and environment-specific
overrides for the metadata catalogue's backend, editor and extractor services, along
with the supporting infrastructure they depend on, such as the graph database and object
storage.

## License

This package is licensed under the [MIT license](/LICENSE). All other software
components of the MEx project are open-sourced under the same license as well.

## Development

### Installation (Linux & Windows)

- install kubectl, helm, helmfile
    - on Linux, consider using the package manager of the distribution (e.g. apt on debian)
    - on Windows, consider using Scoop (https://scoop.sh/)
- install with `helm plugin install <url>`: helm-diff (https://github.com/databus23/helm-diff)
- setup a kubeconfig with contexts named after environments (local, dev)
    - https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/


#### non-local envs
- install sops, age
- install with `helm plugin install <url>`: helm-secrets (https://github.com/jkroepke/helm-secrets)
- get age key from team
  - paste the age secret key in a file somewhere safe in the home folder
- set environment variable SOPS_AGE_KEY_FILE to the file path of the key
- sops needs an editor program. it has some defaults (i.e. vi) but preferred editor should be set in env var SOPS_EDITOR

#### local env
- (Linux-only) consider using minikube: https://minikube.sigs.k8s.io/docs/start/
  - with ingress addon: https://v1-33.docs.kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/

### Deployment

currently, envs are: local, dev

- check changes before deploying with `helmfile -e <env> diff`
- deploy with `helmfile -e <env> apply`

#### non-local envs
- read/edit secrets with: `sops <path/to/secrets.yaml>`

### Updating dependencies

- update boilerplate files with `cruft update`
- update git hooks with `pre-commit autoupdate`
- update github actions in `.github/workflows/*.yml` manually
