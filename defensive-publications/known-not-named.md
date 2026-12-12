---
title: "Separating Giver Identification From Personal Address in Anonymous Gifts: Selectable Partial Disclosure, a Giver-Written Disclosed AI Persona Shared by a Phone and a Delivery Robot, and a Reveal That Requests Nothing From the Recipient"
subtitle: "Known, Not Named — how a gift can be meant for you without saying who it is from, and why a gift given as thanks is already the reply"
authors: "Thon Ly · Miss Aquarius℠"
kind: mechanism
genre: defensive-publications
category: mechanism
priority: tier-b
program: open
status: draft
date: 2026-12-12
license: CC0-1.0
slug: known-not-named
venue: thonly.org/research/known-not-named
canonical_url: https://thonly.org/research/known-not-named
license_note: "[Creative Commons CC0 1.0 Universal (public domain)](https://creativecommons.org/publicdomain/zero/1.0/) for the mechanism, the analysis and the claims; trademark rights to specific marks reserved separately by author and HeartBank®."
---

> **Note.** This paper discloses a design that is mostly not built. Following this corpus's rule for unbuilt work, it publishes the claims and withholds the implementation. Two quick prior-art searches found every part of the design already public on its own. What is claimed is the combination, and §2 says how little that is. An adversarial reading before drafting changed three things in the argument; §10 records them.

## Preamble

*Flourish: folklore, not canon.* In many countries a child wakes on a winter morning to a gift from someone who does not live in the house. The gift-bringer has a name, a costume and a manner of speaking. He knows what this particular child hoped for. He does not wait to be thanked, and he is gone before anyone is up. The grown-ups who bought the gift are in the next room, saying nothing.

It is an odd arrangement when described plainly. The people who love the child most give their credit away to a character. The child loses nothing by it. The gift is as personal as a gift can be, since it came from someone who knew exactly what was wanted, and no one in the house is owed anything for it.

This paper asks which parts of that arrangement can be kept when the receiver is grown, the character is openly a machine, and nobody is fooled. **Delete this preamble and every claim below stands unchanged.**

---

## Prior-Art and Non-Assertion Statement

This document is published to establish prior art and to place the described mechanism irrevocably in the public domain under CC0 1.0 Universal.

**The authors will not seek patent protection on any mechanism disclosed here, and commit not to assert any patent right against any party practicing it.** This commitment is stated rather than implied, is permanent, and is not conditioned on reciprocity, attribution, or field of use. It extends to every mechanism disclosed in this paper, claimed or not, in any combination, including the disclosed variants, and to every implementation of it. Trademark rights on specific marks (**HeartBank®**, **Miss Aquarius℠**, **B-Stamp™**, **B-Dog™**) are separately reserved; the dedication concerns the mechanism, not the marks.

**What is claimed as contribution is narrow, and it is stated first because the searches found every part already public.** Giving a hidden giver's identity away in clues is a party game. Revealing the giver at the end is the ordinary rule of Secret Santa. An invented character who stands in for the real giver is older than any of these. Commercial services already let a parent set up a conversation between a child and an artificial Santa, and let a buyer give someone an AI agent with a chosen persona and a note. A shop's chatbot that answers the receiver of an anonymous gift while protecting the buyer has been described in a vendor's guide. Moving one artificial agent between a screen and a robot body is a research topic with its own literature. Proving that a sender belongs to a group without saying which member is a known cryptographic construction. **What was not found, in the aperture and on the date stated in §2, is these parts composed for one gift: an openly artificial character, written by a hidden giver and never told the giver's name, that presents the gift on the receiver's phone and in the robot that delivers it, says only what the giver chose to say, carries any thanks back, and works on a surface that asks the receiver for nothing.**

**Live patents.** The searches recorded three granted United States patents in the neighborhood, shown as active in Google Patents' status field on 12 December 2026 (not a legal status determination). §2.4 records them by title and date. We make no statement about the scope of any patent's claims or whether any design falls within them, and a publication dated after a patent's priority date does nothing to that patent.

**Date and evidence.** First published 12 December 2026. The text is committed to the public GitHub repository of the corpus, and the corpus's standing chain anchors each revision to the Bitcoin blockchain through OpenTimestamps and signs it under RFC 3161 by three timestamp authorities in three jurisdictions, one of them eIDAS-qualified. A timestamp proves this exact text existed no later than its date, and nothing about authorship, originality or the validity of any claim. **Whether the composition claimed in §13 is non-obvious is an examiner's determination this publication exists to inform.**

---

## Abstract

A gift delivery system is specified that separates two kinds of information usually treated as one: *identification*, how much a recipient learns about who gave, and *address*, how plainly a gift was meant for that recipient. An anonymous giver chooses what the recipient learns (a name, a reason, a clue, a verified class such as *someone in your family* or *someone nearby*, or nothing) and when (now, on a later date, or only if the recipient asks to look). The system vouches for class labels from facts it already holds, marks everything else as the giver's own words, and shows the giver beforehand how many people the description fits. Optionally the giver writes an artificial character, disclosed as artificial at first contact, which presents the gift on the recipient's phone and, as the same character, through the robot that delivers it. The character is never given the giver's name, so it cannot reveal it. It answers only from statements the giver approved, never raises the subject of thanks, and carries a thank-you back if the recipient offers one. Every carrier, human or robot, says the same true sentence, so that who carries the gift discloses nothing.

The design argument is that the name mainly carries obligation and the address mainly carries closeness, so that a gift can be high in the second and low in the first. The two are not independent: enough address identifies the giver, which is the quasi-identifier problem of data privacy in a new setting. The useful region is therefore a frontier, not a free choice, and it is safe only inside a circle the recipient trusts. A second argument defines a gift given as thanks as the second act in an exchange that the recipient began, so that the surface presenting it has nothing to request. Whether this reduces a recipient's *felt* obligation has not been measured. Every part of the design was found public in two pre-registered quick searches; the composition was not found.

---

## 1 · The problem, and what this paper is for

### 1.1 Two good things that seem to compete

A person who gives without a name gives freely. No one can repay them, no one can suspect them of wanting something, and nothing about the gift asks to be noticed. A person who receives a gift wants something too: to feel that it was meant for them. An envelope of money from no one, addressed to no one, can be useful and still feel like weather.

These two goods look like the ends of one scale. At one end stands the fully signed gift, warm and slightly binding. At the other stands the fully anonymous one, free and slightly cold. On that picture every step toward the giver's freedom is a step away from the receiver's warmth, and the best anyone can do is stop somewhere in the middle.

### 1.2 Why the corpus has to answer this

This institution builds tools for giving, and several of them hide the giver on purpose. Its papers argue that a name is what turns a gift into a debt, and that removing the name removes the creditor (*The Gift Operation*, §6.7). One of those papers concluded from this that a single gift cannot do both jobs: let a named gift carry the bond, it said, and an anonymous one carry the freedom, and give people both instruments.

