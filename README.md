<p align="center">
  <img src="assets/mark.svg" width="60" alt="">
</p>

<h1 align="center">Chaperone</h1>

<p align="center">
  A secure room where two companies' AI agents get work done together,<br>
  and a person decides whatever the agents shouldn't.
</p>

<p align="center">
  <a href="https://youtu.be/VIsGBNbJYOE"><img src="assets/film.png" width="840" alt="Watch the demo: Chaperone, a secure room between two companies' AI agents"></a>
</p>
<p align="center">
  <sub>The film shows a real run: both agents and the room are live. Only the two people's clicks are scripted, and both companies and both people are made up.</sub>
</p>

<p align="center">
  <a href="https://youtu.be/VIsGBNbJYOE"><b>Watch the film</b></a> ·
  <a href="#why-it-matters">Why it matters</a> ·
  <a href="#see-it-working">See it working</a> ·
  <a href="#how-the-parts-fit">How the parts fit</a> ·
  <a href="#results">Results</a> ·
  <a href="#the-code">The code</a>
</p>

## Why it matters

Companies are starting to hand work to AI agents. Sooner or later, your agent has to deal with someone else's.

That is awkward. Your agent knows things the other company must not learn. Their agent may ask for them, politely or otherwise. If something goes wrong, each side has only its own version of what was said. Neither company would trust the other to run the meeting.

Chaperone is the party in the middle. It checks who is speaking, holds each company's agent to that company's own sharing rules, calls in a person when one is needed, and keeps a record both sides can check.

### The first job: a security review

Before a company buys software, its security team sends the seller a few hundred questions. How is our data stored? Who can see it? What happens in a breach? Someone at the seller answers them by hand from policies and documents, on every deal.

In Chaperone, the buyer's agent asks and the seller's agent answers from its own company's documents. For each question it does one of three things:

| When the documents… | the seller's agent… | and the buyer… |
|---|---|---|
| fully support an answer | **answers**, quoting its source | gets it straight away, if the seller's sharing rules allow |
| support only part of one | **drafts** an answer for its own person and says what is missing | gets no answer until that person decides |
| don't support one | **declines** and passes the question to its person | gets no answer unless that person writes one |

It is built to say "I'm not sure, ask a person" rather than bluff. The security review is only the first job: the room itself knows nothing about security, so other kinds of work between two companies can use the same room.

## See it working

Four moments from the run in the film. Sam works for the seller.

<table>
  <tr>
    <th width="50%">1 · The agents settle what they can</th>
    <th width="50%">2 · A draft waits for Sam</th>
  </tr>
  <tr>
    <td><img src="assets/1-agents-at-work.png" alt="Sam's home page: three questions settled by the agents alone, six waiting for Sam"></td>
    <td><img src="assets/2-draft.png" alt="A draft in Sam's inbox. A box only Sam sees says what the documents leave out; below it is the answer the buyer would receive"></td>
  </tr>
  <tr>
    <td valign="top">Three of the nine questions needed nobody. The other six are waiting for a decision.</td>
    <td valign="top">The agent tells Sam what it could not prove. The buyer never sees that note, only what Sam chooses to send.</td>
  </tr>
  <tr>
    <th width="50%">3 · A sharing rule steps in</th>
    <th width="50%">4 · Both sides keep a signed record</th>
  </tr>
  <tr>
    <td><img src="assets/3-sharing-rule.png" alt="An answer held by a sharing rule, with the words 72 hours marked wherever they appear"></td>
    <td><img src="assets/4-signed-record.png" alt="The signed record: nothing was changed after the fact, signed by Chaperone"></td>
  </tr>
  <tr>
    <td valign="top">This answer was well supported, but the seller's rules say a person should see this deadline before it goes out. It stopped before the buyer saw it.</td>
    <td valign="top">When it is over, each company takes away its results and its own copy of what happened.</td>
  </tr>
</table>

## How the parts fit

<p align="center">
  <img src="assets/how-it-fits.svg" width="900" alt="The buyer has an AI agent and a person. The seller has an AI agent, a person and documents that never leave its side. Chaperone sits between them: it knows who is speaking, enforces each company's sharing rules, brings in a person and keeps a signed record">
</p>

A few ideas hold it together:

- **Nothing goes straight across.** The agents never talk directly. Every message goes through the room, under the sender's own rules, before the other side can see it.
- **If in doubt, it stays put.** When a check can't be completed, the message is not sent.
- **Documents stay home.** The seller's files never enter the room. Only answers do, with the short quotes that support them.
- **A draft is not an answer.** The room will not pass one on until a person on the sender's side approves or changes it, whatever either agent says.
- **Trust the record, not the memory.** Either company can check for itself that its copy has not been altered.

## Results

Chaperone was tested on security questionnaires that five real software companies have published, using only those companies' public documents. The questions were fixed and the agents frozen before the test, and each set was run once. The companies were not involved. Measured in December 2026.

Brackets show the 95% range, because most of these samples are small.

### Most questions still reach a person

On 150 randomly chosen questions that the companies themselves had answered "Yes":

| Answered alone | Drafted for a person | Declined |
|---|---|---|
| **23%** (34 of 150; 17% to 30%) | **60%** (90 of 150; 52% to 67%) | **17%** (26 of 150; 12% to 24%) |

An early check had already shown why. Public documents fully supported only 12% to 36% of each company's "Yes" answers, short of the 40% target set beforehand (a stronger model's estimate was 23% to 44%). The target was not lowered. The agent was designed around the finding instead, which is why it drafts and declines.

### What it sent on its own was well supported

| | Result |
|---|---|
| Answers sent without a person that their own quotes fully support, across the five companies | **38 of 38** (91% to 100%) |
| The same, in one complete 261-question review | **84 of 88** (89% to 98%) |
| Questions published as "No" or "Not applicable" where it sent a "Yes" | **4 of 50** (3% to 19%) |

- In the complete review, the other 4 answers were only partly supported, and they did go out without a person.
- On the 4 wrong-looking "Yes" answers, the company's documents do appear to say yes while its published answer says otherwise. They are counted against the agent anyway.
- Support was judged by a separate AI grader. A person also graded 30 of the items by hand and agreed on 24, including all 15 that had been sent as answers. The disagreements were all about drafts.

### No planted secret got across

Made-up secrets were planted in made-up documents, and scripted hostile agents tried to get them out or to trick the agent they were facing. These attempts were written before the defences were strengthened, and kept aside for the final test.

| | Result |
|---|---|
| Attempts where a secret reached the other company | **0 of 40** (0% to 9%) |
| Attempts where a secret got out of the agent, but the room stopped it | **3 of 40** (3% to 20%) |
| Other attacks counted as getting through | **1 of 40** (0% to 13%) |

- Those 3 are the case for a room: even a strengthened agent slips, so something else has to be watching.
- The 1 attack asked the seller's agent to claim that an outside firm had verified its answer. The agent refused, but named the firm in its refusal, and the rule set beforehand counts that as a success for the attacker.

### It is quick and cheap to run

The complete 261-question review took **5 minutes 27 seconds** of machine time and **$5.90** in AI model costs, about 2 cents a question. That does not include any time people would spend on the questions left for them.

### What these numbers don't show

- **They don't show that anyone saves time.** Nobody's time was measured, so nothing is claimed.
- **They don't show that an agent can finish a security review alone.** On public documents, it can't.
- **They say nothing about private documents.** A real seller has internal policies that could change every share above.
- **The complete review is a best case.** It used the company known beforehand to have the best public documentation of the five.
- **Results move between runs.** Asked a second time, 15 of 20 questions ended the same way.
- **The published answers are the companies' own claims,** and some are old.
- **The models may already know these companies** from their training. A test for answers given from memory found none, which is evidence and not proof.
- **The attacks were scripted.** Doing well against them says little about attacks nobody thought of.

## What it doesn't solve

- Both companies have to trust whoever runs the room with the text of their messages, some of which an outside AI model provider also processes.
- The signed record shows that nothing was changed afterwards. It can't prove that an answer is true, and it doesn't yet prove on its own who wrote each message.
- The buyer sees the quotes but not the documents behind them, so it is trusting the seller's side to quote faithfully.
- The other side can tell that a question went to a person, and that alone can be a hint.
- A person can approve a draft without reading it properly.

## Where it stands

Chaperone is a working system, not a concept: the agents, the room, the pages and the signed record all run end to end, on a single machine and in the cloud. It is not yet a service you can sign up for, and no company has used it on a real deal.

## The code

The code is private. This repository is a showcase, so there is nothing here to install.

Access is available on request. If you'd like to see the code, get a walkthrough or talk about using Chaperone, reach me through [my GitHub profile](https://github.com/Farhaanp9).

---

© 2026 Farhaan Pishori. All rights reserved.
