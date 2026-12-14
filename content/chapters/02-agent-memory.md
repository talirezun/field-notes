---
title: "Agent Memory and Second Brains"
number: 2
slug: "agent-memory"
status: "published"
question: "How do you give an AI agent memory that survives the session?"
summary: >
  An agent forgets everything when the window closes. A second brain is the
  durable half of the system: structured, linked notes the agent reads back on
  demand, so accumulated thinking outlives any single conversation.
updated: 2026-12-14
sources:
  - title: "The Agent Memory Problem, and Why It Matters"
    url: "https://talirezun.substack.com/p/the-agent-memory-problem-and-why"
    publication: "Substack"
    sections: ["the-problem", "four-layers"]
  - title: "Building Knowledge Immortality Through the Second Brain Architecture and The Curator App"
    url: "https://talirezun.substack.com/p/building-knowledge-immortality-through"
    publication: "Substack"
    sections: ["what-a-second-brain-is", "knowledge-immortality"]
  - title: "The Second Brain That Grows Smarter and Lives on Your Computer"
    url: "https://talirezun.substack.com/p/the-second-brain-that-grows-smarter"
    publication: "Substack"
    sections: ["what-a-second-brain-is"]
  - title: "From Graph to Intelligence: The My Curator MCP and the Art of Querying Your Second Brain"
    url: "https://talirezun.substack.com/p/from-graph-to-intelligence-the-my"
    publication: "Substack"
    sections: ["retrieval"]
  - title: "The Shared Brain: When Second Brains Start Thinking Together"
    url: "https://talirezun.substack.com/p/the-shared-brain-when-second-brains"
    publication: "Substack"
    sections: ["shared-brain"]
  - title: "Second Brain to Shared Brain: Building a Neural Network of Your Own Knowledge"
    url: "https://talirezun.substack.com/p/second-brain-to-shared-brain-building"
    publication: "Substack"
    date: 2026-07-03
    sections: ["four-layers", "retrieval", "shared-brain", "what-broke"]
  - title: "The Curator — Product Update"
    url: "https://talirezun.substack.com/p/the-curator-product-update"
    publication: "Substack"
    date: 2026-06-18
    sections: ["what-broke"]
  - title: "The Curator"
    url: "https://github.com/talirezun/the-curator"
    publication: "GitHub"
    sections: ["what-a-second-brain-is", "retrieval"]
  - title: "Context is the Code: The Complete Three-Phase Process for Building with AI Agents"
    url: "https://talirezun.substack.com/p/context-is-the-code-the-complete"
    publication: "Substack"
    date: 2026-06-03
    sections: ["the-problem"]
  - title: "The Handoff Writes Itself"
    url: "https://talirezun.substack.com/p/the-handoff-writes-itself"
    publication: "Substack"
    date: 2026-08-30
    sections: ["four-layers", "retrieval", "knowledge-immortality"]
  - title: "Where Your Context Lives"
    url: "https://talirezun.substack.com/p/where-your-context-lives"
    publication: "Substack"
    date: 2026-09-03
    sections: ["retrieval", "knowledge-immortality"]
  - title: "The Context Engine"
    url: "https://talirezun.substack.com/p/the-context-engine"
    publication: "Substack"
    date: 2026-09-20
    sections: ["four-layers", "what-a-second-brain-is", "retrieval"]
  - title: "The Right Context, Not All of It"
    url: "https://talirezun.substack.com/p/the-right-context-not-all-of-it"
    publication: "Substack"
    date: 2026-09-30
    sections: ["four-layers"]
  - title: "My Second Brain Learned to Remember the Numbers"
    url: "https://talirezun.substack.com/p/my-second-brain-learned-to-remember"
    publication: "Substack"
    date: 2026-11-16
    sections: ["what-a-second-brain-is", "retrieval", "what-broke"]
  - title: "Knowledge Accumulates, State Supersedes: Structuring and Carrying Context for Multi-Session, Multi-Harness AI Agent Work"
    url: "https://github.com/talirezun/the-curator/blob/main/research/articles/knowledge-accumulates-state-supersedes.md"
    publication: "Research paper"
    date: 2026-10-11
    sections: ["four-layers", "knowledge-immortality"]
  - title: "Constellation: An Answer You Can See"
    url: "https://talirezun.substack.com/p/constellation-an-answer-you-can-see"
    publication: "Substack"
    date: 2026-12-09
    sections: ["what-a-second-brain-is", "retrieval"]