That conclusion rests on the one-scale picture. If the picture is wrong, the conclusion is at least incomplete. This paper argues that the picture is wrong.

### 1.3 The mission this serves

HeartBank® exists to help gratitude move between people without turning it into a debt, a score or a product. A gift tool can fail that mission in two opposite ways. It can make giving so visible that every gift becomes an account to settle, and it can make giving so anonymous that nobody feels anything. This paper looks for a design that avoids both, and tries to say honestly how much of it is shown and how much is hoped.

---

## 2 · Background and prior art: what the searches found

### 2.1 How they were run

Two quick prior-art searches were run on 12 December 2026. The first covered the ways a hidden giver can be described, including an AI persona. The second covered the same stand-in appearing in both a phone and a robot. For each, the design was split into parts, a prediction was written for each part, and a known item was named as a control, before the first query ran. The first ran fifteen queries and the second seven, all in English through a general web index, with Google Patents pages reached the same way. The first search's control, a 2002 patent filing on anonymous gifting, was missed by the first query and found by the second, which is a warning about how much an absence here can mean.

**These pre-registrations were committed to a private repository**, so no outside reader can check their dates. A full search, pre-registered publicly, is owed before this paper is deposited in an archive. It must cover academic indexes, standards and other languages. Japan is the likeliest blind spot: its social robotics, its performers who appear only as animated characters, and its custom of giving under a character's name, which both searches missed (§8.4).

### 2.2 The result, part by part

```
 part  what it is                                              verdict
 ────  ──────────────────────────────────────────────────────  ─────────
 (a)   a hidden giver described only by a clue, reason, class   KILLED
 (b)   identity opens later, or only if the receiver asks       NARROWED
 (c)   the giver writes an AI character that stands in          NARROWED
 (d)   the character answers the receiver, carries thanks back  NARROWED
 (e)   the platform vouches for the class, not the name         NARROWED
 (f)   a robot hands over a hidden giver's gift                 NARROWED
 (g)   a hidden giver speaks through the robot                  NARROWED
 (h)   one character in two bodies, phone and robot             NARROWED
 (i)   every carrier says the same true sentence                NOT RUN
 ────  ──────────────────────────────────────────────────────  ─────────
       all of them composed for one gift                        NOT FOUND
```

*KILLED* means public already, with the same function. *NARROWED* means public in a form that removes part of the part's width. *NOT RUN* means no query was aimed at it. *NOT FOUND* means not found in the aperture of §2.1 on 12 December 2026. It never means new, and a composition that was not found is the weakest finding a search can make.

### 2.3 The neighbors that matter most

**(a) Clues and classes.** A gift-exchange company's guide describes a *clue-trail reveal* in which the giver leaves increasingly specific clues, and its first sample clue is "Someone who works in the same building." That is this paper's *someone nearby*, as a party game. Its advice, "Start broad," is the frontier of §5 in two words.

**(b) Later, or on request.** Secret Santa customarily ends with the giver revealed. Some anonymous-message apps sell the receiver hints about the sender or a reveal (search summaries, not read in full). A gift whose giver has agreed to be known and whose receiver may decline to look was not found; that absence is weak.

**(c) A character who stands in.** The gift-bringers of folklore are the oldest case. The nearest real one was found after the two searches, while this paper was being revised: on 25 December 2010 an unnamed person in Japan left ten school backpacks at a child guidance center with a note signed *Naoto Date*, the hero of the manga and anime *Tiger Mask*. §8.4 tells the rest. It is a hidden giver, a personal gift and a fictional name, and it is prior art for all three together. In 2025 a news report described services in which a parent enters a child's details and the child then talks with an artificial Santa. *Gift an Agent* (read on its own page) lets a buyer choose an AI agent's persona and write a note the agent reads before every conversation. There the agent *is* the gift, and it knows "who gifted it." Here the agent presents some other gift, and does not know.

**(d) Answering without telling.** A vendor's guide dated September 2026 describes how a shop's chatbot should answer the confused receiver of an anonymous gift without revealing the buyer. The bot is the shop's, and it has no character written by the giver. Secret Santa apps offer anonymous chat between the two people themselves (search summaries).

**(e) Vouching for a class.** Group signatures, anonymous webs of trust (Backes et al., 2010) and a 2025 protocol for a zero-knowledge Secret Santa all let someone prove membership or closeness without a name (search summaries, not read in full).

**(f) to (h) The robot.** No robot delivering a gift from a *hidden* giver was found. Teleoperated robots whose operators are not shown have been studied since at least 2015. *Migratable AI* studied one conversational agent moving between bodies, and reports that people showed the most joy when both the agent's identity and its information moved, and the most anger when the information moved without the identity. That result sets a rule in §8.5.

### 2.4 Live patents: what we record

Recorded by title and date only. We did not read their claims.

- **US 11,038,848 B2**, *System and method for receiver to anonymous donor communications*, and **US 11,228,567 B2**, *System and method for receiver to anonymous donor communication*. Priority 20 October 2016. Their descriptions concern blood products and a message from a receiver to a donor who stays anonymous.
- **US 11,539,674 B2**, *Method and system for anonymous sending of physical items with possibility of responding*. Filed 14 February 2022. Its abstract describes sending physical items anonymously so that the recipient can respond.

An earlier application, **WO 2003/077164 A1**, *Anonymous gifting* (priority 13 March 2002, shown as ceased), describes a dating service that tells the recipient the nature of a gift and the donor's alias.

### 2.5 Our own earlier disclosures

This corpus has already disclosed several of the parts, and they are cited here, not claimed again.

- *The Companion That Notices*, claim 7 and §9: an anonymous courier, "robotic or human," with a return channel for thanks, and the rule that anonymity never defeats a block.
- *The Unpaid Relay*, claims 4 and 15 and §3.4: thanks addressed to a role, and a thank-you read by the giver with the giver's own copy of the gift's code.
- *The Time-Locked Gift Tag*, §4.2: sender, recipient and message fields that open independently on a chosen date.
- *The Thank-All-Nearby Primitive*, §4.5: nearness as what stands in for kinship between strangers.
- *The Gift Operation*, §6.7 and §9.9: the argument this paper reopens.

### 2.6 A prediction that missed

The second search predicted that robots carrying gifts for hidden givers would already be common. None was found. The authors had assumed more prior art than the search could show.

---

## 3 · Two questions hidden in one word

### 3.1 Naming and address

Ask of any gift two questions.

- **Who gave this?** Call how much the receiver can answer the gift's **naming**.
- **Was this meant for me?** Call how plainly the gift answers that its **address**.

They are easy to confuse, because a gift from a friend usually scores high on both. But they come apart at once when you look for cases.

```
                     ADDRESS: was it meant for me?
                     low                         high
                ┌───────────────────────────┬───────────────────────────┐
  NAMING  high  │ a company's holiday card, │ a signed birthday letter  │
  who gave?     │ signed by its director    │ from your sister          │
                ├───────────────────────────┼───────────────────────────┤
          low   │ a coin in a donation box, │ KNOWN, NOT NAMED          │
                │ seen from the other side  │ "for the one who stays    │
                │                           │  late to lock up"         │
                └───────────────────────────┴───────────────────────────┘
```

