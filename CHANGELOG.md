## v1.14.0 (2026-12-26)

### Feat

- upgrade to python 3.15

### Fix

- **deps**: update dependency httpx to ^0.29.0

## v1.13.1 (2026-11-26)

### Fix

- remove reference to security
- update python container to 3.14.10
- removing trivy

## v1.13.0 (2026-10-25)

### Fix

- updating python version

## v1.12.0 (2026-09-13)

### Fix

- **deps**: update dependency quart to ^0.23.0
- **deps**: update dependency quart to ^0.22.0

## v1.11.0 (2026-08-06)

## v1.10.1 (2026-08-02)

### Fix

- building release configuration

## v1.10.0 (2026-08-02)

### Fix

- do not use non-existent key in build
- **deps**: update dependency quart to ^0.21.0
- updating to build containers on forgejo
- do not cache python install in actions
- convert to forgejo actions (broken)
- language in workflows
- move to gitea
- **deps-dev**: bump pytest from 9.0.2 to 9.0.3

## v1.9.8 (2026-04-02)

### Fix

- **deps-dev**: bump pygments from 2.19.2 to 2.20.0
- **deps**: bump docker/setup-qemu-action from 3 to 4
- **deps**: bump docker/login-action from 3 to 4
- **deps**: bump docker/setup-buildx-action from 3 to 4

## v1.9.7 (2026-03-23)

### Fix

- update dependencies for security vulns

## v1.9.6 (2026-03-09)

### Fix

- **deps**: bump commitizen-tools/commitizen-action from 0.27.0 to 0.27.1
- updating versions, fixing tests

## v1.9.5 (2026-02-14)

## v1.9.4 (2026-01-26)

## v1.9.3 (2026-01-14)

### Fix

- **deps-dev**: bump filelock from 3.20.1 to 3.20.3
- **deps**: bump werkzeug from 3.1.4 to 3.1.5

## v1.9.2 (2025-12-25)

### Fix

- **deps-dev**: bump filelock from 3.20.0 to 3.20.1

## v1.9.1 (2025-12-07)

### Fix

- updating dockerfile to python 3.14.1
- updating python dependencies
- **deps**: bump commitizen-tools/commitizen-action from 0.24.0 to 0.26.0
- **deps**: bump hypercorn from 0.17.3 to 0.18.0
- **deps**: bump actions/checkout from 5 to 6
- **deps-dev**: bump pytest from 8.4.2 to 9.0.1
- **deps**: bump werkzeug from 3.1.3 to 3.1.4

## v1.9.0 (2025-11-25)

### Feat

- update to python 3.14

## v1.8.0 (2025-10-14)

### Fix

- **deps**: updating docker base image to trixie
- **deps**: bump aquasecurity/setup-trivy from 0.2.3 to 0.2.4
- **deps**: bump actions/setup-python from 5 to 6
- **deps**: bump actions/checkout from 4 to 5
- **deps-dev**: bump pytest-cov from 6.2.1 to 7.0.0
- **deps**: bump h2 from 4.2.0 to 4.3.0
- **deps-dev**: bump pytest-asyncio from 1.1.0 to 1.2.0
- **deps-dev**: bump pytest from 8.4.1 to 8.4.2
- **deps-dev**: bump pytest-asyncio from 1.0.0 to 1.1.0

## v1.7.5 (2025-07-04)

### Fix

- **deps-dev**: bump pytest-cov from 6.1.1 to 6.2.1
- **deps-dev**: bump pytest-asyncio from 0.26.0 to 1.0.0
- **deps-dev**: bump pytest from 8.3.5 to 8.4.1

## v1.7.4 (2025-06-08)

### Fix

- **deps**: updating python to 3.13.4

## v1.7.3 (2025-06-08)

### Fix

- **deps-dev**: bump pytest-asyncio from 0.25.3 to 0.26.0
- **deps**: bump flask from 3.1.0 to 3.1.1
- **deps-dev**: bump pytest-mypy from 0.10.3 to 1.0.1
- **deps**: updating python to 3.13.4
- **deps**: bump aquasecurity/setup-trivy from 0.2.2 to 0.2.3

## v1.7.2 (2025-04-26)

### Fix

- **deps**: updating python dependencies
- **deps**: updating python to 3.13.3

## v1.7.1 (2025-04-02)