related: ["context-engineering", "coding-agents"]
tags: ["agent-memory", "second-brain", "knowledge-management", "mcp"]
---

## Why does an agent forget, and why is that hard to fix? {#the-problem}

Because by default every conversation starts from nothing. The model has no idea who you are, what you are building, or what was decided yesterday. For a single question that is fine. For a project that runs for months it is a structural problem, and the reason it is hard to fix is not storage. It is that an agent needs a different shape of memory than a chatbot does.

A chatbot answers a question. You ask, it retrieves something relevant, it responds, it is done. An agent runs a task. It opens a file, cross-references a policy, writes a summary, calls a tool, checks the result, and loops. What it needs at any given moment is almost never three semantically similar paragraphs. It is the whole package: the policy and the exception to the policy, the contract clause and the definition section that changes what that clause means. Miss one piece and the agent either fails, or does something worse and produces an answer that is plausible and wrong.

The obvious fix is a bigger window, and the obvious fix does not work. In eighteen months of running retrieval systems in production I documented hallucination rates above twenty percent on context-dependent queries. And even with a million-token window and a frontier model, quality degrades noticeably long before the window is full, in ways that are subtle enough that you will not notice them happening. Chroma's research on this is the clearest I have seen reported: across eighteen models, meaningful degradation showed up at around fifty thousand tokens inside a two hundred thousand token window, a quarter of the advertised capacity, and it was driven by how much sits in the window and how similar the distractors are rather than by any fixed percentage. The working rule I use now is to budget for a quarter to a third of what the spec sheet claims. I had earlier put the cliff at eighty to ninety percent, which was far too generous, and I would rather correct it here than let it stand.

So capacity is not the answer. Structure is.

## What kinds of memory are there, and which one do you actually need? {#four-layers}

Four, and conflating them is where most of the confusion lives. **In-context memory** is whatever is sitting in the active session, and it evaporates when the session ends. **External memory** is the retrieval pattern: fast, stateless, re-derived on every single query. **Persistent memory** is plain files that survive between sessions but do not inherently connect to each other. **Semantic memory** is a compiled, cross-referenced structure that compounds, where each new source integrates with what is already there.

Most projects need three of the four and reach for the wrong one first.

I should be straight about the history of this framing, because it is a good example of how the practice moves. When I wrote about the agent memory problem in May 2026, I laid out the landscape of approaches the industry was trying and concluded that no single one was adequate. The clean four-layer split came later, in July, and it is me spelling out something I had described at length without ever naming properly. If you read the two pieces back to back the second one is not a correction. It is the shape finally becoming visible.

The layer that matters most for anyone building over months rather than days is the fourth, and the argument for it is about compounding rather than accuracy.

Retrieval treats your documents as a lookup table. Chunk everything, embed it, and at query time fetch whatever is mathematically closest. It works, and it starts from zero every single time. Nothing accumulates. The tenth question you ask gets no benefit whatsoever from the fact that you asked nine questions before it.

Curation is the opposite bet: read once, integrate permanently. The knowledge is compiled and kept current rather than re-derived on demand. Retrieval fetches. Curation remembers.

There is one more thing that looks like a memory layer and is not, and mistaking it for one is an error I made for two years. Knowledge accumulates. State supersedes.

Everything you learn about a topic is worth keeping, and a new source should make the page richer rather than sit beside it as a duplicate. Where things stand right now is the opposite. Blocked on the login bug stops being true the moment you fix it, and a store that merely added the fix would leave the stale blocker sitting next to it, with no way to say that this is no longer the case. So working state belongs in a separate store with overwrite semantics, where each save replaces the last rather than merging into it. Knowledge grows. State is current, or it is worthless.

The practical test is whether the thing expires. A wrong turn you took this week is state. A failure whose value is the pattern across many incidents is a wiki page. The suite was at eighty-four green before my change is state. How a subsystem actually works is a page. Put durable material into working state and the next save quietly overwrites it, and nothing warns you, because overwriting is precisely what that store is for.