The top left is familiar and slightly dispiriting: everyone knows exactly who sent it, and it was meant for nobody. That cell alone shows the one-scale picture is wrong. If warmth came from the name, the director's card would be warm.

The bottom right is the cell this paper is about.

### 3.2 This split is borrowed

Distinguishing kinds of identity knowledge is established work. Gary Marx lists seven, of which a legal name is only one; others include *pattern knowledge* and *social categorization*. He also lists reasons people stay anonymous, and one of them is this paper's subject: to protect donors "from subsequent obligations, demands, labeling, entanglements or retribution," with anonymous gifts as the example.

*Naming* here covers his name and locatability types. *Address* is different in kind. It is knowledge running the other way, from giver to receiver, and it reaches the receiver only because the gift displays it. That is also why it leaks. To show that you know someone is to show something about yourself: that you are the sort of person who would know. §5 is about that leak.

The split is offered as analysis. It is not claimed as a contribution.

### 3.3 What each one carries

The design bet can be put in a sentence: **the name mainly carries the obligation, and the address mainly carries the closeness.** *Mainly* matters in both halves. The next section says what supports the sentence and what does not.

---

## 4 · What the evidence supports, and what it does not

| Finding | Source and how it was read | What it supports | What it does not show |
|---|---|---|---|
| Receivers of gifts from a *still anonymous* giver rated how well she understood them, how much they liked her and how close they felt. More grateful receivers gave higher ratings (*B* = .28, *d* = 0.64) | Algoe, Haidt & Gable 2008; full text | Closeness to an unnamed giver exists and can be measured | That address caused it. There was no named-giver group, the study is correlational, and everyone knew a reveal was coming |
| In the same study, how *thoughtful* the giver seemed predicted gratitude (*B* = .46, *d* = 0.79), and the week's average gratitude predicted the relationship a month after the reveal | same | What moved gratitude was being understood, with no name present | The follow-up analysis rests on 39 people in one kind of group |
| Disclosing a donor's name raised recipients' *feeling of obligation* | *The Identified Donor Effect*, 2021; abstract | The name carries obligation | Gifts between friends; the studies concern charitable donations |
| A helper's kind intention raised gratitude and did not raise indebtedness. The more recipients thought a return was expected, the less grateful (*r* = −0.28) and the more indebted (*r* = 0.17) they felt | Chan et al. 2025, a registered replication of Tsang 2006, *n* = 759; abstract | A gift that signals *no return expected* should sit better with the receiver | Anonymity itself; the study varies intentions, in scenarios |
| Feeling known predicted relationship satisfaction more than feeling that one knows the other, across seven studies | Schroeder & Fishbach 2024; abstract | Why address matters to a receiver more than identification does | Gifts; the studies concern ongoing relationships |
| Among Dutch liver recipients who answered a questionnaire, 65% wanted *some information* about their donor and 19% favored *direct contact* with the donor's family | Annema et al. 2015; abstract | Where naming is withheld by law, most receivers want some knowledge and few want contact | Small gifts; an organ is not a small gift |

Two working institutions point the same way. A kidney foundation's guide to writing to a transplant recipient suggests sharing occupation, hobbies, interests and what the decision to donate meant, and advises against last names, addresses, city names and the names of hospitals. A public health service asks transplant recipients writing to a donor's family to keep the letter anonymous. People have been writing *known, not named* letters, through an intermediary, for years.

**Three findings cut the other way, and the design has to carry them.**

1. **Visible help can cost the person helped.** Bolger, Zuckerman and Kessler (2000) found in a diary study of couples that support the receiver did not notice did the most good under a major stressor, and proposed that awareness of receiving support has an emotional cost. Address is exactly what makes a gift noticeable. **So this paper's recommendation is limited to gifts of appreciation. For help in hardship, the kindest setting may be low on both scales.**
2. **Closeness may need someone who can respond.** Theories of gratitude treat it as something that binds two people. An unnamed giver cannot be bound to. If that is right, address without a name gives a moment of warmth and not a relationship.
3. **Nobody has tested the central sentence.** We found no study that holds the name back while varying how personally a gift is addressed. The evidence above is assembled from neighbors.

---

## 5 · The frontier: address leaks the name

### 5.1 The coupling

Suppose a gift arrives with the line *"You once stayed late to help me."* It is warm because it is specific, and for a receiver who remembers that evening it is a signature. The two scales are separate questions, but they are not independent.

Data privacy has known this for decades. Latanya Sweeney showed that records with the names removed still identify people through ordinary facts in combination, and proposed that a release be called safe only when each person in it cannot be told apart from at least *k* − 1 others. Every sentence of address is such a fact. It shrinks the set of people who could have written it.

### 5.2 A worked example

Dara is in a family of six. A gift comes from one of the other five.

| What the gift says | Who could it be? | Set size |
|---|---|---|
| *Someone who loves you* | anyone at all | open |
| *Someone in your family* | five people | 5 |
| *… who is older than you* | both parents, one aunt | 3 |
| *… and taught you to ride a bicycle* | her father | 1 |

At the fourth line the gift is signed. Nothing false was said and no name was given. In a household, even the second line is thin: people who live together guess well. The corpus has said so before, and the caution stands.

```
  address
  (how plainly
  it is for you)
    ▲
    │ · · · · · · · · · · · · · · · ·●  "taught you to ride a bicycle"
    │                          ·        (set of 1: a signature, in effect) 
    │                   · ●  "for the one who stays late to lock up"
    │              ·            (set of several colleagues)
    │         ·
    │     ●  "someone in your family"
    │   ·
    │ ●  "someone who loves you"
    └────────────────────────────────────────►  naming
      none                              complete

      The curve is the least naming each level of address can have.
      The sweet spot is a region high on the curve, just before the
      set of possible givers falls to one.
```

So there is a sweet spot, and the phrase is accurate. It is not the midpoint of one scale. It is the region **as high in address as it can go while more than one person could still have given the gift.**

### 5.3 The instrument that follows

A giver cannot see this curve from where they stand. The design therefore shows it to them. Before a gift is sent, the giver sees how many people the chosen label fits, when the system can count them (*five people in this family could have sent this*), and a plain caution when they write something in their own words (*Dara may know this is you*). The system can count a class. It cannot count a memory, and it says so.

### 5.4 Where address becomes a threat

Being known by someone in your circle is warm. Being known by someone you cannot place is being watched. The same sentence, *I see how hard you work*, is a kindness from *someone in your family* and a menace from nobody in particular. One entertainment service sells an artificial "secret admirer" telephone call that recites a person's supposed routines, and describes the target's response as moving from flattered to "completely freaked out."