### Fix

- **deps**: bump jinja2 from 3.1.5 to 3.1.6
- correcting the license configuration
- attempting to fix dependabot
- add deprecated fields to fix dependabot
- **deps**: bump commitizen-tools/commitizen-action from 0.23.1 to 0.24.0
- add license file to docker image
- **deps**: bump quart from 0.19.9 to 0.20.0
- **deps-dev**: bump pytest-asyncio from 0.24.0 to 0.25.0
- **deps**: updating poetry version and cleaning up docker
- updating build scripts, readme, python dependencies

## v1.7.0 (2024-12-15)

### Feat

- enable weekly security scan
- enable trivy scanning in pipelines

### Fix

- updating python version to 3.13 and various actions updates

## v1.6.0 (2024-12-07)

### Fix

- get version number from a clean build
- put application version into the dockerfile
- enable error handling in entrypoint script
- **deps**: updating commitizen pre-commit hook
- **deps**: bumping python docker container version to 3.12.8
- allow poetry to install the package into the venv
- **deps**: bump quart from 0.19.8 to 0.19.9
- **deps-dev**: bump pytest from 8.3.3 to 8.3.4
- **deps**: bump commitizen-tools/commitizen-action from 0.21.0 to 0.22.0
- **deps**: bump softprops/action-gh-release from 2.0.9 to 2.1.0
- **deps**: bump httpx from 0.27.2 to 0.28.0

## v1.5.0 (2024-11-10)

### Feat

- replacing aiohttp with httpx

### Fix

- adding recommended security fix to dockerfile
- removing deprecated safety tool
- updating pre-commit versions
- **deps**: bump quart from 0.19.7 to 0.19.8
- **deps-dev**: bump pytest-cov from 5.0.0 to 6.0.0
- **deps**: bump softprops/action-gh-release from 2.0.8 to 2.0.9
- **deps**: bump aiohttp from 3.10.8 to 3.10.10

## v1.4.1 (2024-10-27)

### Fix

- **deps**: updating base docker image
- **deps**: bump werkzeug from 3.0.4 to 3.0.6 in the pip group
- **deps**: bump quart from 0.19.6 to 0.19.7 in the pip group
- updating dockerfile to use new base python image
- updating pre-commit configuration
- **deps**: bump aiohttp from 3.10.5 to 3.10.8
- **deps-dev**: bump pytest from 8.3.2 to 8.3.3
- **deps**: update base image
- remove pre-commit from deps, update dependencies
- **deps**: bump aiohttp from 3.10.3 to 3.10.5
- **deps-dev**: bump pytest-asyncio from 0.23.8 to 0.24.0

## v1.4.0 (2024-08-12)

### Feat

- writing tests, making tests work
- changing code formatting from yapf to black
- add support for proxying query strings

### Fix

- correcting copyright in the readme file
- correcting the image name when building new container images from the Makefile
- **deps**: bump aiohttp from 3.9.5 to 3.10.1
- **deps-dev**: bump pre-commit from 3.7.1 to 3.8.0
- **deps**: bump tenacity from 8.5.0 to 9.0.0
- **deps-dev**: bump pytest from 8.3.1 to 8.3.2
- fixing argparse configuration bug

## v1.3.1 (2024-07-04)

## v1.3.0 (2024-06-04)

## v1.2.4 (2024-05-20)

## v1.2.3 (2024-05-07)

## v1.2.2 (2024-04-30)

## v1.2.1 (2024-03-21)

## v1.2.0 (2024-02-23)

## v1.1.9 (2023-12-11)

## v1.1.8 (2023-10-17)

## v1.1.7 (2023-10-10)

## v1.1.6 (2023-09-23)

## v1.1.5 (2023-09-14)

## v1.1.4 (2023-08-29)

## v1.1.3 (2023-08-13)

## v1.1.2 (2023-07-24)

## v1.1.1 (2023-06-14)

## v1.0.9 (2023-05-23)

## v1.0.8 (2023-05-13)

## v1.0.7 (2023-04-27)

## v1.0.6 (2023-03-30)

## v1.0.5 (2023-03-23)

## v1.0.4 (2023-03-05)

## v1.0.3 (2023-03-05)

## v1.0.2 (2023-03-05)

## v1.0.1 (2023-03-04)

## v1.0.0 (2023-03-04)
