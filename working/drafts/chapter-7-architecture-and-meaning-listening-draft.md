# Chapter 7: architecture, memory and continuity across agents

Status: applied and deployed on 14 September 2026 in book commit `7dc6d1a3443761a83f553cf02a2e712923c523e4`. The proposed text below is retained as the editorial record; draft-time hold notes are historical.

Based on published book commit `98024900c9adef75a5ce207253f4671f7cfa5f31`.

Placement: replace the Chapter 7 body beneath **Peopling the Machine: Reading the Room**, ending before Chapter 8. Retain the chapter title. The five subheadings below replace the published chapter's seven.

## Proposed replacement

While preparing this book in June, I asked the agent to organise the material. It moved the main manuscript into the folder for working documents. From its account, the repository had been tidied. From mine, the book had disappeared into the supporting material.

I explained that this file was the main book and belonged at the top level. The rest needed organising by what it was and whether it had been processed. The agent restored the manuscript and sorted the supporting folders. It could move files, but had misunderstood what those files meant to me.

Three months later, the system has continued to change. I am still using WhatsApp, and now working through Hermes, Codex and Claude, with models including Astra and Opus. That makes continuity across them part of the problem. I want the next agent to have the relevant understanding of the work, even when it was developed somewhere else.

An agent brings together a model, its current conversation, tools it can use and information it can retrieve. A model such as Astra or Opus does the reasoning for a particular interaction. The surrounding system determines what history it receives and what it can do. Changing models does not, by itself, transfer an understanding of my projects.

By September, the source archive held roughly ninety-four thousand WhatsApp messages, and the active memory contained more than a hundred and fifty thousand derived records. Those are different things. One preserves communications; the other contains interpretations drawn from source material and interactions. The architecture needs to connect them while keeping the distinction clear.

### Keep the source and the memory separate

The source archive is called Correspondence. It keeps messages and email with information about who said what, when and in which conversation. It also resolves different identifiers that may belong to the same person. That matters when someone appears under a phone number in one place and another identifier elsewhere. Without that connection, the system can treat one person as several unrelated people.

Hindsight provides the interpreted memory. It extracts and brings together material that may be useful later: things about people, projects, decisions and relationships. Selected communications feed into it from the archive. The old curated facts remain an audit reference; they are no longer the whole account of the active memory.

The two parts answer different questions. Memory helps with what the system knows about the book. Correspondence helps establish what I actually said about it. If a remembered claim is doubtful, we need the source to check whether the interpretation was fair.

For the manuscript mistake, the useful correction would identify the main book and explain where it belongs. A note that merely says I was unhappy would miss the distinction. Equally, the agent should not turn its own explanation of the mistake into something I supposedly said.

That is why attribution belongs in the structure of the record. A statement from me, a suggestion from another person and an inference made by an agent have different standing. Combining them into a smooth account is useful only if we can still find out which is which.

### Build the context for this request

Stored memory becomes useful when the relevant part reaches the next interaction. Hermes has memory recall built into its operation. Codex reaches memory and source correspondence through its own tools. These are different routes into context, and neither requires every previous conversation to be pasted into the current one.

Consider a later request to organise the book's working material. The useful context would include which file is the manuscript, how the supporting material is arranged and the correction to the earlier attempt. A search result containing the word *book* would not be enough. An abandoned plan could match the request closely while giving the wrong direction.

The system needs to consider what a retrieved statement refers to, when it applied and whether something later changed it. Then it has to read the current request. A history with me should help it understand what I am asking now, including when I am changing my mind.

The questions about people still apply. How does this person operate? How do they see the agent? What do they expect it to know? That last question is the nested doll from earlier in the book. If I ask for the file, I may think we both know which one I mean. A useful model of me includes that expectation, so the agent can recognise when the shared understanding is missing.

It also affects the explanation. Someone who helped make a decision may only need the result. Someone joining later may need the reasons and the alternatives that were ruled out. Understanding the listener helps the agent find a way into the idea. It should also help it explain a disagreement, rather than encourage it to agree with everything the person says.