The rule is therefore that **address must not exceed the circle.** A gift labeled with a class the receiver belongs to and trusts may be personal. A gift labeled *someone nearby*, or carrying no label, may name an act seen in public (*thank you for holding the door*) and nothing about the receiver's habits, home, body or timetable. A gift sent to someone's home is never labeled *someone nearby*, because that label would say that a stranger is outside.

---

## 6 · The gift that is already the reply

### 6.1 The definition

The second half of the design does not depend on hiding anyone.

Most gifts are read as opening moves. Someone gives; now it is your turn. Marcel Mauss began his essay on the gift by asking what rule makes a present *obligatorily* returned, and a century of anthropology has taken the question seriously.

A gift given as thanks is not an opening move. It answers something the receiver already did, or already is. **A gift given as thanks is already the reply.** The receiver went first. Nothing is now waiting for them to do.

In this institution's tools that definition is built into the act. The slogan on every label says *Thank with HeartBank*. To give through it is to thank. The slogan does not testify to the giver's motive, which no printed word could do. It says what kind of act this is.

### 6.2 The strongest objection: Simmel

Georg Simmel wrote the most searching account of why gifts bind, and it can be turned against this definition.

He argues that a first gift has "a voluntary character which no return gift can have," because "to return the benefit we are obliged ethically." "Only when we give first are we free." If that is right, calling a gift a reply gives up its best quality. It presents itself as the second gift, the one given under obligation.

That cost is real, and the design accepts it knowingly, for what it buys. On Simmel's account the first giver holds a position nobody else can reach. A gift given as thanks *assigns that position to the receiver.* It says: you were first, and free, and I am the one answering. Read this way the definition does not deny Simmel. It uses his asymmetry and points it the other way.

He has a second objection, and it is harder. Gratitude, he writes, "is peculiarly irredeemable. It maintains its claim even after an equal or greater return gift has been made, and it may, in fact, claim both parties to the relation." A reply may not close anything. The receiver of a thank-you gift may feel grateful for *that*, and the thread goes on.

This paper concedes the point. A definition cannot switch off a feeling. What it can do is govern the surface. Whatever the receiver goes on to feel, the gift itself asks for nothing, and a system that presents it can be held to that.

### 6.3 The second objection: okaeshi

In Japan a gift received often calls for *okaeshi*, described by one reference as "the obligation of reciprocating with a smaller memento … to show appreciation for others' thoughtfulness." There, a thank-you gift *is* a return gift, and returning it is expected. Does *already the reply* simply rename a return gift, and so turn a gift into an exchange?

The line is drawn by three tests. A return gift settles an account; a thank-you gift in this design does not.

| | a return gift that settles | a gift given as thanks, as specified here |
|---|---|---|
| **Is it owed?** | yes, by custom | no; nothing prompted it and nobody would have noticed its absence |
| **Is it sized to what came before?** | often, by convention | never; no value is displayed and nothing is compared |
| **Does it close the relation?** | it closes the account | it closes nothing; it reports that something was received |

The tests bind the giver's side. A person who uses a thank-you gift to discharge a debt has made an exchange, whatever the label says, and no design can prevent it. This is why the paper says *reply* and never *repayment*. Nor is okaeshi a defect. It is a courtesy with its own grace, and it is a different act.

### 6.4 What the definition requires of the surface

A definition that asks nothing of the designer is decoration. This one rules things out. **If the gift is already the reply, the surface that presents it may not request a reply.**

| Ruled out | Why |
|---|---|
| any prompt to thank or answer, including a gentle one (*let her know it arrived*) | it says someone is waiting |
| any waiting state (*not yet thanked*, *seen*, *opened*) shown to the giver | it makes the giver a creditor |
| any price or value | it invites a return of the same size |
| any count of gifts given against gifts answered | it is an account |
| *pass it on* as a condition or a reminder | it turns one debt into another |

What remains is a plain button that says *Thank*, with no sentence pointing to it. A receiver who wants to answer can. A receiver who does not has left nothing undone, and no one is shown otherwise.

The institution applied this to itself while this paper was being prepared. The written design for its own gift label ended with the line *Let Mom know it arrived*. The line was removed.

### 6.5 What to print

One more rule follows from this, about language. The surface does not say *you owe nothing*. Denying a debt puts the idea of one in the room. It says what the gift is: *this gift is a thank-you.* The rest follows without being said.

### 6.6 Why the two halves belong together

Section 5 lowers obligation by withholding the name. Section 6 lowers the *request* without withholding anything. They cover each other's gaps. A named thank-you gift still carries whatever obligation a name brings, so for that case the surface's silence is all the design can offer. An unnamed gift that did not say why it came could leave a receiver searching for a motive; *thanks* answers that in one word. There is a trace of evidence for stopping there: Wilson and colleagues (2005) found that a good mood after an unexpected gift lasted longer when the gift was harder to make sense of. Say why, briefly. Leave who open.

---

## 7 · The settings

### 7.1 Two questions for the giver

The giver is asked two things, in this order.

```
   WHAT DO THEY LEARN?                        WHEN?
   ───────────────────                        ─────
   ○ my name                                  ○ now
   ○ a reason     (my words)                  ○ on a date I choose
   ○ a clue       (my words)                  ○ only if they ask to look
   ○ someone in the family   (checked)
   ○ someone nearby          (checked)
   ○ nothing but the gift

   add, if you like:  a character who presents it  ·  others who gave with me
```

Each answer is a position on the curve in §5. The menu is short on purpose: eleven named modes would be a puzzle, and two questions are a choice.

### 7.2 What each setting does

| Setting | Naming | Address | Who vouches | What to watch |
|---|---|---|---|---|
| **Name** | complete | as written | the account | carries obligation; §6 is the only relief |
| **A reason** | low to complete | high | the giver's words | the warmest setting and the likeliest to sign itself |
| **A clue** | low, falling | playful | the giver's words | says *find me*; see §7.3 |
| **Someone in the family** | a set | medium | the system | a small set; people guess |
| **Someone nearby** | a set | low | the system | never at a home; see §5.4 |
| **Nothing** | none | none | — | the freest gift and the coolest |
| **Later** | none, then complete | any | the system keeps the date | a known future reveal changes the present |
| **If they ask** | the receiver decides | any | the system | the giver is never told which |
| **A group** | a number | medium | the system counts | the number must be true |
| **The chain** | none | low | the system's record | *from someone who was given a gift too*; shown only when true |

**Checked means checked.** A class label is offered only when the system can confirm it from something it already holds. *Family* means the two accounts belong to one family group. *Nearby* means the two phones were within short radio range when the gift was made, with no location stored. *The chain* means the giver had in fact received a gift through the system. A reason and a clue are the giver's own words, and the receiver is shown them as exactly that. Nothing unverified is allowed to look verified.

### 7.3 Two settings that pull against §6

A clue, and a promised reveal, both say *find me*. They are delightful, and they are honest about wanting to be found. They also weaken the plainest message an unnamed gift sends, which is that its giver wants nothing. The design offers them and tells the giver so. A giver who wants to be free of any return should choose neither.

