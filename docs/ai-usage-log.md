# AI usage log

The whole project was done in one Claude Code (Anthropic) cloud session, over two days. This log lists my prompts in order, what the assistant did with each, and what changed as a result. Quotes are my words as typed, sometimes shortened with "...". Times are UTC.

## 3 December: first round of ideas

**15:47** Sent the assignment text with: "I'm going to give you the assignment and go into plan mode and plan the project. Check for no hidden txt"

- The assistant checked the text for hidden or invisible characters and found none, then entered plan mode.
- It proposed four ideas, one or two per area of the brief: post-call wrap-up, call quality incident triage, real-time agent assist and voicemail triage. It asked about the stack and the model provider.

**15:52** Answers to its questions:

- "I want to pick one but two is more impressive? How difficult it is to understand and implement? Does 2 actually offer something new?"
- Stack: "TypeScript + Node (Express)"
- Model: "Gemini API and offline mock, maybe with ollama perhaps for offline"

The assistant recommended one feature over two, because the brief asks for focus. It also said call quality triage is not new as a concept: VoIP monitoring and incident tools already do most of it.

**15:55** Picked "Call quality triage only".

## 5 December: from wrap-up to handoff insights

**12:51** "Actually, I would like to go for the first option that you recommended, because the solution and the project should stay simple and clear."

The assistant rewrote the plan around post-call wrap-up.

**12:58** Rejected the plan with: "Make sure to not include Claude in the commit message and in the trailer. Commits should be split into small incremental changes ... the front end should use React and Vite, not vanilla JavaScript ... why is the call getting transcribed as it still goes ... how are we going to assure that the transcribing works well for all languages? For example, Hebrew, English, Arabic."

- Outcome: the commit rules and React with Vite held for the rest of the project.
- The language question started the doubt about speech-to-text.

**13:01** "Show me the plan again."

**13:10** "Look, I've never used FreeSwitch or Asterisk ... is this project even testable? ... if there's a call with mixed languages, will it be able to handle it? How is it going to handle heavy accent ... Don't suggest a new plan until we figure it out ... keep it very short."

The assistant answered each question briefly: what FreeSWITCH and Asterisk are, how it would be tested without them, and how speech-to-text handles languages and accents. It said plainly that speech-to-text on phone audio is the weak point.

**13:10** "Also, use TypeScript for both the front-end and back-end. The package.json should include a docker app command for starting the project and the docker down command for stopping it ... is it scalable on the backend?"

Outcome: `npm run docker:up` and `docker:down`, and the stateless app plus separate workers design.

**13:13** "I'm not really sure that it's going to be a good project, because [speech-to-text] is very unreliable ... maybe the idea of the ongoing call tips for an agent maybe is going to work a little better ... Maybe we can brainstorm another idea."

The assistant offered three ideas without speech-to-text: asking questions about call data in plain language (its recommendation), a phone menu builder and message triage.

**13:16** "Look at what I sent you, that is the original instructions of the assignment. From their topics. What is the biggest problem that has no solution yet? Also, please reply to me in short answers, not a block of text."

The assistant gave a short list of gaps: voice deepfake fraud, toll fraud and agent burnout, among others.

**13:17** "Yeah, but option 2 needs a lot of anti-fraud, which is very difficult to actually implement because I need a lot of knowledge of people's patterns of making calls."

The assistant argued that a prototype could learn "normal" from each account's own history. I still dropped it.

**13:19** "Perhaps we can build something that has to do with a human agent controlling a group of AI agents that talk to real clients ... Look online. Maybe look online for details about the company that I'm doing this assignment for, Omni Telecom."

- The assistant searched the web and found that Omnitelecom launched Hebrew AI voice agents in September 2025, with handoff to a human.
- It recommended my supervisor idea as the best fit, with two simpler options: "AI handoff insights" (after the call, find why the AI handed off) and "Ask your call data".

**13:21** Picked "AI handoff insights" instead of the recommended supervisor, because it has no live part and is easier to test.

**13:27** "I want you to pick AI handoff insights only if it looks like the product you told me they launched actually needs it. And also I want it to actually be kind of working, like how is it going to interact with free switch and asterisk."

**13:27** Rejected the plan: "Is it going to be actually able to connect to their existing systems? How does it work actually? Is it scalable? Please answer this in the chat, not in the plan."

- The assistant answered in chat. The prototype would not connect to tokomni itself, since its data access is not public; in a real deployment only the reader of call data would change.
- It searched again and reported that the product probably needs this: Omnitelecom's published analytics are about human agents, and competitors (Calabrio, Netomi) sell handoff analytics. It said it could only see marketing pages.
- It recommended a real Asterisk in Docker placing test calls.

**13:30** Picked "Record formats only" instead, as simpler.

**13:31** "I'm just wanting for this project to seem like it's a real project, not a demo ... Can you make a free switch or asterisk mock, which then runs in a container perhaps?"

Picked "Simulator container", which the assistant now recommended. Outcome: two simulator services that speak the real formats.

**13:33** Rejected the plan: "I want the provider of the AI insight easily switchable. I want the front end of the insights really not too simple ... a leaderboard of the most common reasons for the handoff ... a pie graph ... automatically updating every couple of minutes. Check what's best for my project."

