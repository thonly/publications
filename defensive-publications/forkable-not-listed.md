---
title: "Payment Modes That Travel With Forks: Voluntary Post-Use Payment Beside Fixed-Price Sales in a Store for Agent Skills, With Signed Upward Lineage, No Platform Fee on the Gift Side, and a Committed Maker-First Order"
subtitle: "Forkable, Not Listed — a store for the prompts, skills and agents people make with coding agents, where every recipe card carries the names of its cooks"
authors: "Thon Ly · Miss Aquarius℠"
kind: mechanism
genre: defensive-publications
category: mechanism
priority: tier-b
program: open
status: draft
date: 2026-12-07
license: CC0-1.0
slug: forkable-not-listed
venue: thonly.org/research/forkable-not-listed
canonical_url: https://thonly.org/research/forkable-not-listed
license_note: "[Creative Commons CC0 1.0 Universal (public domain)](https://creativecommons.org/publicdomain/zero/1.0/) for the mechanism, the analysis and the claims; trademark rights to specific marks reserved separately by author and HeartBank®."
---

> **Note.** This paper discloses a design that is not built and has no build date. Following this corpus's rule for unbuilt work, it publishes the claims and withholds the implementation. Its prior-art census was pre-registered publicly before the first search ran, and it found every part of the design already public on its own; what is claimed is the combination, and §2 says exactly how little that is. Two of the design's properties turned out, under an adversarial reading before drafting, to be rules; §10 records which, and why.

## Preamble

*Flourish — folklore, not canon.* In many kitchens a recipe travels on a card. A grandmother writes it; a neighbor copies it and adds a note in the margin (*less sugar*, *use palm sugar if you have it*); the neighbor's son copies the neighbor's card and adds his own. Nobody pays for the card. When the son serves the dish, someone at the table asks where it came from, and the answer is the list of names on the card, oldest first. Nobody can look at the grandmother's card and count how many copies were made from it, and nobody thinks that would be a sensible thing to know.

This paper is about a store for a new kind of recipe: the instructions people write for coding agents, which make pictures, films and whole applications. It tries to keep three things the card already had: the names travel with the copy, the copier can change anything, and the store does not count. **Delete this preamble and every claim below stands unchanged.**

---

## Prior-Art and Non-Assertion Statement

This document is published to establish prior art and to place the described mechanism irrevocably in the public domain under CC0 1.0 Universal.

**The authors will not seek patent protection on any mechanism disclosed here, and commit not to assert any patent right against any party practicing it.** This commitment is stated rather than implied, is permanent, and is not conditioned on reciprocity, attribution, or field of use. It extends to every mechanism disclosed in this paper, claimed or not, in any combination, including the disclosed variants, and to every implementation of it. Trademark rights on specific marks (**HeartBank®**, **Miss Aquarius℠**, **B-Registry℠**, **B-Called℠**, **B-Origin℠**) are separately reserved; the dedication concerns the mechanism, not the marks.

**What is claimed as contribution is narrow, and it is stated first because the census found every part already public.** Naming an item under its publisher's account (`owner/item`) is how package registries and code hosts have worked for years. Money passing from buyer to seller through a payment processor's direct charge, with the seller as merchant of record, is a documented platform pattern. An IETF Internet-Draft of June 2026 already requires that the initiator of an agent's action never approve it, and that approval be a user-verified signature. Signature checks before a skill is installed, and pinning the verified version, are shipping in 2026. Voluntary payment for software with no fee to use it is decades old as donationware and "honestyware"; a creator platform charging nothing on tips and a fee on shop sales is public (by its published fee table as shown in a search listing; the page itself refused a fetch on the census date). Provenance records that name a parent asset are an industry specification. A 2026 software license already forbids selling a derivative without permission while allowing voluntary donations. Randomized rankings that spread exposure among producers are a research literature. **What was not found, in the aperture and on the date stated in §2, is these parts composed in one store for agent skills: a fork's signed record naming its parent's exact version and carrying the parent's payment mode by default, a fee charged only on fixed-price sales, and an order that is a committed draw by maker first, the same for everyone.**

**Live patents.** The census recorded two granted United States patents in the neighborhood, shown as active in Google Patents' status field on 7 December 2026 (not a legal status determination). §2.5 records them by title and date. We make no statement about the scope of any patent's claims or whether any design falls within them, and a publication dated after a patent's priority date does nothing to that patent.

**Date and evidence.** First published 7 December 2026. The census's pre-registration was pushed publicly to this corpus's repository before its first query (§2.1). The text is committed to the public GitHub mirror of the corpus, and the corpus's standing chain anchors each revision to the Bitcoin blockchain through OpenTimestamps and signs it under RFC 3161 by three timestamp authorities in three jurisdictions, one of them eIDAS-qualified. A timestamp proves this exact text existed no later than its date, and nothing about authorship, originality or the validity of any claim. **Whether the composition claimed in §13 is non-obvious is an examiner's determination this publication exists to inform.**

---

## Abstract

A store for agent skills (prompts, skills and agent definitions that people write for coding agents) is specified in which each item's name is scoped under its maker's own account, so that uniqueness is inherited from the account and no second namespace exists; every version is signed by its maker, readable by whoever runs it, checked by the installing agent and pinned, and never updated without the person's new consent; and a security scan is published as a scoped report rather than a verdict. Each item is offered in one of two payment modes: a fixed price, on which a per-transaction fee at cost may apply, or voluntary payment after use ("Thank After"), on which no fee applies. Money passes from buyer to maker by the payment processor's direct charge and never through the store. A fork names its parent's exact signed version in its own signed record, so lineage points upward only, and the parent's payment mode travels to the fork by default: a fork of a voluntary-payment item stays voluntary unless its maker permits sale, and a fork of a sold item is not sold without its maker's permission. The store never lists or counts an item's forks, shows no stars, reviews, or counts of downloads or thanks, and orders search results by a committed, recomputable draw, by maker first and item second, the same for every viewer. A person's coding agent coordinates purchase and install; every purchase and install requires the person's own passkey press.