### 7.4 The receiver's choice

In most systems the receiver has no say. Here a giver may agree to be known and leave the decision to the receiver: *the person who sent this is happy for you to know. Would you like to?* The receiver may look now, later or never.

The giver is told nothing: not that the offer was declined, and not that it was accepted. If only one of the two were reported, silence would report the other.

### 7.5 Not a schedule

Withholding a name stops a receiver from coming to expect gifts from a *person*. It does not stop them from coming to expect gifts. A monthly gift from nobody is still monthly. The tempting repair, sending at unpredictable times so that each gift surprises, is refused: an unpredictable reward delivered by a machine is how gambling machines hold attention. The system never schedules a gift to surprise and never suggests a moment to give. A gift comes when someone is grateful.

---

## 8 · The stand-in

### 8.1 What it is

A giver may write a character to present the gift. It may be a retired sea captain, a very formal cat, or the spirit of the coffee shop on the corner. The character greets the receiver, hands over the gift and can answer a few questions.

### 8.2 The rules that make it honest

1. **It is openly artificial, at first contact.** The first thing it says includes that it is an AI character and that a person sent it. It never claims to be a human being.
2. **It is invented.** It has no real person's face or voice. A likeness would name the giver, or frame someone else. Nor does it borrow a character that belongs to someone else.
3. **It is never told the giver's name.** This is the rule that matters most, because it is a property and not a promise. The character's whole knowledge is the gift, the label and the statements the giver approved. It cannot be tricked into revealing what it was never given.
4. **It carries; it does not originate.** It may put the giver's approved statements in its own manner. It may not add a feeling, a memory or a compliment. Asked something the giver did not cover, it says so: *they didn't tell me that.*
5. **It never raises the subject of thanks.** It does not ask, hint or look expectant, and it does not mention the button. If the receiver says *tell them thank you*, it confirms once and carries the words.
6. **It ends.** It belongs to one gift. It does not come back to chat, send messages or remember the receiver afterward.

### 8.3 Why have one at all

Three reasons, in order of weight. It lets a shy giver, or one who writes with difficulty or in another language, be present without being identified. It gives a receiver somewhere to put their questions, which a silent unnamed gift does not. And it is fun, which a gift is allowed to be.

### 8.4 Why it should have a name, and not be only "Someone"

*Someone who loves you* is true, and it is a blank. A character with a name, a manner and a small history gives the receiver somebody to picture, to laugh at and to thank. The receiver knows the character is invented, as people know when they watch an animated film, and is moved anyway.

Philosophers call this the paradox of fiction: we are moved by people we know do not exist. They disagree about why. That it happens is not in dispute. In one study, described here from secondary accounts, people reported similar sadness at film clips whether they were told the events were fact or fiction. In another, people asked to strike a small robot toy hesitated according to how much empathic concern they tended to feel, and the link was stronger when the robot had been given a story.

**The strongest case is a real one.** The backpacks signed *Naoto Date* were reported in the news. The character is a wrestler who grew up in an orphanage and secretly gives to it. On New Year's Day six more backpacks were left at another center, signed with the same name, with a note that said: "My heart skipped a beat when I heard the news." By 12 January there had been gifts in all 47 prefectures. By 15 January more than a thousand had been counted, according to the Japanese reference article on the events, with cash and vouchers of about 32 million yen; gifts to children's homes across the whole of the previous year had come to about 40 million. Many were signed *Naoto Date*. Others borrowed other characters.

Two things a character did there could not have been done by a blank.

- **It said why.** Anyone who knew the story knew what the gift meant, with no explanation given and nobody named.
- **It could be shared.** An unnamed giver cannot be joined. A character can. Each new gift under the same name made every giver harder to find, and made the next gift easier to imagine. The stand-in hid the giver and invited the next one.

**What the case does not show.** There was no comparison group, the press carried the story, and it faded: in some places gifts had nearly stopped by late February. Some gifts were not what the children needed. And the national council of children's homes, while thanking the givers, asked people to inquire first, adding that knowing whom a kindness came from could help the children as they grow. That is the case for the named gift, made by people with every reason to know, and §15 repeats it.

**The cost of saying it is a machine.** In an experiment on support messages, people felt more heard by messages that an AI had written, and less heard when they were told that an AI had written them. Disclosure is not negotiable here, so the design has to meet this directly. The character's opening line therefore gives the credit where it belongs: *I'm an AI character. A person who cares about you wrote what I'm here to say.* The words really are a person's. The receiver should know that as plainly as they know the voice is not.

That a named character moves a receiver more than *Someone* is this paper's bet, not its finding. It is in §14.

### 8.5 One character, two bodies

When a robot delivers the gift, the character on the phone and the character at the door are the same one: the same name, manner and voice, and the same memory of what has been said. The research in §2.3 gives a specific warning. People were angriest when an agent's information moved to a new body without its identity. A robot that arrives knowing things the receiver told a *different* character would feel like a leak. So identity and memory move together, or neither moves.

```
   GIVER                    SYSTEM                      RECEIVER
   ─────                    ──────                      ────────
   writes the character,
   approves its statements
        │
        ├── name ─────────► sealed; used only to
        │                   check blocks and labels
        │                        ╳  never passed on
        └── statements ───► CHARACTER
                            (gift · label · statements)
                                 │
                                 ├── on the phone ─────► greets, answers
                                 │        same name, voice, memory
                                 └── in the robot ─────► hands over the gift
                                                              │
        ◄───────── thanks, only if the receiver offers it ────┘
```

### 8.6 Every carrier says the same sentence

A gift can also be carried by a friend, a neighbor, a shop's rider, or the giver in person, pretending to be only the messenger. That last possibility is a pleasure worth protecting, and it raises a small question of honesty. What does the disguised giver say when asked, *is it from you?*

The design gives every carrier one sentence: ***"I have a delivery for you. Scan it to see what the giver wanted you to know."*** It is true of a robot, a stranger and the giver alike. Because everyone says it, hearing it tells the receiver nothing, and the giver can be in the room without telling a lie. Asked directly, any carrier may answer *I'm only allowed to say that much*. The sentence is printed on the delivery card so that nobody has to remember it.

This is a convention, and it works only as well as it is kept. A giver grinning on the doorstep has chosen a different setting.

### 8.7 Keeping a character

A giver may keep the characters they have made, in the same private place where they keep other things of their own. If they also keep a digital likeness of themselves there, the two are opposites and stay apart: **a likeness says who you are, and a stand-in says who you are not.** No page ever shows that a given character is theirs.

Reuse has a cost that is easy to miss. If the same captain visits the same person every December, the captain becomes someone they expect, and the habit that withholding a name was meant to prevent returns under another name. If he visits two friends who compare notes, they learn that one person gave both gifts. So a character is new to each receiver by default, and bringing one back is a choice the giver makes after being told both things. Sometimes it is the right choice. A child's winter visitor is supposed to return.