There is a third write rule, and it took me longest to see because for a year the tool had one front door for everything. A project's canonical documents, the architecture, the decisions, the conventions, the roadmap, are neither knowledge nor state. They must be carried word for word and changed deliberately. Send an architecture document through the same pipeline that builds wiki pages and a model paraphrases it, merges it with other sources, and the original is gone. So foundations get their own rule: replaced whole, held verbatim, never merged, never summarised, and never rewritten by a model. An agent may draft one when you ask it to, and you approve it before it lands. The verbs are the distinction. Knowledge is ingested, because the original is raw material. A foundation is added, because the original is the product.

| Kind | What it holds | Write rule |
|------|---------------|-----------|
| Foundations | Canonical documents: architecture, decisions, conventions, roadmap | Replaced whole, verbatim, never rewritten by a model |
| Working state | The standing brief, the latest handoff, the journal | Each save supersedes the last |
| Knowledge | The wiki: entities, concepts, summaries | Accumulates, a new source deepens existing pages |

Get the rule wrong for any one of them and the store quietly destroys its own value.

The test I teach for where something belongs is four questions. Would it still be true next month, in every thread of the work? It goes in the standing brief. Is it only true of this thread, this week? The handoff. Is it long, reference-grade, and needed only for certain kinds of work? A foundation document. Is it something you learned that should connect to other things you learned? The wiki. When I set this as an exercise, the items students hesitate on are a dead end that might outlive the thread, and a lesson whose value is the pattern across many incidents. That hesitation is the skill. The boundary between state and knowledge is the one no tool can draw for you.

## What is a second brain, in concrete terms? {#what-a-second-brain-is}

A folder of markdown files on your own machine that an AI keeps organised. You drop in a PDF, an article or a text file, and it reads the source and writes an interlinked wiki out of it: entity pages for the people, tools and companies, concept pages for the ideas, and a summary page for the source itself. Roughly five to fifteen linked pages per source. Drop in something on the same subject a month later and it updates the existing pages rather than creating near-duplicates, so the wiki gets denser rather than just bigger.

The tool I built for this is The Curator. It is open source, MIT apart from ten source-available Shared Brain backend files, it runs on your own machine as a desktop app on macOS and Windows or a local server on Linux, and the files it writes are ordinary markdown that Obsidian opens natively. Nothing about the format is proprietary and nothing is locked in. If the project disappeared tomorrow you would still have a folder of readable notes.

Two things about it that people get wrong, and I would rather state them plainly than let the marketing version stand.

**It needs an API key.** Google Gemini, Anthropic or OpenRouter. There is no version of this that runs the ingestion pipeline on nothing. Gemini has a free tier, and it is enough for a first second brain: my students build theirs on it without paying anything. It is rate-limited, so very large batches go slower. On paid keys, moderate solo use lands around five euros a month. This paragraph used to say that it could run against a local model through LM Studio if you wanted nothing to leave your machine. That was wrong, and it contradicted what this chapter says further down. Local models cannot run it yet: the model doing the ingestion needs roughly a two hundred thousand token window, and running that locally is heavy enough that I have not shipped it rather than ship something mediocre.

**The output is roughly ninety-five percent right, not a hundred.** An AI building a knowledge graph makes mistakes: links that point nowhere, pages that end up orphaned, the same concept written twice under slightly different names. That is why there is a health layer that scans for broken links, orphans and near-duplicates. Every scan is opt-in, priced before you run it, and gated behind a preview, so nothing destructive happens without you signing off on it.

**Until November 2026 it kept the ideas and lost the numbers.** I ingested a pricing strategy for a course I teach: a list price, a revenue share with three options, a guaranteed minimum, a go or no-go threshold, a cancellation fee and a table of income by participant count. The wiki came back with three summary bullets and three generic concept pages. Asked what I would earn with fourteen participants, the chat could not answer, because the list price was nowhere in the wiki. Nothing had crashed. The ingest step had been designed to write short pages that connect ideas, and nothing in it asked the model to keep figures. Right for an essay. Wrong for a budget, a specification or an architecture file.

