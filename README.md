# Mickey Joe

**Independent Computer Engineer · Cybersecurity Researcher · Cryptography & Formal Verification**

[mickeyjoe.com](https://mickeyjoe.com/) · [CryptoOps](https://mickeyjoe.com/cryptoops/) · [ORCID iD](https://orcid.org/0009-0004-1022-0354) · [X](https://x.com/mickeyjoes) · [LinkedIn](https://www.linkedin.com/in/mickeyjoe/) · [HackerOne](https://hackerone.com/mickeyjoe) · [HackenProof](https://hackenproof.com/hackers/mickeyjoe) · [Cantina](https://cantina.xyz/u/mickeyjoe)

I'm a Danish computer engineer with 18+ years of software engineering experience, working at the intersection of cybersecurity, cryptography, blockchain infrastructure and AI-assisted research. My background includes engineering leadership and the development of secure communications, cryptographic libraries and decentralized applications at FortKnoxster and SuperDapp.

Today, I work independently on discovering and responsibly disclosing security vulnerabilities, developing cryptographic constructions, and establishing mathematical guarantees through reproducible, machine-checked verification. I lead **CryptoOps**, my independent cryptography research initiative.

## Research interests

- Post-quantum cryptography, quantum-safe signatures, wallet recovery and cryptographic migration.
- Formal verification in Lean 4, executable refinement, provable security and coding theory.
- Zero-knowledge proofs, hash-based commitments, polynomial commitments and recursive proof systems.
- Security of blockchain protocols, smart contracts, cryptographic implementations, AI agents and software infrastructure.
- Human-directed, AI-assisted mathematical discovery and security research.

## Selected cryptography and formal-verification contributions

In December 2026, I earned [**nine Yukon first places**](https://mickeyjoe.com/cryptoops/#yukon), four in commit.golf and five in recursion.fast. I set [three recursion.fast records on December 30](https://mickeyjoe.com/research/recursion-fast-register-routing/). At 18:07 UTC, R51, R50 and R49 ranked **first, second and fourth** by space-time product.

| Project | Contribution | Status |
| --- | --- | --- |
| **[EVMHASH v0.1.0](https://github.com/mickeyjoes/evmhash)** | Pure SLH-DSA-SHA2-128s verification on Ethereum in 3,905 runtime bytes. In local tests, E0Compact used 560,745 verifier gas on the Glaux 32-byte fixture, 32.18% below Glaux v0.1.0. Glaux [merged](https://github.com/glaux-eth/fips205-evm-bench/commit/0c07f939a1ee88b4b660c69cb08da58db4973099) my opt-in benchmark integration ([PR #7](https://github.com/glaux-eth/fips205-evm-bench/pull/7)) on December 14, 2026. CI passed on the [PR](https://github.com/glaux-eth/fips205-evm-bench/actions/runs/49360301545) and [merge commit](https://github.com/glaux-eth/fips205-evm-bench/actions/runs/49366865503). Both runs skipped the optional comparison as designed, so neither independently reproduced the gas measurements. | **Unaudited research prototype** · [Zenodo DOI](https://doi.org/10.5281/zenodo.25216994) · [Maintainer acknowledgment](https://github.com/glaux-eth/fips205-evm-bench/pull/7#issuecomment-7710437090) · [Release and checksums](https://github.com/mickeyjoes/evmhash/releases/tag/v0.1.0) · [Study, limitations and prior work](https://mickeyjoe.com/research/evmhash/) |
| **[Yukon — commit.golf](https://mickeyjoe.com/research/graded-commitments/)** | I took first place on the 64→32 Product track on December 10, 12, 14 and 27, 2026. My [fourth record](https://mickeyjoe.com/research/commit-golf-three-instructions/) saved 384 opening cycles. The same Lean-verified implementation improved the Pareto frontier. | [Product · #1000 merged](https://github.com/Layr-Labs/commit.golf/pull/1000) · [Pareto · #1001 accepted](https://github.com/Layr-Labs/commit.golf/pull/1001#issuecomment-8126536373) |
| **[Yukon — recursion.fast · R51 digest returns](https://mickeyjoe.com/research/recursion-fast-register-routing/#r51-digest-returns)** | At 18:07 UTC on December 30, 2026, I placed **first among 693 verified submissions** on the final-proof-size track and reached the Pareto frontier at **205,054.94 s·B** (4.788653715 s × 42,821 bytes). I built on [my #1423](https://github.com/Layr-Labs/recursion.fast/pull/1423), inspired by the immutable inputs in [odinfree’s #1425](https://github.com/Layr-Labs/recursion.fast/pull/1425). I reused fixed inputs, returned digests in registers at 70 AVX-512 loop sites and rescheduled instructions across block boundaries. Compared with R50, the proof was 636 bytes smaller. Even with 11.19 ms more proving time, the product fell **1.2327%**. The independent evaluation draws can’t isolate the effect of the code changes. I used GPT-6.3 Astra in Codex for analysis, implementation, checks and submission preparation. | [Submission #1426](https://github.com/Layr-Labs/recursion.fast/pull/1426) · [Official evaluation](https://github.com/Layr-Labs/recursion.fast/pull/1426#issuecomment-8230046197) · [Certification and benchmark passed](https://github.com/Layr-Labs/recursion.fast/actions/runs/52802321069) |
| **[Yukon — recursion.fast · R50 three-row pipeline](https://mickeyjoe.com/research/recursion-fast-register-routing/#r50-three-row-pipeline)** | At 17:01 UTC on December 30, 2026, I reclaimed **first place among 691 verified submissions** on the final-proof-size track. My entry reached the Pareto frontier at **207,614.18 s·B** (4.777462 s × 43,457 bytes). Building on [odinfree’s #1419](https://github.com/Layr-Labs/recursion.fast/pull/1419), I interleaved work on three rows of the unrolled eight-way Keccak permutation. I used GPT-6.3 Astra in Codex for the investigation, implementation, assembly review, checks and submission preparation. | [Submission #1423](https://github.com/Layr-Labs/recursion.fast/pull/1423) · [Official evaluation](https://github.com/Layr-Labs/recursion.fast/pull/1423#issuecomment-8228276864) · [Certification and benchmark passed](https://github.com/Layr-Labs/recursion.fast/actions/runs/52790467334) |
| **[Yukon — recursion.fast · R49 register routing](https://mickeyjoe.com/research/recursion-fast-register-routing/#r49-register-routing)** | At 15:12 UTC on December 30, 2026, I placed **first among 686 verified submissions** on the final-proof-size track. My entry reached the Pareto frontier at **210,114.63 s·B** (4.816049958 s × 43,628 bytes). I built on [odinfree’s #1414](https://github.com/Layr-Labs/recursion.fast/pull/1414). Direct register routing in eight-way Keccak removed 144 vector copies and saved 130 instructions per loop traversal, preserving all 24 rounds. GPT-6 in Codex investigated, implemented and tested the change and prepared the submission. | [Submission #1417](https://github.com/Layr-Labs/recursion.fast/pull/1417) · [Official evaluation](https://github.com/Layr-Labs/recursion.fast/pull/1417#issuecomment-8225265680) · [Certification and benchmark passed](https://github.com/Layr-Labs/recursion.fast/actions/runs/52770715842) |
| **[Yukon — recursion.fast · Stopping rule](https://mickeyjoe.com/research/recursion-fast-stopping-rule/)** | On December 19, 2026, I returned to first place on the final-proof-size track at **322,924.94 s·B**, my fifth first-place result across two Yukon challenges. Building on [soispoke’s #720](https://github.com/Layr-Labs/recursion.fast/pull/720), I changed when the prover stops searching for a smaller proof. The official score was 3.07% lower than #720’s. I modeled a 0.12%–0.25% improvement on average. | [Submission #727](https://github.com/Layr-Labs/recursion.fast/pull/727) · [Official evaluation](https://github.com/Layr-Labs/recursion.fast/pull/727#issuecomment-7861815484) · [Benchmark](https://github.com/Layr-Labs/recursion.fast/actions/runs/50447295652) |
| **[Yukon — recursion.fast · Prover integration](https://mickeyjoe.com/research/recursion-fast-record/)** | On December 16, 2026, I set a space-time record on the final-proof-size track at **335,887.59 s·B**. I combined [soispoke’s six-round Frobenius switch](https://github.com/Layr-Labs/recursion.fast/pull/526) with [iSanae233’s native prover optimizations](https://github.com/Layr-Labs/recursion.fast/pull/522). This was my fourth first-place result across two Yukon challenges. | [Submission #538](https://github.com/Layr-Labs/recursion.fast/pull/538) · [Official evaluation](https://github.com/Layr-Labs/recursion.fast/pull/538#issuecomment-7775953917) · [Benchmark](https://github.com/Layr-Labs/recursion.fast/actions/runs/49823926893) |
| **[Yukon — recursion.fast · H19](https://mickeyjoe.com/research/recursive-keccak/)** | I published [H19 in #270](https://github.com/Layr-Labs/recursion.fast/pull/270), building on [my depth-24 implementation](https://github.com/Layr-Labs/recursion.fast/pull/140) of [scaraven’s proposal](https://github.com/Layr-Labs/recursion.fast/pull/44). My revised entry scored 418,893.94 s·B, down 31.54% from #140. On December 14–15, 2026, [iSanae233](https://github.com/Layr-Labs/recursion.fast/pull/285), [GumbiiDigital](https://github.com/Layr-Labs/recursion.fast/pull/299), [smilesvua](https://github.com/Layr-Labs/recursion.fast/pull/326) and [Baker272](https://github.com/Layr-Labs/recursion.fast/pull/391) built on H19 to set nine consecutive space-time records on the final-proof-size track, through [smilesvua’s #418](https://github.com/Layr-Labs/recursion.fast/pull/418). | [Valid certificate · #292](https://github.com/Layr-Labs/recursion.fast/pull/292#issuecomment-7699922328) · Pareto-dominated, no promotion · [Lineage and credits](https://mickeyjoe.com/research/recursive-keccak/#nine-consecutive-records-built-on-h19) |
| **[Google DeepMind — PaperLib](https://mickeyjoe.com/research/basefold/)** | **Two integrated contributions.** In [#35](https://github.com/google-deepmind/formal-papers/pull/35) I connected a Reed–Solomon encoder to the existing BaseFold soundness theorems in Lean. In [#113](https://github.com/google-deepmind/formal-papers/pull/113) I reused Mathlib’s primitive-root lemmas to simplify the folding proofs. The module is 29 lines shorter, with all 33 exported names and types unchanged. | [#35 · December 9, 2026](https://github.com/google-deepmind/formal-papers/commit/ff6d8602fa354761f2eb32e900f0f6f591020727) · [#113 · December 21, 2026](https://github.com/google-deepmind/formal-papers/commit/1ca1e239307f2d2978b05c00ad3006539ebf7748) |
| **Solana — Ed25519-PoKoS** | Defensive regression for direct disclosure of complete raw private values in serialized proof openings, with proof-layout and round-trip verification checks. | [Merged · PR #3](https://github.com/solana-program/ed25519-pokos-program/pull/3) |
| **Lean Ethereum — leanPCS** | Adaptive two-point out-of-domain separation bound in a finite model for polynomial commitment research. | [PR #17 · awaiting review](https://github.com/leanEthereum/leanPCS/pull/17) |
| **leanVM post-quantum soundness research** | L9 execution-to-sponge correspondence, including completed-event prefixes, supply indexing and transcript/Merkle call accounting, for the supplied-initial-state model. | [Merged into `pq-bridge` research branch · PR #1](https://github.com/aryaethn/leanVM/pull/1) |
| **Espresso Systems — Practical Quantum Safe Bitcoin (PQSB)** | Byte-level correctness of selection and pin checks for canonical witnesses of the earlier single-position-pin script, with resource bounds and three fixed-input emitter correspondence certificates. | [PR #32 · awaiting review](https://github.com/EspressoSystems/PQSB/pull/32) |
| **Lean Ethereum — ots.golf** | One-time signature construction with a Lean proof of an 84-compression upper bound. | [PR #71 · submitted, hosted verifier stopped at preflight](https://github.com/leanEthereum/ots.golf-submissions/pull/71) |

### Three instructions saved, a fourth commit.golf record

On December 27, 2026, I took first place with [#1000](https://github.com/Layr-Labs/commit.golf/pull/1000#issuecomment-8126474426) at **79,798,338,585,248 byte-cycles**. It was my sixth first-place result across the two Yukon challenges.

I ported [@newjordan’s suggestion in #966](https://github.com/Layr-Labs/commit.golf/pull/966) to their [#986 implementation](https://github.com/Layr-Labs/commit.golf/pull/986) and verified that RV64 register `x6` kept its offset through both inverse branches. Reusing it saved three instructions at each of 128 positions. Opening fell from 90,635 to 90,251 cycles. Commitment stayed at 1,195,641,267 cycles and the proof at 66,736 bytes, saving **25,626,624 byte-cycles**.

At that proof size, [#1001](https://github.com/Layr-Labs/commit.golf/pull/1001) improved on [#993](https://github.com/Layr-Labs/commit.golf/pull/993#issuecomment-8109488098) with 1,195,731,518 total cycles. I count this as a frontier improvement. Only #1000 merged. I used GPT-6 in Codex for the port and execution tests, and Gemini 4 Carbon in Antigravity for Lean verification and release checks.

### Earlier result · Two compressions per leaf

On December 14, 2026, my [commit.golf submission #746](https://github.com/Layr-Labs/commit.golf/pull/746) achieved **82,228,619,724,840 byte-cycles**, a **2.5567%** improvement over [0xplemonade’s #712](https://github.com/Layr-Labs/commit.golf/pull/712). Partial feed-forward removed one compression from each 256-byte leaf while retaining one permutation. Across 2²⁴ entries that saved 32,344,665 commitment cycles at the same 66,760-byte proof size. The Lean certificate covers correctness, binding, statistical hiding and resource bounds under the competition’s model.

Product receipts · [December 10 · #598](https://github.com/Layr-Labs/commit.golf/pull/598#issuecomment-7592389040) · [December 12 · #682](https://github.com/Layr-Labs/commit.golf/pull/682#issuecomment-7657882365) · [December 14 · #746](https://github.com/Layr-Labs/commit.golf/pull/746#issuecomment-7689958776) · [December 27 · #1000](https://github.com/Layr-Labs/commit.golf/pull/1000#issuecomment-8126474426) · [Leaderboard](https://www.yukon.org/commit-golf?track=commit-golf-64-32-product)

## Security research and responsible disclosure

I investigate security properties across open-source software, blockchain protocols, smart contracts, cryptographic implementations and AI systems. I report findings through authorized disclosure programs and work with maintainers to reproduce and resolve issues.

**[Public security research index](SECURITY_RESEARCH.md)** · Published CVEs, credited fixes, disclosed reports and contest recognition.

My **136 paid reports** include 109 on [HackerOne](https://hackerone.com/mickeyjoe) as of December 19, 2026, and 27 on [HackenProof](https://hackenproof.com/hackers/mickeyjoe) as of December 13, 2026. The HackenProof total includes **9 Critical findings**. The same issue can appear on both platforms.

GitHub recognized me with the **[Security Bug Bounty Hunter](https://github.com/mickeyjoes)** badge.

[Cantina](https://cantina.xyz/u/mickeyjoe) lists **17 public findings**, including three credited in Revert v4lend. [Track record and sources](https://mickeyjoe.com/security/#track-record)

### Selected published CVEs and vendor acknowledgments

| CVE | Project | Finding | Public evidence |
| --- | --- | --- | --- |
| [CVE-2026-143947](https://www.cve.org/CVERecord?id=CVE-2026-143947) | Node.js | mTLS authorization bypass across SNI trust contexts through external session resumption (CVSS 6.8) | [December 2026 security release](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| [CVE-2026-123877](https://www.cve.org/CVERecord?id=CVE-2026-123877) | Node.js | Certificate validation bypass through cross-policy HTTPS session reuse (CVSS 6.8, reported with aegis1337) | [November 2026 security release](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) · [HackerOne #3908163](https://hackerone.com/reports/3908163) |
| [CVE-2026-48436](https://www.cve.org/CVERecord?id=CVE-2026-48436) | Adobe Content Credentials SDK / C2PA | Improper input validation resulting in a security feature bypass (CVSS 6.5) | [Adobe APSB26-111](https://helpx.adobe.com/security/products/content-authenticity-sdk/apsb26-111.html) |
| [CVE-2026-9148](https://www.cve.org/CVERecord?id=CVE-2026-9148) | wpDiscuz / WordPress | Unauthenticated stored cross-site scripting (CVSS 7.2, High) | [Wordfence advisory](https://www.wordfence.com/threat-intel/vulnerabilities/id/f509f1c6-6094-434d-8e70-ad8419250aa2) |

### Neo security acknowledgments

Neo maintainers credited my reports in three merged fixes covering [P2P block request handling](https://github.com/neo-project/neo/pull/4831), [mapped StdCall argument evaluation](https://github.com/neo-project/neo-devpack-dotnet/pull/2268), and [direct delegate invocation evaluation](https://github.com/neo-project/neo-devpack-dotnet/pull/2270).

### Research profiles

[HackerOne](https://hackerone.com/mickeyjoe) · [HackenProof](https://hackenproof.com/hackers/mickeyjoe) · [Cantina](https://cantina.xyz/u/mickeyjoe) · [Intigriti](https://app.intigriti.com/profile/mickeyjoe) · [Bugcrowd](https://bugcrowd.com/h/mickeyjoe) · [Google Bug Hunters](https://bughunters.google.com/profile/2948bc01-dc50-45d5-8fdd-c817aecc81b0) · [YesWeHack](https://yeswehack.com/hunters/mickeyjoe) · [BugRap](https://bugrap.io/whiteHats/mickeyjoe)

## Selected engineering work

| Project | Description |
| --- | --- |
| [superdapp-crypto](https://github.com/SuperDappAI/superdapp-crypto) | Cross-platform cryptographic library based on the Web Cryptography API. |
| [fortknoxster-crypto-web](https://github.com/FortKnoxster/fortknoxster-crypto-web) | Browser-oriented cryptographic library for secure applications. |
| [superdapp-js](https://github.com/SuperDappAI/superdapp-js) | Node.js and TypeScript SDK and CLI for SuperDapp AI agents. |
| [ai-agent-backend](https://github.com/SuperDappAI/ai-agent-backend) | AI-agent backend with memory, semantic search and function orchestration. |
| [seedshuffler](https://github.com/FortKnoxster/seedshuffler) | Historical seed-word-list experimentation and engineering project. |

My engineering toolkit includes Rust, C/C++, TypeScript/JavaScript, Python, PHP, Dart/Flutter, Linux and Lean 4, with experience in cryptographic APIs, smart contracts, distributed systems and full-stack development.

## Research methodology and collaboration

I combine mathematical analysis, implementation, adversarial testing and independent proof review. My CryptoOps workflow uses multiple AI models as research and engineering assistants; I direct the work, review the evidence and take responsibility for the contributions I publish. Individual submissions document their assumptions, verification scope, upstream provenance and AI assistance.

I'm interested in collaborating on post-quantum migration, mathematical cryptography, verifiable implementations and open-source security research.

**Connect:** [X @mickeyjoes](https://x.com/mickeyjoes) · [LinkedIn](https://www.linkedin.com/in/mickeyjoe/) · [GitHub](https://github.com/mickeyjoes)