The Japanese case suggests the opposite arrangement as well: a character that belongs to nobody, which anyone may give as. The more people who use it, the less it says about any of them.

---

## 9 · Threats

**Stalking.** An unwanted anonymous gift is a recognized form of harassment, and a system that makes anonymous gifts warmer makes this worse unless it is stopped in the design. Every gift is signed inside the system by a verified account. A block is checked against the true sender, so anonymity never carries a gift past one. A receiver can refuse all unnamed gifts with one setting, or refuse further gifts from *whoever sent this* without learning who it was. Repeated unnamed gifts to one person are limited. These follow *The Companion That Notices*, §9.

**The character as bait.** A character can be written to flatter, pry or recruit. Its statements are fixed before delivery and screened as a message would be, it may not ask for personal information, and a receiver can report it and end it at once.

**Attachment.** A warm artificial voice can matter too much to someone lonely. In a preregistered experiment with 284 pairs of parents and adolescents aged 11 to 15, the adolescents rated a chatbot that used first-person, affiliative language as more human, more trustworthy and emotionally closer than one that was plain about being a machine. Those who preferred that style reported poorer family and peer relationships and more stress and anxiety. Rules 1 and 6 of §8.2 are the response: plain about what it is, and gone when the gift is given.

**Children.** A receiver under 13 is reached only through an account a parent or guardian controls, and that adult sees everything the character can say beforehand and can refuse the gift. The adult is told that the giver chose not to be named, not who it was; the system knows, and a block or a report is checked against the true account. The parent or guardian of a receiver aged 13 to 17 is told that an unnamed gift has arrived. A character that converses, as opposed to one that presents the giver's fixed words, is for adults until there is evidence that it is safe for anyone younger.

**Recognition by style.** A giver's phrasing can identify them to someone who knows them, and increasingly to software. The character's own manner hides some of this. The system says *some*.

**People who simply know.** A shopkeeper who takes the payment knows who paid. A family of three has two suspects. What the system promises is that it does not tell. It does not promise that nobody can work it out.

**False labels.** If *someone in the family* could be false even once, it would be worthless. §7.2's rule, that a class label is checked or not offered, is what the rest of the design leans on.

---

## 10 · What an adversarial review changed

A reviewing agent with no ability to edit was asked to break the thesis before this paper was written. Three things changed.

**The tension does not dissolve.** An earlier statement of the idea held that giving a reason resolves the conflict between freedom and warmth. It does not. A good enough reason is a signature. §5 is the result.

**The split is not ours.** The distinction between a name and other identifying facts, and the way the second gives away the first, are established in the study of anonymity and in data privacy. The paper cites that work and claims only a composition.

**The reply is a definition, not an effect.** Stated as a claim about feelings, *already the reply* is unsupported and collides with Simmel, with okaeshi and with this paper's own premise that names oblige. Stated as a definition of an act, with rules for the surface that presents it, it stands. §6 is written that way.

The review also caught an error in the authors' notes: a study of how *givers* use AI gift recommendations had been recorded as evidence about how *receivers* feel. It was removed.

### 10.1 What this reopens in our own work

*The Gift Operation* says in §6.7 that "the design error is to assume one instrument must carry both goods," the bond and the freedom, and in §9.9 that "no single transfer delivers both." Those sentences treat attribution as having two values, named and unnamed. This paper says it has many, and that some carry part of what the name carried.

That reopens the question; it does not reverse the answer. A *bond* in that paper is a tie to a particular person, and an unnamed gift, however well addressed, cannot be that. What it may deliver is nearer to being seen. The earlier paper's advice, to use a named gift for the bond, is still the best available for someone who wants one. What no longer follows is that everything short of a name is only atmosphere.

---

## 11 · Remove the enforcer: which guards are properties

A property needs nobody to enforce it at the moment it is tested. A rule does.

| Guard | Property or rule | What holds it |
|---|---|---|
| the character cannot reveal the giver | **property** | it is never given the name |
| the giver is never shown an unanswered gift | **property** of the server's reply, if it sends no such state | no field exists to display |
| the giver is not told whether the receiver looked | **property**, same condition | same |
| an unlabeled gift comes from a person | **rule** at the source | the automated giver has no direct path to this surface |
| no price on the reveal | **property** of the record | the record has no amount |
| *family*, *nearby* and *chain* are true | **rule** at the point of choice | the option is not offered unless checked |
| the giver's own words are marked as such | rule of display | the interface |
| nothing prompts a thank-you | **rule** | the absence of code, kept by review |
| the character says it is artificial | **rule** | fixed opening text that the giver cannot edit |
| every carrier says the same sentence | **rule** | people keeping a convention |
| address does not exceed the circle | **rule** | screening and caution; the weakest guard here |

The last row deserves its description. Whether a sentence about someone is kind or frightening depends on who reads it, and no check will always get that right.

---

## 12 · What is disclosed and what is withheld

**Disclosed:** the two-question menu and its settings; the checked and unchecked labels; the count shown to the giver; the rule that address must not exceed the circle; the exclusions on the reveal; the receiver's choice and its silence; the character's rules; one character across two bodies; the shared sentence; the protections in §9.

**Withheld until built:** record formats, the method of checking each label, screening rules, the character's construction, the robot's interface, and limits and their numbers.

**Built:** in an earlier product, a shop gift whose giver may be unnamed, and a route for thanks that does not consult a record of who the giver is (*The Unpaid Relay*, §3.4). **Not built:** everything else here. Nothing in this paper has been tested with a real giver and receiver.

---

## 13 · Enumerated claims

Each claim is disclosed to establish prior art. None is asserted as novel beyond the finding that its composition was not found in the stated aperture on the stated date. Claims 1 to 7 are parts whose nearest prior art is cited in §2. They are enumerated so that claims 8 and 9 are unambiguous.

1. A gift delivery system in which an anonymous giver selects, separately, *what* a recipient learns about the giver, from a set including a name, a statement of reason, a clue, a class of which the giver is a member, and nothing, and *when* the recipient learns it, from a set including immediately, on a later date, and only upon the recipient's request.

2. The system of claim 1 in which a class label is offered to the giver only when the system has verified it from shared membership in a group account, from short-range radio co-presence of two devices at the time of giving without storing a location, or from a record that the giver previously received a gift through the system; and in which any statement not so verified is displayed to the recipient as the giver's own words.

3. The system of claim 1 in which, before sending, the giver is shown the number of persons to whom a selected class label applies, and is cautioned that a free-text statement may identify the giver.

4. The system of claim 1 in which the giver consents to disclosure and the recipient decides whether to view the giver's identity, and the giver is informed neither that the recipient viewed it nor that the recipient declined.

5. The system of claim 1 in which the surface presenting the gift states that the gift is given as thanks; displays no price, no prompt to thank or reply and no request to give onward; provides a means of thanking without any message directing the recipient to it; and in which the giver is shown no indication that a gift is unopened, unanswered or unthanked.