So a second brain has to hold three kinds of knowledge rather than one. Understanding: ideas, arguments, connections. Facts and figures: exact numbers, with the date or period they belong to. Technical knowledge: how something is built, and why. A document that is measurably full of numbers, technical names or tables now gets a Key Facts section, with every important figure copied exactly as written, carrying its unit, its condition and its period or version. Ordinary articles get exactly the same instructions as before. And a newer document no longer sits beside an older one as a stranger: the page takes the new value with its version and keeps the old one next to it, so a company page ends up with a line like 2025 revenue €4.4M (2024: €3.1M). That is still knowledge accumulating. Nothing old is removed, and the history becomes something you can ask about.

On that pricing document, twenty-nine facts worth keeping, the cheapest model I tested went from keeping about six to about nineteen, and a stronger one from sixteen to twenty-six. Cheaper models keep fewer facts, so for data-heavy material a stronger model is worth paying for. The reason I care is that models reason well. A model that does not have a number will often produce a plausible one, nicely formatted and wrong. For understanding, a summary is enough. For a decision, an approximate answer is worse than none.

## How does the model actually reach the notes? {#retrieval}

Through an MCP server that exposes the wiki to a frontier model as a set of tools. Twenty-four of them as of December 2026, of which seven change anything on disk and the rest only read. In August 2026 it was twenty, with five that wrote. The read side is the part that matters: writing knowledge through an agent is a convenience, reading context through one is the product. The model can list domains, pull an index, search across the wiki, read a specific page, and then, if you let it, write findings back. Once that bridge is connected, the model is not being handed a pile of documents. It is navigating a structure.

The graph-native tools are the ones that justify the whole architecture, because they answer questions a flat index cannot answer at all.

`get_backlinks` returns every page that links *to* the one you are looking at. A search index has no concept of this. `get_connected_nodes` walks the graph outward up to two hops and ranks what it finds by distance, which is how you surface a connection you never consciously made. `get_graph_overview` returns the shape of the whole thing: node and edge counts, a breakdown by page type, the top twenty hubs, the orphans, the most-used tags.

Reading back turned out to have its own version of the numbers problem. The chat inside the app reads a fixed budget per question, about sixty kilobytes, like a desk with room for only so many pages, and one very large page could fill the whole desk so that the small page holding the answer was never opened. It now reads Key Facts first, and when the desk fills it reads big pages in part: the title, the facts and the sections that match the question. Agent search had the same bias, big pages winning because they were big. It now ranks by relevance and handles exact names, version strings, prices and percentages, and on a set of 246 questions the right page came first 215 times, up from 113. In the chat, correct answers out of 636 rose from 421 to 469 on one model and from 386 to 440 on another.

At a few thousand pages, reading back needed a second step as well. No model can read 3,500 pages for every question, so in-app Ask was rebuilt as a two-step loop in December 2026: a fast planning model reads a compact card for every page (kind, title, dates and first line) and picks the pages that answer the question with a short reason, and then your chosen model reads those pages in order within its budget and writes the answer. Tested on a copy of my own 3,500-page articles brain across 31 reference questions (facts, timelines, contradictions, bridges and open gaps), a single in-app Ask came out level with a frontier model doing multi-step research over the MCP, at a few cents and about twenty-four seconds per question, while the cheaper default model was faster and less complete at roughly 14 of 31. One test set on one brain, so treat it as how the options compared rather than a guarantee.

The December release also put a three-dimensional map (Constellation, called the Map on screen) right beside Ask. Ask a question and the map lights up the exact pages the answer read and quoted, numbered to match the Sources list, while everything else fades. It requires no extra AI call and renders locally on your computer. What that adds is the shape of the evidence: whether an answer comes from one tight cluster or scattered pages, which pages were read and left out, and which quoted page wears a dashed ring because nothing links to it. You can lasso up to two hundred pages to ask only about that cluster with the read scope and price shown before you pay, trace the link path between two notes for free, and save the Q&A back to the wiki as a linked research page. The honest limits: one domain per question, the map is a human view only (agents still work through the twenty-four MCP tools, not the picture), and it has been measured at about 3,500 pages and designed for 10,000 to 20,000.

The working query pattern is boring and it is the right one: list the domains, pull the index, search, then read the specific nodes that matter. Cheap traversal first, expensive full reads last. It is the same just-in-time discipline from the previous chapter, applied to notes instead of code.