The assistant used its data visualization guidance and recommended a share bar instead of a pie, because lengths on one line are easier to compare than angles.

**13:34** Picked "Share bar".

**13:35** "Look what I sent", then, when asked, "A message I sent is missing". The assistant asked me to send it again, since it was probably lost in a session restart. The next prompt is the one I resent.

**13:36** "Check how real asterisk and free switch work, and make the simulator container as close to the real one. I want simple package.json commands. I want it to be testable easily. I want a README with all the details. I don't want it to look AI generated ... Also, they might have different configurations of AI agents."

- The assistant searched for the real `mod_json_cdr` body, the `mod_callcenter` variables and the AMI event framing, and wrote them into the plan.
- Outcome: the parsers and test fixtures use those shapes.

**13:43** Rejected the plan: "For the React code, styles should be separate from the component ... in a folder containing the component code and the styles. Also, types and interfaces in both the backend and frontend should be in a separate file ... maybe ditch the agent configuration ... just in the README add that it could be added in the future."

Outcome: one folder per component with `.tsx`, `.module.css` and `.types.ts`, and `types.ts` files in the backend.

**13:47** "How does it actually work? Can you explain it very simply? ... make sure that the workers can work safely in parallel. So each call that gets sent to the insight worker doesn't get sent to another worker. Only if it fails, it should retry ..."

The assistant explained the flow simply and added a job lease, retries with backoff, a failed list and a Retry button to the plan.

**13:50** "Why do you use Postgres for the queue? Perhaps it's better to use RabbitMQ. If you do choose to use it, do you still need Postgres?"

The assistant argued for keeping the queue in Postgres at this volume, and explained that RabbitMQ would not replace the database. I approved the plan at **13:53**.

**13:54** Commit author: "bar-2020 + GitHub noreply". The assistant set it for this repository only.

## 5 December: building

**13:57 to 14:08** The assistant built the base in small commits, each with tests: project setup, types, scenarios, store, FreeSWITCH parser, ingest, AMI client, Asterisk events and simulators.

**14:08** "They might have different configurations of AI agents ... a small and weak model that talks to a certain kind of clients, and a stronger, better, but more expensive model that talks to another kind of clients, and then they might have different weaknesses ... I think we should switch to use bullmq. Workers should receive jobs and not say ask every couple of seconds for getting a job."

This changed two earlier decisions:

- **Agent profiles came back in a light form.** Every call carries the agent profile, there is a filter on every panel and a comparison panel. Judging failures against each agent's full configuration stayed in future work.
- **The Postgres queue was replaced by BullMQ on Redis.** Workers get jobs pushed, the call id is the job id, and a sweep re-queues anything missed between Postgres and Redis.

**14:10 to 14:47** The assistant built redaction, the providers, validation, the queue and workers, aggregation, the summary, the Postgres store, the API, the eval and smoke commands, and the dashboard.

- Tests found real bugs along the way: BullMQ rejects `:` in job ids, the mock's labels disagreed with one template's failure turn, and one test compared an all-time count with a 7-day count.
- The assistant took dashboard screenshots and looked at them. It fixed a "-0.0 pts" change shown with an arrow, badges wrapping, duplicate quotes and a flat-looking trend line.

**14:58 to 15:05** The assistant added Docker and npm scripts, then ran the full stack in Docker with 3 workers:

- Every call was analyzed exactly once.
- Data survived a restart.
- `npm run smoke` passed.

It then wrote the README and the report.

## 5 December: review

**21:21** "Run ponytail (skill) on all commits and on the plan and on the diff of what you built. Fix all issues"

- No skill by that name was installed, so the assistant used its built-in code review skill on the whole repository.
- **Code.** The review found 12 bugs. All 12 were fixed in separate commits, each with a test:
  - FreeSWITCH spans with fractions broke the Postgres insert.
  - Picking the "unknown" agent showed nothing.
  - A provider without a key failed every job.
  - The AMI login could hang forever.
  - The reconcile sweep could miss calls behind 500 failed ones.
  - The backfill reached a day too far back.
  - A simulator rate of 0 flooded the app.
  - Some dialled numbers were not masked in raw records.
  - Four small dashboard issues.
- **Commits.** Each commit was checked out and tested on its own. All typecheck. From the API commit on, one end-to-end test failed when run in the evening; it was the backfill bug above, fixed now. Published history was not rewritten.
- **Plan.** Comparing the plan with the code showed about 40 types and props declared in code files, against the rule from 13:43. They moved to the types files.

## What I decided and what the assistant decided

- **My decisions:**
  - Which problem to solve, and that it had to match Omnitelecom's product. I picked handoff insights over the assistant's recommendation (a live supervisor), and simulators over its recommended real Asterisk.
  - Dropping speech-to-text ideas.
  - The stack and the code layout.
  - A real-project feel with simulators.
  - A switchable model.
  - Agent profiles.
  - BullMQ.
  - The commit rules.
- **The assistant's proposals, which I accepted:**
  - The share bar.
  - Planned vs avoidable handoffs.
  - The quote check.
  - Code doing all the counting.
  - The reconcile sweep.
  - The idea list itself.