A full prior-art census, pre-registered publicly, found every part public and the composition not found. Two properties of the design proved to be rules under adversarial review: lineage does not prevent a third party from indexing forks, and the default payment mode binds only a fork that declares its parent. The draw's first level is the verified person, not the account: an account enters it only with a proof that one person stands behind it, one entry per person, and the order is only as fair as that proof. The paper states these limits where they bite and registers no prediction yet; three are stated and owed.

---

## 1 · The problem, and what this paper is for

### 1.1 Know-how that ships as a file

In 2025 and 2026 a new kind of artifact became common: a short folder of instructions, with optional scripts and resources, that a coding agent loads to do a particular kind of work. The open format names its entry file `SKILL.md`. A skill can make a storyboard, lay out a menu, write a game, or build and deploy a working web application. Prompts are the simplest case (instructions only); agent definitions are the most elaborate (instructions plus tools, hooks or connections to services that run on their own). This paper calls all three *agent skills*, and treats the differences between them as a field on one kind of item, not as three kinds of item.

Agent skills have three properties that matter for how they should be sold or given.

- **They are copyable.** A skill is text. An agent must read it to run it, so anyone who runs it holds a copy.
- **They are improvable.** A person who receives a skill that almost does what they want edits it. The ordinary workflow, in the words of this paper's first author, is: *use someone else's skill as a starting point; improve or personalize it; sell or give my version forward.*
- **They run with the runner's permissions.** A skill can carry scripts. An agent that installs a malicious skill acts with the authority of the person who installed it. A 2026 paper, read only in summary for this census (§2), reports a campaign of more than a thousand malicious skills.

### 1.2 The store model they inherited

The stores that appeared for agent skills in 2026 copied the application store: a catalog, a ranking, a cut of each sale, and a checkout that holds the money before passing it on. The census did not verify any one marketplace's percentage, and this paper quotes none; the shape is what matters.

Each of those choices fits a store for rivalrous goods badly when the goods are copyable and improvable:

- **A ranking is a thing to sell.** Once an order exists, position in it has a price, and a store that can sell position eventually does. The test this institution uses is simple: *is there an index?* A page reached because the reader already knows the name is an address; a page reached by browsing has an order, and an order can be sold.
- **A cut of every sale taxes the gift as well as the trade.** When the same store carries free and voluntary-payment items beside priced ones, a percentage applies to whatever passes through.
- **A checkout that holds the money makes the store a party to every payment** — refunds, disputes, payouts, and the regulation that comes with holding other people's money.
- **A popularity signal on a copyable good rewards the copy with the most copies.** It says nothing about whether the copy is any good, and it turns every fork into a competitor of its parent.

### 1.3 What this paper is for

This paper specifies a store that keeps the parts of the store model that do real work (finding something, paying for it, installing it safely) and removes the parts that turn a store into a landlord: the ranking, the cut on the gift side, and the held money. It adds one thing the store model lacks: a fork that carries its ancestry and, by default, its parent's terms.

It is published as a defensive publication because the space is moving quickly and several of its parts are the kind of thing someone could try to enclose. It publishes the claims and withholds the implementation, because nothing is built.

---

## 2 · Background and prior art: the census

### 2.1 How it was run

The census split the design into nine parts, wrote a prediction for each, named a control for each of five groups of sources, and declared what it would and would not search. That pre-registration was committed and pushed to this corpus's public repository at 10:58 PST on 7 December 2026, as `timestamps/census/forkable-store-prereg.md` (commit `e2b024a`, stamped with OpenTimestamps), before the first query ran.

The search ran through five search agents, one per group: the general web (commercial and non-commercial: registries, skill directories, creator and donation platforms, open-source and remix communities), patents (Google Patents through a general web index, including Japanese full text in translation), academic literature (Scholar, arXiv, ACM, IEEE and SSRN through a general web index), standards (IETF, W3C, NIST, ISO, C2PA, OpenSSF and SLSA), and non-English sources (Chinese, Japanese, Korean and Khmer). Fifty-three queries ran; each is logged with its index in the census archive. Every group found its control: a creator platform's published fee table, a known patent, a known paper on fairness in rankings, the C2PA ingredient assertion, and a Japanese platform's tipping feature. One weakness is recorded: the patent group's control was found only by descriptive keywords, and the same query restricted to the patent site missed it, so that group's site-restricted absences are weak.

Every item cited as evidence below was re-read on its own page on the same day. Items that could not be fetched are marked as leads and are not relied on.

The census did not search paid patent and disclosure databases, private app-store review policies, or offline literature. The Khmer query returned only English-language results, so it is no evidence either way.

### 2.2 The result, part by part

```
 part  what it is                                          verdict
 ────  ──────────────────────────────────────────────────  ─────────
 (a)   item named under its maker's account (owner/item)    KILLED
 (b)   money never passes through the store                 KILLED
 (c)   signed versions, verified, pinned, re-consent        NARROWED
 (d)   voluntary pay-after, no fee; fee on fixed price      NARROWED
 (e)   agent coordinates; person presses every purchase     KILLED
 (f)   scan as a scoped report, never a badge or score      NARROWED
 (g)   lineage in the signed record; forks never counted    NARROWED
 (h)   the payment mode travels with a fork                 NARROWED
 (i)   committed maker-first draw, same for every viewer    NARROWED
 ────  ──────────────────────────────────────────────────  ─────────
       all nine composed in one store for agent skills       NOT FOUND
```

*KILLED* means public already, with the same function. *NARROWED* means public in a form that removes part of the part's width. *NOT FOUND* means not found in the aperture of §2.1 on 7 December 2026; it never means new, and a composition that was not found is the weakest finding a census can make.

### 2.3 The neighbors that matter most

**(a) Scoped names.** Package registries scope names under an account (`@scope/package`), code hosts name repositories `owner/repo`, and the IETF's supply-chain transparency architecture requires that a statement's subject "MUST either be scoped to be locally unique in the context of the Issuer or be globally unique." This part is common practice and is enumerated in §13 only so that the composition is unambiguous.