### Carry the work between agents

Once several agents are involved, there is another handover to manage. Hermes can be part of a WhatsApp conversation while Codex or Claude works on a repository. They may have different tools, different current tasks and different pieces of the history.

I now have a service for sharing selected engineering knowledge between them. A checked account of a repository decision or a fix can be delivered into the relevant agents' memory banks, with its source and attribution. The service records whether each delivery completed. That makes the transfer inspectable instead of leaving me to assume that telling one agent has informed all the others.

The selection matters. A useful technical finding can travel without copying the whole conversation in which it arose. The receiving agent needs to know what was established, what supports it and where it applies. Personal conversations do not become general engineering knowledge simply because a coding agent could find them useful.

There is a subtle trap here. If several agents repeat the same shared claim, they have not independently confirmed it. They may all be relying on one mistaken account. Keeping the original source attached helps us recognise that dependence and avoid mistaking repetition for corroboration.

This is another version of the coordination problem in a team. Giving several capable participants the same goal does not give them the same context. Shared memory can reduce the work of bringing them up to speed, while leaving each agent responsible for checking what matters to its task.

What I want to carry across is the understanding of the work: why a decision was made, what has already been tried, what changed and what remains uncertain. The model can change while that account remains available. Whether the next agent actually uses it well is a further question.

### Give corrections somewhere to take effect

The manuscript incident shows a repair: I explained the distinction and the agent restored the file. To show that the correction carried forward, we would need to see a later attempt use it. An apology and a stored note are intermediate steps.

If the mistake happens again, there are several places to look. Was the correction retained? Was it attached to the right project? Did it reach the agent doing the next task? Did that agent retrieve it, understand it and still take the wrong action? Each answer points to a different problem.

The sharing service also has to deal with change. A corrected record is a new revision. A recipient's old copy is retired after the replacement has arrived and been processed. If delivery fails, that failure remains visible. Otherwise, a correction could appear complete while one of the agents kept working from the old account.

This changes what learning can mean at the level of the whole system. Repairing a project record can improve the context supplied to a later model call without retraining the model itself. The improvement still needs to show up in behaviour.

During these audiobook revisions, I asked for changes to stay in draft while I continued listening. An agent could correctly remember how to deploy the book and still be wrong to do it then. Knowledge about how to perform an action does not supply permission to take it. The current task and the person's instructions remain part of the context the agent must work within.

### Read the room the information is entering

Carrying understanding between people has the same appeal as carrying it between agents. Different participants hold different parts of a project: a decision made in one conversation, the reason for it in another, a constraint known to the person doing the work. An agent with access to the relevant records can help assemble those pieces into an account people can check.

The comparison that came to me in an interview was Maps. A driver sees a small part of the road network. A navigation service combines information from beyond that view to help them choose a route. For a team, the useful possibility is an account of the work that draws on more than any one participant's immediate conversation.

Conversations are less tidy than roads. People disagree about what happened and what matters. Some decisions are never recorded. Some information belongs to a private relationship. The assembled picture needs to retain those gaps and disagreements.

Access therefore matters in both the source archive and the memory derived from it. A private statement does not become suitable for a group just because it has been rewritten as a summary. The system uses rules about identity and conversation scope; those rules need to remain effective as information moves through extraction, retrieval and sharing.

For example, a team might be allowed to read a project decision without being allowed to read a private conversation about someone's reasons for supporting it. Remembering both does not make both appropriate to include in a reply. The room the information is entering matters as much as the room it came from.

Participation itself needs judgement. An agent in a group can create more coordination work by answering every message. Sometimes the useful contribution is a missing decision or an explanation of a constraint. Sometimes it is silence.

The agent also needs a continuing account of its own role: what work it is doing and what people can expect from it. That is the practical connection I see with the self-narrative discussed earlier. Different models can participate in that continuity through the history and role they are given. This does not establish that the system feels care, but it gives people something more dependable to work with and correct.

