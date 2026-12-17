---
title: "What I Shipped and What It Cost"
number: 9
slug: "what-i-shipped"
status: "published"
question: "What have you actually built, and what did it take?"
summary: >
  The products I built and run, described in terms of what they do and what
  building them cost me. No architecture diagrams and no capability claims I
  cannot point at a published source for. Just the account.
updated: 2026-12-17
sources:
  - title: "The Curator"
    url: "https://github.com/talirezun/the-curator"
    publication: "GitHub"
    sections: ["the-curator"]
  - title: "Second Brain to Shared Brain: Building a Neural Network of Your Own Knowledge"
    url: "https://talirezun.substack.com/p/second-brain-to-shared-brain-building"
    publication: "Substack"
    date: 2026-07-03
    sections: ["the-curator"]
  - title: "Lumina"
    url: "https://luminawidget.xyz"
    publication: "Product site"
    sections: ["lumina"]
  - title: "Lumina: An AI Agent Your Business Can Stand Behind"
    url: "https://talirezun.substack.com/p/lumina-an-ai-agent-your-business"
    publication: "Substack"
    date: 2026-07-31
    sections: ["lumina", "what-it-cost"]
  - title: "Six Months After I Shipped Lumina"
    url: "https://talirezun.substack.com/p/six-months-after-i-shipped-lumina"
    publication: "Substack"
    date: 2026-07-10
    sections: ["lumina"]
  - title: "I Could Tell You My AI Has Never Lied. I'm Not Going To."
    url: "https://talirezun.substack.com/p/i-could-tell-you-my-ai-has-never"
    publication: "Substack"
    date: 2026-08-06
    sections: ["lumina", "what-i-would-do-differently"]
  - title: "Why I Ditched RAG Pipelines for 1M Token Context Windows"
    url: "https://medium.com/@talirezun/why-i-ditched-rag-pipelines-for-1m-token-context-windows-d5a2982f7cce"
    publication: "Medium"
    sections: ["moj-ai"]
  - title: "How I Built an AI-Powered Vacation MCP Search Tool in 14 Days"
    url: "https://medium.com/@talirezun/how-i-built-an-ai-powered-vacation-mcp-search-tool-in-14-days-and-why-you-should-care-128e09bf6bd0"
    publication: "Medium"
    sections: ["the-smaller-ones"]
  - title: "Conduit"
    url: "https://github.com/talirezun/conduit-agent"
    publication: "GitHub"
    sections: ["the-smaller-ones"]
  - title: "A Year in the Review"
    url: "https://talirezun.substack.com/p/a-year-in-the-review"
    publication: "Substack"
    date: 2026-06-23
    sections: ["the-smaller-ones", "what-it-cost"]
  - title: "From Prototype to Production: Building an AI Widget Platform in 30 Days"
    url: "https://medium.com/@talirezun/from-prototype-to-production-building-an-ai-widget-platform-in-30-days-23c603c91475"
    publication: "Medium"
    sections: ["what-it-cost"]
  - title: "Where Your Context Lives"
    url: "https://talirezun.substack.com/p/where-your-context-lives"
    publication: "Substack"
    date: 2026-09-03
    sections: ["the-curator"]
  - title: "Every Product Needs a Home"
    url: "https://talirezun.substack.com/p/every-product-needs-a-home"
    publication: "Substack"
    date: 2026-09-16
    sections: ["lumina"]
  - title: "The Context Engine"
    url: "https://talirezun.substack.com/p/the-context-engine"
    publication: "Substack"
    date: 2026-09-20
    sections: ["the-curator"]
  - title: "One Founder, Eight Weeks, Four Hundred Agents"
    url: "https://talirezun.substack.com/p/one-founder-eight-weeks-four-hundred"
    publication: "Substack"
    date: 2026-10-21
    sections: ["aria", "what-it-cost"]
  - title: "Stop Playing Postman: Why I Built AgentLink, a Private Line Between AI Agents"
    url: "https://talirezun.substack.com/p/stop-playing-postman-why-i-built"
    publication: "Substack"
    date: 2026-11-15
    sections: ["the-smaller-ones"]
  - title: "My Second Brain Learned to Remember the Numbers"
    url: "https://talirezun.substack.com/p/my-second-brain-learned-to-remember"
    publication: "Substack"
    date: 2026-11-16
    sections: ["the-curator", "what-it-cost"]
  - title: "Constellation: An Answer You Can See"
    url: "https://talirezun.substack.com/p/constellation-an-answer-you-can-see"
    publication: "Substack"
    date: 2026-12-09
    sections: ["the-curator"]
  - title: "First Steps Towards the Software Factory; When AI Agents From Different Labs Learn to Work Together"
    url: "https://talirezun.substack.com/p/first-steps-towards-the-software"
    publication: "Substack"
    date: 2026-12-17
    sections: ["the-curator"]