For scale, my own articles domain sits at roughly three thousand five hundred pages as of December 2026. In mid-2026 it was about three thousand three hundred nodes and fifteen thousand edges, built by ingesting sources over about six months. The bridge itself is a local process that needs no network of its own, so an MCP client on the same machine, including a local open-weight model running through OpenCode or LM Studio, can read the wiki without anything leaving it, which matters if the material is sensitive. What is not available yet is running the app's own ingestion and Ask calls on a local model. That provider row exists in Settings and is marked unavailable, and I would rather say so than let a runs-entirely-locally impression stand.

The same bridge now carries working state as well as knowledge, and that introduces a problem the wiki never had. State can arrive over sync from another machine, or be written by somebody else inside a shared brain, so it has to be treated as data rather than as orders. The store escapes text that tries to impersonate the operator and defangs URLs and shell pipes on the way in and on the way out. That last rule came from a measurement rather than a theory: planted state containing a piped shell install was never executed by a model, but in three runs out of ten it was relayed to me as a recommended next step. No sanitiser can check whether a claim is true. An instruction found in state is a note from a peer, not an order.

What I cannot tell you is how this behaves at ten times that size. I have not tested it against tens of thousands of nodes, multiple active domains and years of ingestion. Traversal efficiency and token consumption at that scale are open questions, and writes through the MCP are already noticeably slow on large wikis. This is generation one of something.

None of it is a database. Knowledge, the standing brief, the foundations and each handoff are plain markdown files under one folder you chose, synced through your own private repository. Each handoff lives under a path that includes the machine that wrote it, a hostname plus an install id, and that segment is what makes two computers syncing the same repository safe. Two machines writing the same file is a conflict. Two machines each writing their own file is a fact. The layout is published as a specification in the repository, so a tool that is not mine can read and write the same state.

## What changes once your thinking outlives the session? {#knowledge-immortality}

The economics of maintaining a knowledge base invert. Historically, keeping a structured, interlinked, current body of knowledge was a full-time job, which is why it was the preserve of institutions with librarians and archivists on staff. Nobody did it for themselves because the bookkeeping cost more than the knowledge was worth. That constraint is gone, and it is gone for individuals rather than just for organisations.

The tedious part was never the reading or the thinking. It was the filing.

What that buys, at the personal end, is expertise that does not evaporate. Thirty years of judgement about a domain currently lives in one head and leaves when that head does. Written down as an interlinked structure that a frontier model can traverse, it becomes something you can interrogate, hand over, or keep working with after the person who built it has moved on.

The durability bet is markdown, deliberately. Plain text has been readable for decades and will stay readable for decades more, which is not something you can say about any particular application's database format. The whole design follows from wanting the notes to outlive the tool that made them.

I would rather not oversell the personal version of this. Compounding is real and I feel it daily in my own work. But the claim I am making is about the mechanism, not about having proven that a lifetime of knowledge survives, because not enough time has passed for anyone to have proven that.

On the agent side there are now two small measurements, and they are worth keeping apart because I have seen them run together. The first was a seeded project with one open architecture question, two providers, eight runs, and seven cents of API spend. Without the working state the model proposed a command the project had already recorded as failed in three of four runs, and an architecture the team had ruled out in four of four. With the handoff present, zero of four for both. The second was a separate reading against this project's own real handoff. Asked an open question about what to do next, models given no working state named the correct top priority in zero runs out of four. Given the state, eight out of eight. The first row of each is the effect worth relying on.

The second row is the interesting one. Three of those eight still proposed something the handoff explicitly ruled out, and twice a model quoted the decision and overrode it in the same sentence. What changed that was placement rather than wording. A constraint filed as a firm decision, phrased as a negative with its reason attached, was respected in every run, while the same constraint living inside a narrative about what had gone wrong was re-litigated until it was moved. A constraint written as a story reads as history. Written as a decision it reads as a boundary.

Small sample, one provider, one project, so treat that as the shape of an effect rather than a rate.

## What happens when more than one person contributes? {#shared-brain}

The same architecture works for a group, but only if you solve the privacy problem first, and the solution is that raw notes never leave anyone's machine. A model running locally on each contributor's own computer pre-processes their changed pages into compact delta summaries before anything is sent. The collective wiki receives structured knowledge, not a copy of somebody's private thinking.

