# go-connect

<a name="v1.34.0"></a>
## [v1.34.0] - 2026-12-21
### New Features
- exlude kube private ip from rate limiter


<a name="v1.33.0"></a>
## [v1.33.0] - 2026-11-04
### Other Improvements
- upgrade echo v4.16.3 & opentelemetry v1.47.0 ([#57](https://github.com/kumparan/go-connect/issues/57))


<a name="v1.32.1"></a>
## [v1.32.1] - 2026-08-28
### Fixes
- resolve vulnerabilities from grpc and echo ([#56](https://github.com/kumparan/go-connect/issues/56))


<a name="v1.32.0"></a>
## [v1.32.0] - 2026-08-27
### Other Improvements
- log db pool metrics ([#55](https://github.com/kumparan/go-connect/issues/55))


<a name="v1.31.0"></a>
## [v1.31.0] - 2026-08-06
### New Features
- add echo http request logger middleware ([#54](https://github.com/kumparan/go-connect/issues/54))


<a name="v1.30.1"></a>
## [v1.30.1] - 2026-07-15
### Other Improvements
- bump go.mod to fix security in crypto library ([#53](https://github.com/kumparan/go-connect/issues/53))


<a name="v1.30.0"></a>
## [v1.30.0] - 2026-06-24
### New Features
- add circuit breaker on http connector ([#52](https://github.com/kumparan/go-connect/issues/52))


<a name="v1.29.0"></a>
## [v1.29.0] - 2026-05-13
### Other Improvements
- bump dependencies ([#51](https://github.com/kumparan/go-connect/issues/51))


<a name="v1.28.0"></a>
## [v1.28.0] - 2026-04-22
### New Features
- add http request log on http client ([#50](https://github.com/kumparan/go-connect/issues/50))


<a name="v1.27.0"></a>
## [v1.27.0] - 2026-04-08
### New Features
- pass metadata from incoming context to outgoing context ([#49](https://github.com/kumparan/go-connect/issues/49))


<a name="v1.26.0"></a>
## [v1.26.0] - 2026-03-25
### Other Improvements
- upgrade go 1.26 & deps ([#48](https://github.com/kumparan/go-connect/issues/48))


<a name="v1.25.0"></a>
## [v1.25.0] - 2026-02-25
### New Features
- use CIDR block to determine private IP, rather than using Regex ([#47](https://github.com/kumparan/go-connect/issues/47))


<a name="v1.24.0"></a>
## [v1.24.0] - 2025-10-29
### New Features
- upgrade go redis and set default buffer sizes ([#46](https://github.com/kumparan/go-connect/issues/46))


<a name="v1.23.0"></a>
## [v1.23.0] - 2025-07-31
### Other Improvements
- use default health check server ([#44](https://github.com/kumparan/go-connect/issues/44)) ([#45](https://github.com/kumparan/go-connect/issues/45))


<a name="v1.22.0"></a>
## [v1.22.0] - 2025-04-15
### New Features
- update to latest dependencies version to resolve security issues


<a name="v1.21.0"></a>
## [v1.21.0] - 2025-02-28
### New Features
- customizeable span name in HTTP Request in trace ([#42](https://github.com/kumparan/go-connect/issues/42))


<a name="v1.20.1"></a>
## [v1.20.1] - 2024-12-19
### Fixes
- upgrade go/x/net dependencies vulnerability ([#41](https://github.com/kumparan/go-connect/issues/41))


<a name="v1.20.0"></a>
## [v1.20.0] - 2024-12-16
### Fixes
- upgrade go version dan dependencies to fix vulnerability issue ([#40](https://github.com/kumparan/go-connect/issues/40))


<a name="v1.19.0"></a>
## [v1.19.0] - 2024-10-14
### New Features
- add deployment.environment resource in tracer ([#39](https://github.com/kumparan/go-connect/issues/39))


<a name="v1.18.2"></a>
## [v1.18.2] - 2024-09-26
### Other Improvements
- circuit breaker can only open by certain error codes


<a name="v1.18.1"></a>
## [v1.18.1] - 2024-07-11
### Other Improvements
- fix vulnerabilities library and fix lint ([#37](https://github.com/kumparan/go-connect/issues/37))


<a name="v1.18.0"></a>
## [v1.18.0] - 2024-07-08
### Fixes
- create proper ping ([#36](https://github.com/kumparan/go-connect/issues/36))

### New Features
- add mysql connector

### Other Improvements
- upgrade go to 1.22


<a name="v1.17.0"></a>
## [v1.17.0] - 2023-12-22
### Fixes
- use applied http conn options which is not nullable ([#33](https://github.com/kumparan/go-connect/issues/33))

### Other Improvements
- upgrade dependencies ([#34](https://github.com/kumparan/go-connect/issues/34))


<a name="v1.16.1"></a>
## [v1.16.1] - 2023-12-05
### Fixes
- use applied http conn options which is not nullable


<a name="v1.16.0"></a>
## [v1.16.0] - 2023-11-16
### New Features
- make keep-alive option configurable on http conn


<a name="v1.15.1"></a>
## [v1.15.1] - 2023-07-06
### Other Improvements
- up grpc & echo lib version


<a name="v1.15.0"></a>
## [v1.15.0] - 2023-04-05
### New Features
- add RegisterHealthCheckService ([#29](https://github.com/kumparan/go-connect/issues/29))


<a name="v1.14.0"></a>
## [v1.14.0] - 2023-04-03
### New Features
- trace before return
- add param excluded ips and user agents
- grpc rate limiter

### Other Improvements
- add comment


<a name="v1.13.0"></a>
## [v1.13.0] - 2023-03-27
### New Features
- recover from panic ([#27](https://github.com/kumparan/go-connect/issues/27))


<a name="v1.12.0"></a>
## [v1.12.0] - 2023-03-13
### New Features
- add asynq task tracer middleware ([#26](https://github.com/kumparan/go-connect/issues/26))


<a name="v1.11.0"></a>
## [v1.11.0] - 2023-03-10
### New Features
- enable exclusion of user agents on rate limiter ([#25](https://github.com/kumparan/go-connect/issues/25))


<a name="v1.10.1"></a>
## [v1.10.1] - 2023-03-07
### Fixes
- remove rate limit information ([#24](https://github.com/kumparan/go-connect/issues/24))


<a name="v1.10.0"></a>
## [v1.10.0] - 2023-03-06
### New Features
- echo redis rate limiter support redis v7


<a name="v1.9.1"></a>
## [v1.9.1] - 2023-02-22
### Fixes
- bump otel version ([#22](https://github.com/kumparan/go-connect/issues/22))


<a name="v1.9.0"></a>
## [v1.9.0] - 2023-02-22
### Fixes
- move tracer into retryableInvoke
- prevent panic on span set attributes

### New Features
- upgrade library to support goredis v9 for redis7 ([#21](https://github.com/kumparan/go-connect/issues/21))


<a name="v1.8.0"></a>
## [v1.8.0] - 2023-02-01
### Code Improvements
- move log level into opt
- naming
- option otel on cockroach
- lowerize function and const name
- lowerize function and const name

### New Features
- create InitializeCockroachConn
- handle opt use otel on NewElasticsearchClient
- create NewElasticsearchClient
- remove insecure option
- add InitTraceProvider
- fix panic
- fix panic
- rename elastic option into http option
- add elastic connect option
- add trace on go redis
- add UnaryServerInterceptor
- add UseOpenTelemetry field


<a name="v1.7.0"></a>
## [v1.7.0] - 2023-01-06
### Code Improvements
- remove grpc connection pool ([#19](https://github.com/kumparan/go-connect/issues/19))


<a name="v1.6.2"></a>
## [v1.6.2] - 2022-11-22
### Fixes
- exclude ip configuration on rate limiter


<a name="v1.6.1"></a>
## [v1.6.1] - 2022-11-21
### Fixes
- ignore private ip on rate limiter


<a name="v1.6.0"></a>
## [v1.6.0] - 2022-11-21
### New Features
- add redis ip rate limiter middleware


<a name="v1.5.2"></a>
## [v1.5.2] - 2022-07-01

<a name="v1.5.1"></a>
## [v1.5.1] - 2022-06-29
### Other Improvements
- fix dependabot issue ([#13](https://github.com/kumparan/go-connect/issues/13))
- fix dependabot issue & upgrade to go 1.18 ([#12](https://github.com/kumparan/go-connect/issues/12))


<a name="v1.5.0"></a>
## [v1.5.0] - 2022-03-23
### New Features
- enable wait for connection when max active connection is rea… ([#11](https://github.com/kumparan/go-connect/issues/11))


<a name="v1.4.3"></a>
## [v1.4.3] - 2020-09-08
### Fixes
- return original error ([#10](https://github.com/kumparan/go-connect/issues/10))


<a name="v1.4.2"></a>
## [v1.4.2] - 2020-09-07
### Fixes
- missing nil
- fix double invoke ([#9](https://github.com/kumparan/go-connect/issues/9))


<a name="v1.4.1"></a>
## [v1.4.1] - 2020-04-20
### New Features
- change max idle and max active default value ([#8](https://github.com/kumparan/go-connect/issues/8))
- add ReadOnly option in go-redis cluster ([#7](https://github.com/kumparan/go-connect/issues/7))


<a name="v1.4.0"></a>
## [v1.4.0] - 2020-04-06

<a name="v1.3.0"></a>
## [v1.3.0] - 2020-04-06
### New Features
- Add gRPC Pool connection constructor ([#6](https://github.com/kumparan/go-connect/issues/6))


<a name="v1.2.0"></a>
## [v1.2.0] - 2020-04-03
### New Features
- add circuit breaker and retry wrapper for grpc UnaryClientInterceptor ([#5](https://github.com/kumparan/go-connect/issues/5))


<a name="v1.1.0"></a>
## [v1.1.0] - 2020-03-18
### New Features
- add config timeout (read, write, dial) in goredis ([#4](https://github.com/kumparan/go-connect/issues/4))


<a name="v1.0.2"></a>
## [v1.0.2] - 2020-03-12
### Fixes
- redis-cluster url validation should be reverse of valid standalone ([#3](https://github.com/kumparan/go-connect/issues/3))


<a name="v1.0.1"></a>
## [v1.0.1] - 2020-03-12
### Fixes
- fix goredis connect on non clustered redis ([#2](https://github.com/kumparan/go-connect/issues/2))


<a name="v1.0.0"></a>
## v1.0.0 - 2020-03-11
### New Features
- init go-connect with http and redis connector ([#1](https://github.com/kumparan/go-connect/issues/1))


[Unreleased]: https://github.com/kumparan/go-connect/compare/v1.34.0...HEAD
[v1.34.0]: https://github.com/kumparan/go-connect/compare/v1.33.0...v1.34.0
[v1.33.0]: https://github.com/kumparan/go-connect/compare/v1.32.1...v1.33.0
[v1.32.1]: https://github.com/kumparan/go-connect/compare/v1.32.0...v1.32.1
[v1.32.0]: https://github.com/kumparan/go-connect/compare/v1.31.0...v1.32.0
[v1.31.0]: https://github.com/kumparan/go-connect/compare/v1.30.1...v1.31.0
[v1.30.1]: https://github.com/kumparan/go-connect/compare/v1.30.0...v1.30.1
[v1.30.0]: https://github.com/kumparan/go-connect/compare/v1.29.0...v1.30.0
[v1.29.0]: https://github.com/kumparan/go-connect/compare/v1.28.0...v1.29.0
[v1.28.0]: https://github.com/kumparan/go-connect/compare/v1.27.0...v1.28.0
[v1.27.0]: https://github.com/kumparan/go-connect/compare/v1.26.0...v1.27.0
[v1.26.0]: https://github.com/kumparan/go-connect/compare/v1.25.0...v1.26.0
[v1.25.0]: https://github.com/kumparan/go-connect/compare/v1.24.0...v1.25.0
[v1.24.0]: https://github.com/kumparan/go-connect/compare/v1.23.0...v1.24.0
[v1.23.0]: https://github.com/kumparan/go-connect/compare/v1.22.0...v1.23.0
[v1.22.0]: https://github.com/kumparan/go-connect/compare/v1.21.0...v1.22.0
[v1.21.0]: https://github.com/kumparan/go-connect/compare/v1.20.1...v1.21.0
[v1.20.1]: https://github.com/kumparan/go-connect/compare/v1.20.0...v1.20.1
[v1.20.0]: https://github.com/kumparan/go-connect/compare/v1.19.0...v1.20.0
[v1.19.0]: https://github.com/kumparan/go-connect/compare/v1.18.2...v1.19.0
[v1.18.2]: https://github.com/kumparan/go-connect/compare/v1.18.1...v1.18.2
[v1.18.1]: https://github.com/kumparan/go-connect/compare/v1.18.0...v1.18.1
[v1.18.0]: https://github.com/kumparan/go-connect/compare/v1.17.0...v1.18.0
[v1.17.0]: https://github.com/kumparan/go-connect/compare/v1.16.1...v1.17.0
[v1.16.1]: https://github.com/kumparan/go-connect/compare/v1.16.0...v1.16.1
[v1.16.0]: https://github.com/kumparan/go-connect/compare/v1.15.1...v1.16.0
[v1.15.1]: https://github.com/kumparan/go-connect/compare/v1.15.0...v1.15.1
[v1.15.0]: https://github.com/kumparan/go-connect/compare/v1.14.0...v1.15.0
[v1.14.0]: https://github.com/kumparan/go-connect/compare/v1.13.0...v1.14.0
[v1.13.0]: https://github.com/kumparan/go-connect/compare/v1.12.0...v1.13.0
[v1.12.0]: https://github.com/kumparan/go-connect/compare/v1.11.0...v1.12.0
[v1.11.0]: https://github.com/kumparan/go-connect/compare/v1.10.1...v1.11.0
[v1.10.1]: https://github.com/kumparan/go-connect/compare/v1.10.0...v1.10.1
[v1.10.0]: https://github.com/kumparan/go-connect/compare/v1.9.1...v1.10.0
[v1.9.1]: https://github.com/kumparan/go-connect/compare/v1.9.0...v1.9.1
[v1.9.0]: https://github.com/kumparan/go-connect/compare/v1.8.0...v1.9.0
[v1.8.0]: https://github.com/kumparan/go-connect/compare/v1.7.0...v1.8.0
[v1.7.0]: https://github.com/kumparan/go-connect/compare/v1.6.2...v1.7.0
[v1.6.2]: https://github.com/kumparan/go-connect/compare/v1.6.1...v1.6.2
[v1.6.1]: https://github.com/kumparan/go-connect/compare/v1.6.0...v1.6.1
[v1.6.0]: https://github.com/kumparan/go-connect/compare/v1.5.2...v1.6.0
[v1.5.2]: https://github.com/kumparan/go-connect/compare/v1.5.1...v1.5.2
[v1.5.1]: https://github.com/kumparan/go-connect/compare/v1.5.0...v1.5.1
[v1.5.0]: https://github.com/kumparan/go-connect/compare/v1.4.3...v1.5.0
[v1.4.3]: https://github.com/kumparan/go-connect/compare/v1.4.2...v1.4.3
[v1.4.2]: https://github.com/kumparan/go-connect/compare/v1.4.1...v1.4.2
[v1.4.1]: https://github.com/kumparan/go-connect/compare/v1.4.0...v1.4.1
[v1.4.0]: https://github.com/kumparan/go-connect/compare/v1.3.0...v1.4.0
[v1.3.0]: https://github.com/kumparan/go-connect/compare/v1.2.0...v1.3.0
[v1.2.0]: https://github.com/kumparan/go-connect/compare/v1.1.0...v1.2.0
[v1.1.0]: https://github.com/kumparan/go-connect/compare/v1.0.2...v1.1.0
[v1.0.2]: https://github.com/kumparan/go-connect/compare/v1.0.1...v1.0.2
[v1.0.1]: https://github.com/kumparan/go-connect/compare/v1.0.0...v1.0.1