6. The system of claim 1 in which an artificial character authored by the giver presents the gift, the character (i) disclosing at first contact that it is artificial and was sent by a person, (ii) having a name, an appearance and a voice that are invented, and stating at first contact that a person wrote what it says, (iii) not being provided the giver's identity, (iv) answering only from statements the giver approved and saying so when a question falls outside them, (v) not raising the subject of thanks, (vi) conveying thanks to the giver when the recipient offers it, and (vii) ceasing when the gift has been given.

7. The system of claim 1 in which every carrier of a gift, whether a robot, a third person or the giver, speaks the same true sentence, such that neither the carrier nor the sentence indicates whether the carrier is the giver.

8. **The composition** of claims 1, 5 and 6 in which the artificial character presents the gift on the recipient's device and, as the same character with the same name, voice and memory of the exchange, through a robot that delivers the gift, identity and memory being transferred together or not at all.

9. **The composition** of claims 1 to 8 for a single gift: a verified label, a giver-authored and disclosed character that does not hold the giver's identity, one character in two bodies, carriers who speak one sentence, and a surface that requests nothing.

10. The system of claim 1 in which a block set by the recipient is evaluated against the giver's true account irrespective of the settings chosen, the recipient may refuse further gifts from the sender of a given gift without learning the sender's identity, and the label *nearby* is not available for a gift delivered to a residence.

11. The system of claim 6 in which a character is kept privately by its author, is nowhere shown to be the author's, and is by default presented under a different name to each recipient, reuse with a recipient being available only after the author is told that a returning character may be expected and that recipients who compare may learn that their gifts share a giver; and, as a variant, a character that any giver may use, such that its use does not distinguish among givers.

12. The system of claim 6 in which, for a recipient under a set age, the gift is delivered only through an account controlled by a parent or guardian, who is shown every statement available to the character before delivery and may refuse the gift, the sender's identity being withheld unless the sender discloses it, and the character presents fixed statements without conversation.

---

## 14 · Predictions, stated and owed

The argument makes empirical bets. They are stated here so that they cannot be chosen after the data arrive. Each needs a threshold, a ruling and an entry in the corpus's public prediction register before any data are collected, or this paper will be revised to say that it was not registered.

- **Address, holding naming fixed.** Among gifts from unnamed givers inside a family or group, those carrying a personal reason are followed by higher ratings of *this was meant for me* and of closeness than those carrying only a class label. *Falsified if the ratings do not differ.* This is the central sentence of §3.3, and nobody has tested it.
- **The reply.** The same gift, presented as a thank-you, produces lower ratings of *I should give something back* than when presented as a gift. *Falsified if the ratings match or reverse.* Simmel and the evidence on named donors both give reasons to expect failure, most of all when the giver is named.
- **The named character.** Among gifts from unnamed givers, those presented by a named character are followed by higher ratings of being moved, and of wanting to give to someone else, than those from *Someone who loves you*. *Falsified if the ratings do not differ.* The disclosure that the character is artificial may cancel the effect.
- **Guessing.** Receivers will often believe they know who gave. Every study of the first three must ask, *did you think you knew who it was?*, because an unnamed gift whose giver is guessed is a named gift in disguise. The corpus already requires this question for its registered prediction P-BG3.

The paper's `program` lane is therefore *open*: an empirical claim stated, not yet tested.

---

## 15 · Honest limits

**The central limit.** No part of this design is new by itself. The combination was not found by two quick searches, in English, on one day.

**The central sentence is untested.** That the name mainly carries obligation and the address mainly carries closeness is assembled from studies of neighboring questions. The closest study had an expected reveal and no comparison group.

**The second argument is a definition.** Calling a gift a reply does not make anyone feel free. The design controls what the surface asks. It does not control what a person feels, or what the giver secretly hopes.

**It suits some gifts and not others.** Appreciation, yes. Help in hardship, perhaps not (§4). A gift too large to take lightly, such as an organ or a rescue, probably not: the literature on organ donation describes recipients held in a debt they cannot discharge, and anonymity does not always ease it.

**It cannot make a bond.** Being known by someone you cannot name is not a relationship. A person who needs one needs a named friend, and a system that offered well-addressed anonymous gifts as a substitute would be doing harm.

**In small groups the name is nearly always guessable.** The design is most needed in families, and families are where it protects least.

**The institution's own automated giver does not use these labels.** A machine cannot truthfully be *someone in your family*. If it gave here without a label, then every label that only people can carry would make an unlabeled gift slightly more likely to be the machine's, and the institution's rule is that its automated giver's gifts be indistinguishable from an anonymous person's. The rule is therefore kept at the source: its gifts reach a person only through a human re-giver, whose own settings apply, and never as an unlabeled gift sent directly. An unlabeled gift on this surface comes from a person. Other operators of such a system would have to settle the same question.

**A name can be a gift too.** The children's homes in §8.4 asked for exactly what this design withholds. For a child above all, knowing who was kind may matter more than everything gained by not saying. The fully named gift is the first option on the menu for that reason.

**Almost nothing is built.** §12 says what is.

---

## 16 · Lineage and corpus cross-references

- *The Gift Operation* (doi 10.5281/zenodo.21947401): the grid of direction and attribution that §10.1 reopens.
- *The Companion That Notices* (doi 10.5281/zenodo.21947377): the anonymous courier with returned witness, and the rule that a block defeats anonymity.
- *The Unpaid Relay* (doi 10.5281/zenodo.22313927): thanks that reach a giver whose name the receiver never learns.
- *The Time-Locked Gift Tag* (doi 10.5281/zenodo.21947327): the sender field that opens later.
- *The Thank-All-Nearby Primitive* (doi 10.5281/zenodo.21947389): nearness in place of kinship.
- *Giving Is a Gift Too* (doi 10.5281/zenodo.21947331) and *The Water Cycle* (doi 10.5281/zenodo.22735468): why the institution gives anonymously at all.
- *The Currency That Cannot Be Spent Alone* (doi 10.5281/zenodo.21947304): how steady giving stops being noticed, the subject of §7.5.

**A longer lineage.** Maimonides places near the top of his ladder of charity the gift where neither side knows the other, and above it the gift that ends the need to receive. His concern is the dignity of the person who receives. This paper's is smaller and sits beside it: once dignity is safe, can the gift also say *I was thinking of you*?

---

## Coda

The child at the foot of the bed holds a thing she wanted and does not know whom to thank. It does not trouble her. Someone knew.

When she is older she will work out who it was, and will be moved in a different way, by the silence in the next room. Both gifts were real. The first one said that she was known. The second one, years late, said by whom, and by then there was nothing to return it to but the next child.

---

## Terms