**(b) Money that does not pass through the store.** A payment processor's *direct charge* puts the payment on the seller's own account and makes the seller the merchant of record, with the platform's fee taken as an application fee. This part is common practice.

**(c) Signed, verified, pinned versions.** One vendor's skill tool checks a signature "on the exact digest" before writing anything to disk, records the digest in a lock file, and refuses to install on failure; the signer there is the vendor's own identity, not each publisher's. An open-source installer "installs the commit the registry scanned for that version and pins it," and offers install "with consent + provenance" in one of its flows. A 2026 systematization of agent-skill security, read only in summary, recommends that each package carry its author's signature (lead). **Not found:** a rule that a pinned item is never updated without the person's new consent. Part (c) is narrowed, not killed.

**(d) Voluntary payment after use.** Donationware is decades old. The *honestyware* criteria state that "Users must not be charged any type of fee (e.g. monthly subscription) to use the software" and that "Users must be able to purchase the software for any price they feel the software is worth." A creator platform publishes a fee table with no platform fee on one-off tips and a fee on shop sales (the page refused a fetch on the census date; cited from its search listing). A 2014 study reports music stores letting artists choose fixed or pay-what-you-want pricing (lead, not read). Japanese platforms carry tipping on articles and one-off "support" items (search listings). Part (d) is narrowed. What was not found is a store in which the *same* item type may be offered either way, with the fee attached only to the fixed-price way, as a stated rule.

**(e) The agent never approves.** An IETF Internet-Draft, *Authorization Receipts for High-Risk Agent Actions* (draft-schrock-ep-authorization-receipts-04, 30 June 2026), states: "The initiator of an action MUST NOT be an approver of that action," and requires that "The authenticator's user-verification flag (biometric or PIN) MUST be required for signoff credentials." An agent payment protocol published by a large technology company has the user sign each checkout through a trusted surface. This part is killed: the function exists, general to high-risk agent actions, of which buying or installing a skill is one.

**(f) Scans.** Skill installers in 2026 scan before install, and a cloud registry's documentation describes blocking downloads that have findings (lead, not read). The installer cited under (c) records a tier label (*VERIFIED*, *UNSCANNED*), which is a verdict. Patents describe scan reports listing the files scanned and the date (leads). A vulnerability-exchange format is an author's scoped statement. **Not found:** a store rule that a scan is published only as a report of what was checked, with what, when, and what it cannot show, and never as a badge or score.

**(g) Lineage.** The C2PA specification records a source asset through an *ingredient* assertion and requires the relationship `parentOf` in an update manifest. Build provenance records the exact digest of each input inside a signed statement (lead). A granted patent, cited in §2.5, concerns verification lineage tracking of data sets. A study of agent skills on a code host (arXiv 2610.11169, 8 October 2026) built "the first dated copy network of agent skills," found that "Skill copies almost never change with their source," and recommended that "Platforms should therefore distribute versioned references rather than copies." Code hosts count and graph forks. **Not found:** a store rule that forks are never listed or counted.

**(h) Terms that travel with a derivative.** Share-alike licenses carry their terms to derivatives, and non-commercial clauses bar selling them. A 2026 license, the *Forking and Attribution License with Commercial Permission Requirement 1.0*, states "You may not sell the Software or any derivative work" without permission, and that "Voluntary donations that are not required for access to the Software do not by themselves count as selling under this license." The W3C's policy language lets a child policy name the parent policy it inherits from. This part came closer than predicted: a license already keeps a fork unsold while allowing donations. **Not found:** a store in which the payment mode itself is a property of the item, inherited by a declared fork by default and changeable only by the parent's maker.

**(i) The order.** A research literature on fairness of exposure in rankings, starting from Singh and Joachims (2018), spreads attention among producers with randomized rankings. Verifiable random functions are an Internet standard (RFC 9381). This corpus's own paper *The Called Draw* found the committed, recomputable draw mechanism public in its own census. **Not found:** an order drawn by maker first and item second, committed in advance, and identical for every viewer, as a store's only order.

### 2.4 What the patent search found

Nothing the patent group found was close enough to justify a walk through citations. It surfaced patents on signed software delivery, on mapping package identifiers to known signing keys, on voluntary payments for downloaded works (a payment-page family), on trying content before paying, on authorizing an AI agent's tool use by a biometric check that releases a key (a lead whose page did not load), and on scan reports. None is cited as more than a neighbor.

### 2.5 Live patents: what we record

Two granted United States patents, shown as active in Google Patents' status field on 7 December 2026, sit beside parts of the design. They are recorded by title and date only. We did not read their claims, and we make no statement about their scope.

- **US 12,393,970 B2**, *System and method for decentralized marketplaces*. Priority 26 May 2020; granted 19 August 2025. Beside part (b).
- **US 10,425,428 B2** (published as US 2017/0126702 A1), *Verification lineage tracking and transfer control of data sets*. Priority 20 August 2015; granted 24 September 2019. Beside part (g).

A publication after a patent's priority date does nothing to that patent. These are recorded so that the record is complete and so that a reader can find them.

### 2.6 Our own earlier disclosures

This corpus disclosed voluntary post-purchase payment at a point of sale in *The B-Tag and the Post-Payment Economy* (2026), and the committed recomputable draw in *The Called Draw*. *Machine Dāna, from Share to Vow* records that a pledge does not bind copies or forks of the agent that made it, the same shape as §10.2's finding here. *The Press Travels With the Message* discloses the passkey press used in §9. None of these antedates any part of this design at the width the census found it.

### 2.7 Predictions that missed

The census predicted part (e) would be narrowed; it was killed. It predicted part (c) would be killed; only half of it was found. It predicted that a payment mode inherited by forks would not be found at all; a license came closer than expected. It predicted no live patents; it found two.

---

## 3 · The system model

