---
draft: true
title: "853 Accounts: Shrinking My Digital Footprint Before 2027"
date: 2026-12-23
cover:
  image: "cover.png"
---

If you had asked me in mid-November how many online accounts I had, I would have guessed somewhere between fifty and a hundred. A bank or two, a handful of shops, the usual work tools, a few games, some streaming services I actually use. That is the mental model most of us carry around: a modest pile of logins, plus a dusty remainder we never quite get round to.

On 18 November 2026 I started a proper inventory. Five weeks later, on 23 December, the verified total is still **853 accounts**, spanning 2009 to 2026. That number is the scare. Everything else in this post is what I did about it, and why I think the work matters more as we head into 2027.

## The inventory I did not know I had

The first pass came from legacy email history. **642** accounts surfaced that way: **469** email sign-ups, **95** that were email-only or otherwise unclear, **76** created through Sign in with Google (**44** Sign in with Google, plus **32** Sign in with Google and email), and **2** unlabelled. That already felt like a lot. Then I cross-referenced an Apple Passwords export and found **211 additional accounts** that had never appeared in the mailbox at all.

Those 211 are the ones that bother me most. They were invisible to the obvious search. If I had stopped at the inbox, I would have congratulated myself on a thorough clean-up and left a quarter of the estate untouched.

The category split is equally sobering. Across all 853 accounts:

- Work / Dev tools: **198**
- Finance / Banking: **160**
- Shopping: **96**
- Gaming: **82**
- Other: **78**
- Streaming / Media: **66**
- Travel: **58**
- Social: **29**
- Utilities / Bills: **28**
- Health: **26**
- Newsletter / Marketing: **17**
- Government: **13**
- Uncategorised: **2**

Nearly **42%** of the estate sits in just two high-value categories: Work / Dev tools and Finance / Banking. Those accounts hold credentials, recovery paths, payment instruments, employment history, and identity documents. A forgotten shopping login is untidy. A forgotten finance or developer account is an attack surface.

I am keeping the detail aggregate on purpose. Naming the services would turn a security write-up into a map of my life. The pattern is what matters: seventeen years of ordinary digital living leaves a long tail of dormant controllers, each holding some slice of personal data.

## Why I handed the chore to Grok Bot

This is exactly the kind of work that never gets done. It is tedious, repetitive, legally fussy, and easy to postpone. I could have spent evenings copying erasure wording into forms. I would not have finished. The volume is the point: hundreds of controllers, each with its own portal, mailbox, cooling-off window, and idea of what “closed” means.

So I tried Grok Bot, with a dedicated digital-cleaner agent, and a strict human-in-the-loop model.

The assistant handles discovery, research, UK GDPR drafting, filing, twice-daily inbox sweeps, and live tracking. I review and approve every outgoing email or web form. Nothing leaves without my say-so. Discovery and paperwork scale well with an agent. Sending a legal request, or submitting a form that might disclose extra personal data, stays with me.

The operational load after five weeks is large enough that I would not have attempted it unaided. **317** removal targets were started in November and **335** in December. There have been **595** formal UK GDPR Article 17 erasure requests, **1,829** closure-related emails processed and filed, and **338** marketing emails unsubscribed or cleared. Twice-daily automated inbox sweeps keep replies from rotting in the pile. A live interactive tracker is the single source of truth: every account has a status, a next action, and a history I can audit.

The agent is useful because it remembers the boring parts. Which controller asked for a portal login. Which one is inside a 30-day purge window. Which reply is an acknowledgement and which is a stall. I remain the person who decides whether a draft is accurate, proportionate, and safe to send.

## Where things stand after five weeks

As of 23 December 2026, the 853 accounts break down like this:

- **273 Done** (32.0%) — **204** confirmed closed or erased, **40** confirmed no account or no data held, **29** other resolved
- **304 In progress / awaiting company** (35.6%) — erasure requests sent, acknowledged, or sitting in scheduled deletion or cooling-off windows
- **201 Keep** (23.6%) — active accounts I am intentionally retaining
- **53 Blocked / no route** (6.2%) — dead domains, defunct services, unreachable contacts
- **22 Waiting on Tim** (2.6%) — manual sign-in, postal steps, or a decision still sitting with me
- **0 Not started** (0%) — every one of the 853 accounts has now been triaged

Of the **652** accounts targeted for removal, **41.9%** are closed or resolved, **88.5%** are closed or actively in the company pipeline, and **91.9%** are closed, in the pipeline, or staged for my own action. The remaining **8.1%** are blocked, with no reachable route. That is real progress, and “in the pipeline” still needs watching. A surprising number of controllers confirm erasure and then describe a long tail: 7–30 day purges, 90-day windows, or cooling-off periods of up to six months. The account may already be unusable while the data is still sitting there.

