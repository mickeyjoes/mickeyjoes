# Mickey Johnnysson

**Independent Computer Engineer · Cybersecurity Researcher · Cryptography & Formal Verification**

[GitHub](https://github.com/mickeyjoes) · [X](https://x.com/mickeyjoes) · [LinkedIn](https://www.linkedin.com/in/mickeyjoe/) · [HackerOne](https://hackerone.com/mickeyjoe) · [HackenProof](https://hackenproof.com/hackers/mickeyjoe) · [Cantina](https://cantina.xyz/u/mickeyjoe)

I'm a Danish computer engineer with 18+ years of software engineering experience, working at the intersection of cybersecurity, cryptography, blockchain infrastructure and AI-assisted research. My background includes engineering leadership and the development of secure communications, cryptographic libraries and decentralized applications at FortKnoxster and SuperDapp.

Today, I work independently on discovering and responsibly disclosing security vulnerabilities, developing cryptographic constructions, and establishing mathematical guarantees through reproducible, machine-checked verification. I lead **CryptoOps**, my independent cryptography research initiative.

## Research interests

- Post-quantum cryptography, quantum-safe signatures, wallet recovery and cryptographic migration.
- Formal verification in Lean 4, executable refinement, provable security and coding theory.
- Zero-knowledge proofs, hash-based commitments, polynomial commitments and recursive proof systems.
- Security of blockchain protocols, smart contracts, cryptographic implementations, AI agents and software infrastructure.
- Human-directed, AI-assisted mathematical discovery and security research.

## Selected cryptography and formal-verification contributions

| Project | Contribution | Status |
| --- | --- | --- |
| **Yukon / Eigen Labs — commit.golf** | Graded hash-chain vector commitment with compact openings and a complete Lean certificate for the submitted RISC-V programs. Set the certified #1 record in the 64→32 Product track (30-cycle permutation) on December 10, 2026. | [Verified, merged and promoted · PR #598](https://github.com/Layr-Labs/commit.golf/pull/598) |
| **Google DeepMind — PaperLib** | Formalized the Reed–Solomon foldable-code construction and its connection to the existing BaseFold soundness development. | [Integrated into PaperLib](https://github.com/google-deepmind/formal-papers/commit/ff6d8602fa354761f2eb32e900f0f6f591020727) |
| **Solana — Ed25519-PoKoS** | Defensive regression for direct disclosure of complete raw private values in serialized proof openings, with proof-layout and round-trip verification checks. | [Merged · PR #3](https://github.com/solana-program/ed25519-pokos-program/pull/3) |
| **Lean Ethereum — leanPCS** | Adaptive two-point out-of-domain separation bound in a finite model for polynomial commitment research. | [PR #17 · awaiting review](https://github.com/leanEthereum/leanPCS/pull/17) |
| **leanVM post-quantum soundness research** | L9 execution-to-sponge correspondence, including completed-event prefixes, supply indexing and transcript/Merkle call accounting, for the supplied-initial-state model. | [Merged into `pq-bridge` research branch · PR #1](https://github.com/aryaethn/leanVM/pull/1) |
| **Espresso Systems — Practical Quantum Safe Bitcoin (PQSB)** | Byte-level correctness of selection and pin checks for canonical witnesses of the earlier single-position-pin script, with resource bounds and three fixed-input emitter correspondence certificates. | [PR #32 · awaiting review](https://github.com/EspressoSystems/PQSB/pull/32) |
| **Lean Ethereum — ots.golf** | One-time signature construction with a Lean proof of an 84-compression upper bound. | [PR #71 · submitted, hosted verifier stopped at preflight](https://github.com/leanEthereum/ots.golf-submissions/pull/71) |

### Featured result: commit.golf

On December 10, 2026, my graded hash-chain construction established a certified record of **84,816,807,188,200 byte-cycles**, improving the previous promoted score by **0.8726%**, with **35.08% fewer opening cycles** and **728 fewer proof bytes**. The official verifier accepted the complete Lean certificate, covering the competition's binding, statistical hiding, executable correctness and resource guarantees under its ideal-primitive model.

[Official verification receipt](https://github.com/Layr-Labs/commit.golf/pull/598#issuecomment-7592389040) · [Competition leaderboard](https://www.yukon.org/commit-golf?track=commit-golf-64-32-product) · [Promoted source](https://github.com/Layr-Labs/commit.golf/commit/b86a4e1e1577f565941af1ef22e240fef36c6217)

## Security research and responsible disclosure

I investigate security properties across open-source software, blockchain protocols, smart contracts, cryptographic implementations and AI systems. I report findings through authorized disclosure programs and work with maintainers to reproduce and resolve issues.

**[Public security research index](SECURITY_RESEARCH.md)** · Published CVEs, credited fixes, disclosed reports and contest recognition.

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