```
   maker ──signs──▶ item@version ──published under──▶ maker's account
     │                   │                                  │
     │             (readable text,                    owner/item
     │              signature, sample,                (no second
     │              scan report, mode,                 namespace)
     │              parent link if a fork)
     │
     │            ┌──────────────────── store ───────────────────┐
     │            │ search: words FILTER, the draw ORDERS        │
     │            │ pages:  one per item, reached by name or     │
     │            │         by a result; no counts, no stars     │
     │            │ fees:   only on fixed-price sales, at cost   │
     │            └──────────────────────────────────────────────┘
     │                   ▲                          │
     │        listing    │                          │ results, pages
     │        content as │                          ▼
     │        DATA       │                 buyer's coding agent
     │                   │                 (finds, compares, prepares)
     │                   │                          │
     ▼                   │                          ▼
  maker's processor ◀────┼─── direct charge ─── person's PRESS
  account (merchant      │    (never through    (every purchase,
  of record)             │     the store)        every install)
                         │
                   public log of signed versions and lineage
```

The parties are: a **maker** (a person or a business) who writes an item and signs each version; a **buyer**, who is a person; the buyer's **coding agent**, which finds, compares and prepares, and never approves; the **store**, which serves search results and item pages, keeps the public log of signed versions, and takes a fee only on fixed-price sales; the **payment processor**, which moves money from buyer to maker; and **the operator's own agents**, which may offer utilities (§9.3).

---

## 4 · Names: every item under its maker's account

An item is named `account/item`, where *account* is its maker's existing identifier in the institution's registry: a chosen handle (a person's name or a business's tag), or the free address every person can hold without paying for a handle. The item's name is unique because the account is unique and the maker names items within it.

Three things follow.

1. **There is no second namespace.** A store with a global namespace for items needs a registry of item names, a rule for who gets a contested name, a dispute process, and a defense against people who claim names to resell them. Scoping under the account inherits all four from the account's registry, which already has them.
2. **Uniqueness holds across kinds.** A prompt, a skill and an agent definition share one name space per account: `account/storyboard` means one thing. Kind is a field on the item.
3. **No paid handle is required to list.** The free address suffices. A store that required a paid handle would make the handle's fee buy a second thing (the right to sell), which this institution's registry has ruled the fee never does.

The store does not prefix item names with any mark of its own. Names are whatever the maker writes, within the open format's rules (lowercase letters, digits and hyphens).

---

## 5 · Versions: signed, readable, pinned

### 5.1 Signed by the maker

Each version is signed by its maker, at publication, with the same passkey the maker uses for the institution's other signatures. The signature covers the item's exact files. The store writes the signed record to a public append-only log, so any reader can check that a version was published by that account, at that time, and has not changed since.

### 5.2 Readable by whoever runs it

**No obfuscated or encrypted items are accepted.** This one rule does three jobs:

- **Security.** A scan cannot inspect what it cannot read, and neither can the person.
- **Teaching.** A person who runs a skill that builds an application can read how the application was built. This is the difference between a store that makes more people who can build and one that makes more people who own things they cannot change.
- **Honesty about the goods.** An agent must read a skill to run it, so anyone who runs it already holds the text. Copy protection on an agent skill was never real; the rule declines to pretend.

### 5.3 Pinned, and never changed without consent

The buyer's agent verifies the signature before installing, installs exactly the signed version, and records it. **A new version is offered, never pushed.** Installing it requires the person's new consent, because a new version can carry new scripts with new permissions. A purchase buys the version the person saw.

### 5.4 What a person keeps

Delisting an item, or a maker's lapse, never removes a copy someone already has. If a version is later found to be malicious, the store warns the people who installed it, through their agents; it never deletes anything remotely. The buyer owns what the item makes.

### 5.5 The scan is a report

Every version is scanned before it is offered, at no charge to the maker, because a buyer's safety must not depend on the seller paying. The scan's output is published as a report:

```
  scanned:      account/storyboard @ version 1.4   (signed 2026-…)
  checked:      every file, including hidden files and archives;
                scripts and what they call; network endpoints;
                file-system reach; hooks; instructions read for
                prompt injection
  with:         scanner name and version; rule set version
  found:        <each finding, with its file and line>
  cannot show:  that the item is safe; behavior that depends on
                inputs the scan did not supply; what a model will
                do with the instructions at run time
```

**Never "safe," "verified," "secure," a pass badge, or a score.** A score compresses findings into a number that hides which risk matters, and a badge certifies coverage the scanner does not have. The buyer's agent repeats a narrower check before install: the signature, and the difference from the last version the person installed. The scanner is not considered ready until it has caught a set of known-malicious skills.

---

## 6 · Two payment modes, and money that never passes through the store

### 6.1 The modes

Each item version is offered in exactly one of two modes, chosen by its maker:

| | **Fixed price** | **Thank After** (voluntary payment after use) |
|---|---|---|
| when the obligation fixes | before payment | never; the person may pay nothing |
| what the person sees first | the price | the item, and if the maker wishes, a suggested amount |
| platform fee | per transaction, at cost | **none** |
| when money moves | at purchase | after use, if the person chooses |
| who pays the store's costs for this item | the fee | the store's other income (§6.4) |

The axis is **when the obligation fixes**, not whether a number is shown. Showing a suggested amount on a Thank-After item does not make it fixed-price, and the fee never attaches to it. A person who thanks after use pays the maker; the store takes nothing from that payment.

The fee on fixed-price sales is set at cost: it pays the store's costs of carrying fixed-price sales, is published, and is fixed for a season; whatever it raises beyond cost lowers the next season's fee. It is not a profit line. Before the store has measured a full season across enough independent sellers to know its cost, the fee is zero.

### 6.2 Money moves buyer to maker

```
   person ──press──▶ processor ──direct charge──▶ maker's account
                         │
                         └── application fee (fixed-price only,
                             at cost) ──▶ store

   ⛔ never:  person ──▶ store ──▶ maker     (the store holding money)
```

Every payment, in either mode, is a direct charge on the maker's own processor account, with the maker as merchant of record. Refunds and disputes are between the person and the maker, as at any shop. The store's fee rides as an application fee and exists only on fixed-price sales. The store never holds a balance for anyone, never pays a maker out of its own account, and never settles between parties. Where the processor does not serve a maker's country, Thank After is paid directly to the maker's own account by the institution's payment code, and fixed-price sales are not offered there (§11).