The manuscript mistake began with a distinction that was obvious to me and absent from the agent's understanding. The architecture now has to carry such distinctions across conversations, tasks and agents. Its value is in making them available where they matter, with enough of their history intact that we can still question them.

## Editorial notes, outside the book text

- **September revision:** the June example remains historical. The current architecture now distinguishes Correspondence, Hindsight, agent-specific access routes and selected engineering distribution. The former source → accepted facts → Obsidian pages → QMD diagram has been replaced; the draft no longer presents that June stack as the current universal request path.
- **Sources and fresh statistics:** see the [14 September evidence note](../ch7-evidence/september-2026-update-notes.md) and [aggregate snapshot](../ch7-evidence/snapshot-2026-09-14.json). Only two rounded quantities enter the narrated prose. Exact counts, dates, filters and limitations are kept outside it. The current totals are not used to recalculate June's response percentages or to claim a measured improvement in understanding.
- **Apps, agents and models:** Stefan explicitly confirmed continued WhatsApp use and current Hermes, Astra and Opus use in this task. Live Hermes configuration uses `gpt-5.6-sol`; this draft does not say that Hermes defaults to Astra or Opus. No cross-app usage or model-quality ranking has been inferred from the Hermes session database.
- **Current verification:** the Correspondence reader, privacy module, Codex source helper, engineering distributor and Hermes memory-scoping patch were checked against deployed file hashes. Gateway and both sync timers were active. Live delivery status showed completed copies in all three agent banks. This establishes the inspected configuration and delivery state, not a complete security audit or proof that every recipient later recalled a record correctly.
- **Source boundaries:** the initial misfiling and repair are recorded in [the repository correction](https://github.com/Dixie-Flatl1ne/peopling-book/commit/1e5989cf401f1cc3c7af163a0d95b5b4d076859f). The later request and file/access examples are explanatory hypotheticals. They do not claim that the manuscript correction was automatically extracted, distributed or permanently learned. The audiobook hold is Stefan's actual instruction in this task, paraphrased without inventing a downstream failure.
- **Voice and argument:** the Maps analogy is grounded in Stefan's named 11:55 turn in [the trust and leadership interview](../transcripts/exploring-trust-and-leadership-otter-transcript.txt). The new multi-agent section extends the chapter's coordination argument to the current setup. It preserves the distinction between common evidence and independent corroboration, and between knowledge and authority.
- **Figure held:** the published `images/memory-bank.svg` remains unchanged. The diagram below is a draft explanation of the current relationships. It is outside the proposed book text and must not be included as raw syntax in audiobook input.

### Draft architecture diagram, outside the narration

Arrows show the principal context paths, not every interaction. The sharing service distributes selected engineering records; it does not synchronise every memory bank wholesale. Access rules must remain effective across all paths, including derived memory.

```mermaid
flowchart TD
    source["Messages and email"] --> archive["Correspondence: original record, identity and source"]
    subgraph banks["Hindsight: interpreted memory in separate banks"]
        hm["Hermes: people, projects and selected engineering"]
        cb["Codex engineering memory"]
        ab["Claude engineering memory"]
    end
    archive -->|"Selected, attributed material"| hm
    hm -->|"Automatic scoped recall"| hermes["Hermes"]
    archive -->|"Source reads through authorised tools"| hermes
    archive -->|"Owner source tools"| codex["Codex"]
    hm -->|"Relevant permitted recall through tools"| codex
    request["Current request, role and permissions"] --> hermes
    request --> codex
    request --> claude["Claude"]
    checked["Source-checked engineering finding or correction"] --> sharing["Versioned sharing and delivery tracking"]
    sharing --> cb
    sharing --> ab
    sharing --> hm
    cb --> codex
    ab --> claude
    hermes --> outcome["Response or action using the selected model"]
    codex --> outcome
    claude --> outcome
    outcome --> check["Check the result and retain an attributed correction"]
    check -.->|"When suitable for engineering sharing"| checked
```

The canonical manuscript, generated reading pages, published figure and audiobook remain unchanged. This draft is held alongside the listening drafts for Chapters 1, 2, 5 and 6.