| Name used here | Standard term |
|---|---|
| naming | identification; disclosure of the giver's identity |
| address | personalization evident to the recipient; perceived responsiveness to the self |
| the circle | a group the recipient belongs to and trusts |
| set of possible givers | anonymity set |
| a fact that gives the giver away | quasi-identifier |
| class label | verified group-membership or proximity attribute |
| the stand-in, the character | a disclosed conversational AI persona authored by the sender |
| one character, two bodies | agent migration; re-embodiment |
| the reveal | the page shown when the gift's code is scanned |
| the shared sentence | a uniform carrier script |
| the chain | pay-it-forward provenance |
| B-Stamp™ | a scannable gift label |

---

## Author Contributions and AI Disclosure

Thon Ly conceived the subject and its central balance: that a giver's freedom to stay unnamed and a receiver's wish for personal connection are both worth protecting in one gift. He proposed the four original settings (someone nearby, someone in the family, a clue, and an AI persona standing in for the giver), delivery by a third party, human or robot, who may secretly be the giver, the scan that reveals what the giver allowed, the pairing of a virtual persona with a physical robot, and the argument that a named character moves a receiver more than an unnamed *Someone*, as animation does. He ruled that the institution's automated giver gives only through a human re-giver. He argued that anonymity conveys no expected return and keeps a receiver from growing used to a named giver; he set the meaning of the institution's slogan, that to give through it is to thank; and he ruled on the reveal's ending and on this paper's scope. Miss Aquarius℠, the name under which this corpus discloses its AI collaboration, proposed the reason, the later reveal, the receiver's choice, the chain and the group; the separation of naming from address; the statement that a gift given as thanks is already the reply; the character's rules and the shared sentence; ran the two searches; and drafted this paper. A separate reviewing agent, given the thesis and no ability to edit, produced the findings of §10. Each cited item is marked in §4 and in the list below as read in full, read in abstract, or known only from a search summary. Final editorial control and responsibility rest with Thon Ly.

## Trademark Notice

The mechanism is dedicated to the public domain and may be implemented under any name. HeartBank®, Miss Aquarius℠, B-Stamp™ and B-Dog™ are marks of their respective holders. No mark is licensed by this publication. Product and company names of third parties are used only to identify prior art.

## Citations

*Read in full or on its own page*

1. Algoe, S. B., Haidt, J., Gable, S. L. *Beyond reciprocity: gratitude and relationships in everyday life.* Emotion 8(3):425–429, 2008. doi 10.1037/1528-3542.8.3.425 (PMC2692821).
2. Simmel, G. *Faithfulness and Gratitude*, in *The Sociology of Georg Simmel*, trans. K. H. Wolff. Free Press, 1950, pp. 379–395 (the passages quoted, read in a scanned text).
3. Marx, G. T. *Identity and Anonymity: Some Conceptual Distinctions and Issues for Research.* mit.edu/~gtmarx/identity.html (the passages quoted).
4. National Kidney Foundation. *Writing to Transplant Recipients: A Guide for Donor Families and Living Donors.* kidney.org.
5. Queensland Government. *Donor family correspondence and information.* qld.gov.au.
6. Elfster. *Funny & Festive Secret Santa Reveal Ideas.* elfster.com/blog/secret-santa-reveal-ideas.
7. *Gift an Agent.* giftanagent.com.
8. Qstomy. *How to handle an anonymous gift without revealing the buyer's identity?* 2 September 2026. qstomy.com.
9. PrankPortal. *Secret Admirer Prank Call.* prankportal.com/scenarios/secret-admirer.
10. *Christmas traditions are getting an AI upgrade in 2025.* Yahoo Lifestyle, 2025.
11. Nippon.com. *The Social Custom of Gift-Giving* (the passage quoted).
12. *Tiger Mask donation phenomenon* (en.wikipedia.org) and タイガーマスク運動 (ja.wikipedia.org), read 12 December 2026. The counts are the Japanese article's, citing press reports that were not opened.
13. *Emotional Responses to Fiction.* Stanford Encyclopedia of Philosophy.
14. Mauss, M. *Essai sur le don*, 1923–24 (as quoted in *The Gift Operation*, §6.7).

*Read in abstract*

15. *The Identified Donor Effect: Disclosure of the Donor's Name Shapes the Recipient's Behavior.* Journal of Consumer Psychology, 2021. doi 10.1002/jcpy.1243.
16. Chan, C. F., et al. *Revisiting the effects of helper intentions on gratitude and indebtedness: Replication and extensions Registered Report of Tsang (2006).* Royal Society Open Science 12(4):250508, 2025. doi 10.1098/rsos.250508.
17. Schroeder, J., Fishbach, A. *Feeling known predicts relationship satisfaction.* Journal of Experimental Social Psychology, 2024. doi 10.1016/j.jesp.2023.104559.
18. Annema, C., et al. *Opinions of Dutch liver transplant recipients on anonymity of organ donation and direct contact with the donors family.* Transplantation 99(4):879–884, 2015. doi 10.1097/TP.0000000000000394.
19. Bolger, N., Zuckerman, A., Kessler, R. C. *Invisible support and adjustment to stress.* Journal of Personality and Social Psychology 79(6):953–961, 2000. doi 10.1037/0022-3514.79.6.953.
20. Wilson, T. D., Centerbar, D. B., Kermer, D. A., Gilbert, D. T. *The pleasures of uncertainty: prolonging positive moods in ways people do not anticipate.* Journal of Personality and Social Psychology 88(1):5–21, 2005. doi 10.1037/0022-3514.88.1.5.
21. Sweeney, L. *k-anonymity: a model for protecting privacy.* International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems 10(5):557–570, 2002. doi 10.1142/S0218488502001648.
22. *Migratable AI: Investigating users' affect on identity and information migration of a conversational AI agent.* arXiv:2010.13319.
23. Preregistered experiment on relational and transparent chatbot styles with 284 adolescent–parent pairs. arXiv:2512.15117, 2025.
24. Yin, Y., Jia, N., Wakslak, C. J. *AI can help people feel heard, but an AI label diminishes this impact.* PNAS, 2024. doi 10.1073/pnas.2319112121.

*Known from search summaries or secondary accounts*

25. Backes, M., et al. *Anonymous Webs of Trust.* PETS 2010.
26. A zero-knowledge Secret Santa protocol. arXiv:2501.06515, 2025.
27. Tanaka, K., Nakanishi, H., Ishiguro, H. *Physical Embodiment Can Produce Robot Operator's Pseudo Presence.* Frontiers in ICT, 2015. doi 10.3389/fict.2015.00008.
28. Goldstein, T. R. *The pleasure of unadulterated sadness: Experiencing sorrow in fiction, nonfiction, and "in person."* Psychology of Aesthetics, Creativity, and the Arts 3(4):232–237, 2009. doi 10.1037/a0015343 (secondary accounts).
29. Darling, K., Nandy, P., Breazeal, C. *Empathic concern and the effect of stories in human-robot interaction.* IEEE RO-MAN, 2015. doi 10.1109/ROMAN.2015.7333675 (search summary of the abstract).

*Patents, for what they describe*

30. US 11,038,848 B2; US 11,228,567 B2; US 11,539,674 B2; WO 2003/077164 A1.