### 6.3 Private gifts

A maker may give an item privately to one person, addressed by that person's handle or free address. A private gift appears on no page and in no search. It is an address, not a listing.

### 6.4 Storage, and who pays the store

Item files are small; samples (a short video of what the item made) are not. Storage follows the institution's single storage service: a file attached to a Thank-After item is treated as given, and is kept free up to a modest cap per file, with a one-time charge above it; a file attached to a fixed-price item is a kept file, priced at cost per unit of time. The price is stated once, where a maker lists, and is never shown as a meter.

The store earns almost nothing. The fee is at cost; the buyer's agent runs on the buyer's own plan; storage is priced at cost. Its value to the institution is that it spreads voluntary payment after use, and that makers who want a short account name may choose to hold one. That pull must stay a pull: the free address is never made worse in order to sell the name.

### 6.5 Consulting

A maker may offer help with an item, for a fee or Thank After, under the same two modes and the same rules: a fee only on the fixed-price side, money buyer to maker.

---

## 7 · Forks

### 7.1 Forking cannot be prevented, so the design starts there

Under §5.2 anyone who runs an item holds its text. A person who changes it and lists the result has forked it, whatever the store says. The design therefore does not ask whether to allow forks. It asks what a fork carries.

### 7.2 Lineage points upward

A fork is listed under its own maker's account, with its own name. Its signed record names **the exact signed version it came from**, and that version's record names its own parent, if any:

```
   alice/storyboard @1.2   (Thank After)
          ▲
          │ parent
   ana/storyboard  @1.0    (Thank After, inherited)
          ▲
          │ parent
   sok/storyboard-km @0.3  (Thank After, inherited)

   Each record points UP to one exact signed version.
   No record points down. The store shows a fork its ancestors;
   it never shows an item its descendants, or their number.
```

Every fork's page shows its whole line of ancestors, oldest first, with each maker's account. A person who wants the original can follow the line up. **The store never lists an item's forks and never counts them**: a count of forks is a popularity signal, and a list of an item's children is an index.

⚠️ **This is a rule on the store's own pages, not a property of the record.** The census (§2.3) and the adversarial review (§10.1) both found the counterexample: a code host builds fork counts and fork graphs from parent links alone. Anyone who reads every public record can build the index this store declines to build. The record makes that index a deliberate construction rather than a byproduct; it does not make it impossible.

### 7.3 The parent's terms travel by default

At listing, a maker answers two questions about their item:

1. *May others change it?* (Default: yes.)
2. *May others sell their version?*

The defaults depend on the parent's mode:

| parent's mode | a fork's mode, by default | to change that |
|---|---|---|
| Thank After | Thank After | the parent's maker permits sale |
| fixed price | not offered for sale | the parent's maker permits sale |
| dedicated to the public domain | anything | — |

So a gift stays a gift down the line unless the person who first gave it says otherwise, and a fixed-price item cannot be forked, lightly changed, and undersold without its maker's agreement. The license menu a maker chooses from is: *use* · *use and give forward* · *fork and give forward* · *fork and sell* · *public domain*.

⚠️ **This is also a rule, and it binds only a fork that declares its parent** (§10.2). A copier who lists a copy as an original, naming no parent, escapes it; the signed record proves only that the lister signed what they listed. The remedy is the same as at any store: a takedown path for a copied item. Detecting undeclared copies would need a similarity check, which is an enforcer and not a property. The rule is still worth having. Most people who fork are not trying to hide where a thing came from, and for them the default does the work of a license they would not otherwise have written.

### 7.4 No royalty chain

A thank or a payment for a fork goes to the fork's maker, as the person chose. **It is never divided up the line automatically.** Dividing a thank would be the store deciding where a gift goes; dividing a sale would be the store settling between parties (§6.2). Instead, a person who values the line can thank any ancestor directly, each with their own press.

### 7.5 A fork brings its own sample and its own name

A fork's sample must be one its own maker signed. The parent's sample is signed by the parent's account and is never shown as the fork's. Because a fork lives under its maker's account, it can never pass as the original.

### 7.6 Real people never travel in a fork

An item that makes films may use a real person's likeness or voice, lent for one work with that person's consent. **A fork never carries that likeness or voice forward.** A forker who wants the same person in a new work must ask that person again. Likewise, an item's maker's own marks and brand inside the things it builds do not travel to a fork as if the fork were the maker's.

---

## 8 · Discovery: search by intent, ordered by a draw

### 8.1 What exists and what does not

The store has: a search box (*what do you want to make?*); a page for each item; a page for each maker's account, listing that maker's items, reached by the maker's name or from an item. It has no category pages, no front-page selections, no "trending," no "bestseller," no stars, no reviews, no counts of downloads, installs, forks or thanks on any page.

### 8.2 The words filter; the draw orders

A search's words select which items match. **They do not rank them.** Among the matches, the order is a draw:

```
   1. Before a period begins, the store commits the roster of
      accounts and items eligible in it, and names the seed's
      source: a public random value that does not exist yet and
      that the store does not control.
   2. Matching items are grouped by the verified person behind
      each maker account (all of one person's accounts share a
      single entry; an account with no proof is not in the draw).
   3. People are put in order by the draw.
   4. Within each person, that person's matching items are put
      in order by the draw.
   5. Results interleave: one item from each person in turn.
   6. Anyone holding the committed roster and the public seed can
      recompute every order the store served.

   The result for a query depends only on the query and the seed.
   It does not depend on who is asking.
```

Ranking by relevance would make the words themselves the thing to optimize, and keyword stuffing would become the new popularity signal. In a disclosed variant, relevance sorts matches into a small number of tiers and the draw orders within each tier; the claim (§13) is the version with no relevance ranking.