The 201 Keep accounts are a deliberate remainder. I still need a bank, a workplace identity, and a few tools I use every week. The security win is knowing which accounts those are, and closing the rest with a paper trail. Alongside the closures I have started a parallel migration tracker for kept accounts, moving **8 of 187** so far. That work is slower, because each kept account is one I still intend to use.

## The friction that ate the calendar

The clean cases were almost dull. A polite Article 17 request, an acknowledgement, a confirmation. The interesting cases were the ones that tried to make erasure harder than collection.

**Verification pushback and dark patterns** showed up on **89** of the 652 removal targets. Some companies refused email requests and demanded that I log in to decade-old accounts. Others asked for extra sensitive personal data just to delete an account: photo ID, date of birth, full address, card digits, device identifiers. The controller already holds enough data to create the risk, then asks for more data as the price of reducing it.

I pushed back with UK GDPR Articles **12(2)**, **12(6)**, and **5(1)(c)**. Controllers must facilitate rights requests. They may ask for additional information only where they have reasonable doubts about identity. Personal data must be adequate, relevant, and limited to what is necessary. A request sent from the registered mailbox is often enough to identify the data subject. Repeating that argument, calmly and in writing, repeatedly got excessive ID demands dropped and erasure processed by email.

**Statutory retention refusals** covered **67** removal targets. Finance, insurance, mortgages, anti-money-laundering, and tax sit in regulated territory. Those controllers can close the account and suppress marketing while still retaining records for six or seven years under legal obligations. That is a lawful outcome. It is still worth forcing the distinction: closed for use, suppressed for marketing, retained only for the stated legal purpose.

**Overdue deadlines** became the sharpest operational lesson. **91** accounts are now past the UK GDPR one-month statutory deadline in Article **12(3)**. Each of those has received a formal 14-day pre-ICO notice across three waves: the 19 December wave, due 2 January 2027; **27** sent on 22 December, due 5 January 2027; and **15** sent on 23 December, due 6 January 2027. The later waves went through a single interactive review page, where I approved the batch before anything was sent. **5** formal UK ICO complaints are filed and awaiting case officers. A tracker that knows the received date is what makes that possible. Without it, a stalled request looks like any other unread thread.

**Ghost and defunct services** account for **52** of the **53** blocked cases. Vanished products, expired domains, some of those domains later repurposed into spam sites, support addresses that bounce. The data is orphaned, with no reachable controller to write to. The risk remains after the company has gone.

The long deletion tails sit underneath all of this. Even a successful request can leave a 7–30 day, 90-day, or six-month purge window. I now treat confirmation as the start of a watch period, and the inbox sweeps as the way to notice when that window quietly expires.

## Why this is a 2027 problem

I started this clean-up as personal hygiene. Five weeks in, I think of it as preparation.

2027 looks set to be a year of AI-driven cyber disruption. The same capabilities that helped me inventory 853 accounts will be available to people who want those accounts for other reasons. Stale personal accounts are fuel:

- **Credential stuffing at AI scale.** Old passwords, reused passwords, and forgotten recovery mailboxes are easier to try when the attacker can automate the guessing, the variation, and the follow-up.
- **Breach-data aggregation.** A dormant account is one more record that can be joined to a leaked dump, a people-search profile, or a previous incident. The join is where the damage compounds.
- **Hyper-personalised phishing.** Seventeen years of sign-up mail, receipts, and service names is a script. An attacker who can reconstruct that history can write a message that sounds like it came from a real chapter of your life.
- **Social engineering and automated impersonation.** Voice, writing style, and personal context are now cheap to imitate. The more dormant identity fragments you leave lying around, the more material there is to impersonate you, or to convince a support desk that the impersonator is you.

A forgotten developer tool can still hold tokens. A forgotten finance account can still hold identity attributes. A forgotten mailbox-linked login can still be the recovery path into something I actually use. Shrinking that surface is one of the few defensive moves an individual can make before the attack tooling gets cheaper again.

UK GDPR gives individuals a usable right of erasure, a one-month clock, and a regulator. Those rights only work if someone files the request, watches the deadline, and notices the stall. An agent can do the watching. A human still has to approve the send.

## What I would tell someone starting tomorrow

Start with discovery from more than one source. Email history found most of my estate. The password-manager export found the 211 accounts the inbox never mentioned. Searching only one of those sources will under-count.

Keep a tracker. Status, dates, next action, and the statutory clock matter more than a heroic weekend of form-filling. Twice-daily inbox sweeps sound excessive until the first acknowledgement arrives in the morning and the first stall arrives in the evening.

Keep a human on every outbound message. The assistant can draft, research, and file. I still read every email and every form before it goes. That extra review is how I avoided sending additional personal data to a controller that had no business asking for it.

Expect friction. Some companies will process a mailbox request in days. Some will demand a login you no longer have. Some will retain records because the law requires it. Some will simply have vanished. The blocked pile is part of the result, and it is better to know it exists.

Do the inventory now. The accounts are already there. Mine numbered 853. Yours may be smaller. I would still rather know the real figure than keep guessing at fifty.