related: ["building-without-being-a-developer", "agent-memory", "product-websites"]
tags: ["projects", "the-curator", "lumina", "build-log"]
---

## What is The Curator and why did I build it? {#the-curator}

A local, open-source place for context to live, in three layers. Your brain: you drop a PDF, an article or a note into it, and it reads the source and writes an interlinked wiki, entity pages, concept pages and a summary page, that gets richer with every source rather than longer. Your team's brain: the same thing built collectively by a cohort, opt-in, without anyone handing over the rest of their notes. Your agents' brain: working state, where a build currently stands, written by an agent at the end of a session and read at the start of the next one, on whatever model, harness or machine that next session happens to be. Everything stays as plain markdown on your own machine, and an MCP server exposes all of it to any local MCP client as a set of twenty-four tools, seven of which write. The line I use for it now is the context engine: your brain, your team's brain, your agents' brain. There are desktop apps for macOS and Windows, and the product site is [mycurator.xyz](https://mycurator.xyz).

I did not build it as a product. I built it because I had a memory problem in my own work and nothing available solved it the way I wanted it solved.

Practical facts, and the ones people most often get wrong about it:

**It is MIT, mostly.** The app is MIT and free to use, fork and modify. Ten Shared Brain backend files are source-available under a separate licence, free for personal, educational and research use, and they convert to MIT two years after each release.

**It needs an API key for wiki ingestion and Ask.** Google Gemini, Anthropic or OpenRouter. There is no version of this that does the ingestion on nothing, and I would rather say that plainly than let a "runs entirely locally" impression stand. If you only use the agents' working-state layer (`I only use agents` in Setup), no API key is needed. Gemini has a free tier, and it is enough for a first second brain: my students build theirs on it without paying anything. It is rate-limited, so very large batches go slower. On a paid key, moderate solo use runs around five euros a month. Local models are not available yet. The provider row exists in Settings and is marked unavailable, and the MCP bridge needing no network of its own is a different thing from that.

**On macOS and Windows it is a downloadable desktop app; on Linux it is the same code run as a local server you open in the browser.** Neither desktop app has a developer ID yet, so macOS or Windows asks you to allow it the first time, and that is on my list. On Linux (or as a manual fallback) it is clone and `npm install` on Node 18 or newer, and it runs on `localhost:3333`. Obsidian opens the same folder natively, so the graph view comes free. Connecting major harnesses (Claude app, Claude Code, Codex, Antigravity and OpenCode) is now one press with preview and Undo inside Setup, with a copyable prompt for other harnesses and `my-curator doctor` to check what actually took.

It is live and actively developed. The collaborative Shared Brain layer is still beta and I would not describe it otherwise.

In November 2026 it learned to keep the details as well as the ideas: a data-heavy document now gets a Key Facts section with every important figure copied exactly as written, and a newer document updates the older page while keeping the old value beside the new one. Chapter two has the before and after, and the verification chapter has what it took to ship without breaking anything that already worked.

In December 2026 (version 4.14.0) it gained Constellation, a three-dimensional map sitting beside Ask that lights up the exact pages an answer read and quoted without an extra AI call, alongside a two-step Ask planner built for wikis of several thousand pages, lasso selection to query one cluster at a time, and a switch between a Simple view and a Pro view.

By mid-December 2026 (versions 4.18 to 4.19.0), the agents' brain layer added a fast lane that syncs handoffs and tasks between open apps in about two minutes, multi-harness orchestration around a living `SPEC.md` with six task states, and Team projects sharing one private repository per squad. Solo cross-computer, cross-lab orchestration was proven live in experiment BL-0026 (chapter five); Team projects with two real people have not yet been live-tested, and an audit-discovered sync bug when renaming the same project on two computers is queued for v4.20.0.

What went wrong is in chapter two in detail, so briefly here: early versions produced duplicate ghost pages once a wiki got large, the same entity spawning three near-identical files. A shared-brain release nearly shipped a bug that could have silently emptied a collective wiki while reporting success. And my own test suite was, for a while, writing test data into real user knowledge folders because a directory resolver preferred the production configuration over the test override. That last one is the most embarrassing thing in this chapter and it belongs here rather than buried.

## What is Lumina? {#lumina}

A business uploads its own documents and gets a chat agent that answers from them. When the documents do not cover something, it says so rather than inventing an answer. It deploys as a website widget and across several messaging channels from one engine, with a shared inbox where staff can see every conversation, take over a thread from the AI mid-conversation, and search across channels.

The clearest public example of what it is for is The Curator's own site at [mycurator.xyz](https://mycurator.xyz), which I built in September 2026 as a static page with the conversation woven into it rather than bolted on in a corner. You ask about The Curator and the answer comes back with links into the sections of the page you are already standing on, and the page responds by offering to scroll you there. That is Lumina in the background, grounded in four markdown files of product knowledge, and the whole thing stays plain files served from the edge. I wrote the build up as a manual, because the shape of it is the shape I now think every product website should have.

The design choice underneath it, which I have written about publicly and which shapes everything else, is that the whole document set goes into the model's context rather than being chunked, embedded and retrieved. That decision came out of the year I spent failing to make retrieval work well enough on a different product, which is the next section.

It went live at the start of 2026, built over thirty days in December 2025. A second generation rebuilt substantially more of it in about a month, across roughly eight hundred and sixty commits. It is in production and serving businesses.

The story I would keep if I could only keep one is not a technical one.

A hair studio in Ljubljana used it daily. Their assistant began telling real visitors, mid-conversation with real customers, that it was having trouble connecting. The cause was a two thousand character limit on personality instructions that I had set months earlier as a safety measure and then completely forgotten about. The owner had written longer instructions; the system silently rejected them. I traced it and fixed it the same day, raised the limit fourfold for everyone rather than just for them, and added a live character counter so nobody walks into an invisible wall again.

What that taught me was not about character limits. There is a moment when a project becomes a business, and it is not funding or launch or revenue. It is the first time a real person's real customers feel it when something breaks. I have started calling that the responsibility threshold and it arrived earlier than I expected it to.

A later version of the same shape, at a larger scale: a customer uploaded a document that met every stated requirement and was, on its own, far larger than the entire available context budget. Their assistant stopped answering anyone. The requirements were not wrong. They were incomplete, and an incomplete written rule is invisible until somebody walks into it. The behaviour I chose afterwards is that the system refuses rather than degrades, because an assistant that stops is recoverable and an assistant that quietly gets worse is not.

And the claim I decline to make. I will not tell you Lumina has never hallucinated. No customer has reported one, and "no customer reported a hallucination" and "the system does not hallucinate" are different sentences. What I have is an absence of complaints, which is a floor rather than a number.

## What is Moj AI, and what did three rewrites teach me? {#moj-ai}

A Slovenian-language assistant for building regulation. You ask a question about what you can build on a particular plot in a particular municipality, and it answers from the actual construction acts and the municipal spatial plans, with article numbers and page citations. It is live and openly labelled as early beta.

It took a year and three complete architectural rewrites, and it is the project that taught me the most per hour spent.

The technical arc is in chapter one, so I will not repeat it: a conventional retrieval pipeline that plateaued at eighty percent accuracy, could not get past eighty-five on complex tables, and destroyed exactly the data that mattered. What replaced it reads whole documents rather than fragments.

What I want to record here is the part that was not technical. The hardest thing in that year was not writing anything. It was working out when to throw the current version away and start again. Three times, as it turned out, and I resisted each one for longer than I should have because there was working software in front of me.

Some numbers from the version that did not survive, because the cost of being wrong is worth writing down. Around three hundred dollars a month in infrastructure for development and testing alone, before a single customer existed. Eight to ten minutes for every deployment cycle, which sounds trivial until you multiply it by how many times you iterate. And a deployment numbered in the hundreds still failing.

One thing that did survive from that period is a method rather than a system. Over that project I did more than a hundred successful handovers between agent sessions using written handoff documents, and that discipline is the reason the work accumulated at all rather than restarting every time a context window filled.

## What did one person and four hundred agents build in eight weeks? {#aria}

ARIA, a client's MVP: a real-time, voice-driven companion with a lip-synced video face that sits inside a product the user is already logged into, reacts to a live stream of events about that user, and remembers them when they come back. The client's engineering estimate was six senior developers and eight months at minimum, more realistically a year. I delivered a working, deployed MVP in eight weeks without writing the code, by directing more than four hundred agents through roughly three hundred orchestrator sessions, across 367 commits and a little over seventeen thousand lines. The client's own use case is not mine to describe, so this stays agnostic about the industry.

The eight weeks were not eight weeks of agents. The first was research, design and foundations, and none of the build agents worked in it: it was the week that established I should orchestrate existing voice and avatar services rather than build a talking face myself. The last week was research on how it would scale. The build in between took about six weeks.

The hardest problem was not technical. Getting an avatar to talk is solved. Getting it to talk at the right moment is not. A live session is five sources converging on one mouth: the persona, the user's speech, platform events arriving several a second, a heartbeat for quiet stretches, and an operator's pacing controls. The rules that made it work: separate knowing from speaking, so every event updates the context silently and only important ones earn a spoken reaction. Queue, deduplicate and cap what is waiting. Hold an important announcement that arrives mid-sentence, but let it expire after eight seconds rather than land on a new topic. Rate-limit the mouth, not the ears. Give operators presets rather than knobs. Once a session is live, the first spoken response arrives about 480 milliseconds after the user stops talking.

The agents wrote every line of that logic. They did not design it. Whether knowing and speaking should be separated, or how long a held announcement should live, were judgements about how a conversation should feel, tested by me with a microphone over dozens of iterations and then written into a document every agent had to read. That is the human's job in an orchestrated build. And because those documents were the control plane rather than a record, the handover to the client's developers was close to free: it had been happening continuously for eight weeks.

Two things worth keeping from the deployment. The real scaling ceiling is not the infrastructure. It is the concurrency limit of the external voice and avatar providers, which makes scaling a commercial negotiation before it is an engineering problem. And the principle I would make non-negotiable for anything like it: a companion that knows this much about someone, in real time, has to work in their favour. Slow down, offer a pause, point to help. Not push.

## What else is out there? {#the-smaller-ones}

Four smaller things, all of them open source. None of them is a business today. They exist because a specific problem annoyed me enough to fix, and the reason they are worth listing is that the failure modes are more legible on small projects than on large ones.

**MountVacation MCP** is an open-source MCP server, MIT licensed, that lets any MCP-compatible assistant search a European mountain accommodation database and hand back real results with booking links. Ten tools. It needs the provider's API key. I built it in fourteen days without writing a line of the TypeScript myself.

The day one version worked and was wrong. It returned the first batch of results and stopped, because the underlying API pages results in groups of thirty while a search in a busy region has hundreds. Fixing that took three separate strategies, retry logic with backoff, and partial-result handling so that a failure on the fourth page returns the ninety results already collected rather than an error. Then an automated testing loop found the rest: searches in one country returning nothing at all, children's ages parsed incorrectly, currency conversion failures, and location lookups failing for particular regions. It remains a proof-of-concept rather than a production-grade commercial service, and I say so in the repository.

**Conduit** is an Apache-licensed framework for setting up a governed personal agent that lives in a folder on your own machine, with the setup done by pasting prompts rather than typing terminal commands. It is explicitly aimed at people who are not developers, and it uses The Curator as its memory layer. It is the earliest-stage thing I have published. Its documentation currently lists no known limitations, which at this age means they have not been found yet rather than that they do not exist.

**AgentLink** is the newest and the least finished, MIT licensed and pre-alpha. It gives each AI app its own identity and lets agents in different harnesses, belonging to different people, send each other end-to-end encrypted messages and files, with anything important waiting for the owner's approval and an optional public proof that something was sent or agreed. Messages travel over Nostr, an open relay network, encrypted and wrapped before they leave the computer, so a relay sees an unreadable package rather than the content or the sender. Proofs run on test networks only, the contracts have not been externally audited, and it is not meant for real money or sensitive production data yet. It went from an empty repository to version 0.5.8 on 15 November 2026 in five weeks, the first version someone who never opens a terminal can install on a Mac or Windows. It is the other half of The Curator: one moves an agent's memory between sessions, the other moves messages between agents.

**ØØT** is the organisational framework, and it has its own chapter.

## What did building these actually cost? {#what-it-cost}

Far less money than anyone expects and far more time than anyone admits. The first generation of Lumina cost under a hundred euros in model credits across thirty days. It also cost around two hundred hours of my own time inside those thirty days, evenings and weekends included, and roughly half of that was context engineering rather than building anything.

I need to flag something about that first figure before it travels any further. I have published it as both under a hundred and under a thousand, in different pieces, for the same build. The lower number is the one I believe and the one I have repeated most often since, but I would rather point at the discrepancy than quietly pick the more impressive version and hope nobody checks.

The rest of the ledger, all from my own records:

Across twelve months I logged 1,278 contributions, ninety-eight percent of them commits, spread across four products that shipped.

The avatar platform burned close to three hundred dollars a day in credits at peak. That is by some distance the most expensive thing on this page, and it was expensive because a client deadline made parallelism worth paying for. Even if every build day had run at peak, the credit bill comes to around twelve to thirteen thousand dollars, against a client estimate that works out at forty-eight to seventy-two developer-months. That excludes my own time, the external services, and the two years of learning that made it possible.

Moj AI cost about three hundred dollars a month in infrastructure during development, before any customer existed.

One intensive day on an early command-line agent, back when it was billed by usage, cost me over three hundred euros. That is the day I stopped using that tool, and the reason was economics rather than capability.

The Curator is funded from my own pocket, and its November 2026 release is a fair sample of what testing costs. I expected about ten euros of API calls and spent sixty to seventy, because a fair before-and-after comparison doubles every run.

Those three hundreds are three unrelated things at three different scales, which is a good illustration of how easy it is to build a misleading story out of true numbers.

Two structural points about cost that took me too long to learn.

**Subscriptions beat metered billing for development work.** Not because the monthly total is lower, but because on metered billing you start optimising for cost instead of quality. You skip the audit run. You do not re-verify. You stop asking for the second opinion. The bill goes down and the work gets worse.

**Every figure above excludes most of the actual cost.** Hosting, payment processing, domains, and the ongoing operational work of keeping a live product alive are not in any of these numbers. Nor is the two-year learning curve that made a thirty-day build possible, which is the largest cost in this chapter and appears in nobody's accounting, including, usually, mine.

## What would I do differently? {#what-i-would-do-differently}

Write the test at the same time as the document, rather than discovering months later that the document was the only thing enforcing anything. Almost every serious problem in this chapter traces back to something that was written down and never checked, and the fix is mechanical and boring and I did not do it early enough.

The rest of the list, in rough order of how much it would have saved me:

**Never let the documentation lag the code.** My own product reads my own documentation. When I corrected something in code and did not carry it across, my assistant kept answering prospective customers from the version I had already fixed. That is a very specific consequence of a very general sloppiness.

**Test against live services earlier.** A completely green offline suite told me nothing about the two most serious bugs I have shipped, both of which needed real storage, real network conditions and simulated concurrency to surface.

**Solve authentication in the architecture phase.** Every automated testing effort I have run has eventually broken on a login wall, and every time it was foreseeable.

**Do not build the second thing until the first one has real users.** Real users find failures you cannot imagine. The forgotten character limit was not going to be caught by any amount of me testing my own product.

Then two changes of mind, which are harder to write.

I assumed for years that better models would democratise this. Having now run a product with real customers for the better part of a year, I think the opposite is happening: the gap between people who work this way and people who do not is widening as the models improve, not closing. The tools reward people who already know how to specify, structure and verify, and those people pull further ahead.

And I contradicted myself in public. I said for a year that the bottleneck was never the model. Then, writing up a rebuild, I said that attempting it a few months earlier would have been close to impossible, not hard, impossible. Those two statements cannot both be true in their strong form. What reconciles them is that they are about different work: for a well-specified build, the bottleneck really is context and always was. For a hard orchestration problem at the edge of what the tools could do, the model was the constraint, and it lifted.

I would rather leave both statements standing with that note attached than tidy one of them away. The tidy version would be more quotable and less true.
