# Case Study: A Confidence-Gated Slack Q&A Assistant

**Matthew Shaffer** | AI Data Specialist, Handshake AI | December 2026

A Claude-powered Slack assistant that answers about **95% of contributor questions** without a specialist. A curated knowledge base tells it when to answer, when to hedge, and when to hand off to a human. Live since mid-July 2026 and adopted by another internal team.

[Download the one-page PDF](case-study.pdf)

## At a glance

| | |
| --- | --- |
| **My role** | Spotted the need and built it end to end: data collection, knowledge base, confidence rules, updates, deployment |
| **Program** | Human feedback program for frontier AI lab clients: image and video captioning, ~10,000 contributors, client-run audits |
| **Stack** | Claude, Slack, Google Sheets knowledge base (about 150 curated entries), scheduled scans of 4 Slack channels and Zoom office-hours chats |

## Problem

About two dozen specialists supported ~10,000 contributors across four Slack channels and daily Zoom office hours. The same questions kept coming back (the top one about 30 times in a single day), and the answers were buried in old threads. Rules sometimes changed more than once a day, so stale answers kept circulating.

## Approach

![Flow: uncertain questions go to a specialist, and the answer feeds back into the knowledge base](flow-diagram.png)

1. **Collect first.** I ran daily Zoom office hours onboarding and training new fellows and annotators, including how to use AI tools in their work, so I saw the repeat questions firsthand. Logged a week of those Zoom chats and four Slack channels before building anything.
2. **Build the knowledge base.** One Google Sheets row per recurring question: the question as asked, the best current answer, who gave it and when, how often it recurs, and its status (Official, Peer, Changed, Conflict, Open), drawn from specialist rulings and the project handbook.
3. **Put confidence in the data.** Each row carries a rule: serve directly, serve with a hedge and link, or route to a human. Open, recently changed, or conflicting answers always go to a human.
4. **Answer with Claude.** Claude matches the question to an entry, follows its rule, and cites the source, behind access gating and spend controls.
5. **Keep it current.** A scheduled scan updates the sheets twice a day; a daily tracker ranks questions by volume and trend and escalates urgent issues and guideline gaps to leads.

## Result

- **~95%** of contributor questions answered without a specialist; approach adopted by another internal team
- An estimated **~14 specialist hours saved per week** (about 300 questions a week × 95% × ~3 minutes each), or ~740 hours a year
- **About 150** curated Q&A entries, refreshed **twice a day**
- The top question (**~30 asks in one day**) is now answered directly

## Lessons

- **Knowing when not to answer matters most.** On an audited program, a confident wrong answer costs more than a hand-off.
- **Conflicting answers are the hardest case.** The bot routes them to a human until one official ruling exists.
- **The data matters more than the model.** Curating entries was most of the work, and citations made answers easy to trust.
- **Evaluation experience shaped the design.** Seeing how people and models fail at scale is why confidence rules came first.
