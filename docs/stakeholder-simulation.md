# Stakeholder simulation

**This is not a real interview.** I had no access to Omnitelecom or its customers. After the prototype was built, I asked the AI assistant to play a contact-center manager and react to the dashboard, to find questions I had not asked myself. A model playing a manager can only repeat what it thinks a manager would say. It confirms nothing about real demand, and nothing below should be read as evidence.

## The persona

Noa, operations manager of the support center of a mid-size Israeli internet provider:

- 40 human agents.
- Has used AI voice agents on the main support line for four months.
- Two agent profiles: a cheaper model for home customers and a larger one for business customers.
- Reports monthly to a VP on cost per call.

## The conversation (shortened)

**Me:** What do you know today about why the AI hands calls to your team?

**Noa:** The transfer rate, per day. When it goes up, someone listens to ten calls and guesses. Last month we found out after three weeks that the AI did not know the new fiber prices.

**Me:** Here is the dashboard. What do you look at first?

**Noa:** The top of the reasons list, and the minutes next to it. My VP asks about cost, not about categories. If "doesn't know fiber prices" costs 1,900 human minutes a week, I can get a fix approved.

**Me:** Do you trust the reasons?

**Noa:** Only because I can click and read the call. Without the quote and the transcript I would not show this to anyone. I would also want to mark a reason as wrong when it is wrong.

**Me:** The list separates planned handoffs from avoidable ones. Is that useful?

**Noa:** Very. Cancellations must go to a human, that is our policy. If they sit in the same number as real failures, the number lies to me.

**Me:** You run two agent profiles. Does the comparison help?

**Noa:** Yes, this is the argument I keep having: is the cheap model good enough for home customers? If it fails mostly on misunderstandings and the large one doesn't, that is a decision about money.

**Me:** What is missing?

**Noa:**

- An alert. I do not open dashboards every morning. If a new reason jumps, send me a message.
- My team leads read Hebrew, so the screen should be in Hebrew.
- An export for the monthly report.
- After we fix something, show me that the reason went down since the fix date.

**Me:** Anything that worries you?

**Noa:** Transcripts with customer details going to an outside AI company. Legal will ask where it runs.

## What I took from it

| Point raised | Status in the prototype |
| --- | --- |
| Cost in human minutes per reason | Built (leaderboard and "What to fix first") |
| Every reason linked to real calls | Built (quotes, calls list, transcript drawer) |
| Planned vs avoidable handoffs | Built |
| Comparing agent profiles | Built (agent filter and comparison panel) |
| Marking a reason as wrong | Future work; corrections would also become the eval set |
| Alerts on a fast-growing reason | Future work |
| Hebrew interface | Future work |
| Export | Future work |
| Before and after a fix | Future work (compare bot versions) |
| Where transcripts are processed | Redaction is built; a local model works through the OpenAI-compatible provider; regional hosting is future work |

The role-play mostly agreed with choices already made, which is expected from a model that saw the design. Two points were new to me: marking a wrong reason, now in the report's next steps, and an export for monthly reports, which is not built.
