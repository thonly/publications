# Census pre-registration — `b-encrypt-to-name-full`

*Published verbatim from the private memory file `project_b_agreement.md` by `census.py publish-prereg` (A251), before any search ran. ⛔ Never edited: a correction is a new file. The census's RESULT is recorded after the searches, in the paper that cites it.*

## ⏳ §census-b-encrypt-to-name-full — PRE-REGISTERED 2026-12-23, **BEFORE ANY SEARCH RAN** (roadmap A812, the founder's *"add to backlog"* of 2026-12-10; run on his *"do 1, 3, 4"* of 2026-12-23)

**The claim** is claim 5 of `the-press-the-layers-and-the-scope` (§7.11), as conjuncts. The quick census (§census-b-encrypt-to-name) already found *encrypting to a person by a name* and *a key pair tied to a passkey's PRF output* public; they are cited from it, not searched again.

**(a)** one encryption SEED per person, stored only as WRAPS, one per passkey of that person (each opened by that passkey's PRF output) plus an optional recovery code, the key pair derived from it at each use, the operator holding no unwrapped seed · **(b)** the public key published by a statement signed by a PASSKEY already listed under the name · **(c)** that statement recorded in the SAME public append-only log as the name's other signed statements · **(d)** the exact-name look-up returning the key WITH that statement, beside the name's listed passkeys AND the dated statements about them (personhood and device layers) · **(e)** the sender's client, before encrypting, checking that the signer was listed for the name AS OF the statement's minute and that the statement is in the log, refusing if either fails, and showing the layers as facts, never a score.

| | prediction, pre-data (KILL-FIRST order) |
|---|---|
| **P-BEF1** — (c) | **KILLS** at mechanism width: Keybase's signature chain records a user's keys, encryption keys among them, and their other signed statements in one chain under a public Merkle root |
| **P-BEF2** — (a) | **KILLS** at mechanism width without the passkey (Keybase's per-user key: one seed, encrypted to each device and to a paper key); **NARROWS** with the PRF wraps (password managers, passkey toolkits, end-to-end encrypted note apps) |
| **P-BEF3** — (b) | **NARROWS**: XMTP lets a passkey member approve an installation whose key package others encrypt to; a WebAuthn assertion over the encryption key itself is less common |
| **P-BEF4** — (e) | **NARROWS**: key-transparency clients check inclusion before use (CONIKS, WhatsApp, Apple); *as of the statement's minute* and *refuse, then show the layers as facts* less common |
| **P-BEF5** — (d) | **NARROWS**: Keybase shows a user's identity proofs beside the key before encrypting; dated PERSONHOOD statements about the signing passkeys, returned with the key, likely not found |
| **P-BEFC** — ⭐ **CONTROL**, one per source group | ✅ each must be found, or that group's NOT FOUND rows are VOID: web → Keybase's per-user key documentation · patents → US10510057B2's page on Google Patents · academic → CONIKS (Melara et al., USENIX Security 2015) · standards → RFC 9420 (MLS) · non-english → LINE's Japanese engineering article on Letter Sealing |
| **P-BEFN** — all five in one system | NOT FOUND, narrowly; Keybase the nearest, short of passkeys and personhood layers |

**Also to be read on their own pages, not through summaries (A812):** XMTP's identity specification (JOIN-001 to JOIN-019, verbatim) and its API specification (is its log public and append-only?) · Signal PQXDH · Apple PQ3 and Contact Key Verification · WhatsApp's auditable key directory · pknotes · Tinfoil.

**Depth:** `full` · **Aperture, declared before searching:** commercial and non-commercial web (product documentation, protocol and open-source projects) · patents (Google Patents pages by phrase and by number, one hop from the nearest hit, as a general web index reaches them) · academic (arXiv, IACR ePrint, USENIX, ACM, IEEE pages and indexed PDFs) · standards (IETF, including the keytrans and MLS work; W3C WebAuthn and DID; FIDO Alliance) · Japanese, Korean and Chinese queries. **Not covered:** Khmer (NOT RUN) · paywalled text · non-public vendor systems · IP.com · any patent's claims, which are never read.
⚠️ **Honest discount, pre-committed:** the search tool is a general web index, not Scholar or Google Patents' own search, so a null is weak at any depth. A conjunct KILLED here leaves claim 5 and is cited in §2.8; if (a) to (e) are each public, claim 5 can stand only as the composition, and only if P-BEFN holds.