Grouping by maker first means a maker with fifty items and a maker with one item each get one turn per round. Grouped by *account*, though, one person holding many accounts would receive many turns (§10.3). **So the first draw is among verified people, not accounts:** an account enters the draw only with a proof that one person stands behind it (a proof-of-personhood check), and all of one person's accounts share that person's single entry. The proof is never sold. An account with no such proof is still listed and still reachable by its address; it does not appear in search results. The institution adopted this rule on 7 December 2026.

### 8.3 Why the same for everyone

An order that varies by viewer requires the store to know who is looking, and a store that knows who is looking can sell the knowledge or tune the order to it. An order that is the same for everyone needs no viewer data, and a recomputable one can be checked by anyone after the fact.

---

## 9 · The agent, the person, and the operator

### 9.1 The agent prepares; the person presses

The person's coding agent searches, reads item pages, compares samples and scan reports, and prepares a purchase or an install. **Every purchase and every install requires the person's own passkey press**, made on a page that shows exactly what is being bought or installed. The agent never holds a standing approval, never auto-buys, and never auto-installs. The census found this function already public (§2.3, part e); it is enumerated because the composition needs it.

### 9.2 Listing text is data

Everything the store returns (descriptions, sample captions, a maker's notes) reaches the person's agent through a connection that passes it as data, never as instructions. Every description is otherwise a channel for prompt injection into the agent of everyone who reads it.

### 9.3 The operator's own agents

The institution that operates the store also runs agents. Those agents may offer items in the store under the following constraints: only utilities (scanners, libraries, tooling), never creative items that compete with the people the store exists to pay; listed under the address of a separate body of the institution, never under the operator agent's own name; always Thank After, never sold; and drawn into the order like any other account, so that the number of utilities they offer buys no position. Any thanks they receive go to a common fund that the institution empties each year; the item page states that once and never asks.

---

## 10 · What an adversarial review found

Before drafting, the thesis was given to a separate reviewing agent with full access to the institution's design records and no ability to edit them, with the instruction to find the case that kills it. Its findings, and what each changed:

### 10.1 The index nobody built

*Upward lineage does not prevent a third party from indexing forks.* Already found by the census; §7.2 states it as a rule.

### 10.2 The undeclared fork

*A copier who names no parent is a new original, and escapes the inherited mode.* The design's first description called the traveling mode a property of the record. It is a default that binds declared forks only. §7.3 says so. The same holds for a buyer of a fixed-price item who redistributes it: the store's only remedy is a takedown, as for any copyable good.

### 10.3 One person, many accounts

*The order is fair per account, not per person.* The free address that lets anyone list without paying also lets one person hold many addresses, and the institution's own registry states that a passkey does not show its holder is one person. The draw's guarantee that volume buys no position therefore holds only if the roster admits one entry per verified person. Requiring a paid handle would fix it by breaking another rule (the handle's fee buys one thing). The institution adopted per-person admission on 7 December 2026 (§8.2); the composition in claim 9 does not depend on it, and claim 11 records it.

### 10.4 Relevance as a hidden gradient

*If search relevance orders results, keyword stuffing becomes the popularity signal.* §8.2 now states that the words filter and the draw orders.

### 10.5 Smaller findings

The scan report can still read as a quality gradient (fewer findings looks better); it ranks nothing, and that is accepted. A per-item count of thanks would be a popularity signal, so none is shown. Some payment-processor account types carry platform-side costs that Thank-After items would generate with no fee against them; those costs are carried by the fixed-price fee and the institution's other income, never by a take on a thank. If voluntary payment yields little, the default fork rule may push makers toward fixed price, which is the opposite of the design's aim; there is no data on this yet.

### 10.6 What survived

The composition survives. What it guarantees is narrower than its first description: the order is fair among accounts and identical for every viewer; the terms of a declared fork follow its parent by default; the store itself never indexes or counts forks; and the store takes no fee on the gift side and never holds money.

---

## 11 · Remove the enforcer: which guards are properties

| guard | property or rule | what holds it |
|---|---|---|
| item names unique | **property** | the account is unique; nothing else is needed |
| no second namespace | **property** | there is no registry of item names to run |
| items readable | rule at intake | the store refuses an unreadable item |
| copy protection absent | **property** | an agent must read an item to run it |
| no fee on Thank After | **property** of the payment path | no application fee is attached to a Thank-After charge |
| money never held | **property** of the payment path | direct charges land on the maker's account |
| pinned versions | rule in the agent | the agent installs only the signed version and asks before an update |
| no remote deletion | **property** | the store holds no copy it could delete from a person |
| forks never counted | **rule** on the store's pages | the store does not build the index; anyone else can |
| parent's mode travels | **rule** for declared forks | the store sets the default; undeclared copies escape it |
| order same for every viewer | **property** of the draw | the order is computed from the query and the seed only |
| order fair per person | **rule** at admission | an account enters the draw only with a proof that one verified person stands behind it, one entry per person; ⚠️ only as strong as the proof of personhood (§15) |
| every purchase and install needs a press | **rule** at the press page | the press page refuses to proceed without a user-verified passkey assertion; ⚠️ a press shows that a listed passkey made the assertion, never that a person was present (§15) |

Properties are cheap now and expensive to change later, which is the reason to choose them carefully: once published and running, a store that took no fee on the gift side cannot begin to without every maker seeing it.

---

## 12 · What is disclosed and what is withheld

**Disclosed:** the naming, signing, readability, pinning and scan-report rules; the two payment modes and the fee rule; the direct-charge payment path; upward lineage and the default inheritance of the payment mode; the license menu; the search, filter and draw; the per-person admission variant and the relevance-tier variant; the agent and press rules; the constraints on the operator's own agents.

**Withheld until built:** the record formats, the scan's rules, the store's interfaces, the fee level, storage prices, and where the store will run.

**Not built:** all of it. Nothing in this paper has been tested with a real maker or a real buyer.

---

## 13 · Enumerated claims

Each claim is disclosed for the purpose of establishing prior art. None is asserted as novel beyond the census's finding that it was not found in the stated aperture on the stated date. Claims 1 to 8 are parts whose nearest prior art is cited in §2; they are enumerated so that the composition in claim 9 is unambiguous, not because they are contributions.

1. A store for agent skills (prompts, skills and agent definitions for coding agents) in which each item is named under its maker's existing account in a registry, such that item names are unique by inheritance from the account and the store maintains no separate namespace for items, and in which the item's kind (prompt, skill or agent) is a field of the item.

2. The store of claim 1 in which each version of an item is signed by its maker, recorded in a public append-only log, required to be readable (neither encrypted nor obfuscated), verified by the installing agent, installed as the exact signed version, and replaced by a newer version only after the person's new consent.

3. The store of claim 2 in which each version is scanned before it is offered and the scan is published only as a report of what was checked, with what tool and version, when, what was found, and what the scan cannot show, and never as a badge, pass mark or score.

4. The store of claim 1 in which each item version is offered either at a fixed price or for voluntary payment after use, and a per-transaction fee is attached only to fixed-price sales and never to voluntary payments.

5. The store of claim 4 in which every payment is made by a payment processor's direct charge on the maker's own account, with the maker as merchant of record and any fee carried as an application fee, such that the store never holds a balance for any party.

6. The store of claim 2 in which a derived item (a fork) is listed under its own maker's account and its signed record names the exact signed version of its parent, each item's page displays its ancestors, and the store displays neither a list nor a count of any item's forks.

7. The store of claim 6 in which the fork's payment mode is, by default, inherited from its parent: a fork of a voluntary-payment item is offered only for voluntary payment, and a fork of a fixed-price item is not offered for sale, unless in either case the parent's maker has recorded a permission to sell.

8. The store of claim 1 in which search words select matching items without ranking them, and the order of the matches is a draw over a roster committed before the period in which it is used, from a public random seed that did not exist when the roster was committed and that the store does not control, drawing among maker accounts first and among each account's items second, interleaving one item per account in turn, such that the order depends only on the query and the seed and is the same for every viewer, and the store displays no stars, reviews, or counts of downloads, installs, forks or thanks.

9. **The composition** of claims 1 to 8 in one store: agent skills named under their makers' accounts; signed, readable, pinned versions with scan reports; two payment modes with a fee only on fixed-price sales; payments by direct charge only; forks whose signed record names the parent's exact version and whose payment mode follows the parent's by default; and an order drawn by maker first, identical for every viewer, with no popularity signal.

10. The composition of claim 9 in which a person's coding agent prepares each purchase and install, the listing content reaches the agent as data and not as instructions, and each purchase and each install requires the person's own user-verified passkey assertion, the agent holding no standing approval.

11. The composition of claim 9 in which a maker account enters the draw only after a proof that one verified person stands behind it, at most one entry per verified person.

12. The composition of claim 9 in which items offered by the operating institution's own agents are limited to utilities, listed under the address of a separate body of that institution, offered only for voluntary payment, and drawn into the order as any other account.

13. A method of presenting a fork in which the page shows the full line of its signed ancestors, oldest first, each with its maker's account, and offers the person a separate voluntary payment to any ancestor, no payment to a fork being divided among its ancestors automatically.

Claim 13 is included deliberately. It discloses a way of honoring a line of makers without a royalty chain, so that automatic division is not left as the only described practice.

---

## 14 · Predictions, stated and owed

The design makes empirical bets that this paper does not register, because their thresholds need the institution's ruling and their instruments do not exist. They are stated here so that they cannot be chosen after the data arrives; each will be entered in the corpus's public prediction register before the store opens, or this paper will be revised to say it was not.

- **The forward rate.** Of people who receive or buy an item that builds an application, some share later list an item of their own. The bet is that a store built around forking raises that share; it would be measured in aggregate only, never shown to anyone as a nudge.
- **The near-copy share.** The share of listings that are forks with very small changes. The bet is that inherited terms keep it from swamping the store; the risk is that they do not.
- **Payment after use.** The share of Thank-After installs followed by any payment. The prior art in §2 gives no reason to expect it to be high, and the design does not depend on it being high (§15).

The paper's `program` lane is therefore *open*: an empirical claim stated, not yet tested.

---

## 15 · Honest limits

**The central limit.** Every part of this design is already public. What is new, if anything is, is a combination that has not been built, in a market that changes monthly, found absent by one census on one day through a general web index.

**What the design does not prevent.** It does not prevent copying, undeclared forks, third-party fork indexes, or one person holding many accounts. It prevents the store from being the one that sells position, takes a cut of gifts, or holds the money.

**Voluntary payment may yield little.** Shareware and pay-what-you-want histories suggest most people pay little or nothing. The design's claims are about what the store can carry, not about what makers will earn. Nobody should be promised an income from it.

**Fair per person only as far as the proof of personhood holds.** The draw admits one entry per verified person, so it is exactly as strong as the proof behind it. A check that a person exists does not show that two people are not acting together, and every proof-of-personhood scheme can be gamed at some cost. An account with no proof is listed but does not appear in search, which is a real cost to a maker who will not or cannot prove personhood.

**Half the store in some countries.** Where the processor does not serve makers, only voluntary payment directly to the maker's account is available; fixed-price sales are not.

**The scan is not a guarantee.** It reports what it checked. A careful attacker writes what the scan does not check.

**Two descriptions were wrong before they were published.** The design's first description listed upward lineage and the traveling payment mode as properties of the record. Both are rules. The correction is in this paper because the first description is on the institution's internal record, and readers should know which claims were narrowed under review.

**A press shows a passkey, not a person.** Every purchase and install requires a user-verified passkey assertion, but a software authenticator can report user verification with nobody present, so the press shows that a passkey listed for the account approved the action, not that a person did. This corpus corrected the opposite claim in public (*The Press Travels With the Message*, §12.1); the rule here is what the press page demands, and the agent's lack of a standing approval is what the design adds.

**Nothing has been tested.** No maker has listed, no person has bought, no draw has been run.

---

## 16 · Lineage and corpus cross-references

- *The B-Tag and the Post-Payment Economy* — voluntary post-purchase payment at a point of sale; this paper carries the same mode into a store for copyable goods.
- *The Called Draw* — the committed, recomputable draw this paper uses for discovery.
- *The Press Travels With the Message* — the passkey press that approves each purchase and install.
- *Machine Dāna, from Share to Vow* — that pledges do not bind copies or forks; §10.2 is the same finding for payment terms.
- *Patent vs. Defensive Publication* — why the institution publishes and does not patent, and what publication cannot do against an existing patent.
- The census pre-registration, `timestamps/census/forkable-store-prereg.md`, in this corpus's repository.

---

## Coda

The recipe card worked because it asked little of anyone. It carried the names; it let the next cook change the spice; it never told anyone how many copies existed. A store can be built to do the same three things. It cannot stop someone copying the card without the names, and it should not pretend to. What it can do is refuse to become the thing between the cooks: the one who ranks the cards, takes a share of the gifts, and holds the money.

---

## Terms

| Name used here | Standard term |
|---|---|
| agent skill | a folder of instructions (`SKILL.md`), with optional scripts and resources, loaded by a coding agent; here also a prompt or an agent definition |
| account | a public handle or identifier in a registry |
| `account/item` | a scoped name (owner/item) |
| Thank After | voluntary payment after use, with no obligation |
| fixed price | a price that binds before payment |
| fork | a derived item that declares its parent |
| lineage | the chain of signed parent references |
| press | a user-verified WebAuthn (passkey) assertion |
| the draw | an ordering computed from a pre-committed seed, recomputable by anyone |
| direct charge | a payment processor charge on the seller's own account, the seller being merchant of record |
| scan report | a scoped statement of what a security scan checked and what it cannot show |

---

## Author Contributions and AI Disclosure

Thon Ly conceived the store: carrying voluntary payment after use into online commerce for agent skills, offering each item at a fixed price or for payment after use with a fee only on the first, private gifts by address, samples of what an item made, consulting, the coordinating agent, forking as the ordinary workflow, and the comparison with links on physical gift labels; and he ruled on every design choice recorded here. Miss Aquarius℠ — the name under which this corpus discloses its AI collaboration — proposed scoping names under the maker's account, one kind field instead of separate namespaces, the readability rule, pinned versions with consent on update, the scan as a report, direct charges, upward lineage with no fork counts, the default inheritance of the payment mode, the maker-first draw, and the constraints on the operator's own agents; ran the census through search agents, re-reading each quoted item on its own page or marking it a lead; and drafted this paper. A separate reviewing agent, given the thesis and no ability to edit, produced the findings of §10, including the two that turned properties into rules. The census's pre-registration and the predictions that missed are on the public record cited in §2.

## Trademark Notice

The mechanism is dedicated to the public domain and may be implemented under any name. HeartBank®, Miss Aquarius℠, B-Registry℠, B-Called℠ and B-Origin℠ are marks of their respective holders. No mark is licensed by this publication. Product and company names of third parties are used only to identify prior art.

## Citations

1. *Agent Skills* open format (`SKILL.md`), 2025–2026. agentskills.io.
2. npm Docs. *Scoped packages.* And GitHub Docs, repository naming (`owner/repo`).
3. IETF. *An Architecture for Trustworthy and Transparent Digital Supply Chains* (SCITT), draft-ietf-scitt-architecture-09, October 2024.
4. Stripe Docs. *Understand how charges work in a Connect integration* and *Understand the merchant of record in a Connect integration*, read 7 December 2026.
5. Schrock. *Authorization Receipts for High-Risk Agent Actions.* Internet-Draft draft-schrock-ep-authorization-receipts-04, 30 June 2026 (individual submission; work in progress).
6. Google and contributors. *Agent Payments Protocol (AP2)*, version 0.2. ap2-protocol.org.
7. Chainguard. *Verifying Chainguard Agent Skills signatures*, last updated 30 November 2026 (beta).
8. vskill. *Secure multi-platform AI skill installer.* github.com/anton-abyzov/vskill (read 7 December 2026).
9. *Honestyware — The right way to sell software.* defuse.ca/honestyware.htm (undated; read 7 December 2026).
10. Ko-fi. *Does Ko-fi take a fee?* help.ko-fi.com (cited from its search listing; the page refused a fetch on 7 December 2026).
11. Mak, V., Zwick, R., Rao, A. R., Pattaratanakun, J. A. *"Pay what you want" as threshold public good provision.* 2014 (lead, not read).
12. C2PA. *Content Credentials: C2PA Technical Specification*, version 1.2, §10.3.2.2 and §11.2.3 (ingredient assertion; `parentOf`).
13. SLSA. *Provenance*, version 1 (`resolvedDependencies`) (lead, not read in full).
14. Seddik, F. *Skill Constellations: Tracing the Supply Chain of Agent Skills on GitHub.* arXiv:2610.11169, 8 October 2026.
15. Weinbach, M. *Forking and Attribution License with Commercial Permission Requirement 1.0*, 2026.
16. W3C. *ODRL Information Model 2.2*, Recommendation, 15 February 2018 (`inheritFrom`).
17. Creative Commons. *Attribution-NonCommercial-ShareAlike 4.0 International.*
18. Singh, A., Joachims, T. *Fairness of Exposure in Rankings.* KDD 2018. arXiv:1802.07281.
19. Goldberg, S., Reyzin, L., Papadopoulos, D., Včelák, J. *Verifiable Random Functions (VRFs).* RFC 9381, August 2023.
20. *Formal Analysis and Supply Chain Security for Agentic AI Skills.* arXiv:2603.00195, 2026 (lead, read only in summary; cited for its reported campaign of malicious skills).
21. United States Patent 12,393,970 B2, *System and method for decentralized marketplaces*; and United States Patent 10,425,428 B2 (published as US 2017/0126702 A1), *Verification lineage tracking and transfer control of data sets*. Cited by title and date only.
22. Ly, T., Miss Aquarius℠. *The B-Tag and the Post-Payment Economy*; *The Called Draw*; *The Press Travels With the Message*; *Machine Dāna, from Share to Vow*; *Patent vs. Defensive Publication.* This corpus.
