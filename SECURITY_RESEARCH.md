# Public security research

Public vulnerability disclosures and remediation credits for Mickey Joe (`mickeyjoe` on disclosure platforms, `mickeyjoes` on GitHub). Each finding appears once, with related advisories, reports and fixes grouped in the same row.

## Published CVEs

| Project | Finding | Official severity | CVE publication | Disposition and evidence |
| --- | --- | --- | --- | --- |
| Node.js | mTLS authorization bypass across SNI trust contexts | Medium (CVSS 6.8) | 2026-12-09 | Fixed in the December security releases. [CVE-2026-143947](https://www.cve.org/CVERecord?id=CVE-2026-143947) · [Node.js advisory and credit](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| Node.js | HTTPS certificate validation bypass across trust policies | Medium (CVSS 6.8) | 2026-11-11 | Fixed in the November security releases. Shared reporter credit with `aegis1337`. [CVE-2026-123877](https://www.cve.org/CVERecord?id=CVE-2026-123877) · [Node.js advisory and credit](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) · [HackerOne #3908163](https://hackerone.com/reports/3908163) |
| Adobe Content Credentials SDK / C2PA | Security feature bypass from improper input validation | Important (CVSS 6.5) | 2026-08-11 | Fixed in Adobe’s security update. Adobe credits MJ (`mickeyjoe`). [CVE-2026-48436](https://www.cve.org/CVERecord?id=CVE-2026-48436) · [Adobe APSB26-111](https://www.adobe.com/trust/security/products/content-credentials-sdk/apsb26-111.html) |
| wpDiscuz / WordPress | Unauthenticated stored cross-site scripting | High (CVSS 7.2) | 2026-07-03 | Patched. Wordfence published the advisory on July 2 and credits `mickeyjoe`. [CVE-2026-9148](https://www.cve.org/CVERecord?id=CVE-2026-9148) · [Wordfence advisory](https://www.wordfence.com/threat-intel/vulnerabilities/id/f509f1c6-6094-434d-8e70-ad8419250aa2) |

## Public remediation acknowledgments

Neo maintainers name `@mickeyjoes` as the reporter in each linked pull request. The dates are when the upstream fixes merged.

| Project | Finding | Official severity | Remediation date | Disposition and evidence |
| --- | --- | --- | --- | --- |
| Neo P2P | Peer prioritization after block request timeouts | Unlisted | 2026-11-09 | Fix merged. [PR #4831 and reporter credit](https://github.com/neo-project/neo/pull/4831) · [Merged commit](https://github.com/neo-project/neo/commit/c5717033fb04dab3f53a7ed8c1599fb74c06bccc) |
| Neo DevPack compiler | Named argument evaluation order in mapped StdCall invocations | Unlisted | 2026-11-11 | Fix merged. [PR #2268 and reporter credit](https://github.com/neo-project/neo-devpack-dotnet/pull/2268) · [Merged commit](https://github.com/neo-project/neo-devpack-dotnet/commit/c6ed9dde77ecef00896f78e90ed46a7e7728c944) |
| Neo DevPack compiler | Argument evaluation order in direct delegate invocations | Unlisted | 2026-11-07 | Fix merged. [PR #2270 and reporter credit](https://github.com/neo-project/neo-devpack-dotnet/pull/2270) · [Merged commit](https://github.com/neo-project/neo-devpack-dotnet/commit/f7ca6dc9a6e801ea882f7e55ee98010511ebcf97) |

## Publicly disclosed reports

HackenProof lists its report creation dates. Where the platform leaves the publication or remediation date unlisted, the table labels the available date as a submission date.

| Project | Finding | Official severity | Date | Disposition and evidence |
| --- | --- | --- | --- | --- |
| OpenThread | Buffer overflow in CoAP option parsing | Unlisted | 2026-03-11 (fix merged) | Google Bug Hunters credits Mickey Joe and lists the report as Fixed. [Google VRP report](https://bughunters.google.com/reports/vrp/m7mkS97ge) · [Upstream fix](https://github.com/openthread/openthread/pull/12670) |
| Overlayer | First inbound bridge transfer can lock user funds | Critical | 2026-03-27 (submitted) | Disclosed. [HackenProof OVLRSCDD-24](https://hackenproof.com/reports/OVLRSCDD-24) |
| Zendex | Invalid joins can create unbacked vault notes | Critical | 2026-08-30 (submitted) | Disclosed. [HackenProof ZNDXSCDD-136](https://hackenproof.com/reports/ZNDXSCDD-136) |
| Zendex | Withdrawal replay can cause loss of vault deposits | Critical | 2026-08-30 (submitted) | Disclosed. [HackenProof ZNDXSCDD-138](https://hackenproof.com/reports/ZNDXSCDD-138) |

## Public contest findings

The Rain entries are individually attributed in the public HackenProof contest reports. Severity and disposition follow the labels on those pages.

| Project | Finding | Official severity | Date | Disposition and evidence |
| --- | --- | --- | --- | --- |
| Rain / RAIN-USDR | Liquidation accounting can understate reserve losses | High | 2026-09-14 (submitted) | Disclosed. [HackenProof RAINUSDR-1232](https://hackenproof.com/reports/RAINUSDR-1232) |
| Rain / RAIN-USDR | Debt issuance can exceed reserve solvency limits | Medium | 2026-09-14 (submitted) | Disclosed. [HackenProof RAINUSDR-1238](https://hackenproof.com/reports/RAINUSDR-1238) |
| Rain / RAIN-USDR | Cross-vault collateral accounting can misstate reserve solvency | High | 2026-09-14 (submitted) | Disclosed. [HackenProof RAINUSDR-1248](https://hackenproof.com/reports/RAINUSDR-1248) |
| Rain / RAIN-USDR | Liquidation throttle bypass | High | 2026-09-15 (submitted) | Disclosed. [HackenProof RAINUSDR-1253](https://hackenproof.com/reports/RAINUSDR-1253) |
| Rain / RAIN-USDR | Price circuit breaker can miss threshold breaches | Medium | 2026-09-15 (submitted) | Disclosed. [HackenProof RAINUSDR-1254](https://hackenproof.com/reports/RAINUSDR-1254) |

## Other public recognition

GitHub displays the **Security Bug Bounty Hunter** badge under Highlights on [Mickey Joe’s profile](https://github.com/mickeyjoes).

| Project | Recognition | Date | Evidence |
| --- | --- | --- | --- |
| Revert v4lend / Cantina | Cantina credited `@mickeyjoe` with three findings (2 High, 1 Medium), all marked as duplicates. | 2026-11-03 (contest ended) | [Official competition leaderboard](https://cantina.xyz/competitions/e275368c-547d-4d91-a418-053ad31082a8/leaderboard) |
| Reserve Governor / Cantina | The public leaderboard lists `@mickeyjoe` tied for seventh. | 2026-05-10 (contest ended) | [Official competition leaderboard](https://cantina.xyz/competitions/980a5976-9a7d-4014-b2e1-c248b4c6fa44/leaderboard) |

[Back to profile](README.md)
