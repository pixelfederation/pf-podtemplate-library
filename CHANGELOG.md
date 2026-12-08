# Changelog
## [v0.10.0 - 2026-12-08]
- Bump util image to v4.7.0 - support for SSH commit signing

## [v0.9.0 - 2026-11-18]
- Bump util image to v4.6.0 - dvc 3.62.0 -> 3.67.1

## [v0.8.12 - 2026-11-18]
- jnlp: mitigate CVE-2026-114938 (Java4Shell) - set `JAVA_TOOL_OPTIONS=-XX:-UseBASE64Intrinsics`

## [v0.8.11 - 2026-11-10]
- Bump util image to v4.5.0

## [v0.8.10 - 2026-10-29]
- Bump util image to v4.4.0

## [v0.8.8 - 2026-09-29]
- buildx container: add `docker info` startupProbe so builds wait for the dind daemon (fixes intermittent "Cannot connect to the Docker daemon" in buildx prepare)

## [v0.8.7 - 2026-09-23]
- GetTemplate constructor accepts null containersConf/podConf (defaults to empty map)

## [v0.8.6 - 2026-01-09]
- Set latest tag to newman container

## [v0.8.5 - 2025-12-17]
- Deep copy Map parameters in GetTemplate constructor

## [v0.8.4 - 2025-12-04]
- bump util image to v4.2.0

## [v0.8.3 - 2025-12-03]
- bump util image

## [v0.8.2 - 2025-12-01]
- update buildx image to multiarch

## [v0.8.1 - 2025-09-01]
- util bump to v4.1.0 - bump all tools

## [v0.8.0 - 2025-08-28]
- util bump to v4.0.0 - bump all tools

## [v0.6.0 - 2025-02-12]
- add `mostallocated-scheduler` scheduler to jnlp pod
- bump jnlp to 3261.v9c670a_4748a_9-8-jdk21

## [v0.5.7 - 2024-12-11]
- util bump to v3.0.12

## [v0.5.6 - 2024-02-15]
- util bump to v3.0.9

## [v0.5.5 - 2024-01-22]
- jnlp bump to 3206.vb_15dcf73f6a_9-3-jdk21

## [v0.5.4 - 2023-08-16]
- util bump to 3.0.7

## [v0.5.3 - 2023-05-10]
- util bump to 3.0.1

## [v0.5.2 - 2023-04-18]
- migrate gh-release workflows

## [v0.5.1 - 2023-04-04]
- bump newman container image

## [v0.5.0 - 2023-03-27]
- add Pod override
- add default container template

## [v0.4.1 - 2023-03-22]
## Change
- change default nodeSelector

## [v0.4.0 - 2023-03-01]
## Change
- added startup probes for util and php
- util - aws cli via asdf, now default aws-cli v2
- util - debian based image instead of alpine
- util - sh wrapper not used any more

## [v2.0.2 - 2023-02-21]

## Change

- bump util container image to v1.8.3

## [v2.0.1 - 2023-02-21]

## Change

- bump util container image to v1.8.1

## [v2.0.0 - 2023-02-10]

## Change

- buildx container added

## [v0.1.7 - 2021-08-12]

## Change

- bump util container image to v1.1.1
