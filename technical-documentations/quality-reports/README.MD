# VOTING Stimmregister - Quality Reports

The product [SonarQube](https://www.sonarqube.org/) is used for static code analysis.

The quality profiles used for this are stored in the [sonar-quality-profiles](./sonar-quality-profiles/) directory.

## Component Metrics

| Metric | Stimmregister Service | Stimmregister WebApp | Stimmregister E-Service | Stimmregister E-Voting |
| --- | --- | --- | --- | --- |
| Type | Backend | Frontend | Backend | Backend |
| Version | `v2.28.2` | `v3.10.7` | `v2.0.7` | `v2.8.4` |
| Used Quality Profiles | Abraxas v1.4 way (cs)<br>Abraxas v1.0 way (docker)<br>Sonar way (json)<br>Abraxas v1.2 way (xml)<br>Abraxas v1.0 way (yaml) | Abraxas v1.1 way (css)<br>Abraxas v1.5 way (js)<br>Abraxas v1.6 way (ts)<br>Abraxas v1.2 way (web) | Abraxas v1.4 way (cs)<br>Abraxas v1.0 way (docker)<br>Sonar way (json)<br>Abraxas v1.0 way (yaml) | Abraxas v1.4 way (cs)<br>Abraxas v1.0 way (docker)<br>Sonar way (json)<br>Abraxas v1.2 way (xml)<br>Abraxas v1.0 way (yaml) |
| Quality Gate | `OK` | `OK` | `OK` | `OK` |
| Vulnerabilities | 0 | 0 | 0 | 0 |
| Bugs | 0 | 0 | 0 | 0 |
| Code Smells | 210 | 37 | 3 | 84 |
| Accepted Issues | 10 | 1 | 9 | 1 |
| Security Hotspots | 0 | 0 | 0 | 0 |
| Coverage | 72.3% | 0.0% | 0.0% | 83.1% |
| Duplicated Lines | 1092 | 0 | 0 | 0 |
| Lines to Cover | 11,441 | 848 | 55 | 1,858 |
| Lines of Code (ncloc) | 28,076 | 7,911 | 229 | 3,383 |
| Maintainability Rating | A | A | A | A |
| Reliability Rating | A | A | A | A |
| Security Rating | A | A | A | A |