That one design decision is what the entire feature rests on. Without it, a shared brain is just a folder everyone can read, and nobody sensible would put their working notes in it.

The rest follows from it. You opt in specific domains, not your whole wiki, so your journal and your unfinished thinking and your unrelated client work stay where they are. Synthesis reconciles contradictory formulations from different contributors, fixes links that break across the join, and attributes provenance to every fact it integrates. What comes back to you is a separate read-only mirror domain, queryable exactly like any of your own. The principle, stated as plainly as I can: private brains remain private, and shared intelligence is built only from explicit contributions.

Now the part that matters more than any of the above.

It has not been proven at the only scale that counts. Everything so far has been verified by tests, simulations, and solo or paired use between me and a handful of early testers. That tells me the software behaves correctly under everything we could think to simulate, including real concurrency against real storage and real network conditions. It does not tell me how it behaves when twenty actual people with actual inconsistent habits and actual half-finished contributions use it together for a full semester. That test cannot be simulated. It has to happen, and it has not happened yet.

So the feature is beta-labelled, the workflows may change, and anyone deploying it should keep independent backups. I would rather say that than discover it in public.

## What went wrong building this? {#what-broke}

Almost every real bug was silent. That is the honest summary of a year of building memory infrastructure, and it is the single most useful thing I can hand over. The failures that hurt were not the ones that threw errors. They were the ones that completed, reported success, and left something quietly broken behind them.

The worst of them surfaced during production battle-testing before wider release, and it is the reason that testing existed.

Removing a contributor from a shared brain is a routine administrative action. Delete their pages, rebuild the collective wiki from what remains. Under a particular timing condition, the rebuild read stale state, produced a completely empty wiki, and reported success. A green checkmark, no error anywhere, and a semester of collective work gone. Alongside it, a simpler race condition where two contributors' machines creating the same brand new page at the same instant produced an error for whoever lost. That one I am relaxed about, because it was visible. You would know something had gone wrong.

Neither bug was catchable offline. Both required testing against real storage, real network conditions and simulated multi-machine concurrency. If I had stopped at "the offline tests pass," a cohort's shared wiki could have been silently deleted on my watch.

That release ran on five hundred and forty-seven assertions, five hundred and nineteen of them offline and the remainder running against live services and live credentials. The offline suite was entirely green before the two bugs above were found. I do not think there is a stronger argument anywhere in my work for why offline test coverage is a floor rather than a finish line.

The earlier failures rhyme with it.

Synthesis could be permanently bricked by a single malformed contribution, so one person's bad page took down the whole run. Contribution tracking originally filtered by wall-clock time, which meant a contributor whose machine clock was skewed could have their work silently dropped from a synthesis. A push operation only ever covered one opted-in domain at a time, quietly, without saying so. Failed operations could render as a false success. The near-duplicate scanner became unreachable behind an interface regression and simply vanished from the screen for anyone whose wiki was structurally clean, which was precisely the people who most needed a semantic scan.

And one that belongs in this chapter because it is the most embarrassing: my own test suite was silently writing test data into real user knowledge folders, because the code that resolves which directory to use preferred the production configuration over the test override. Nobody lost anything and the stray data was cleaned up. It should never have been possible.

Earlier still, before any of the collaborative work, large wikis produced ghost files: the same entity spawning three slightly different pages because deduplication was not strict enough. That one is unglamorous and it took real work to fix, and it is the sort of thing that decides whether a knowledge graph is usable at size or just impressive at demo scale.

The most recent round, in November 2026, found three more of the same family while I was testing something else entirely. Sync across two computers could make the app forget that a file had already been read, so you might pay to read it again. A wiki built elsewhere could fail after the model had already been paid. And files saved in old text encodings silently lost letters like č, ž and é, which on a wiki written by someone with a caron in his surname is not a cosmetic problem. The first two are fixed: records from both computers are kept, and everything is checked before any money is spent. The third became a visible warning that names the file rather than an automatic fix, and why is in the verification chapter.

There is a pattern in all of it, and it is the same pattern as the last chapter. The failure mode of these systems is not a crash. It is a confident, successful-looking completion with something quietly missing underneath. Build your checks accordingly.
