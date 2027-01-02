![Awesome LLM Wiki](site/src/assets/brand/cover.png)

# Awesome LLM Wiki [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![Last-Commit](https://img.shields.io/github/last-commit/gavischneider/awesome-llm-wiki) [![Join the Discussion](https://img.shields.io/badge/Reddit-r/LLM_Wiki-orange)](https://reddit.com/r/LLM_Wiki) [![Ask DeepWiki](https://img.shields.io/badge/Ask%20DeepWiki-6E56CF?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACwAAAAyCAYAAAAnWDnqAAAAAXNSR0IArs4c6QAAA05JREFUaEPtmUtyEzEQhtWTQyQLHNak2AB7ZnyXZMEjXMGeK/AIi+QuHrMnbChYY7MIh8g01fJoopFb0uhhEqqcbWTp06/uv1saEDv4O3n3dV60RfP947Mm9/SQc0ICFQgzfc4CYZoTPAswgSJCCUJUnAAoRHOAUOcATwbmVLWdGoH//PB8mnKqScAhsD0kYP3j/Yt5LPQe2KvcXmGvRHcDnpxfL2zOYJ1mFwrryWTz0advv1Ut4CJgf5uhDuDj5eUcAUoahrdY/56ebRWeraTjMt/00Sh3UDtjgHtQNHwcRGOC98BJEAEymycmYcWwOprTgcB6VZ5JK5TAJ+fXGLBm3FDAmn6oPPjR4rKCAoJCal2eAiQp2x0vxTPB3ALO2CRkwmDy5WohzBDwSEFKRwPbknEggCPB/imwrycgxX2NzoMCHhPkDwqYMr9tRcP5qNrMZHkVnOjRMWwLCcr8ohBVb1OMjxLwGCvjTikrsBOiA6fNyCrm8V1rP93iVPpwaE+gO0SsWmPiXB+jikdf6SizrT5qKasx5j8ABbHpFTx+vFXp9EnYQmLx02h1QTTrl6eDqxLnGjporxl3NL3agEvXdT0WmEost648sQOYAeJS9Q7bfUVoMGnjo4AZdUMQku50McDcMWcBPvr0SzbTAFDfvJqwLzgxwATnCgnp4wDl6Aa+Ax283gghmj+vj7feE2KBBRMW3FzOpLOADl0Isb5587h/U4gGvkt5v60Z1VLG8BhYjbzRwyQZemwAd6cCR5/XFWLYZRIMpX39AR0tjaGGiGzLVyhse5C9RKC6ai42ppWPKiBagOvaYk8lO7DajerabOZP46Lby5wKjw1HCRx7p9sVMOWGzb/vA1hwiWc6jm3MvQDTogQkiqIhJV0nBQBTU+3okKCFDy9WwferkHjtxib7t3xIUQtHxnIwtx4mpg26/HfwVNVDb4oI9RHmx5WGelRVlrtiw43zboCLaxv46AZeB3IlTkwouebTr1y2NjSpHz68WNFjHvupy3q8TFn3Hos2IAk4Ju5dCo8B3wP7VPr/FGaKiG+T+v+TQqIrOqMTL1VdWV1DdmcbO8KXBz6esmYWYKPwDL5b5FA1a0hwapHiom0r/cKaoqr+27/XcrS5UwSMbQAAAABJRU5ErkJggg==)](https://deepwiki.com/gavischneider/awesome-llm-wiki) [![Website](https://img.shields.io/badge/Website-Browse%20the%20wiki-8878FF)](https://gavischneider.github.io/awesome-llm-wiki/) [![Stars](https://img.shields.io/github/stars/gavischneider/awesome-llm-wiki)](https://github.com/gavischneider/awesome-llm-wiki)

> A curated list of foundational blueprints, functional frameworks, and technical guides for building compounding, AI-compiled knowledge bases.

Inspired by a paradigm shift in software development engineering, this architecture treats large language models not as ephemeral chat engines, but as stateful knowledge compilers. Instead of parsing fragmented document partitions dynamically at runtime via traditional RAG loops, these systems leverage autonomous agents to read static source files and systematically construct an interlinked, persistent Markdown knowledge topology.

---

## Contents

- [Foundations](#foundations)
- [GitHub Gists](#github-gists)
- [Articles and Guides](#articles-and-guides)
  - [Conceptual Primers and Foundations](#conceptual-primers-and-foundations)
  - [Comparative Analyses (Wiki vs. RAG)](#comparative-analyses-wiki-vs-rag)
  - [Codebase and Developer Context](#codebase-and-developer-context)
  - [Digital Gardens and Public Notes](#digital-gardens-and-public-notes)
  - [Scaling and Enterprise Systems](#scaling-and-enterprise-systems)
  - [Tutorials and Setup Guides](#tutorials-and-setup-guides)
- [Case Studies and Retrospectives](#case-studies-and-retrospectives)
  - [Personal Second Brains and Workflows](#personal-second-brains-and-workflows)
  - [Domain-Specific Implementations](#domain-specific-implementations)
  - [Team and Enterprise Deployments](#team-and-enterprise-deployments)
  - [Comparative Audits and Architecture Trials](#comparative-audits-and-architecture-trials)
- [Books and Ebooks](#books-and-ebooks)
- [Specifications and Standards](#specifications-and-standards)
  - [Open Knowledge Format (OKF)](#open-knowledge-format-okf)
  - [Yet Another Notes Project (YANP)](#yet-another-notes-project-yanp)
- [Tools and Plugins](#tools-and-plugins)
  - [Libraries and Frameworks](#libraries-and-frameworks)
  - [Desktop Applications and Local Workbenches](#desktop-applications-and-local-workbenches)
  - [Web Applications and Collaborative Workspaces](#web-applications-and-collaborative-workspaces)
  - [Multi-Workspace Cockpits and Agent Platforms](#multi-workspace-cockpits-and-agent-platforms)
  - [Personal Knowledge Operating Systems and Life Assistants](#personal-knowledge-operating-systems-and-life-assistants)
  - [Editor Extensions and Plugins](#editor-extensions-and-plugins)
  - [CLI Compilers and Background Daemons](#cli-compilers-and-background-daemons)
  - [Open Knowledge Format (OKF) Harnesses](#open-knowledge-format-okf-harnesses)
  - [Vault-Centric Compilers and Local Managers](#vault-centric-compilers-and-local-managers)
  - [Codebase and Documentation Builders](#codebase-and-documentation-builders)
  - [Graph Compilation and Semantic Link Analyzers](#graph-compilation-and-semantic-link-analyzers)
  - [Ingestion and Synchronization Utilities](#ingestion-and-synchronization-utilities)
  - [MCP Servers and Integrations](#mcp-servers-and-integrations)
  - [Hosting and Infrastructure Platforms](#hosting-and-infrastructure-platforms)
  - [Agent Skills and System Rules](#agent-skills-and-system-rules)
  - [Starter Templates and Boilerplates](#starter-templates-and-boilerplates)
- [Live Implementations and Reference Vaults](#live-implementations-and-reference-vaults)
- [Evaluations and Benchmarks](#evaluations-and-benchmarks)
- [Research and Papers](#research-and-papers)
- [Academic Courses and Lectures](#academic-courses-and-lectures)
- [Videos](#videos)
- [Podcasts](#podcasts)
- [Forums and Discussions](#forums-and-discussions)

## Foundations

*Foundational material from Andrej Karpathy that introduced and defined the LLM Wiki architecture.*

- [Andrej Karpathy's First Post on LLM Knowledge Bases](https://x.com/karpathy/status/2039805659525644595) - The original post by Andrej Karpathy introducing the concept of using LLMs to compile and maintain persistent, file-based knowledge bases over traditional RAG.
- [Andrej Karpathy's Follow-up Post on the LLM Wiki Idea File](https://x.com/karpathy/status/2040470801506541998) - The follow-up post by Andrej Karpathy publishing the formal LLM Wiki gist and conceptual framework for autonomous knowledge compilation.
- [Andrej Karpathy's LLM Wiki Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) - The foundational idea file laying out the core pattern, operations, and architecture for compounding AI knowledge bases.
- [Andrej Karpathy's Post on Farzapedia and LLM Wiki Personalization](https://x.com/karpathy/status/2040572272944324650) - A
  follow-up post by Andrej Karpathy highlighting Farzapedia as an example of LLM Wiki personalization and outlining four
  core principles—Explicit (inspectable memory artifacts), Yours (local user ownership), File over app (universal
  Markdown and image files operable with Unix tools), and BYOAI (model-agnostic access across coding agents or future
  fine-tuning).

## GitHub Gists

*Community blueprints, proof-of-concept system schemas, and architectural experiments published as GitHub Gists.*

- [Farza's Personal Wiki Skill](https://gist.github.com/farzaa/c35ac0cfbeb957788650e36aabea836d) - A functional blueprint for implementing an LLM wiki compiler using Claude Code skills, including commands for ingestion, absorption, and automated cleanup.
- [graphwiki: an LLM Wiki pattern for graph databases](https://gist.github.com/lucianfialho/44034e0d02a2bfccca2ad6358bde1dff) - A conceptual blueprint mapping the LLM Wiki pattern to a property graph (Neo4j) with entity resolution benchmarks.
- [LLM Wiki v2](https://gist.github.com/rohitg00/2067ab416f7bbe447c1977edaaa681e2) - An architectural extension of Karpathy's blueprint focused on scale, memory lifecycles, confidence decay, and typed knowledge graphs.
- [LLM Wiki v3: A State-Space Knowledge System](https://gist.github.com/HousamKak/ba96124547d1b7c68d270c293106fe53) - An architectural specification extending the LLM Wiki pattern into a probabilistic state-space model where the LLM extracts structured observations, a belief engine updates evidence states, and markdown wiki pages are rendered as deterministic views of underlying truth graphs.
- [LLM Wiki V3: Segmentation](https://gist.github.com/ahumanft/6c96385be6ca4af578cc9b20e0f79e66) - A scaling specification addressing context drift and schema overload in LLM Wikis. Proposes segmenting systems into specialized roles (Ingestor, Librarian, Linter), dual ingestion modes ('restricted section' deep curation vs. 'open stacks' shallow indexing), explicit schema triggers to minimize drifting implicit instructions, and cache rewarming to prevent multi-agent navigation bias.

## Articles and Guides

*Technical examinations, exhaustive architectural deep-dives, and detailed workflow overviews.*

### Conceptual Primers and Foundations

*High-level conceptual breakdowns, foundational ideas, and introductory guides to the LLM Wiki concept.*

- [16 Million Views for a Folder Structure (HR Srinivas)](https://hrsrini.github.io/srinivas-writes/ai/karpathy-llm-wiki.html) - A conceptual primer analyzing
  Andrej Karpathy's LLM Wiki pattern and 'idea file' paradigm. Details the three-layer architecture, the
  Ingest-Query-Lint execution cycle with back-filing query answers, and the historical connection to Vannevar Bush's
  1945 Memex—showing how zero-cost AI maintenance solves the 81-year-old associative trail bottleneck.
- [6 reasons why you need a wiki for your LLM (Kai Mysliwiec on Medium)](https://medium.com/@kaimys/6-reasons-why-you-need-a-wiki-for-your-llm-a367c9a4a4a2) - A
  conceptual primer based on real-world multi-agent development. Breaks down six core advantages of grounding LLMs in
  an interconnected Markdown wiki: cross-session persistent memory, linking decisions directly to work tickets, team
  knowledge democratization, storing agent skills as Markdown, automated maintenance, and local file retrieval speed.
- [Andrej Karpathy Wiki: LLM Wiki Concept Guide](https://andrej-karpathy.com/#/concepts/llm-wiki.md) - A conceptual breakdown embedded inside the live Karpathy encyclopedia detailing the explicit operating models, file structures, and automated compilation loops that define a production-grade LLM Wiki setup.
- [Andrej Karpathy's LLM Knowledge Bases Explained (Mehul Gupta on Medium)](https://medium.com/data-science-in-your-pocket/andrej-karpathys-llm-knowledge-bases-explained-2d9fd3435707) - A conceptual primer explaining the LLM Wiki pattern. Contrasts standard vector RAG (where the model remains a "tourist") with Karpathy's compiled knowledge approach (where the model acts as a "compiler"), detailing the workflow steps of collection, compilation, maintenance, and querying.
- [Andrej Karpathy’s LLM Wiki: Full Breakdown and How to Build Your Own (Hari Krishna on Tech in General Substack)](https://nandigamharikrishna.substack.com/p/andrej-karpathys-llm-wiki-full-breakdown) - A comprehensive conceptual primer detailing the limitations of stateless RAG, explaining the three-layer architecture (immutable raw sources, LLM-generated markdown notes, and system schema configuration), outlining the three core operations (Ingest, Query, Lint), and connecting the pattern to Vannevar Bush's Memex.
- [Beyond Karpathy's LLM-Wiki: The Necessity of Cognitive Governance (Jônadas Techio)](https://www.jonadas.com/writing/essays/beyond-karpathys-llm-wiki) ([GitHub](https://github.com/jonadas-tech/agentic-memory-template)) - An
  architectural essay critiquing ungoverned LLM compilers for smoothing notes into generic summaries. Introduces
  Cognitive Governance via a strict `SCHEMA.md` ruleset over immutable raw sources, Literature (`LIT`), Permanent
  (`ZET`), and Map of Content (`MOC`) nodes—enforcing claim extraction, implicit antagonist discovery, friction
  mapping, and session reviews.
- [Beyond LLM Wiki: Build and Query Knowledge Graphs Progressively (URIBurner)](http://linkeddata.uriburner.com/weblog/?post=beyond-llm-wiki-and-query-claude_sonnet_5_5.html) ([Companion Document](http://linkeddata.uriburner.com/DAV/demos/daas/beyond-llm-wiki-and-query-claude_sonnet_5_5.html)) - An
  architectural guide and interactive infographic formalizing the progression from flat-file LLM Wikis to linked data
  knowledge graphs. Details how agent skills ingest source URLs into schema.org ontologies, compile RDF Turtle graphs
  into Virtuoso-backed SPARQL endpoints, and query structured entities using semantic inference pragmas.
- [Building an 'Agent Only' Obsidian Vault (The Thinkers Club)](https://www.thethinkers.club/p/building-an-agent-only-obsidian-vault) - A technical architectural guide defining a human-agent sandbox paradigm. Details a methodology for isolating autonomous AI writers inside a dedicated secondary vault to compile a self-organizing wiki of consumed data, preventing context contamination and layout drift in human-authored notes.
- [Building on LLM Wikis: Turn Any Document URL into a Living, Queryable Knowledge Graph (Kingsley Idehen on LinkedIn)](https://www.linkedin.com/pulse/building-llm-wikis-turn-any-document-url-living-queryable-idehen-u4zue/) - An
  architectural guide exploring how to extend Karpathy LLM Wikis into Semantic Web knowledge graphs. Details how an AI
  agent skill ingests any document URL into schema.org ontologies and compiles queryable RDF graphs into
  Virtuoso-backed SPARQL endpoints.
- [Building Self-Correcting Memory in OpenWiki (LangChain Blog)](https://www.langchain.com/blog/self-correcting-memory-openwiki) - A technical
  primer exploring how OpenWiki manages memory staleness and drift for evolving codebases. Details the use of a
  "claims runtime" that connects wiki assertions to versioned code evidence, allowing agents to detect, track, and
  correct stale knowledge without rebuilding vaults from scratch.
- [Buried, not deleted: why your agent's memory needs negative knowledge (Christopher Mullins on DEV Community)](https://dev.to/zerokool1986/buried-not-deleted-why-your-agents-memory-needs-negative-knowledge-49l7) - An
  architectural essay examining the retention of disproven hypotheses and superseded premises in agent memory vaults.
  Explains why deleting invalidated facts causes agents to re-derive failed approaches, detailing a non-destructive
  burial pattern with bi-temporal validity bounds, bidirectional supersession links, and consolidation loops that keep
  the active context core compact.
- [Commonplace](https://zby.github.io/commonplace/) - A technical framework establishing the theory of deploy-time learning for bounded AI observers, detailing semantic distillation operations, and providing automated CLI workspace management skills.
- [Compounding Knowledge with LLMs: Karpathy's Wiki Pattern in Action](https://pub.towardsai.net/compounding-knowledge-with-llms-karpathys-wiki-pattern-in-action-d01db84d5b8b) - An architectural analysis connecting Andrej Karpathy's LLM Wiki pattern to Vannevar Bush's historical vision of the Memex. Discusses how LLMs resolve the bottleneck of active knowledge maintenance, detailing layout models, indexing processes, and scalable retrieval strategies for multi-agent environments.
- [Create Your AI Brain Today](https://saranfn.substack.com/p/create-your-ai-brain-today) - The final part of a structural context trilogy pinpointing why knowledge management setups fail at the content layer. Focuses on content architecture optimization, detailing how to engineer high-signal markdown nodes, construct type-safe frontmatter blocks for explicit entity tracking, and implement strict data compression filters to protect agent context windows from token bloat.
- [Delete Everything, Keep the Graph: LLM-Wiki and OKF (Paul Hackenberger on Medium)](https://paul-hackenberger.medium.com/delete-everything-keep-the-graph-llm-wiki-and-okf-531e2f10848b) - A conceptual primer framing
  graph engineering as the durable foundation for AI agent memory. Synthesizes Andrej Karpathy's LLM Wiki pattern
  with Google's Open Knowledge Format (OKF), arguing that while models, prompts, and frameworks are ephemeral, an
  agent-maintained Markdown graph (pages as nodes, wikilinks as edges, YAML frontmatter as typed properties) is the
  only persistent asset that compounds over time.
- [Does AI have memory and can agents dream? (Trishan Panch on Harvard Chan School)](https://hsph.harvard.edu/advanced-learning-academy/news/agentic-memory-can-ai-dream/) - A
  conceptual primer exploring persistent agentic memory and offline "dreaming" consolidation, analyzing Anthropic's
  222-page LLM wiki findings across a 350,000-file repository. Contrasts keyword RAG and opaque profile memory with
  four institutional memory principles—verbatim provenance, epistemic quarantine, hypothesis lineage, and source
  lifecycle synchronization—alongside clinical and public health applications.
- [Does Your Knowledge Base Remember Why It Believes Things? Consistency in the Age of LLM Wikis (Bailing Zhang on LinkedIn)](https://www.linkedin.com/pulse/does-your-knowledge-base-remember-why-believes-things-bailing-zhang-5skfc/) - An architectural essay examining knowledge system
  consistency across five dimensions (logical, semantic, temporal, dependency, provenance) split into state and
  support layers. Connects Karpathy's LLM Wiki compilation loops with classical Truth Maintenance Systems (TMS) and
  database provenance semirings to solve silent cascading failures when source premises drift or are retracted.
- [Give Your AI Unlimited Updated Context](https://saranfn.substack.com/p/give-your-ai-unlimited-updated-context) - An operational architecture guide exploring decoupled, portable text vaults. Outlines the strategic benefits of maintaining plain text markdown knowledge graphs over proprietary, model-siloed memories, detailing how to utilize root configuration files (`CLAUDE.md`) and automated background agent loops to keep cross-functional context updated natively.
- [Inside the LLM Wiki Movement: Build Knowledge That Won't Betray You (Allen on AFFiNE Blog)](https://affine.pro/blog/llm-wiki) - A deep conceptual primer examining the LLM Wiki movement, contrasting the four core architectures (single-file, multi-file vault, code-based, and RAG-augmented), discussing hallucination mitigation via confidence tagging, and reviewing platform trade-offs.
- [Introducing OpenWiki Brains, general-purpose wiki memory for agents (LangChain Blog)](https://www.langchain.com/blog/introducing-openwiki-brains-general-purpose-wiki-memory-for-agents) - The official announcement of OpenWiki Brains, detailing how agents use flat-file local wikis as proactive long-term memory.
- [Karpathy LLM Wiki: The Pattern Behind Agent Memory (Yash Thakker on explainx.ai)](https://explainx.ai/blog/karpathy-llm-wiki-pattern-agent-memory-guide-2026) - A comprehensive
  architectural guide breaking down Andrej Karpathy's LLM Wiki pattern. Analyzes the three-layer layout (raw sources,
  agent-maintained markdown graph, schema), details the Ingest-Query-Lint execution cycle and index navigation files,
  and contrasts compiled persistent memory against stateless runtime RAG.
- [Karpathy shares 'LLM Knowledge Base' architecture (VentureBeat)](https://venturebeat.com/data/karpathy-shares-llm-knowledge-base-architecture-that-bypasses-rag-with-an) - The foundational tech journalism coverage analyzing Andrej Karpathy's autonomous archive philosophy. Details the engineering advantages of substituting dense vector RAG with an evolving, AI-maintained local Markdown wiki to prevent context-limit lobotomies in developer prompt streams.
- [Karpathy's LLM Wiki as Agent Memory](https://aaif.io/blog/karpathys-llm-wiki-as-agent-memory/) - A conceptual framework published by the Agentic AI Foundation mapping the LLM Wiki pattern to cognitive agent memory architectures. Explains how directory boundaries transform flat markdown files into distinct functional memory layers—mapping schemas to procedural execution rules, logs to episodic records, and cross-linked entity directories to semantic graph memory.
- [Karpathy's LLM Wiki: A Knowledge Base That Compounds (AI Builder Club)](https://www.aibuilderclub.com/blog/karpathy-llm-wiki) - An architectural breakdown of the LLM Wiki pattern contrasting it with standard RAG pipelines, defining the three-layer structure and three operations.
- [Karpathy's LLM Wiki: The Complete Guide (Agentpedia Codes)](https://agentpedia.codes/blog/karpathy-llm-wiki-idea-file) - An exhaustive breakdown analyzing the three-layer architecture, comparing static compilation vs. traditional RAG, and detailing prompt configurations.
- [Karpathy's LLM Wiki: What It Is and How We Run One with Four Agents (Dexio)](https://dexio.wiki/guides/llm-wiki/) - A
  conceptual primer and multi-agent retrospective detailing Karpathy's three-layer architecture, comparing 12 community
  GitHub implementations, and sharing operational lessons from running a 115-page hosted wiki shared across four
  autonomous agents over MCP.
- [LLM Markdown Wiki: A Personal Second Brain Without the Maintenance (Kiryl Bahdanovich on WAVEPILLARS)](https://wavepillars.com/learn/ai/llm-markdown-wiki-knowledge-base/) - A conceptual guide detailing how an LLM-maintained markdown wiki cuts knowledge maintenance overhead. Explores the raw/wiki/schema architecture, Obsidian graph-based hierarchy reviews, Cursor agent sync workflows, and utilizing frontmatter-first agent searches to optimize token usage.
- [LLM Wiki Is Not a Magic Knowledge Machine (Mark Chen on Medium)](https://medium.com/@markchen69/llm-wiki-is-not-a-magic-knowledge-machine-192b50a76a9f) - A
  conceptual critique of the LLM Wiki pattern examining the boundary between machine bookkeeping and human judgment.
  Argues that while agents excel at mechanical maintenance (cross-referencing, updating indexes, and linting),
  compounding knowledge bases require bounded domain scope and active human curation rather than passive all-in-one data
  dumping.
- [LLM Wiki: From Karpathy's Idea File to a Wiki of Thousands of Documents (Crow)](https://crowllmwiki.com/llm-wiki/) - A
  conceptual primer and architectural guide breaking down the LLM Wiki pattern. Analyzes the three layers and core
  operations (ingest, query, lint), contrasts static compile-at-ingest wikis with query-time RAG, examines scaling
  bottlenecks (index bloat, n-way compilation costs), and details three implementation paths: hand-crafted agent prompts,
  the CROW classifier-routed engine (`llmwiki2`), and no-code desktop applications.
- [LLM Wiki: Karpathy's Idea for AI Knowledge Bases (Denser.ai)](https://denser.ai/blog/llm-wiki-karpathy-knowledge-base/) - An analysis of Karpathy's LLM Wiki pattern, reviewing top implementations, product principles, and RAG integration.
- [LLM Wiki: The Compounding Knowledge Base, Explained (Mikko Lehtimäki on Softlandia Blog)](https://softlandia.com/articles/llm-wiki-the-compounding-knowledge-base-explained) - A conceptual primer explaining how LLM Wikis function as self-updating knowledge bases for AI agents. Compares link-based traversal against vector RAG models, outlining the minimal operational structure (sources/, wiki/, index.md, and system instructions) needed to enable compounding context.
- [LLM-Wiki: A Detailed Walkthrough (Harshal Sant on Medium)](https://medium.com/@harshalsant0/llm-wiki-a-detailed-walkthrough-e54244a7c7cc) - An architectural walkthrough
  analyzing the convergence of LLM-maintained wikis across developer tools (OpenWiki, DeepWiki, AutoWiki). Identifies
  the critical failure mode of knowledge base poisoning and compression drift—where repeated summarization distorts
  ground-truth nuances—and advocates for a verification trust layer to benchmark provenance.
- [Personal Knowledge Management Is Missing a Step (Scribelet Blog)](https://scribelet.app/blog/personal-knowledge-management) - An article analyzing the lifecycle of personal knowledge management systems (Zettelkasten, PARA, digital gardens).
  Argues that standard pipelines neglect knowledge decay and outlines how automated agentic verification loops
  serve as a maintenance layer to keep flat-file notes grounded and accurate.
- [Pinecone Nexus: The Knowledge Engine for Agents (Pinecone Blog)](https://www.pinecone.io/blog/knowledge-infrastructure-for-agents/) - An announcement of Pinecone Nexus, a knowledge engine that compiles raw data into task-optimized markdown artifacts.
- [Self-Authoring LLM Knowledge Bases](https://www.ricardodecal.com/projects/self-authoring-llm-knowledge-base/) - A technical conceptualization extending the compilation loop to live developer conversations, transforming ephemeral terminal and editor interactions into structured, persistent memory.
- [The Benefits of Using an LLM Wiki for Your AI Chatbot (Nick Kirtley on 99helpers)](https://99helpers.com/blog/benefits-llm-wiki-for-your-ai-chatbot) - A conceptual breakdown outlining the structural advantages of using compiled Markdown wikis to ground AI chatbots, covering setup simplicity, response speed, contextual consistency, and cost metrics compared to vector RAG setups.
- [The Designer's LLM Wiki (Fanny on AI Product + Design)](https://medium.com/ai-product-design/the-designers-llm-wiki-fcf499354457) - An essay exploring the value of personal, queryable LLM Wikis for product designers. Highlights the challenge of design insights scattered across Figma, Notion, and Slack, proposing a markdown context layer to let models synthesize design learnings and onboarding flows across multi-product histories.
- [The Four Pillars of a Company Brain (Femke Plantinga on X)](https://x.com/femke_plantinga/status/2092918452423983363) - A post
  comparing nine different implementations to extract the four pillars of agent memory: gathering signals,
  remembering, dreaming & pruning (updating/purging knowledge), and retrieving & speaking.
- [The Goal is Curation, not Compilation (LLM Wiki) (Steven Thompson)](https://medium.com/a-voice-in-the-conversation/the-goal-is-curation-not-compilation-llm-wiki-6f90f829b15d) - An essay analyzing the tension
  between machine compilation and human curation in LLM Wikis. Argues that a knowledge vault should serve as a
  "biography of understanding" rather than a database, suggesting that humans must retain responsibility for weighing
  ideas and tracking perspective changes.
- [The invalidation sweep: what happens to conclusions when a premise dies (Christopher Mullins on DEV Community)](https://dev.to/zerokool1986/the-invalidation-sweep-what-happens-to-conclusions-when-a-premise-dies-13cg) - An
  architectural essay detailing dependency tracking and invalidation cascades within Markdown-based agent memory
  vaults. Explains how frontmatter `depends_on:` declarations enable automated sweeps that flag downstream conclusions
  as `needs_review` when a foundational premise is superseded, contrasting human-in-the-loop review gates against
  silent automatic overwrites.
- [The LLM Wiki: Stop Retrieving, Start Compounding (Rohit Ghumare)](https://aiengineeringfromscratch.com/blog/the-llm-wiki) - A
  conceptual primer contrasting stateless vector retrieval with compounding compiled markdown wikis. Explains the
  three-layer architecture (sources, wiki, schema), the Ingest-Query-Lint execution cycle with query back-filing, the
  compiler mental model (Obsidian as IDE, LLM as programmer), and the historical connection to Vannevar Bush's Memex.
- [The Real Second Brain: An Autonomous Knowledge Engine](https://vasileioszografos.substack.com/p/the-real-second-brain-an-autonomous) - An architectural essay defining the paradigm shift from ephemeral chat interfaces to persistent, agent-driven local wikis. It details how flat-file markdown vaults serve as a deterministic long-term memory layer for autonomous daemons, allowing collaborative, human-in-the-loop knowledge compilation and state management.
- [The Schema Is the Product: An Architectural Reading of Karpathy's LLM Wiki (Han Heloir Yan on Data Science Collective)](https://medium.com/data-science-collective/the-schema-is-the-product-an-architectural-reading-of-karpathys-llm-wiki-abf2fbb838c8) - An
  architectural analysis mapping the LLM Wiki pattern to a compiler architecture: raw sources as source code, ingestion
  as compilation, markdown as intermediate representation, querying as linking, and linting as optimization. Critiques
  static knowledge assumptions and explores lifecycle mechanics like confidence decay and supersession chains.
- [The State of Agent Wikis (Mem0 Blog on X)](https://x.com/mem0ai/status/2079585032587694582) - An overview by the Mem0 team analyzing the emerging landscape of model-maintained markdown vaults.
- [The State of the Nation in LLM Knowledge Bases (David R. Oliver on Medium)](https://medium.com/@davidroliver/the-state-of-the-nation-in-llm-knowledge-bases-0d5417b23940) - An essay
  examining the evolving landscape of LLM knowledge bases through Niklas Luhmann's Zettelkasten analogy. Highlights
  industry consensus around the "file over app" philosophy (storing plain text files in Git) and explores emerging
  frontiers including agent reading rooms, complex knowledge shapes, and automated knowledge compilation pipelines.
- [Three Answers to Karpathy's Question: Google OKF, Tencent WeKnora, and LangChain OpenWiki (Bailing Zhang on LinkedIn)](https://www.linkedin.com/pulse/three-answers-karpathys-question-google-okf-tencent-weknora-zhang-l8f9c/) - A comparative primer examining three architectural responses to Karpathy's LLM Wiki pattern: Google's Open Knowledge Format (OKF) specification, Tencent's layout-aware WeKnora framework, and LangChain's OpenWiki engine. Explores how each manages persistent knowledge, document parsing, and agent memory.
- [Two Directions for a Self-Maintaining Knowledge Base (Scribelet Blog)](https://scribelet.app/blog/karpathy-llm-wiki-reaction) - An
  architectural critique contrasting Karpathy's compiled external wiki pattern with human-authored personal knowledge
  management. Compares their maintenance loops, arguing that while LLM-authored wikis can aggressively rewrite external
  syntheses, human second brains require non-destructive maintenance (diffs and auto-linking) to protect personal voice.
- [What Is an LLM Knowledge Base? (Emily Winks on Atlan Blog)](https://atlan.com/know/what-is-an-llm-knowledge-base/) - A foundational primer defining the architecture and component layers of external LLM knowledge stores. Distinguishes between vector, graph, and context-window models (such as Karpathy's), diagnoses the main reasons enterprise RAG systems fail (lossy source audits, conflicting schemas), and outlines best practices for upstream metadata enrichment.
- [What Is an LLM Wiki — and Should You Build One? (Floatboat Blog)](https://floatboat.ai/blog/what-is-llm-wiki) - A high-level primer introducing the LLM Wiki concept, detailing the three-layer architecture, highlighting Farza's personal wiki case study, and suggesting lighter alternatives for solo operators.
- [What Is an LLM Wiki? A Simple Guide to Karpathy's Personal Knowledge System (Nick Kirtley on 99helpers)](https://99helpers.com/blog/what-is-an-llm-wiki) - An introductory conceptual guide explaining the core model of LLM Wikis, contrasting their pre-compiled markdown approach with vector-only RAG pipelines, and detailing formatting best practices (one-idea notes, header summaries).
- [What Is Andrej Karpathy's LLM Knowledge Base Architecture? The Compiler Analogy Explained (MindStudio Blog)](https://www.mindstudio.ai/blog/karpathy-llm-knowledge-base-architecture-compiler-analogy) - An architectural breakdown explaining the compiler analogy for LLM Wikis, comparing raw sources to source code.
- [What is LLM Wiki Pattern? Persistent Knowledge with LLM Wikis](https://medium.com/@tahirbalarabe2/what-is-llm-wiki-pattern-persistent-knowledge-with-llm-wikis-3227f561abc1) - A structural guide defining the core filesystem architecture and ingestion loops of the LLM Wiki pattern. Outlines the read/write boundaries between raw source directories and compiled wiki spaces, detailing a 5-step compilation pipeline and contrasting the pre-compiled text routing method against traditional single-pass vector RAG pipelines.
- [What Is the LLM Knowledge Base Index File? How Agents Navigate Without Vector Search (MindStudio Blog)](https://www.mindstudio.ai/blog/llm-knowledge-base-index-file-no-vector-search) - An article explaining the design, formatting, and structural benefits of using an index.md navigation map in LLM Wikis.
- [Your Agent's Memory Isn't the Problem. What It Does With a Dead Fact Is. (Christopher Mullins on DEV Community)](https://dev.to/zerokool1986/your-agents-memory-isnt-the-problem-what-it-does-with-a-dead-fact-is-35b3) - An
  architectural essay examining the epistemic lifecycle of agent memory and the challenge of handling dead premises.
  Details a three-stage Markdown memory model (Remember, Trust, Act) grounded in Karpathy's LLM Wiki pattern,
  incorporating bi-temporal tracking, dependency-driven invalidation cascades, negative knowledge preservation, and the
  compilation of replicated wiki procedures into executable SKILL.md agent skills.
- [Your AI Does Not Need More Tools Yet. It Needs a Small Wiki (Mark Chen on Medium)](https://medium.com/@markchen69/your-ai-does-not-need-more-tools-yet-it-needs-a-small-wiki-2521bc1f2ee2) - An
  architectural essay arguing that inconsistent agent behavior stems from context deficiency rather than a lack of tool
  integrations. Outlines why grounding models in a compact, human-maintained Markdown wiki and a repeatable skill
  produces higher-fidelity outputs than chasing expansive tool ecosystems.
- [Your Personal Brain: A Practical Guide for Leaders, Practitioners, and Enthusiasts (Nufar Gaspar LinkedIn)](https://www.linkedin.com/pulse/your-personal-brain-practical-guide-leaders-nufar-gaspar-8oajf/) - A management playbook exploring how to establish a "dump-and-housekeep" maintenance cycle for agent memory.

### Comparative Analyses (Wiki vs. RAG)

*Deep technical comparisons, comparative benchmarks, and evaluations of compiled memory systems against standard vector RAG pipelines.*

- [Agent Memory: How AI Agents Remember, and Which Kind to Use (Dexio)](https://dexio.wiki/guides/agent-memory/) - A
  comparative analysis examining five distinct paradigms of agent memory: session memory files, built-in chat app
  memory, memory APIs (Mem0, Zep, Letta), runtime document RAG, and compiled LLM Wikis. Compares who writes, storage
  formats, human readability, and multi-agent sharing to guide architectural selection.
- [AI agent memory vs search: 2 studies, 11 tools tested (Eugeniu Ghelbur on The AI Operator)](https://theaioperator.io/p/ai-memory-tools-lost-to-search-in) - A
  comparative analysis of two October 2026 studies ("Memory Tax" and "Do Conversational Agents Need Explicit Memory?")
  showing how lossy memory rewrites (`Mem0`, `A-Mem`, `OpenViking`) lost to hybrid search plus reranking over raw
  history in 90 of 99 tests. Explains how keeping immutable `raw/` Markdown sources in `obsidian-second-brain`,
  down-ranking superseded notes, and measuring local semantic recall (`/obsidian-retrieval-eval`, 0% to 77% top-10
  recall across 35 queries) avoid fact loss.
- [Andrej Karpathy Killed RAG. Or Did He? The LLM Wiki Pattern (Mandar Karhade)](https://pub.towardsai.net/andrej-karpathy-killed-rag-or-did-he-the-llm-wiki-pattern-7824d876e790) - An architectural analysis comparing traditional vector RAG pipelines against the compiled, static LLM Wiki pattern.
- [Best LLM wiki tools and databases for AI agents in 2026 (HydraDB on Medium)](https://medium.com/@hydra_db/llm-wiki-tools-88d2662a0801) - An architectural overview
  and comparative analysis examining trade-offs between Markdown-based LLM wikis and temporal graph database systems.
  Contrasts file-based compilation and human-inspectable vaults against dedicated database infrastructure for
  multi-hop reasoning, temporal tracking, and stateful agent memory layers.
- [Better Models Won’t Save Your Agent (Pinecone Blog)](https://www.pinecone.io/blog/introducing-nexus-knowledge-engine/) - A technical analysis on why vector search loops fail for agents, advocating for a pre-compiled context engineering layer.
- [Beyond RAG: How Andrej Karpathy's LLM Wiki Pattern Builds Knowledge That Actually Compounds (Plaban Nayak in Level Up Coding)](https://levelup.gitconnected.com/beyond-rag-how-andrej-karpathys-llm-wiki-pattern-builds-knowledge-that-actually-compounds-31a08528665e) - A conceptual breakdown of the compilation loop model in LLM Wikis. Explains why stateless RAG pipelines fail to accumulate learning over time, comparing vector search to an "amnesic assistant" and detailing the three-layer layout (raw, wiki, schema) required to support self-maintaining agent knowledge bases.
- [Beyond RAG: Knowledge That Compiles (Bailing Zhang on LinkedIn)](https://www.linkedin.com/pulse/beyond-rag-knowledge-compiles-bailing-zhang-vaumc/) - A conceptual primer examining the limits of stateless vector search and the necessity of compiled knowledge for complex agent behaviors. Reflects on a review of thirty-nine agent builds, showing that while plain RAG handles descriptive lookups, multi-step workflows require a structured, self-maintaining Markdown knowledge layer to prevent context decay.
- [From Agentic RAG to Compiled Knowledge: Why Karpathy's Wiki Idea Is Spreading (Dotzlaw Consulting)](https://dotzlaw.com/insights/ai-02-agentic-rag-to-compiled-knowledge/) - An architectural analysis of the industry convergence on compiled knowledge engines over expensive agentic RAG loops.
- [Karpathy's LLM Wiki Explained: Knowledge Graph, Ontology, RAG (Pebblous)](https://blog.pebblous.ai/report/karpathy-llm-wiki/en/) - A
  technical report evaluating Karpathy's LLM Wiki through the 20-year history of ontology engineering and knowledge
  representation (from OWL/SPARQL knowledge graphs to Markdown-based "Cheap Ontology"). Compares LLM Wikis, Vector RAG,
  Fine-Tuning, and GraphRAG across cost and scale thresholds, detailing why raw-data quality diagnosis is essential to
  prevent downstream hallucination cascades.
- [Karpathy's LLM Wiki Pattern: When Compiled Knowledge Beats RAG (Particula Tech)](https://particula.tech/blog/karpathy-llm-wiki-compiled-knowledge-vs-rag) - An architectural analysis contrasting runtime vector RAG pipelines against ahead-of-time LLM knowledge compilation. Explores how pre-compiled markdown structures eliminate chunk-boundary errors and embedding drift, proposing a hybrid enterprise architecture that routes stable core knowledge to a compiled wiki and volatile high-scale data to vector search.
- [Karpathy's LLM Wiki: Stop Re-Deriving, Start Compiling (Rohan Dave on Medium)](https://medium.com/@rohan.dave2688/karpathys-llm-wiki-stop-re-deriving-start-compiling-b6cfbdcbded4) - A
  comparative architectural analysis contrasting runtime vector retrieval against ahead-of-time LLM compilation.
  Evaluates the three-layer layout (raw, wiki, schema), outlines ingest-query-lint operational loops, and explores
  production scaling bottlenecks around memory lifecycle and staleness.
- [LLM Wiki Is Not a RAG Replacement - It's a Synthesis-Time Decision (Ranjan Kumar on Personal Blog)](https://ranjankumar.in/llm-wiki-synthesis-time-decision-rag-agentic-memory) - An architectural deep-dive analyzing why the LLM Wiki pattern does not replace vector RAG, but rather shifts the synthesis timeline. Explains the difference between ingest-time synthesis (compiling) and query-time synthesis (interpreting), outlines the "Synthesis Horizon" scaling cliff, and proposes a stratified corpus model.
- [LLM Wiki vs RAG: How an AI Actually Reads Your Documents, and When Each One Wins (Timothy Biondollo on Medium)](https://medium.com/@timbiondollo/llm-wiki-vs-rag-how-an-ai-actually-reads-your-documents-and-when-each-one-wins-c05cc332ee25) - A comparative analysis
  contrasting vector RAG, dynamic agent browsing, and pre-compiled LLM Wikis. Explains link traversal for multi-hop
  relational queries, cost and context-density trade-offs, and failure modes around staleness, non-deterministic
  relation extraction, passage citation drift, and faceted classification.
- [LLM Wiki vs RAG: The Karpathy Concept and Enterprise Reality (Emily Winks on Atlan Blog)](https://atlan.com/know/llm-wiki-vs-rag-knowledge-base/) - A comparative analysis of Karpathy's LLM Wiki approach against enterprise RAG systems. Discusses the trade-offs in token efficiency, access control, concurrency, and data freshness pipelines, outlining the additions (such as role-based permissions and transactional layers) needed to scale markdown-based memory vaults for team collaboration.
- [LLM Wiki: Understanding the New AI Knowledge Architecture (Dario Radečić on DataCamp Blog)](https://www.datacamp.com/blog/llm-wiki) - A conceptual primer contrasting traditional retrieval-first systems (vector RAG) with compilation-first systems (LLM Wikis), explaining the three-layer pipeline architecture, key tradeoffs (freshness, accuracy, maintenance, scalability), and real-world agent memory benefits.
- [Obsidian: Your AI Second Brain isn't Memory (Roan Brasil Monteiro)](https://medium.com/@roanmonteiro/obsidian-your-ai-second-brain-isnt-memory-and-here-s-the-architecture-that-actually-is-bf944929e144) - A deep-dive system design guide mapping out the engineering mechanics of an active knowledge compiler loop over passive vector RAG. Formulates why standard semantic search layers cause context decay, providing a clean blueprint for building deterministic, git-backed file topologies in plain Markdown.
- [RAG vs. Agent Memory vs. LLM Wiki: A Practical Comparison (visrow Medium)](https://medium.com/@visrow/rag-vs-agent-memory-vs-llm-wiki-a-practical-comparison-41a9a0dc4dec) - A comparative analysis of stateless vector RAG, stateful agent memory, and pre-compiled LLM Wikis.
- [RAG, LLM Wiki, Agentic Search: Differences, Costs and Use Cases (2026) (Pasquale Pillitteri)](https://pasqualepillitteri.it/en/news/1496/rag-llm-wiki-agentic-search-differences-costs-2026) - A comparative analysis of RAG, LLM Wikis, and agentic search architectures. Details their technical evolution from 2022 to 2026, compares build/operational cost structures ($15k–$200k for enterprise RAG/agents vs. $200–$500 compilation cost for wikis), and maps out specific enterprise use cases.
- [RAG, LLM Wiki, or Gbrain? How Your Agent Remembers Changes Everything (Yanli Liu on GOPUBBY)](https://ai.gopubby.com/rag-llm-wiki-or-gbrain-how-your-agent-remembers-changes-everything-56829e66725c) - A comparative architecture analysis contrasting traditional runtime RAG, compiled LLM Wikis, and Garry Tan's workflow-centric Gbrain framework to guide the choice of agent-optimized knowledge substrates.
- [The Hidden Flaw in Karpathy's LLM Wiki (Anand Lahoti on Medium)](https://foundanand.medium.com/the-hidden-flaw-in-karpathys-llm-wiki-e3a86a94b459) - An
  architectural critique diagnosing "knowledge base poisoning" when write-time wiki summaries become indexed sources.
  Contrasts write-time compilation against normal RAG retrieval failures and query-time synthesis, recommending
  immutable originals, span-cited structured extraction, and query-time answer synthesis to prevent silent drift.
- [What Is an LLM Wiki? The RAG Alternative (Zentor Blog)](https://zentor.ai/blog/what-is-llm-wiki) - An architectural analysis
  contrasting runtime vector retrieval with compile-at-ingest knowledge systems. Analyzes cost and latency trade-offs
  across synthesis versus lookup queries, provides an architectural breakdown of the nashsu/llm_wiki desktop app
  (two-pass analysis/generation ingestion, purpose.md steering, and four-signal knowledge graphs), and examines
  GPL-3.0 licensing implications alongside automated linting against knowledge drift.
- [Why Karpathy is Right: RAG is Dead, Long Live the Agentic Wiki (Epsilla Blog)](https://www.epsilla.com/blogs/karpathy-agentic-wiki-beyond-rag-enterprise-memory) - An enterprise analysis comparing flat-file Markdown wikis against database semantic graphs for corporate memory.
- [Wiki Memory (LangChain Blog)](https://www.langchain.com/blog/wiki-memory) - An architectural examination of the emerging wiki memory pattern, comparing file-based compilation against RAG loops.
- [Your RAG Has Amnesia — and Another Vector Store Won't Cure It (Roan Brasil Monteiro)](https://medium.com/@roanmonteiro/your-rag-has-amnesia-and-another-vector-store-wont-cure-it-8b1d1eb77470) - An article analyzing why
  traditional RAG pipelines fail to compile compounding knowledge. Proposes a persistent markdown memory layer
  inspired by the LLM Wiki pattern to support stateful context and trace provenance.
- [Your Second Brain Doesn't Need RAG, It Needs a Map (Fabio Yáñez Romero on Towards AI)](https://pub.towardsai.net/your-second-brain-doesnt-need-rag-it-needs-a-map-5feaca01b923) - An architectural essay
  contrasting chunk-based vector RAG with structured Markdown vaults and wikilink navigation maps. Explains how
  flat-file topologies and semantic folder paths preserve contextual integrity, enabling LLM agents with large
  context windows to traverse personal knowledge graphs without fragmented retrieval.

### Codebase and Developer Context

*Architectural articles exploring how to design, customize, and route codebase-specific context for AI coding agents.*

- [A Home for Personal Context (Duncan Davidson on O'Reilly Radar)](https://www.oreilly.com/radar/a-home-for-personal-context/) - An architectural essay on the hosting substrates and design principles of user-controlled agent memory. Analyzes the trade-offs of storing context vaults locally (flat-file Markdown/Git), on the web (REST/MCP over Cloudflare Workers), and on mobile devices (SwiftUI/iCloud), outlining seven core principles for durable, interoperable personal context.
- [Agents Don't Need Memory. They Need Documentation (Kevin Liao)](https://liao.gg/blog/agents-dont-need-memory) - An
  architectural essay arguing why conversational RAG memory plugins fail for AI coding agents. Contrasts
  similarity-based snippet recall with structured, git-versioned project documentation—exploring lean catalog
  discovery, in-place fact rewriting to prevent bloat, and codebase subindexes to eliminate blind exploratory search.
- [Andrej Karpathy's Fix for LLM Memory Works on Code Too (Yanli Liu on Medium)](https://medium.com/ai-all-in/andrej-karpathys-fix-for-llm-memory-works-on-code-too-9a9e38b18b4e) - An article analyzing the extension of the LLM Wiki pattern to software repositories. Discusses compiling codebase structure into SQLite databases via tree-sitter AST parsing and exposing symbol relationship graphs to coding agents over MCP servers.
- [Build a Second Brain for Your AI Coding Agents (Rick Hightower on Spillwave)](https://pub.spillwave.com/build-a-second-brain-for-your-ai-coding-agents-create-self-improving-loops-and-master-graph-64a874a7ba88) - An architectural guide on structuring persistent codebase memory for coding agents. Details harness engineering, deterministic write boundaries, tiered context disclosure, and graph-based self-improving loops to eliminate decision re-litigation and quality collapse.
- [Karpathy's LLM Wiki for a Software Team: What Breaks, and the Four Rules That Fix It (Emanuele Pugliese on PuglieseWeb)](https://www.puglieseweb.com/blog/karpathy-llm-wiki-for-a-software-team) ([GitHub](https://github.com/puglieseweb/architecture-as-truth)) - An
  architectural guide contrasting personal LLM Wikis with Architecture as Truth (AAT) across 60+ production
  repositories. Diagnoses four software-team failure modes (truth ownership, shifting code, agents rewriting specs to
  pass, and copy drift), defining four `AGENTS.md` rules, a `docs/` contract and decision layout, and zero-dependency
  Python PR checks enforcing amendment and provenance discipline.
- [Karpathy's LLM Wiki: Have Your Agents Write One for You and Your Team (Karl Wirth on Nimbalyst)](https://nimbalyst.com/blog/karpathy-llm-wiki-for-teams/) - An
  architectural article on turning coding agent sessions, plans, and code changes into a maintainer-edited project wiki
  for individuals and teams. Proposes a three-part inclusion filter for decisions, open questions, and principles,
  addresses multi-agent team concurrency and cascading link updates, and compares DIY Obsidian vaults with
  `nimbalyst-local/wiki` Git workflows.
- [LLM Wiki vs RAG for Internal Codebase Memory: Which Approach Should You Use? (MindStudio Blog)](https://www.mindstudio.ai/blog/llm-wiki-vs-rag-internal-codebase-memory) - A comparative guide analyzing the tradeoffs between RAG and flat-file LLM Wikis for codebase memory and agent context routing.
- [Load less, remember more (Jun Suzuki)](https://blog.junsuzuki.xyz/blog/load-less-remember-more) - An
  architectural essay on applying Karpathy's LLM Wiki pattern to production codebases at Wisetax via a `CLAUDE.md`
  knowledge router and session hooks. Contrasts one-shot codebase mapping against incremental "map-as-you-go"
  fog-of-war curation, highlights how rejected alternatives (constraint trails) get missed, and unifies wiki, skill,
  and codebase context patterns around spatial progressive disclosure and temporal compounding.
- [Long-Term Memory for AI Coding Agents: 7 Design Choices (Wallaby)](https://wallabytoken.com/blog/p/long-term-memory-ai-coding-agents) ([GitHub](https://github.com/Dawncoral/wallaby-memory)) - An
  architectural article detailing the seven design choices behind `wallaby-memory`, a repo-native Markdown memory and
  MCP layer (`MEMORY.md`, `NOW.md`, `LOG.md`, `INDEX.md`, `PROPOSALS.md`). Explores dated source-cited facts, stale
  reference alerts, section-level lookups (88.7% median token cut), human approval gates, `reconcile.py` drift
  audits, and LongMemEval-S/M results (98.8% / 97.8%).
- [OpenWiki 0.2 brings OKF to codebase documentation (LangChain Blog)](https://www.langchain.com/blog/openwiki-0-2-adds-okf-support) - The official announcement of OpenWiki 0.2, detailing its integration of the Open Knowledge Format (OKF) specification.
- [Share LLM Memory With Markdown Files In Git (Thiery Michel on Marmelab Blog)](https://marmelab.com/blog/2026/12/10/improving-llm-memory.html) - An
  engineering report on replacing append-only agent memories and stale ADRs with Git-versioned Open Knowledge Format
  (OKF) Markdown files reviewed in pull requests. Contrasts instruction files, built-in auto-memory, Cline memory
  banks, and external memory databases, shares lessons from building the `memnos` Datalog truth-maintenance MCP server,
  and details why agents editing Markdown directly under `.claude/rules/knowledge.md` with in-place concept updates
  and `knowledge/log.md` logs outperformed rigid structural conflict rules.
- [Superwiki: An LLM Wiki and Task Tracker for Claude Code, Codex, and Copilot CLI (Mehmet Şerefoğlu on Medium)](https://mehmetserefoglu.medium.com/superwiki-an-llm-wiki-and-task-tracker-for-claude-code-codex-and-copilot-cli-967d2681ad98) ([GitHub](https://github.com/mhmtsrfglu/superwiki)) - An
  architectural article detailing Superwiki, an open-source agent skill suite transforming a repository's `docs/` folder
  into an agent-maintained Markdown wiki and task tracker. Outlines directory structures (`index.md`, `log.md`, `raw/`,
  `wiki/`, `tasks/`, `plans/`), persistent `AGENTS.md` steering rules, subagent verification runs to minimize context
  costs, and integrations with Obsidian and an interactive HTML viewer.
- [The Seven-Layer Memory Graph for Coding Agents (Rajat S. Lakhina on Medium)](https://medium.com/@er.rajatlakhina/the-seven-layer-memory-graph-for-coding-agents-how-claude-code-graphify-obsidian-and-karpathys-798351961d0b) - An
  architectural article analyzing seven failure modes of memory loss in AI coding agents and proposing a layered
  memory graph. Synthesizes Claude Code session contexts, Graphify AST structural code maps, persistent Obsidian
  Markdown vaults, and Karpathy's LLM Wiki pattern to eliminate repetitive codebase rediscovery.
- [Your AI Agent Needs a Map: LLM Wiki vs README-Driven Documentation (Roman Dykyi on Medium)](https://medium.com/@dykyi.roman/your-ai-agent-needs-a-map-llm-wiki-vs-readme-driven-documentation-747e683c9ab4) - A comparative analysis examining how developers feed context to AI coding agents, contrasting project-mapping files (like README.md and CLAUDE.md) with compounding knowledge layers (LLM Wikis), and exploring token management, drift risks, and file-linking topologies.

### Digital Gardens and Public Notes

*Notes, digital gardens, and public wiki entries from personal knowledge bases detailing real-world implementations and critiques of the LLM Wiki pattern.*

- [LLM Wiki (Business Data Solutions AI-Wiki)](https://businessdatasolutions.github.io/ai-wiki/concepts/llm-wiki) ([GitHub](https://github.com/businessdatasolutions/ai-wiki)) - A public digital garden concept entry analyzing the
  architectural spectrum of LLM Wiki implementations (browser-only, KG-augmented, and database-backed). Details
  the three-layer layout (`raw/`, `wiki/`, `CLAUDE.md`), four operational primitives (Ingest, Query, Lint, Synthesize),
  lifecycle retention decay curves, and typed knowledge graph relationships.
- [LLM Wiki (DeveloPassion Digital Garden)](https://notes.dsebastien.net/30+Areas/33+Permanent+notes/33.02+Content/LLM+Wiki) - A digital garden
  note summarizing the LLM Wiki pattern. Covers the three-layer architecture, core operations (Ingest, Query, Lint),
  and outlines Steven Thompson's critique on compilation versus curation.
- [LLM Wiki (Kamenik Solutions)](https://kameniksolutions.com/garden/llm-wiki/) - A digital garden note summarizing the LLM Wiki pattern. Explains when to use compiled vaults over dynamic vector RAG, outlines the three core layers (raw sources, structured wiki, instruction schemas), and notes its trial as an organizational technique for agent-curated vaults.
- [LLM wiki (Tuck Labs)](https://tuckdatalabs.com/notes/llm-wiki/) - A public knowledge-base note on running Karpathy's
  LLM Wiki pattern in production, arguing for human promotion gates before unread agent drafts count. Recommends
  frontmatter review dates for staleness queries, deterministic lint scripts ahead of LLM contradiction checks,
  verifying technical notes against live systems rather than each other, encoding review fixes as rules, and archiving
  over deletion via Git history.
- [LLM Wiki (Wazoo Wiki)](https://wiki.wazoo.dev/LLM_Wiki/) - A public wiki entry in a personal knowledge base
  detailing the implementation of Karpathy's LLM Wiki pattern. Explores the shift from runtime RAG to compiled
  knowledge codebases, Farzapedia, declarative YAML-LD frontmatter, SHACL validation, SPARQL graph queries, and
  recursive learning systems.
- [LLM Wiki Pattern (Karpathy) (personal-vault on tomelam.com)](https://tomelam.com/compendium/personal-vault/utilities/theory/llm-wiki-pattern.html) - A
  public digital garden entry detailing the implementation of Karpathy's LLM Wiki pattern in a personal vault.
  Explores the three-layer layout, operational loops, keeping operational logs outside the published wiki reference
  layer, and contrasting traditional human-written Zettelkasten systems against agent-written, human-governed vaults
  with strict promotion gates.

### Scaling and Enterprise Systems

*Articles exploring scaling limits, context-window optimizations, concurrency, access governance, and enterprise architectures.*

- [A New Shape for Work (Notion)](https://www.notion.com/a-new-shape-for-work) - A field guide for building a shared
  enterprise context system and reusable AI agent workflows ("factories"). Explores moving past ephemeral chat threads
  and isolated local skills by combining structured object storage, core entity ontologies, cross-tool syncs, granular
  permissions, validation gates, and automated background maintenance to cure context rot across team knowledge bases.
- [Company Brain (YC RFS 2026): Four Builders, One Architecture (Alex Lockey)](https://www.alexlockey.com/writing/the-company-brain-four-builders-one-architecture/) - An architectural analysis of how four
  builders (Andrej Karpathy, Garry Tan, Hannah Stulberg, and Ramp) converge on a shared organizational AI memory
  architecture. Identifies five universal pillars—a structured store, a routing layer, skills as the unit of work,
  a writeback habit, and separating context from compute—while analyzing practical deployment hurdles, capture
  friction, and permission boundaries.
- [Company Brain for Enterprise AI: Why the Data Layer Decides Everything (Mayank Mudgal on Colrows)](https://colrows.com/blogs/company-brain-for-enterprise-ai/) - An architectural
  essay examining why standard document wikis, vector RAG, and MCP tool registries fail as enterprise company brains.
  Argues that organizational AI agents require meaning to be a compile-time concern, proposing a governed semantic
  layer of typed entities, versioned metric definitions, and verifiable policy constraints to eliminate query-time
  hallucinations and metric disagreements.
- [Company Brain, Part 2: Factual Memory (Ashwin Gopinath)](https://nanothoughts.substack.com/p/company-brain-part-2-factual-memory) - An
  architectural essay examining factual memory as the foundational layer of enterprise company brains. Argues against
  centralized repositories and naive RAG in favor of a semantic file system that maps artifact relationships, supports
  emergent memory from individual to team levels, and personalizes proactive context across IC, manager, and CEO roles.
- [Company Brain, Part 3: Interaction Memory (Ashwin Gopinath)](https://nanothoughts.substack.com/p/company-brain-part-3-interaction) - An
  architectural essay exploring interaction memory as organizational chain-of-thought. Examines how to capture unwritten
  rationale, fragile assumptions, and implied commitments from human conversations into an evolving context graph,
  using domain ontologies to surface conflicting team assumptions and prevent context loss for autonomous agents.
- [Company Brain, Part 4: Action Memory (Ashwin Gopinath)](https://nanothoughts.substack.com/p/company-brain-part-4-action-memory) - An
  architectural essay exploring action memory as the operational layer of enterprise company brains. Deconstructs action
  into four components—procedural, trigger, execution, and outcome memory—arguing that 'doing nothing is a first-class
  action' and outlining contextual guardrails that govern when autonomous agents should act, wait, or escalate.
- [Company Brain: What It Is and 5 Ways Teams Build One (Dexio)](https://dexio.wiki/guides/company-brain/) - An
  architectural guide breaking down five enterprise company brain architectures: enterprise search, document RAG,
  memory APIs, live MCP tool connectors, and agent-written Markdown wikis. Evaluates synthesis timing, token economics,
  multi-tenant failure modes, and schema design for shared organizational vaults.
- [Company Brain: Why Most Companies Have Data But No Memory (Ashwin Gopinath)](https://nanothoughts.substack.com/p/company-brain-why-most-companies) - An
  architectural essay exploring the structural requirements of enterprise company brains. Formulates a four-layer
  framework (factual memory, human communication, context graphs, and action coordination) to distinguish passive search
  from living organizational memory that preserves decision rationale, tradeoffs, and intent for autonomous agents.
- [Designing a Medium, Not a Tool (Gurden Batra on Civilizational Optionality)](https://civilizationaloptionality.substack.com/p/designing-a-medium-not-a-tool) - An
  architectural essay reframing the LLM Wiki as institutional learning infrastructure. Formulates three layers with
  distinct mutation rights (`raw/`, `wiki/`, and policy), separates tripartite authority (deterministic instruments,
  model interpretation, human Git authorization), details deployment gates for public/private visibility tiers, and
  explores lexical centre-of-mass metrics to detect unresisted conceptual drift.
- [From Obsidian Vault to Enterprise Company Brain: Where Agents Write, Branch and Merge (Simon Späti on ssp.sh)](https://www.ssp.sh/blog/from-obsidian-to-enterprise-company-brain/) ([GitHub](https://github.com/ssp-data/company-brain-crm)) - An
  architectural essay and demo comparing personal Obsidian vaults to enterprise company brains. Details how to adapt
  Karpathy's LLM Wiki pattern to multi-agent organizations using typed graph schemas as data contracts, open columnar
  object storage (Lance/DataFusion), and Git-style branch-and-merge workflows that enable concurrent agent writes while
  blocking conflicting updates for human review.
- [How to Build a Company Brain That (actually) Runs While You Sleep (Hila Shmuel on X)](https://x.com/HilaShmuel/status/2082198288061944311) - An
  architectural guide examining the transition from personal LLM wikis to scheduled, multi-agent company brains.
  Details access governance via scoped directory permissions, read-only external mounts (Google Drive, Notion),
  background cron maintenance loops, and agent-generated adaptive HTML interfaces using Cabinet.
- [How to Build a Knowledge Factory for AI Agents (Harrison Chase on LangChain Blog)](https://www.langchain.com/blog/knowledge-factory) - An
  architectural blueprint detailing how to build and maintain compounding enterprise knowledge for AI agents. Separates
  ephemeral task context from durable organizational knowledge (procedural skills, semantic company wikis, and data
  access schemas), outlining a division of labor where task agents flag missing information during execution and
  background curator agents continuously synthesize updates from raw sources, execution traces, and human review.
- [Karpathy's LLM Wiki v2: What to Keep](https://theaioperator.io/p/karpathys-llm-wiki-v2-what-to-keep) - A critical architectural teardown outlining the evolution of the LLM Wiki design pattern. Details the necessary shift from manual workflows to parallel background agent pipelines, explains how to replace heavy index rewrites with vector mapping arrays, and demonstrates how to implement a targeted JSON pre-routing layer to keep API context costs minimal as local vaults grow past thousands of nodes.
- [Karpathy's LLM Wiki: How It Works, and What a Team Needs to Add (Harbor)](https://gethrbr.com/blog/karpathy-llm-wiki) - An
  architectural essay analyzing the three layers and operations of Karpathy's LLM Wiki pattern, examining empirical
  studies on token trade-offs and index navigation limits, and detailing the governance primitives (ingestion gates,
  claim expiration dates, and served-versus-cited metrics) required when scaling to shared multi-agent team wikis.
- [LLM Wiki v2: What Breaks at Scale (Rohit Ghumare)](https://aiengineeringfromscratch.com/blog/llm-wiki-v2) - An
  architectural guide examining how flat markdown wikis degrade across thousands of sessions. Details memory lifecycle
  mechanics (confidence decay, Ebbinghaus retention curves, supersession), multi-tier consolidation, typed knowledge
  graphs, event-driven hooks, and hybrid search (BM25, dense vector, and graph traversal fused via RRF).
- [LLM Wiki: Karpathy's Pattern, Built for a Paying Client (Adam Sandler on The Viable Edge)](https://www.viableedge.com/blog/llm-wiki) - An
  architectural guide exploring how to adapt Karpathy's LLM Wiki pattern and Claude Code for client delivery. Details
  four key shifts for enterprise company brains: resolving conflicting client sources with provenance precedence rules,
  treating the schema as a contract, converting linting into structured retrieval test scorecards, and establishing
  autonomous handoff routines.
- [LLM Wiki: The Self-Updating AI Knowledge Base (Tericsoft Blog)](https://www.tericsoft.com/blogs/llm-wiki) - A conceptual primer analyzing the scaling of the LLM Wiki pattern to enterprise teams, detailing the compute cost tradeoffs (compile-time vs. query-time RAG), scheduled linting loops, access governance, version control integration, and agent memory architectures.
- [Meaning, Traversal, Reasoning, Action: The Graph Stack for Agentic AI (George Anadiotis in The Year of the Graph)](https://yearofthegraph.xyz/newsletter/2026/09/meaning-traversal-reasoning-action-the-graph-stack-for-agentic-ai-the-year-of-the-graph-newsletter-vol-32-autumn-2026/) - An
  architectural analysis examining the convergence of flat-file LLM wikis, formal ontologies, and context graphs.
  Explores Vault-LD (Markdown with W3C YAML-LD frontmatter), Google's OKF v0.2 trust signals, bitemporal agent memory
  properties, and syncing Neo4j graphs deterministically from markdown directories.
- [Notes from building CROW 2.0, a memory for documents and agents (Marco Sassarini on DEV Community)](https://dev.to/marcosassarini/notes-from-building-crow-20-a-memory-for-documents-and-agents-2046) - An
  engineering retrospective on scaling CROW 2.0 (`llmwiki2`), an open-source LLM Wiki engine and MCP memory layer.
  Details shifting folder routing, subject matching, and linking from LLMs to a typed classifier (63% token savings),
  adding an `fdatasync` write-ahead journal for 100 concurrent agents (8 ms writes), tracking `amends` and `replaces`
  update arcs in frontmatter, and pairing compiled wiki notes with BM25 source-passage retrieval on MultiHop-RAG.
- [Reimagining Karpathy's LLM Knowledge Base for enterprise teams (Christophe Pasquier on X)](https://x.com/Christophepas/status/2049855798226907502) - An architectural essay examining the requirements for adapting Karpathy's personal LLM knowledge base pattern to enterprise organizations, detailing multi-source automated ingestion, factual verification layers, and self-healing staleness detection.
- [Scale Karpathy's LLM Wiki with a Lightweight Graph (Zach Blumenfeld on Neo4j Blog)](https://neo4j.com/blog/agentic-ai/scaling-karpathy-llm-wiki-graph/) - An
  architectural deep-dive exploring how to overcome the file-system and context-window scaling bottlenecks of
  Karpathy's LLM Wiki pattern using a lightweight property graph. Details how modeling containment, section
  sequences, and wikilinks in Neo4j enables constant-time progressive retrieval, graph traversal, and GDS community
  detection across large Markdown vaults without index-time token costs.
- [Taking Karpathy's Wiki to Work (Knut Melvær on Sanity Blog)](https://www.sanity.io/blog/taking-karpathys-wiki-to-work) - An
  architectural essay analyzing how to scale Karpathy's LLM Wiki pattern into organizational context infrastructure.
  Examines content entropy, drift, and ownership through a ContentOps lens, detailing requirements for non-technical
  approval workflows, audit trails, pinned overrides that survive rebuilds, and multi-audience wiki compilation.
- [The Brain Stack: Second, Company, and Single Brain Explained (Vectorize)](https://vectorize.io/articles/brain-stack-second-company-single-brain) - An architectural
  guide unifying personal second brains, company brains, and multi-agent shared brains into a cohesive three-tier
  stack. Analyzes how a shared memory primitive applies across individual, team, and agent fleet scopes, explaining
  why naive RAG fails and detailing auto-consolidating memory, contradiction reconciliation, and multi-scope tagging.
- [The LLM Wiki at Scale: From Personal Research Tool to Production RAG (Michal Nasternak on Medium)](https://michalnasternak.medium.com/the-llm-wiki-at-scale-from-personal-research-tool-to-production-rag-247710a1284c) - An architectural analysis examining how to scale the LLM Wiki pattern to enterprise production. Details the bottlenecks of single index files once vaults grow past hundreds of pages, proposing session-level on-demand wiki compilation and per-user persistent knowledge layers to optimize synthesis quality, cost efficiency, and debuggability over traditional vector RAG.
- [The Missing Data Layer in LLM Knowledge Bases (Claudiu Dascalescu on Xata Blog)](https://xata.io/blog/llm-knowledge-bases) - An architectural primer proposing a dual-layer structure that pairs PostgreSQL (for transactional data/metrics) with a Markdown wiki (for qualitative context), detailing saved SQL queries, database branching, and agent skill configurations.
- [What Is a Company Brain? A Full Guide for 2026 (Slite)](https://slite.com/learn/company-brain) - An
  architectural guide by Christophe Pasquier tracing the evolution of company brains from personal second brains,
  enterprise search, and Karpathy's LLM wiki pattern to multi-agent organizational context layers. Contrasts personal
  memory vaults against company brains across access permissions, conflicting source resolution, and automated
  maintenance, providing an operational decision framework for teams deploying autonomous agents.
- [What Is a Company Brain? Definition, Examples, How to Build (Ashwin Gopinath on Sentra)](https://www.sentra.app/articles/what-is-a-company-brain) - An
  architectural guide defining the company brain category across five requirements: write-time comprehension,
  bi-temporal validity tracking, org-wide scope, commitment tracking, and proactive contradiction detection.
  Deconstructs four CoALA-derived memory layers (factual, interaction, reasoning, action) and outlines an
  implementation sequence to unify human and multi-agent context over MCP.
- [What Is an LLM Wiki and How to Build One for Your Team (Roop Reddy on Documentation.AI)](https://documentation.ai/blog/what-is-an-llm-wiki) - An
  architectural guide examining how to scale Karpathy's LLM Wiki pattern from individual vaults to collaborative team
  environments. Details managing context-window saturation past the 100-page threshold using integrated page search,
  establishing Git branch-and-merge review workflows for agent-drafted diffs, splitting human vs. model page ownership,
  and serving verified context to agents via Authoring and Reader MCP servers.
- [What Is an LLM Wiki? How to Build a Governed, Self-Improving Knowledge Layer for Enterprise AI (Jay Wilder on deepset Blog)](https://www.deepset.ai/blog/llm-wiki) - An
  enterprise architecture guide detailing how to harden and scale Karpathy's LLM Wiki pattern for production teams,
  drawing on lessons from deepset's internal Kosmos wiki. Contrasts classic RAG, LLM wikis, knowledge graphs, and
  agent memory, and outlines deterministic code controls—ingress redaction, citation-checked write gates, Git-backed
  versioning, and permission-filtered egress—alongside model-routing and eval-driven optimization loops.
- [What Karpathy's LLM Wiki is Missing (And How to Fix It)](https://dev.to/penfieldlabs/what-karpathys-llm-wiki-is-missing-and-how-to-fix-it-1988) (Penfield Labs) - A deep architectural critique outlining solutions for token scaling limits in file-based context stores, featuring code patterns for semantic deduplication and pre-commit syntax hooks to protect structural integrity.

### Tutorials and Setup Guides

*Practical setup walkthroughs, implementation blueprints, and step-by-step guides for constructing personal vaults.*

- [A free starter that makes your Obsidian vault AI ready (Sébastien Dubois)](https://www.dsebastien.net/make-your-obsidian-vault-ai-ready/) ([GitHub](https://github.com/dsebastien/ai-ready-starter)) - A
  guide introducing the MIT-licensed AI Ready Starter kit for Obsidian using only core Properties, Templates, and
  Bases. Details generating a plain-Markdown `VAULT.md` rules contract, running ten vault and Karpathy-style wiki
  skills (`wiki-create`, `wiki-ingest`, `wiki-ask`, `wiki-grow`, `wiki-check`, `wiki-graduate`), tracking
  confidence/maturity with human-only `reviewed` flags, and separating AI research wikis from human-owned notes.
- [Andrej Karpathy's LLM Wiki: Create your own knowledge base (Urvil Joshi on Medium)](https://medium.com/@urvvil08/andrej-karpathys-llm-wiki-create-your-own-knowledge-base-8779014accd5) - A step-by-step setup guide for building a personal LLM Wiki, outlining the three-layer vault architecture (raw sources, wiki nodes, and CLAUDE.md guidelines) managed via the Claude Code terminal agent and visualized in Obsidian.
- [Automate AI Second Brain (LLM Wiki Pattern) With Claude Code and Obsidian](https://medium.com/@tahirbalarabe2/automate-ai-second-brain-llm-wiki-pattern-with-claude-code-and-obsidian-38bc07c9214e) - An advanced guide transitioning the LLM Wiki pattern from interactive commands into an automated background operating system. Details how to orchestrate automated morning briefings and evening debriefs using Anthropic Cloud Routines, steer background agents with structured priority maps, and integrate live external context using Google Calendar and Gmail MCP servers.
- [Beyond Catastrophic Forgetting: How to Build an LLM Wiki for the Long Game (Part 1 of 3)](https://medium.com/artificial-intel-ligence-playground/beyond-catastrophic-forgetting-how-to-build-an-llm-wiki-for-the-long-game-8cea92f3868c) - A step-by-step guide to building a persistent, compounding markdown wiki using Claude Code and Obsidian on Windows. Outlines schema rules, ingestion pathways, and automated maintenance loops.
- [Beyond RAG: How I built a serverless AI LLM Wiki engine using OKF and AWS RODA (visrow Medium)](https://medium.com/@visrow/beyond-rag-how-i-built-a-serverless-ai-llm-wiki-engine-using-okf-and-aws-roda-straight-in-the-064a17c11489) - A guide on building a browser-based, serverless OKF wiki compiler using WebLLM and AWS Registry of Open Data.
- [Build a Personal Knowledge Base with Claude Code (Ketan Damle on Medium)](https://medium.com/@koriigami/build-a-personal-knowledge-base-with-claude-code-25d215b61822) - A
  step-by-step tutorial on constructing a Karpathy-inspired personal knowledge base using Claude Code over local
  Markdown. Details setting up the three-layer layout (raw sources, living wiki pages, and CLAUDE.md schema rules),
  advises starting small with a single domain to avoid migration churn, and explores relying on direct context-window
  reasoning over an active index for vaults under 100k tokens.
- [Build an AI Second Brain (LLM Wiki Pattern) With Claude Code and Obsidian](https://medium.com/@tahirbalarabe2/build-an-ai-second-brain-llm-wiki-pattern-with-claude-code-and-obsidian-fc41cc213d50) - A practical implementation blueprint executing the LLM Wiki pattern using Claude Code as a vault maintainer. Demonstrates how to configure text-based slash commands (`/ingest`, `/query`, `/lint`, `/log`) to manage the boundary lines between raw input stores and compiled concept nodes while establishing hard citation tracking across file line coordinates.
- [Build an LLM Wiki for Your AI Agents with myKG and Obsidian](https://medium.com/@senol.isci/build-an-llm-wiki-for-your-ai-agents-b993af38d7c4) - An implementation guide introducing the open-source `myKG` library to enforce type-safe ontologies in local vaults. Demonstrates how to run automated pipeline integrations for Claude Code using terminal skill configurations, establish explicit source traceability records, and configure numerical confidence tracking metrics to eliminate silent agent hallucinations.
- [Build an Obsidian Second Brain Every AI Agent Can Use (Eugeniu Ghelbur on The AI Operator)](https://theaioperator.io/p/build-an-obsidian-second-brain-every) - A
  complete setup manual for obsidian-second-brain across eight agent builds (Claude Code, Codex CLI, Gemini CLI,
  OpenCode, Grok Bot, Hermes, Pi, and Agent Skills) and MCP clients. Walks through installation, presets, 47 commands
  for ingestion and contradiction reconciliation, bitemporal facts, and scheduled nightly cleanup.
- [Build Your LLM Wiki: A Citizen Developer's Implementation Guide (HR Srinivas)](https://hrsrini.github.io/srinivas-writes/ai/llm-wiki-implementation.html) - A practical implementation guide
  and prompt template for domain practitioners and citizen developers to build a Karpathy LLM Wiki using Claude.
  Details a three-layer directory layout, a complete ready-to-run CLAUDE.md schema prompt, a three-session onboarding
  workflow, and starter kits for insurance, finance, and automation domains.
- [Building an LLM Wiki with OpenKnowledge: Practical Operations (maryo1994matsutake94)](https://medium.com/@maryo1994matsutake94/building-an-llm-wiki-with-openknowledge-practical-operations-7d5a6c9444cb) - A practical
  implementation walkthrough on building a local-first Karpathy LLM Wiki using OpenKnowledge and AI coding agents.
  Covers schema setup (`external-sources/`, `research/`, `articles/`, `index.md`, `log.md`), MCP bridging to Claude
  Code and Cursor, and executing automated ingestion, cross-linking synthesis, and continuous vault linting passes.
- [Building an LLM Wiki, Part 1 (Erik Evenson Blog)](https://www.erikevenson.net/building-an-llm-wiki-part-1.html) - A guide explaining how to implement the basic Karpathy pattern using Obsidian, its Local REST API, and Claude Code.
- [Building an LLM Wiki, Part 2 (Erik Evenson Blog)](https://www.erikevenson.net/building-an-llm-wiki-part-2.html) - An article detailing schema linting, staleness detection, contradiction handling, and search testing for LLM Wikis.
- [Building an LLM Wiki, Part 3 (Erik Evenson Blog)](https://www.erikevenson.net/building-an-llm-wiki-part-3.html) - A
  guide to isolating the wiki agent inside a disposable Linux container while keeping the Obsidian vault on the host
  behind its Local REST API (`host.docker.internal`) rather than a directory mount. Covers enforcing raw-file
  immutability in the HTTP client, preventing credential and `rm` blast-radius risks, evaluating the Docker-socket
  trade-off, and snapshotting container memory back into the vault.
- [Building an LLM Wiki: From Karpathy's Gist to a Working CLI (Dik Rana)](https://dikrana.dev/blog/building-an-llm-wiki/) - An
  implementation guide detailing how to build a standalone TypeScript CLI (`wiki-cli`) using Bun and the Claude Code
  Agent SDK. Explains how to synthesize knowledge on write over plain Markdown and JSONL logs, hook into agent sessions
  for silent two-phase auto-capture, configure schema-based quality bars, and automate self-healing health checks with
  `wiki lint --fix`.
- [Building an Offline-Local, Multi-Vault LLM Wiki for Obsidian (Paul Hackenberger on Medium)](https://paul-hackenberger.medium.com/building-an-offline-local-multi-vault-llm-engine-for-obsidian-5de473878c4f) - A practical implementation guide
  for constructing a private, offline multi-vault LLM Wiki in Obsidian. Details an air-gapped local AI stack (Qwen for
  reasoning and conflict resolution, Gemma for vision, and DeepSeek-OCR-2 for PDFs via oMLX), a two-layer directory
  layout separating raw inbox drops from living wiki nodes (`concepts/`, `persons/`, `timeline.md`, `index.md`),
  automated `/wiki-sync` ingestion with source citations, cross-vault synthesis via `/wiki-report`, and a TypeScript
  lifecycle hooks plugin (`commandHooks.ts`).
- [Claude Code + Obsidian: Build Karpathy's LLM Wiki From Your ChatGPT History (Artyom Shimanski on DEV Community)](https://dev.to/ashimanski/claude-code-obsidian-build-karpathys-llm-wiki-from-your-chatgpt-history-2dbn) - A practical walkthrough
  for converting conversational ChatGPT data exports into a compounding Karpathy LLM Wiki using Claude Code and
  Obsidian. Outlines parsing non-linear message trees from `conversations.json` into linear Markdown files under
  `raw/chatgpt/`, structuring vault schemas in `CLAUDE.md`, and running automated ingestion loops that synthesize
  accumulated insights into atomic, cross-linked concept nodes with provenance citations.
- [Compiling knowledge, not retrieving it (Roan Brasil Monteiro)](https://medium.com/@roanmonteiro/compiling-knowledge-not-retrieving-it-a-hands-on-deep-dive-into-llm-wiki-compiler-a495523a8085) - A code-level implementation guide detailing the software architecture of the `llm-wiki-compiler` engine. Walks through the step-by-step orchestration of a multi-model text compilation loop, local workspace linting rules, and inline source-provenance tracking without vector databases.
- [Hermes LLM Wiki: How to Set Up Karpathy's LLM Wiki in Hermes Agent (Julian Goldie on Goldie Agency)](https://goldie.agency/hermes-llm-wiki/) - A
  practical setup walkthrough for running Karpathy's LLM Wiki pattern using Hermes Agent and its bundled `llm-wiki`
  skill. Details directory layouts (`SCHEMA.md`, `entities/`, `concepts/`, `queries/`), automated ingestion and linting
  routines, pairing with Obsidian, and setting up headless continuous synchronization via `obsidian-headless`.
- [How Row-Bot Uses a Local Knowledge Graph for Private AI Memory (Syd Sachar)](https://x.com/SydSachar/status/2067205476421341647) - A technical guide explaining how Row-Bot compiles local-first memory into an Obsidian-compatible wiki graph.
- [How to Build a Karpathy-Style LLM Wiki? (How To Institute)](https://www.howto.institute/how-to-karpathy-llm-wiki) - A
  step-by-step recipe for building a Karpathy-style LLM Wiki with Claude Code, Obsidian, and git. Covers a
  copy-pasteable `CLAUDE.md` schema with five page types, local Web Clipper image downloads, `qmd` hybrid search
  past 100 sources, and mitigations for wiki poisoning and cognitive outsourcing.
- [How to Build a Second Brain You Can Actually Trust Using myKG and Obsidian (Senol Isci on Medium)](https://medium.com/@senol.isci/how-to-build-a-second-brain-you-can-actually-trust-52ac621188b7) - A guide addressing facts and hallucination risks when extracting knowledge graphs with LLMs. Introduces myKG configurations using confidence-scoring metrics, strict source attributions, pre-extraction schema validation gates, and tunable trust thresholds to build verifiable personal Obsidian wikis.
- [How to Build an AI Brain That Never Forgets](https://saranfn.substack.com/p/how-to-build-an-ai-brain-that-never) - A practical implementation blueprint detailing how to build an air-gapped, local Obsidian memory vault. Walks through extracting conversational data streams from proprietary web platforms, configuring root-level orchestration instructions (`CLAUDE.md`), and deploying background automation scripts to sync data sources and log daily workflow progress.
- [How to build an AI second brain that doesn't go stale (Scribelet Blog)](https://scribelet.app/blog/ai-second-brain-setup) - A guide adapting the CODE and PARA frameworks for AI workflows, highlighting knowledge decay, semantic auto-linking, and Model Context Protocol (MCP) integrations.
- [How to Build an LLM Knowledge Base (DAIR.AI)](https://academy.dair.ai/blog/how-to-build-an-llm-knowledge-base) - A practical workshop guide defining a standard local directory architecture and outlining repeatable agentic compiler patterns.
- [How to Build an LLM Wiki (Arthur Reimus on Ylang Labs)](https://ylanglabs.com/blogs/llm-wiki) - An architectural guide
  and implementation blueprint detailing a disciplined operating contract for LLM Wikis. Outlines deterministic
  intake with source manifests and content hashes, structured page types (`topics/`, `entities/`, `decisions/`,
  `contradictions/`, `candidates/`), diff-producing ingestion passes, and an answer writeback protocol.
- [How to Build an LLM Wiki From First Principles (Paul Iusztin on Decoding AI)](https://www.decodingai.com/p/build-llm-wiki-first-principles) ([O'Reilly Radar](https://www.oreilly.com/radar/build-an-llm-wiki-from-first-principles/)) ([GitHub](https://github.com/decodingai-magazine/llm-wiki-workshop)) - A
  three-phase implementation blueprint constructing an LLM Wiki as a file-based knowledge graph. Explores 2-source
  recurrence thresholds for entity and concept promotion, Open Knowledge Format (OKF) frontmatter schemas, deterministic
  Python index generation, a 3-step progressive disclosure query ladder, and multi-source ingestion adapters.
- [How to Build Karpathy's LLM Wiki: The Complete Guide to AI-Maintained Knowledge Bases (Dylan Boudro on Starmorph)](https://blog.starmorph.com/blog/karpathy-llm-wiki-knowledge-base-guide) - A comprehensive setup walkthrough detailing the three-layer LLM Wiki architecture, outlining the ingest/query/lint workflows, and providing a production-ready CLAUDE.md schema template for Obsidian and Claude Code integration.
- [How to Build Your Agentic Knowledge Base (after 16 months of running my own) (Chris Lettieri on Bits of Chris Substack)](https://bitsofchris.com/p/how-to-build-your-agentic-knowledge) - A practical implementation guide outlining a three-layer folder structure (inbox, notes, map) to let a knowledge vault taxonomy emerge organically, detailing the standard eight components of agentic vaults and the scaling progression path.
- [Karpathy's LLM Wiki: How a Local Folder Gives Claude a Lasting Memory of Your Work (Finley on FoxAI World)](https://foxaiworld.com/karpathy-llm-wiki-second-brain-claude-folder/) - A
  practical guide breaking down the three-layer LLM Wiki architecture (raw sources, compiled pages, schema) and core
  routines (ingest, query, lint). Outlines a setup recipe for bootstrapping a local Claude knowledge base from exported
  chat history, and examines scaling limits (~100 sources) alongside local storage and cloud privacy trade-offs.
- [LLM Knowledge Bases (DAIR.AI)](https://academy.dair.ai/blog/llm-knowledge-bases-karpathy) - A detailed breakdown of the four-phase compilation pipeline (Ingest, Compile, Query, Lint) with architecture diagrams and implementation workflows.
- [LLM Wiki (2026): Karpathy's Pattern and How to Build One (Ashwin Gopinath on Sentra)](https://www.sentra.app/articles/karpathy-llm-wiki) - A
  practical implementation guide and starter template breaking down the three layers (sources, wiki, schema) and core
  operations (ingest, query, lint) of Karpathy's LLM Wiki. Includes a copy-pasteable CLAUDE.md/AGENTS.md schema for
  Claude Code or Codex, an Obsidian setup walkthrough, and an architectural analysis of team scaling bottlenecks.
- [LLM Wiki 1: Building a Minimal LLM Wiki (Ken Moriwaki)](https://medium.com/@ken.moriwaki/building-a-minimal-llm-wiki-19a2fb0e9ac7) - A three-part implementation series on building a minimal Markdown knowledge base and maintaining it with agents.
- [LLM Wiki 2: Visualising an LLM Wiki in Obsidian (Ken Moriwaki)](https://medium.com/@ken.moriwaki/visualising-an-llm-wiki-in-obsidian-0e9ec9a4fb04) - The second part of a practical series exploring how to visualize and inspect compiled Markdown wikis inside Obsidian.
- [LLM Wiki 3: From LLM Wiki to Agentic Knowledge Maintenance (Ken Moriwaki)](https://medium.com/@ken.moriwaki/from-llm-wiki-to-agentic-knowledge-maintenance-8a71500aabb9) - The third part of a series outlining how to transition static Markdown wikis to autonomous agentic maintenance workflows.
- [LLM Wiki for Notion: Building a Claude-Powered Second Brain with a 3D Knowledge Graph (IVGraph)](https://ivgraph.com/journal/second-brain-llm-notion-claude-code/) - A guide on building a Claude-powered LLM Wiki from Notion databases using MCP and 3D knowledge graph visualizations.
- [LLM Wiki in Obsidian: Set Up Karpathy's Pattern in a Vault (Dexio)](https://dexio.wiki/guides/llm-wiki-obsidian/) - A
  practical setup guide for implementing Karpathy's LLM Wiki pattern in an Obsidian vault. Details folder layout,
  attachment routing, writing schema contracts (SCHEMA.md, CLAUDE.md, AGENTS.md), configuring maintainers
  (Claude Code, Hermes Agent, Obsidian plugins), and tailoring graph view filters for knowledge auditing.
- [LLM Wiki Local (Local LLM) (Part 2 of 3)](https://medium.com/artificial-intel-ligence-playground/llm-wiki-local-locall-llm-part-2-88ecfa2cf6c2) - A tutorial on configuring a fully local-first LLM Wiki using llama.cpp and Opencode on Windows. Demonstrates manual environment wiring, setting up AGENTS.md instructions as standard operating procedures, and deploying custom scripting gates to manage local data compilations.
- [LLM Wiki Local: The Hybrid Engine and the PDF Bridge (Part 3 of 3)](https://medium.com/artificial-intel-ligence-playground/llm-wiki-part-3-the-hybrid-engine-and-the-pdf-bridge-2ece8d831b5f) - A tutorial on constructing a hybrid ingestion engine for local LLM Wikis on Windows. Focuses on resolving formatting issues with large PDF documents using a custom Python script (the PDF Bridge) and routing local traffic via the Bifrost gateway.
- [LLM Wiki: Turn Documents Into an Organized Knowledge Base with AI (PyShine)](https://pyshine.com/LLM-Wiki-Turn-Docs-Into-Organized-Knowledge-Base/) - A
  technical walkthrough and architectural analysis of the nashsu/llm_wiki desktop application. Details its two-step
  chain-of-thought ingest pipeline, Louvain community graph clustering, LanceDB vector search, and four-phase
  context-assembly retrieval pipeline.
- [LLM Wiki: Your Self-Building Personal Knowledge Base (Mohamed-Amine Romdhane)](https://romdhane.fr/blog/llm-wiki) - A
  comprehensive setup guide and technical walkthrough for the cross-platform Nash Su LLM Wiki desktop application.
  Details its two-step chain-of-thought ingestion pipeline (analysis pass and file generation), Obsidian-compatible
  vault layout, Louvain community knowledge graph, optional LanceDB vector hybrid retrieval, and local HTTP API.
- [OpenWiki: Persistent Context for Your Codebase and Documents (Sudhakar Punniyakotti on DEV Community)](https://dev.to/sudhakar_punniyakotti/openwiki-persistent-context-for-your-codebase-and-documents-1n43) - A
  hands-on setup guide and operational walkthrough for OpenWiki 0.9.0. Explores codebase wiki generation with Open
  Knowledge Format (OKF v0.2) structures, Grounded Claims linking facts to source code lines, and daily GitHub Actions
  maintenance PRs. Also details personal document mode using Notion, Gmail, Slack, and MCP connectors, alongside agent
  steering patterns, multi-repo workspaces, and scaling trade-offs.
- [Readers Asked for My LLM Wiki Skill. Here's a Template You Can Make Your Own (Mark Chen on Medium)](https://medium.com/@markchen69/readers-asked-for-my-llm-wiki-skill-heres-a-template-you-can-make-your-own-8b685cdfd77e) - A
  practical tutorial and customizable template for building an LLM Wiki using Claude Code. Outlines a
  beginner-friendly three-layer architecture (immutable sources in `raw/`, model-maintained markdown in `wiki/`, and
  steering rules in `CLAUDE.md`), detailing repeatable ingest, query, and linting procedures while preserving human
  curation oversight.
- [Standardizing Agent Memory: Building a Self-Updating Codebase Knowledge Graph with Google’s OKF (Udaykiran Estari on Medium)](https://medium.com/data-science-collective/stop-wasting-llm-tokens-building-a-self-updating-codebase-knowledge-graph-with-okf-20284060c1b1) - A configuration guide detailing how to build a git-hook-triggered pipeline to keep an OKF knowledge graph in sync. Demonstrates how to automatically compile, link, and lint repository context with every commit to serve pre-warmed context to agents.
- [Supercharging LLM Wiki with Knowledge Graphs: Build a Self-Evolving Research System](https://support.noduslabs.com/hc/en-us/articles/26724863249180-Supercharging-LLM-Wiki-with-Knowledge-Graphs-Build-a-Self-Evolving-Research-System) ([Video](https://www.youtube.com/watch?v=yYSTsKo8moU)) - A guide and video tutorial detailing how to integrate network analysis and knowledge graphs into an LLM Wiki. Uses InfraNodus and Obsidian to identify conceptual clusters, map structural gaps, and direct agents (via custom skills in Claude Code) to formulate research questions that resolve disconnected topics.
- [The Enterprise LLM Wiki: Scaling Karpathy's Pattern to Your Org (Falconer Guides)](https://falconer.com/guides/enterprise-llm-wiki-karpathy/) - A guide on scaling the LLM Wiki pattern to organizations, detailing tool-native ingestion and drift detection.
- [The Wiki That Reads for You: Studying AI Behind Glass (Guilherme Salgueiro on Outcome Bias)](https://outcomebias.com/writing/wiki-that-reads-for-you) - Shows
  how to build a research wiki in three stages, from one document to a maintained collection and then to parallel
  research. The Claude Mythos Preview example shows how three assistants helped turn eight sources into a brief
  readers can check against the originals.
- [Turn Saved Sources Into a Maintainable Wiki with Karpathy LLM Wiki (Buda)](https://buda.im/blog/karpathy-llm-wiki-source-backed-knowledge) - A
  practical setup walkthrough and workflow guide for running the Karpathy LLM Wiki skill on Buda AI. Details the
  separation of immutable raw sources and compiled markdown articles, cascading updates for disputed and outdated
  claims, read-only query routing, and evidence verification via `check_evidence.py`.
- [Turning Karpathy's LLM Wiki Idea into a Kiro Setup (AWS Builder Center)](https://builder.aws.com/content/3DDSTQuCtKJgJg0GMhAaaY9RTUj/turning-karpathys-llm-wiki-idea-into-kiro-setup) - A configuration guide detailing how to implement Andrej Karpathy's LLM Wiki pattern in the Kiro AI IDE. Explores configuring three-layer vault directories, defining system steering instructions, automating raw source ingestion via fileCreated event hooks, and running one-click health linting to prevent structural drift.
- [We Took Karpathy's LLM Wiki and Wired It to the Live Web (Ilan Chemla on Nimbleway)](https://www.nimbleway.com/blog/we-took-karpathys-llm-wiki-and-wired-it-to-the-live-web) ([GitHub](https://github.com/Nimbleway/agent-skills)) - A
  tutorial and architecture case study demonstrating how to feed live web search and structured extraction directly
  into an LLM Wiki compilation pipeline. Uses Claude Code agent skills to compile multi-source research into an
  Obsidian-compatible markdown vault (`~/.nimble/memory/`), illustrated with domain vaults across tech ecosystem
  intelligence and healthcare market analysis.
- [What Is an LLM Wiki? Karpathy's Pattern and How to Build One (Andrii Danylchenko on IVGraph)](https://ivgraph.com/journal/what-is-llm-wiki/) - A
  seven-step implementation guide with copy-pasteable prompts for building an LLM Wiki using Claude Code, Codex,
  Obsidian, or Notion MCP. Covers schema interviews, source ingestion, two-commit Git reviews, filing answers back into
  `wiki/answers/`, read-only weekly lint reports, `qmd` scaling, and prompt-injection guardrails for clipped sources.
- [What Is Andrej Karpathy's LLM Wiki? How to Build a Personal Knowledge Base With Claude Code (MindStudio Blog)](https://www.mindstudio.ai/blog/andrej-karpathy-llm-wiki-knowledge-base-claude-code) - A beginner-friendly tutorial for setting up a local Obsidian vault and querying it using the Claude Code terminal client.
- [Your Second Brain Is a Graveyard. Make It Agent Memory. (Decoding AI)](https://www.decodingai.com/p/llm-wiki-agent-memory) - A guide on building an AI Research OS memory layer to compile notes and web sources into a queryable wiki for agents.

## Case Studies and Retrospectives

*Real-world production case studies, domain-specific implementations, enterprise deployments, and empirical
architecture audits.*

### Personal Second Brains and Workflows

*Personal vault architectures, individual developer routines, voice and mobile capture workflows, and multi-month
operational retrospectives.*

- [A Guest Post From Jibot (Joi Ito's Web)](https://joi.ito.com/weblog/2026/04/20/jibot.html) ([Architecture](https://jibot.md/learnings/architecture)) ([Gist](https://gist.github.com/Joi/120f86eb39758ef75deb5e6145e5a717)) - A
  production retrospective tracing how Joi Ito's 4,300-file Obsidian personal wiki (`jibrain`) paired with a NanoClaw
  agent (`jibot`) evolved from his 2003 IRC bot into a multi-channel intake manager across bookmarks, meetings, PDFs,
  Telegram, Slack, and email, incorporating provenance logs, reweave contradiction checks, and query writeback from
  Karpathy's gist.
- [A Self-Maintaining Second Brain Your AI Agent Reads (Tuana Irkey on Medium)](https://medium.com/@tuirkey/a-self-maintaining-second-brain-your-ai-agent-reads-5e2dbe9bdeef) ([GitHub](https://github.com/tuirk/Kompl)) - An
  engineering case study detailing the architecture of Kompl, an open-source compounding LLM Wiki. Explores
  replacing query-time vector RAG with a compile-at-ingest pipeline, utilizing local NLP and deterministic rules to
  constrain LLM writes, tracking conflicting source claims in dedicated Disputed sections, and exposing the compiled
  wiki to external AI coding agents via an integrated MCP server.
- [A Voice-First Extension of Karpathy's LLM Wiki (Kieran Adair)](https://medium.com/@kieran_adair/a-voice-first-extension-of-karpathys-llm-wiki-8aa61a38657a) - A case study outlining a voice-first
  ingestion pipeline for the LLM Wiki pattern. Details how to utilize mobile audio recordings, Whisper API
  transcriptions, and local LLM processing to transcribe spoken thoughts and automatically compile them into a
  structured Obsidian wiki.
- [An LLM wiki changed how I work (Casey Newton on Platformer)](https://www.platformer.news/karpathy-llm-wiki-journalism-productivity/) - A case study by tech journalist Casey Newton detailing his experience building a personal "beat wiki" inspired by Andrej Karpathy. Explores how using an LLM to process and synthesize source materials into a structured, self-updating Obsidian-compatible Markdown wiki serves as a valuable research assistant, streamlining beat reporting and productivity.
- [Build your AI Brain (Leo Alexandru)](https://leoalexandru.substack.com/p/158-build-your-ai-brain) - A comprehensive production case study implementing a customized Karpathy LLM Wiki using the Claude Code CLI. Outlines a five-layer folder taxonomy, a flat permanent note topology, and a twelve-part modular agent skill ecosystem (`.claude/skills/`) to drive automated multi-stream file compilation (`/wiki-compile`), structural link linting (`/wiki-lint`), and contextual content generation.
- [Context Beats Tools: Reading a Memory Back (Part 3 of 4) (Brett Washington on Medium)](https://medium.com/@skooliano/context-beats-tools-reading-a-memory-back-03736c19b312) - Part 3 of a 4-part series analyzing the read layer of an agentic wiki, explaining why feeding structured, pre-compiled markdown contexts back into context windows outperforms multi-round tool loops, and detailing index-first query routing.
- [Engineers use markdown wikis as lightweight memory for Codex, Claude Code, and Hermes (AI Primer)](https://www.ai-primer.com/engineer/stories/markdown-agent-memory-openwiki-pattern) - A collection of case studies on how developers use local folders, cron jobs, and MCP servers to serve as agent memory.
- [Everything You Save Online, Cataloged Like a Library (Tuana Irkey on Medium)](https://medium.com/@tuirkey/everything-you-save-online-cataloged-like-a-library-2f9cb9e06b68) ([GitHub](https://github.com/tuirk/pre-KOMPL)) - An
  engineering case study introducing pre-KOMPL, a personal bookmark catalog designed to precede LLM Wiki compilation
  loops. Explores applying classical library science principles (Cutter's catalog objects, FRBR/BIBFRAME entity
  modeling, MARC access points, and Ranganathan faceted classification) to personal saves across browsers, X, and
  notes, combining local SQLite BM25 indexing with agent skills for faceted retrieval and dead-link tracking.
- [From Chat Memory to Knowledge Graph: My LLM Wiki Experiment (Chris Crosland-Taylor on Medium)](https://medium.com/@chriscroslandtaylor/from-chat-memory-to-knowledge-graph-my-llm-wiki-experiment-66754ab8a571) - A
  personal case study detailing the shift from ephemeral chat histories and vector RAG toward a persistent LLM Wiki.
  Explores ingesting raw notes into structured Markdown files, leveraging agentic skills for continuous compilation,
  and integrating a Neo4j property graph backend to support multi-hop relational queries.
- [From Karpathy's LLM Wiki to a Working Second Brain: My Implementation w/ Amazon Quick Desktop](https://www.doit.com/blog/llm-wiki-second-brain-implementation) - Dima Kramskoy's step-by-step production review of a local flat-file LLM wiki automated via Amazon Quick Desktop and served locally using MkDocs. Details a four-tier ontology schema (concepts, entities, projects, sources) and implements an elegant visual diff-approval ingestion pipeline that treats the agent as a local workspace code contributor while preserving absolute human state control.
- [From Second Brain To LLM Wiki: How I Built a Compounding Knowledge Base with AI (Ian Forster on IMF Software Blog)](https://blog.imfsoftware.com/post/llm-wiki/) - A case study describing a transition from a traditional Logseq PARA second brain to an AI-maintained compounding wiki, detailing the three-layer layout (sources, wiki, schema) and three core compiler operations (ingest, query, lint).
- [From Second Brains To Compounding Intelligent Knowledge Bases (Robin Good on TRUST-able)](https://robingood.substack.com/p/from-second-brains-to-llm-wiki-knowledgebases-the-curator) - An essay examining the transition from personal document indexing to compiled sense-making engines. Evaluates how Tali Režun's open-source Curator application implements Karpathy's LLM Wiki pattern to build private, compounding knowledge architectures.
- [From Watch Time to Wiki Source: Turning YouTube into LLM-Ready Knowledge (Chris Crosland-Taylor on Medium)](https://medium.com/@chriscroslandtaylor/from-watch-time-to-wiki-source-turning-youtube-into-llm-ready-knowledge-ca1f95c0d417) - A
  practical case study detailing a capture pipeline that converts YouTube video streams into structured Markdown
  source evidence. Explores Slack-triggered automation, yt-dlp audio extraction, local speech-to-text transcription,
  and publishing formatted transcripts into an immutable raw/ directory for downstream agent synthesis.
- [How I Built a Second Brain That Builds Itself (Alex Lockey)](https://www.alexlockey.com/writing/knowledge-base-system/) - A personal case study detailing an
  operational autopilot (AFCS) built over Karpathy's LLM knowledge base pattern to run four businesses. Highlights
  the critical compound loop of filing answers back into Markdown context, using strict quality review gates between
  drafts and permanent memory to prevent compounding noise, and keeping context sovereign so AI tools remain
  interchangeable.
- [How I gave Claude Code memory without a vector DB (Eugeniu Ghelbur on The AI Operator)](https://theaioperator.io/p/how-i-gave-claude-code-memory-without) - A
  case study on replacing vector stores with a bounded `UserPromptSubmit` recall hook over a 1,700+ note Markdown
  vault (`obsidian-second-brain`). Details a 4-note (~900-character) injection budget, low-confidence abstention,
  fail-closed JSONL audit logging, and reusing pre-built lexical indexes with freshness and supersession reranking.
- [HUGE update on obsidian-second-brain: The Architect (Eugeniu Ghelbur on The AI Operator)](https://theaioperator.io/p/huge-update-on-obsidian-second-brain) - A case study detailing Ghelbur's Architect update to the obsidian-second-brain CLI tool. Explains how the system was expanded from compiling personal notes to parsing and documenting codebases inside the Markdown vault, detailing pipeline structures and context alignment.
- [I am building a private synthetic wiki factory. Here is how and why. (Victor Golovin Blog)](https://www.glvn.me/blog#i-am-building-a-private-synthetic-wiki-factory-here-is-how-and-why) - An
  article detailing a multi-model pipeline compiling technical source materials into a SQLite-managed synthetic wiki.
- [I Built a Graph Explorer for Obsidian Bases. Here's Why LLM Wikis Need a Visual Layer (Sébastien Dubois)](https://www.linkedin.com/pulse/i-built-graph-explorer-obsidian-bases-heres-why-llm-wikis-dubois-m1pme/) - A case study explaining the
  design of the Graph Explorer Base View plugin. Details why flat markdown lists are hard to curate at scale and how
  visual nodes colored by confidence, maturity, and explored status aid human oversight.
- [I built Karpathy's LLM Wiki as a product — the hard part was stopping the LLM from writing (Frank Chu on DEV Community)](https://dev.to/frankchu/i-built-karpathys-llm-wiki-as-a-product-the-hard-part-was-stopping-the-llm-from-writing-819) ([GitHub](https://github.com/frankchu91/mindbase-llm-wiki)) - An
  engineering case study detailing the construction of MindBase, an open-source, local-first LLM Wiki implementation.
  Explores architectural mechanisms designed to safely constrain LLM write permissions: strict Zod schema action
  boundaries preventing edits to raw sources, mandatory human checkbox approvals for ingest plans, tool-restricted
  builder agents with atomic snapshots and a 400-line cap, deterministic on-disk quote verification for contradiction
  linting, and single-shot JSON completions optimized for small local models.
- [I built this for myself. Then 1,374 strangers cloned it: How I gave Claude Code memory without a vector DB (Eugeniu Ghelbur on The AI Operator)](https://theaioperator.io/p/i-built-this-for-myself-then-1374) - A follow-up case study on the launch and open-source reception of the obsidian-second-brain CLI tool. Focuses on the compound effect of sharing personal AI integrations and details how to provide Claude Code with long-term memory capabilities without relying on third-party vector databases.
- [I Found a Full LLM Wiki App. So I Built the Smaller Thing I Actually Needed (Mark Chen on Medium)](https://medium.com/@markchen69/i-found-a-full-llm-wiki-app-so-i-built-the-smaller-thing-i-actually-needed-62c629b3c8d2) - A
  personal implementation reflection contrasting heavy desktop LLM Wiki applications with a minimalist, terminal-first
  setup. Explains the rationale for avoiding UI overhead and application lock-in by maintaining a lightweight
  three-layer vault via Claude Code and plain Markdown.
- [I Gave My AI a Memory. Here’s How I Built It (Part 1 of 4) (Brett Washington on Medium)](https://medium.com/@skooliano/i-gave-my-ai-a-memory-heres-how-i-built-it-401a89dbf330) - A senior engineering leader's case study introducing his journey to build a compounding personal knowledge system, detailing why vector search RAG decays for agent context and illustrating the initial setup of an LLM-curated memory vault.
- [I Rebuilt Karpathy's LLM Wiki. Here's What I Learned (Eugeniu Ghelbur on The AI Operator)](https://theaioperator.io/p/i-rebuilt-karpathys-llm-wiki-heres) - A personal retrospective exploring the construction of the Obsidian Second Brain CLI tool. Details the practical limitations of raw vector RAG for coding agents, outlines lessons learned around prompt routing and context persistence, and offers a blueprint for building folder-native knowledge layers in plain Markdown.
- [I Run My Second Brain on Four AI CLIs (Eugeniu Ghelbur on The AI Operator)](https://theaioperator.io/p/i-run-my-second-brain-on-four-ai) - A
  case study on separating a Git-backed Markdown vault from interchangeable agent harnesses in `obsidian-second-brain`.
  Details compiling one instruction codebase into four CLI targets (Claude Code, Codex, Gemini, and OpenCode) with
  auto-generated routing tables (40 shared commands across all four CLIs plus four Claude-specific calendar tools),
  running open or local Ollama models, and evaluating tradeoffs around multi-target maintenance overhead.
- [I Used Claude Code to Build a Personal Knowledge Base Inspired by Karpathy's LLM Wiki Pattern (Mark Chen on Medium)](https://medium.com/@markchen69/i-used-claude-code-to-build-a-personal-knowledge-base-inspired-by-karpathys-llm-wiki-pattern-6a81a9661d49) - A
  personal implementation case study detailing how to build an LLM Wiki using Claude Code as a knowledge base
  maintainer. Explores setting up three-layer directory boundaries (raw sources, living markdown pages, steering
  rules), running ingest and linting workflows, and managing compounding personal context over time.
- [Karpathy Just Described the System I Was Already Building. So I Finished It. (Bronson Elliott on Learning Out Loud)](https://bronsonelliott.substack.com/p/karpathy-just-described-the-system) ([GitHub](https://github.com/bronsonelliott/living-wiki)) - A
  personal case study detailing how a Claude Code "Brain Dump" workflow evolved into the open-source Living Wiki
  framework. Walks through three compounding loops (brain-dump ingestion, self-filing `/recall` queries, and automated
  vault health checks) and evaluates the system against Karpathy's Farzapedia principles (explicit, yours, file over
  app, and BYOAI).
- [Karpathy Plugin for Obsidian (Learning Aloud Blog)](https://learningaloud.com/blog/2026/07/08/karpathy-plugin-for-obsidian/) - A personal case study exploring the setup, troubleshooting, and model tradeoffs of running a local Obsidian LLM Wiki.
- [Karpathy's 'LLM Wiki' with a Single Brain (Tony Demol on Medium)](https://medium.com/@tony.demol/karpathys-llm-wiki-with-a-single-brain-975df9c84be6) - A personal methodology case study reframing the LLM Wiki pattern as a 'single-brain knowledge catalyst' rather than an outsourced second brain. Details a 4-phase workflow (Explore, Learn, Index, Enrich) where human-authored notes maintain cognitive ownership and critical thinking, while the LLM acts as an automated sidecar for indexing, active recall, and quiz generation.
- [Karpathy's LLM Wiki Works. Here's What Broke When I Ran It at Real Scale. (Michael Tuszynski on The Cloud Codex)](https://www.mpt.solutions/karpathys-llm-wiki-works-heres-what-broke-when-i-ran-it-at-real-scale/) - A
  six-month personal retrospective running a multi-hundred-page Obsidian LLM Wiki across four domains. Identifies three
  structural failure modes (internal drift between changelogs and reference docs, silent entity contradictions, orphan
  page accumulation) and details engineering remedies: a pre-commit drift linter, scoped per-domain sub-schemas, and a
  companion pgvector index for recall once index context exceeds 100k tokens.
- [LLM Wiki (Filippo Mameli on Mameli.Dev)](https://www.mameli.dev/blog/llm_wiki/) - A practitioner guide and personal
  workflow detailing a local Markdown LLM Wiki setup based on Karpathy's pattern. Outlines a six-file vault structure
  (`_Wiki/` with `raw/`, `wiki/`, `outputs/`, `AGENTS.md`, `index.md`, and `log.md`), multi-format ingestion workflows
  using Obsidian Web Clipper, MarkItDown, and opendataloader-pdf, local search via `qmd`, and a four-stage maintenance
  loop (collect, synthesize, query, and clean).
- [LLM Wiki Setup: Karpathy's Knowledge Base \[2026 Guide\] (Kunal Ganglani Blog)](https://www.kunalganglani.com/blog/llm-wiki-karpathy-local-knowledge-base) - A detailed case study exploring the setup, best tools, incremental updates, and common failure modes of running a local LLM Wiki.
- [My Obsidian PKM Setup: Karpathy's LLM Wiki + Claude Code + Local Search (Alfonso Fortunato)](https://alfonsofortunato.com/writing/obsidian-pkm-llm-wiki.html) - A
  personal implementation case study detailing an Obsidian PKM setup maintained by Claude Code as a disciplined
  librarian. Features hierarchical index navigation (`_master-index.md` to topic indexes), four-verb workflows (clip,
  compile, query, audit), and integration with `qmd` for local-first hybrid search.
- [My Second Brain: How a Personal Encyclopedia Taught Me to Work with AI (Mileipedia 2027)](https://mileipedia2027.netlify.app/en/analyses/second-cerveau) - A
  case study and operational retrospective detailing Mileipedia, a public Karpathy-style second brain compiled from
  753 sources into 71 markdown pages and nearly 2,000 links. Details a dual-agent workflow separating ingestion,
  fact/opinion classification, and scoring from read-only Quartz site compilation, showing how query answers compound
  back into the vault as permanent wiki pages.
- [My Wiki's 154 Broken Links Took 45 Minutes to Fix. The Budget Line Is What Comes Back. (Michael Tuszynski on The Cloud Codex)](https://www.mpt.solutions/wiki-154-broken-links-45-minutes-budget-line-inflow/) - A
  follow-up case study resolving a 154 dead-link backlog across a 334-page Obsidian LLM Wiki in a 45-minute agent
  session. Details bracket removal for single-mention terms, title rewrites, entity card creation, and aligning
  resolution rules between linters and repair scripts. Analyzes four weeks of subsequent growth, establishing a
  recurring maintenance rate of at least 11 human triage decisions per 100 new pages.
- [Persistent Agent Memory with an Obsidian Wiki and Claude Code (Mike Moore on Web of Mike)](https://webofmike.com/agent-memory-obsidian-wiki/) ([GitHub](https://github.com/themsquared/agent-wiki-graph)) - A
  production case study detailing a two-layer Obsidian knowledge graph (per-account relationship vaults and a root
  concepts layer) maintained by Claude Code. Explores Pocket AI voice memo ingestion into immutable `_raw/` storage,
  provenance steering with `[UNVERIFIED]` flags, 5-15 page fan-out targets per source, and parallel agent Git merging.
- [The AI Knowledge Layer: 127 Pages, Zero Vector Databases, and What I Got Wrong (Sebastian Kehle on Webvise)](https://www.webvise.io/blog/ai-knowledge-layer-guide) - A production retrospective and practical guide detailing the operation of a 127-page LLM knowledge layer without vector databases. Outlines real-world operating numbers, architectural lessons across the three-layer setup, common failure modes in agent maintenance, and setup blueprints for business research and project workflows.
- [The Karpathy/Wyndo Wiki: How I Built a Knowledge Base That Maintains Itself (Lee Shand on Wired Differently Substack)](https://shaggyrs6.substack.com/p/the-karpathywyndo-wiki-how-i-built) - A personal case study detailing the construction of a self-maintaining Obsidian wiki using Claude Code, Readwise sync, and a custom skill toolkit, exploring cold-start sparse connections, import command challenges, and LLM-tagging behaviors.
- [The Lint Ran Every Week. The Dead-Link Count Never Went Down. (Michael Tuszynski on The Cloud Codex)](https://www.mpt.solutions/lint-ran-every-week-dead-link-count-never-went-down/) - A
  follow-up case study analyzing 10 weeks of scheduled linting telemetry across a 334-page Obsidian LLM Wiki. Explores
  why automated detection failed to reduce dead links (which grew from 109 to 146) or orphan pages, tests automated
  fuzzy repair scripts (resolving 0 of 185 broken links), evaluates why auto-generated stub cards merely convert dead
  links into hollow orphans, and argues for budgeting human entity-triage decisions over automated checkers.
- [The LLM Wiki at 490 Pages: What 3 Months of Agent-Maintained Knowledge Actually Takes (Sebastian Kehle on Webvise)](https://www.webvise.io/blog/llm-wiki-3-month-report) - A comprehensive 3-month operations report detailing the maintenance of a 490-page, 880-commit LLM Wiki in Obsidian. Explores six discrete agent operations (ingest, update, query, lint, enrich, reorganize), deterministic 20-check pre-commit lint gates, split human-agent ownership models, and healthy page-count consolidation passes.
- [The LLM Wiki: 3 Months of Letting Agents Run My Second Brain (Sebastian Kehle on X)](https://x.com/sebastiankehle/status/2079452931489702369) - A detailed production review of an LLM Wiki operating over a 450-page Obsidian vault, outlining folder structures, pre-commit linter checks, and split-ownership boundaries.
- [The Schema Is the Product (Part 2 of 4) (Brett Washington on Medium)](https://medium.com/@skooliano/the-schema-is-the-product-484aae1696f5) - Part 2 of a 4-part series detailing why the system instructions and formatting rules (the schema) represent the true value of an agentic wiki, explaining how to write rules that force agents to capture raw facts, structure page layouts, and log contradictions.
- [The Wiki Is What Makes Local Models Usable (Part 4 of 4) (Brett Washington on Medium)](https://medium.com/@skooliano/the-wiki-is-what-makes-local-models-usable-64d0f69c960c) - Part 4 of a 4-part series exploring how an external, flat-file Markdown wiki acts as a load-bearing memory layer that compensates for the small context windows of local on-device models, enabling private and cost-efficient knowledge work.
- [The Wiki of My Highlights (Marco Delmastro on Borborigmi)](https://www.borborigmi.org/2026/11/11/the-wiki-of-my-highlights/) - A
  personal retrospective by a CERN physicist compiling 3,300+ Kindle highlights across 141 books into an Obsidian LLM
  Wiki using Claude Code. Audits subtle hallucinated quotations and epistemic error cascades as text moves further
  from source evidence (10% error in quotes, 17% in book facts, 33% in syntheses), highlighting why mechanical
  deterministic verification scripts are essential over model self-checking.
- [This Open-Source App Turns Your Documents Into a Self-Building Wiki (Kristopher Dunham on Medium)](https://medium.com/@creativeaininja/this-open-source-app-turns-your-documents-into-a-self-building-wiki-b3b5778903dd) - A review and user experience case study of the nashsu/llm_wiki desktop app. Runs through the core components of automated document ingestion, entity graph linkage, and automated markdown linting, outlining a lightweight manual recipe for testing the compiler loop before installing local tools.
- [Three Months of My LLM Wiki: A Follow-Up and an Update (Medium)](https://medium.com/@paulo.deassis/three-months-of-my-llm-wiki-a-follow-up-and-an-update-43d95cc9246b) - A follow-up case study on separating agentic reasoning from deterministic linting rules to prevent consistency drift.
- [Vibe note-taking: from thoughts to a living markdown wiki (Marco Fogliatto on Medium)](https://medium.com/@marcofogliatto/vibe-note-taking-from-thoughts-to-a-living-markdown-wiki-5b041ea934e0) - A case study outlining a low-friction voice
  capture and structuring workflow. Details using mobile dictation interfaces to dump unstructured ideas into raw
  files, using local LLM agents to extract concepts and links, and rendering the results inside an Obsidian wiki.
- [What My Personal Knowledge Base Made Visible That I Couldn’t See (Robin Good Substack)](https://robingood.substack.com/p/what-my-llm-wiki-personal-knowledge-base-made-visible) - An essay exploring how converting personal writings into a local LLM Wiki exposes hidden cognitive patterns, expert positioning, and missing research areas.
- [Why AI Memory Isn't the Same as a Second Brain (Durganshu Mishra on HackerNoon)](https://hackernoon.com/why-ai-memory-isnt-the-same-as-a-second-brain) ([GitHub](https://github.com/samosa-ai-com/Gotcha)) - A
  conceptual comparison and case study contrasting proprietary chatbot memory, runtime RAG, and Memex/Zettelkasten
  traditions with adapting Karpathy's LLM Wiki to mobile in Gotcha v1.5.0. Maps `raw/`, `people/`, `areas/`, `notes/`,
  `MEMORY.md`, `SOUL.md`, dated notes, `[[wikilinks]]`, and link-health linting into an Obsidian-compatible folder.

### Domain-Specific Implementations

*Production case studies applying the LLM Wiki architecture to specialized disciplines, including medical research,
history, philosophy, and multi-agent synthesis teams.*

- [Building an LLM Research Wiki: How I Turned 3,000 Pages of Philosophy into a Living Knowledge System (Medium)](https://medium.com/@paulo.deassis/building-an-llm-research-wiki-how-i-turned-3-000-pages-of-philosophy-into-a-living-knowledge-609de9935cd9) - A case study outlining a phased ingestion methodology and the use of epistemic markers to compile dense academic texts.
- [Building my own LLM-Wiki Research Team (Dylan Tartarini on Towards AI)](https://pub.towardsai.net/building-my-own-llm-wiki-research-team-e5ab61582c55) ([GitHub](https://github.com/DylanTartarini1996/dyresearch)) - A case study defining the DyResearch multi-agent framework, utilizing specialized agent roles (Coordinator, Professor, Librarian, Researcher, Note Taker) and a FastAPI backend to compile research notes into Obsidian.
- [Customizing Karpathy's LLM Wiki for Fighting Disease (Ben Kamens)](https://kamens.com/blog/llm-wiki-for-fighting-disease) - A deep-dive production case study auditing the Karpathy flat-file wiki pattern under dense medical domain data. Details custom multi-modal ingestion strategies for complex clinical trial papers, multi-agent mutation strategies to resolve overlapping disease-symptom relationships, and deterministic verification protocols to enforce absolute factual integrity without relying on external relational databases.
- [From Documents to a Living Knowledge Graph: Introducing MyKG (Senol Isci on Medium)](https://medium.com/@senol.isci/from-documents-to-a-living-knowledge-graph-introducing-mykg-fab7cea22de5) - An introductory case study presenting myKG, an open-source Python library that transforms unstructured documents into confidence-scored, source-grounded knowledge graphs. Explains how the library induces an OWL/RDFS schema, extracts verified entities and relations, and exports the resulting network as a wikilinked Obsidian vault, JSONL, or RDF Turtle database.
- [I Used Karpathy's LLM Wiki to Build a Research Brain That Updates Itself (Adi on Towards AI)](https://pub.towardsai.net/i-used-karpathys-llm-wiki-to-build-a-research-brain-that-updates-itself-ff02dda47335) - A step-by-step production case study detailing a self-updating research vault. Combines Claude Code with Obsidian to automate note compilation, discusses why standard RAG models require constant re-teaching compared to persistent wiki files, and explores Git diff reviews to mitigate model hallucination and epistemic drift.
- [Karpathy's LLM Wiki: How We Built a 2,188-Document Personal Knowledge Base (Echofold)](https://echofold.ai/news/karpathy-llm-wiki-how-to-build-personal-knowledge-base) - A case study detailing the extraction of 1,414 research tasks from Manus AI and compiling them into a structured Obsidian vault of 2,188 quality-scored, categorised documents.
- [LLM wiki for the historical research (szymonszym on dev.to)](https://dev.to/szymonszym/llm-wiki-for-the-historical-research-4o9p) - A case study exploring the application of the LLM Wiki pattern to historical research, detailing vault organization in Obsidian, prompt configuration using AGENTS.md, OCR text processing, and model ingestion costs.
- [WikiMind: Building an AI Knowledge Platform Inspired by Wiki LLM (Jayashan Manodya on Medium)](https://medium.com/@jayashanmanodya/wikimind-building-an-ai-knowledge-platform-inspired-by-wiki-llm-cb58d3470f2a) - A case study on building a full-stack, AI-powered knowledge platform centered on the LLM Wiki pattern. Outlines utilizing LangGraph StateGraph to orchestrate stateful agentic ingestion workflows, LangSmith for QA validation, Turso Cloud Database for cross-device context pooling, and an interactive 2D physics-based knowledge graph to visualize concept nodes.

### Team and Enterprise Deployments

*Organizational implementations, production trust systems, quality control immune systems, and multi-user knowledge
infrastructure.*

- [Adding Quality Control to Andrej Karpathy's LLM Wiki (Mick Yates on Yatesweb)](https://www.yatesweb.com/adding-quality-control-to-andrej-karpathys-llm-wiki/) - A case study and methodology guide introducing a quality-control 'immune system' to an Obsidian LLM Wiki. Borrows from the NUSAP epistemic framework to implement a 5-column pedigree matrix (Provenance, Rigour, Coherence, Relevance Anchors, Claim Differentiation) in YAML frontmatter, ensuring agent ingestion loops distinguish rigorous peer-reviewed papers from unverified thought experiments.
- [An LLM Wiki for the Rest of Us (André Bergholz on AI Advances)](https://aiadvances.org/an-llm-wiki-for-the-rest-of-us-2a2b19fe7dd3) - A practical guide
  outlining a hybrid personal and team knowledge architecture that pairs human-edited notes with an agent-compiled
  wiki. Details the "Four Folders, Two Wikis" layout, conflict resolution rules ("When They Disagree, the People Win"),
  explicit compiler guardrails, and prompt configurations to let Claude Code maintain structured living pages in
  Obsidian without overwriting human truth.
- [An Organizational Second Brain: Building an AI That Learns From Experts (Meta Engineering)](https://engineering.fb.com/2026/09/02/ml-applications/organizational-second-brain-ai-learns-from-experts/) - A
  production case study detailing Meta's domain-expert AI agent built on Karpathy's LLM Wiki pattern and Google's
  OKF. Combines a 200+ file structured knowledge graph (with YAML dependency tracking) and procedural recipes with an
  automated self-improvement compilation flywheel that diagnoses expert feedback and lands regression-tested diffs
  without model retraining.
- [Build a small LLM wiki in an AgenticOS project (Kacper Włodarczyk on DEV Community)](https://dev.to/deenuu1/build-a-small-llm-wiki-in-an-agenticos-project-3cmd) - A
  practical implementation case study demonstrating how to build and maintain a collaborative team LLM Wiki inside
  AgenticOS. Explores directory layouts (`sources/`, `notes/`, `inbox/`), `index.md` and changelog tracking,
  maintaining visible conflict trails between revisions, and query routing across fresh chats without conversational
  context pollution.
- [From Self-Updating OKF Wiki to Production Trust System (Udaykiran Estari on Towards AI)](https://pub.towardsai.net/from-self-updating-okf-wiki-to-production-trust-system-b014dbd12149) - A technical analysis on building a production trust system for agent-generated wikis. Explores how to transition from OKF generation to trust boundaries, outlining governance policies (signed bundles, append-only audits, and human review gates) to validate AI-drafted documentation.
- [How our shape of collaboration is evolving with LLMs (Gurden Batra on Civilizational Optionality)](https://civilizationaloptionality.substack.com/p/how-our-shape-of-collaboration-is) ([Overview](https://dark-matter-labs.github.io/ino-learning-system/)) - A
  production case study by Dark Matter Labs and xCO detailing a 26-wiki federation (15 personal, 11 team commons)
  spanning 2,757 pages and 832 sources using Claude Code. Outlines Inquiry-Native Organising (INO) principles:
  preserving contested claims rather than forcing consensus, keeping confidence separate from peer validation,
  enforcing consent before pages move between wikis, and establishing strict anti-surveillance boundaries.
- [How We Built an AI Second Brain for 60K Knowledge Workers (Analytics at Meta on Medium)](https://medium.com/@AnalyticsAtMeta/how-we-built-an-ai-second-brain-for-60k-knowledge-workers-78c507dd795b) - A production case study
  detailing how Meta scaled an internal AI second brain to 60,000 employees. Explores adapting the PARA framework into
  an agent-legible filesystem, using progressive disclosure to prevent context window saturation, establishing strict
  boundaries between mutable context and append-only historical records, and federating personal workspaces into
  team-level shared memory.
- [Obsidian Second Brain Manual, 2027 Edition (Wetware Labs)](https://wetwarelabs.io/learn/obsidian/second-brain/2027) - A
  free 15-chapter manual for running an Obsidian vault as a firm's shared record, read and written by staff and AI
  agents. Covers vault structure, a generated start page that every agent reads first, marks for verified notes,
  Claude Code and a second maintenance agent, authorship, MCP search and the link graph, 5-minute Git sync, team PR
  rulesets, and safeguards for credentials, deletion, and history.
- [The Open Knowledge Format, and why Headknot writes its Notebook in it (Sonu Nigam on Headknot Blog)](https://headknot.com/blog/notebook-open-knowledge-format) - A
  production architecture guide explaining OKF v0.3 (`superseded_by`, invalidation of prior human reviews on edits,
  trust tiers) and how Headknot builds its team Notebook as an OKF bundle. Details per-sentence footnote citations
  to `references/` and connected apps, commit-pinned answers, per-sentence ACL filtering across Drive/GitHub/Jira,
  and pairing portable Markdown bundles with a typed knowledge graph.
- [We gave our agent a memory: building an LLM Wiki over sources that never sit still (Taktile Blog)](https://engineering.taktile.com/blog/llm-wiki-agent-memory/) - A case study on transitioning an agent from runtime RAG to an LLM Wiki structure to reduce latency and cost.

### Comparative Audits and Architecture Trials

*Empirical head-to-head comparisons, multi-implementation reviews, and architectural audits evaluating wiki
performance, schema rigor, and retrieval accuracy.*

- [Claude Code Obsidian: 3 Plugins Tested Side by Side (AI Parabellum)](https://aiparabellum.com/claude-code-obsidian-vs-obsidian-wiki-vs-ars-contexta/) - An
  empirical comparative audit evaluating three Obsidian knowledge base plugins for Claude Code: AgriciDaniel's
  claude-obsidian, Ar9av's obsidian-wiki, and Ars Contexta. Benchmarks sandbox vault setup, ingestion performance,
  plan hash pinning, provisional vs. inferred claim marking, and hook safety behaviors like automated Git commits.
- [Company Brain Solutions: 10 Architectures Compared (Slite)](https://slite.com/learn/company-brain-solutions) - An
  architectural audit and comparative review analyzing 10 company brain implementations across four families:
  self-hosted patterns (Claude Code, GBrain, Sylph), memory SDKs (mem0, Zep, Letta), vertical setups (Pletor,
  Gorgias Cortex), and dedicated platforms (Carrara, Slite Agent). Evaluates signals, storage shapes, maintenance
  loops, and query interfaces against empirical survey findings from 149 teams.
- [Exploring the LLM Wiki: Letting a Model Maintain a Knowledge Base of a Technical Blog (William Oliveira)](https://woliveiras.com/posts/exploring-the-llm-wiki/) ([GitHub](https://github.com/woliveiras/llm-wiki-experiment)) - An
  empirical trial comparing Claude Opus 5.5 vs. Claude Haiku 5.5 on building and querying an LLM Wiki from 6-post and
  20-post (~79.4K word) corpora in isolated Claude Code sessions, blind-verified with Claude Sonnet 5.5. Measures ingest
  token growth (2.26M vs. 2.86M tokens), discovery of 94 confirmed post/cross-post problems (8/9 vs. 4/9 cross-post
  issues), query token savings vs. direct reads (no savings at 6 posts; 29% Opus / 45% Haiku token usage at 20 posts),
  and lint false positives alongside over-splitting.
- [Hybrid RAG vs LLM-Wiki: 13-Question A/B Evaluation (Kevin Wu)](https://osisdie.github.io/blog/2026/hybrid-vs-llm-wiki-eval/) - An
  empirical comparative audit benchmarking Karpathy's LLM Wiki against Hybrid RAG (BM25 + dense + RRF) across a
  60-document knowledge base. Highlights scorecard metrics (13/13 vs. 12/13 accuracy, 9.3× token overhead, 2.5× p50
  latency) and diagnoses three critical LLM Wiki failure modes: cross-tenant contamination, baked-in page synthesis
  noise, and paraphrase over-simplification.
- [I Built Karpathy's LLM Wiki Twice — Once as Code, Once as a .md (Leandro Bernardo on Towards AI)](https://pub.towardsai.net/i-built-karpathys-llm-wiki-twice-once-as-code-once-as-a-md-heres-what-each-one-gives-up-08b31170999a) ([GitHub](https://github.com/LeoBR84p/wiki_llm)) - A comparative case study outlining the tradeoffs between a programmatic pipeline (predictability, typed contracts, token budgets) and an agentic instruction-based Markdown setup.
- [I Built Two AI Second Brains From the Same Documents (Deepak Singh on Medium)](https://medium.com/@dksingh0429/built-two-ai-second-brains-with-the-same-documents-one-gave-better-answers-heres-why-6e96483935a8) - A comparative empirical case study examining the impact of knowledge organization on Claude Code reasoning. Compares a rigidly structured Obsidian vault (strict SCHEMA.md, YAML metadata) against a minimally structured one, demonstrating how over-structuring can lead to confidently incorrect answers when data is missing and outlining a progressive structuring threshold at ~300 notes.
- [I Tested 5 'LLM Wiki' Implementations So You Don't Have To (Mike Written)](https://medium.com/@aitrends24/i-tested-5-llm-wiki-implementations-so-you-don-t-have-to-d68ba7cc9100) - A comparative review of five open-source LLM Wiki implementations, focusing on automation and workflow integration.
- [I Tested Karpathy's Second Brain Against the AI Setup I Already Use (James Presbitero on Unpromptable)](https://unpromptable.substack.com/p/karpathy-llm-wiki-tested) - An
  empirical comparative trial benchmarking Karpathy's LLM Wiki against a flat file folder using Claude Code across
  166 business documents and 20 evaluation questions. Analyzes build duration (154 minutes), API token costs ($54.39
  build, 4.6% query token savings), multi-LLM council grading across five question types, and contradiction detection
  during vault linting.
- [Karpathy's LLM Wiki: How to Keep It From Becoming Legacy (Felipe Fontoura)](https://felipefontoura.com/articles/llm-wiki/) - A
  practitioner build of an LLM wiki, with four maintenance rules, two zero-token drift checks, and an audit of the
  author's own vault.
- [LLM Wiki on GitHub: Karpathy's Gist and 12 Repos Compared (Dexio)](https://dexio.wiki/guides/llm-wiki-github/) - An
  empirical comparative review and audit examining 12 open-source implementations of Karpathy's LLM Wiki pattern across
  desktop applications, Obsidian plugins, agent skills, and compilers. Evaluates interfaces, model providers, and
  offline capabilities alongside an empirical study of 46 public LLM wikis on GitHub.
- [OpenWiki Alternatives: 5 Codebase Wikis Compared (Raghav Chamadiya on repowise)](https://repowise.dev/blog/comparisons/openwiki-alternatives) - An
  architectural comparative review evaluating five codebase wiki implementations alongside LangChain's OpenWiki:
  DeepWiki, Google Code Wiki, OpenDeepWiki, deepwiki-open, and repowise. Analyzes tradeoffs across in-repo
  agent-maintained Markdown vaults, hosted public readers, self-hosted enterprise portals, and AST code-graph
  extraction without model token spend.
- [OpenWiki: The LLM Wiki Pattern as Running Code (Rohit Ghumare)](https://aiengineeringfromscratch.com/blog/openwiki) - An
  architectural audit and comparative review contrasting two production implementations of the LLM Wiki pattern:
  LangChain's file-based CLI product (openwiki) and III HQ's decomposed runtime worker. Compares their storage layers
  (committable OKF Markdown in Git vs. runtime KV state with commit-pinned line citations), execution interfaces
  (CLI/CI vs. HTTP/SSE/MCP), and incremental refresh loops to evaluate when to ship wikis as files versus services.
- [Teaching an AI to Remember: What I Learned Building a Wiki LLM (Ido Efrati on Cornell AI Innovation Hub)](https://innovationhub.ai.cornell.edu/articles/teaching-an-ai-to-remember-what-i-learned-building-a-wiki-llm/) - A
  case study evaluating Karpathy's three-layer LLM Wiki architecture (sources, wiki, schema) against traditional RAG.
  Stress-tests chapter-by-chapter ingestion and contradiction reconciliation on *The Hound of the Baskervilles*,
  utilizing a CLI tool (`wiki_tool.py`) for catalog indexing, metadata validation, and orphan-page linting.
- [What Is Karpathy's LLM Wiki? A Zettelkasten User's Honest Review (WenHao Yu)](https://yu-wenhao.com/en/blog/karpathy-zettelkasten-comparison/) - A
  comparative trial running Karpathy's LLM Wiki pattern on 7 sources alongside a six-month Obsidian + LYT/Zettelkasten
  setup with Claude Code. Maps their matching four-layer skeletons, adopts contradiction detection, cross-page updates,
  and linting, and critiques topic-aggregated wiki pages versus atomic notes on container boundaries, model collapse,
  and vibe thinking.
- [When is the Karpathy Wiki Better than RAG (Learning Aloud Blog)](https://learningaloud.com/blog/2026/07/27/when-is-the-karpathy-wiki-better-than-rag/) - A follow-up case study comparing pre-compiled local wiki query outputs against direct cloud RAG query results.
- [Why Your AI Agent Needs a Wiki (And Why RAG Isn't Enough) (Eyal)](https://eyal454160.substack.com/p/why-your-ai-agent-needs-a-wiki-and) - An
  empirical case study benchmarking Karpathy's LLM Wiki against raw file RAG across six tournament rounds on a 134-file
  production codebase (~50K LOC). Highlights how pre-synthesized wikis dominate cross-file architecture tracing
  (94 vs. 84) and retain deleted historical context, while a hybrid pipeline (wiki context plus code verification)
  swept every tournament across both architectural and exact code retrieval questions.

## Books and Ebooks

*Long-form books, interactive volumes, and published guides exploring compiled agent memory, knowledge architectures, and enterprise context systems.*

- [The Ontology of the Company Brain (Slite)](https://slite.com/ebooks/company-brain/content) - An interactive ebook synthesizing insights from 149 teams on designing, maintaining, and scaling autonomous company-wide knowledge bases for AI agents, covering core components, governance, and build-versus-buy trade-offs.
- [The Vault Is the Agent (Michael Gannotti)](https://github.com/smfworks/smf-works-books/tree/main/books/the-vault-is-the-agent) ([PDF](https://github.com/smfworks/smf-works-books/blob/main/books/the-vault-is-the-agent/the-vault-is-the-agent.pdf)) - A
  comprehensive free community book and practical guide exploring how to ground AI agents in persistent Markdown vaults
  and LLM Wikis. Covers the progression from Memex to Karpathy wikis, vault setup, automatic ingestion, nightly
  research routines, dream cycles, weekly linting passes, and multi-agent fleet architectures across Hermes Agent,
  OpenClaw, and Obsidian.

## Specifications and Standards

*Official architecture blueprints, industry standards, and schema specifications formalizing flat-file, agent-ready knowledge layout structures.*

### Open Knowledge Format (OKF)

- [How the Open Knowledge Format Can Improve Data Sharing (Google Cloud Blog)](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing/) - The official announcement and contextual release brief introducing OKF v0.1. Outlines the industry-wide problem of fragmented AI context landscapes and formalizes the Karpathy LLM-wiki pattern into an enterprise-accepted format for decoupling knowledge generation from proprietary database frameworks.
- [Open Knowledge Format (OKF) Specification (Version 0.2)](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) - The official technical blueprint by Google Cloud defining an open, vendor-neutral standard for human- and agent-friendly knowledge bundles. Outlines the exact structural contracts for a file-based layout: directories of raw Markdown documents, YAML frontmatter configurations (featuring provenance, trust status, and lifecycle tags), standard horizontally linked graphs, and attested computations.
- [Open Knowledge format v0.2 tackles agentic trust (Google Cloud Blog)](https://cloud.google.com/blog/products/data-analytics/okf-v0-2-adds-trust-signals) - The official announcement and release brief introducing OKF v0.2. Focuses on the addition of queryable frontmatter metadata properties (such as source credentials, provenance, and trust ratings) and attested computations to enable automated verification of agent-managed knowledge.

### Yet Another Notes Project (YANP)

- [YANP Vault Specification (spinchange)](https://spinchange.com/yanp/) - A formal specification for plain-text,
  tool-agnostic knowledge vaults, defining YAML frontmatter schemas for human and agent co-authors, deterministic
  wikilink resolution, and publish transforms.

## Tools and Plugins

*Software utilities, automation scripts, and development plugins for structuring and maintaining LLM wikis.*

### Libraries and Frameworks

*Code-first SDKs, programmatic pipelines, and developer libraries used to orchestrate or validate local context vaults.*

- [agent-swarm.dev](https://www.agent-swarm.dev/) ([GitHub](https://github.com/desplega-ai/agent-swarm)) - An open-source multi-agent execution framework and runtime engine. Coordinates lead and worker agents (Claude Code, Codex) inside isolated Docker containers, capturing tasks from Slack, GitHub, Linear, and Jira while maintaining a shared, compounding persistent memory substrate with hybrid graph-linked recall and human-in-the-loop review gates.
- [AgentOS](https://github.com/framerslab/agentos) ([Docs](https://docs.agentos.sh/features/soul-files)) - An
  open-source TypeScript AI agent framework whose `souledAgent()` runtime implements a two-layer Karpathy LLM Wiki
  memory architecture. Separates shared operator-written Markdown pages (`memory/index.md`, `entities/`, `concepts/`)
  from scoped per-user memory pages incrementally merged by `WikiCompiler`, exposing `read_memory_page` retrieval,
  cognitive decay mechanisms, and verifiable `forgetUser()` deletion.
- [axoviq-ai/synthadoc](https://github.com/axoviq-ai/synthadoc) ([Demo Video](https://www.youtube.com/watch?v=rIGO6zi9XQE)) - A local-first knowledge engine compiling multi-format sources into OKF markdown wikis, with a web UI and MCP server.
- [codejunkie99/agentic-stack](https://github.com/codejunkie99/agentic-stack) - A framework providing a unified, portable `.agent/` directory structure to standardize local memory, skills, and protocols across multiple environments (such as Claude Code, Cursor, and Windsurf). Features a multi-layered local file storage engine, an automated configuration syncing CLI, and self-improving pattern-clustering workflows that keep knowledge persistent across different development tools.
- [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) ([Website](https://evermind.ai/)) - A local-first agent memory runtime that compiles conversations and files into Git-versioned Markdown.
- [expo-llm-wiki (equationalapplications)](https://github.com/equationalapplications/expo-llm-wiki) - A cross-platform TypeScript and SQLite library for long-term agent memory, featuring background fact extraction, vector search with offline MiniSearch keyword fallback, and memory pruning. Offers full support for importing and exporting Google's Open Knowledge Format (OKF) v0.1 bundles alongside dedicated adapters for Expo, React Native, React, and Node.js.
- [Graphify](https://github.com/safishamsi/graphify) - A multi-modal knowledge graph compilation engine that handles codebase AST parsing via tree-sitter alongside media transcription, producing localized agentic subgraphs to yield up to a 71.5x token efficiency gain.
- [JeanBaissari/llm-wiki-monorepo](https://github.com/JeanBaissari/llm-wiki-monorepo) ([PyPI](https://pypi.org/project/baissarienterprises-llm-wiki/)) - A production-grade monorepo combining a Python CLI, MCP server, and graph engine for self-building Markdown wikis.
- [Jonex Wiki (yuezhiai)](https://github.com/yuezhiai/jonex-wiki) - A standalone Python LLM-Wiki processing service,
  framework, and CLI. Parses multimodal documents via MinerU, compiles raw sources into incrementally updatable Wiki
  bundles, and supports BM25 retrieval and multi-hop graph traversal with traceable, location-pinned citations.
- [LLM Research Wiki](https://pypi.org/project/llm-research-wiki/) - A typed Python graph pipeline and framework engineered for complex literature mapping. Enforces a rigid 6-tier academic document topology via Pydantic schemas, features automated cross-link validation, and exports a native MCP server optimized for piping structured research vaults into Claude Code and Cursor.
- [llm-wiki (krishddd)](https://github.com/krishddd/llm-wiki) ([PyPI](https://pypi.org/project/llm-compounding-wiki/)) - A self-healing agentic knowledge engine and FastAPI service implementing the Google Open Knowledge Format (OKF) v0.1 specification. Distributes ingested documents across four memory tiers (working, episodic, semantic, procedural), executing automated bi-temporal fact tracking, Ebbinghaus memory decay, NLI-based contradiction resolution, and a staged "Review Autopilot" to verify low-confidence drafts.
- [llmwiki-harness (chancelu)](https://github.com/chancelu/llmwiki-harness) ([PyPI](https://pypi.org/project/llmwiki-harness/)) - A context-memory
  harness for AI agents. Bridges context windows (acting as RAM) and local Markdown wikis (acting as disk) to support
  structured, long-term memory retrieval and visual mapping.
- [obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) - A pip-installable Python framework that transforms any local Obsidian vault into a cross-agent knowledge base. Deploys unified markdown skill primitives across Claude Code, Cursor, Windsurf, and Pi to execute automated document processing, multi-hop graph queries, structural link linting, and automated conversational history mining.
- [OpenKB](https://github.com/VectifyAI/OpenKB) ([Website](https://pageindex.ai/)) - An open-source Python CLI knowledge base framework that compiles multi-format documents into interlinked markdown vaults using a specialized tree-based index for vectorless long-document retrieval.
- [SenolIsci/mykg](https://github.com/SenolIsci/mykg) - An open-source neuro-symbolic knowledge graph extraction library that converts mixed-format document folders (`.pdf`, `.docx`, `.md`) into confidence-scored, ontology-grounded Obsidian vaults. Features a two-pass pipeline separating RDFS/OWL schema induction from instance extraction, built-in disk-state checkpoint recovery, and a deterministic code-based validation layer to completely eradicate link hallucination.
- [smgam29/knowhub](https://github.com/smgam29/knowhub) - A Python library that compiles technical documents into cross-confirmed knowledge graphs, exporting to JSON, Neo4j, or OKF.
- [wikiskill (ashutoshsinghpr7)](https://github.com/ashutoshsinghpr7/wikiskill) ([PyPI](https://pypi.org/project/wikiskill/)) ([Docs](https://ashutoshsinghpr7.github.io/wikiskill)) - An open-source Python framework and CLI implementing the Google Research WikiSkill architecture. Compiles raw multi-agent execution traces into a persistent, Git-managed Markdown wiki, using an iterative proposal and validation loop to evolve and patch agent skill sets on held-out tasks.

### Desktop Applications and Local Workbenches

*Native operating system binaries, desktop shells, and local editors operating directly on filesystem markdown vaults.*

- [Ambient Context (dragthelake)](https://github.com/dragthelake/ambient-context) - An open-source, local-first macOS
  menu bar application that captures on-screen text via the accessibility tree into plain-Markdown daily logs. Drives
  agent CLIs (Claude Code, Codex) to compile the raw record into a cited 6-topic knowledge base (People, Commitments,
  Threads, Products, Issues, Reading) and daily summaries, exposing 20 MCP tools and bundled skills for coding agents.
- [Ars Umbris](https://arsumbris.ai/) ([GitHub](https://github.com/arsumbris/arsumbris/)) ([Companion X Article](https://x.com/arscontexta/status/2099242402259042313)) - An open-source,
  agent-native IDE and malleable workbench for typed knowledge. Built on a local Rust graph engine and an extensible
  Electron shell, it compiles plain Markdown and YAML into a validated knowledge graph with diagnostics, custom
  projections, and native MCP adapters for Claude Code and Codex.
- [Brainstead](https://brainstead.davies.co.za/) ([GitHub](https://github.com/waynetd777/brainstead)) - An open-source,
  local-first desktop application for macOS and Windows implementing Karpathy's LLM Wiki pattern over plain-Markdown
  vaults. Uses local AI assistants (Claude Code, Codex, Copilot, Antigravity) to compile raw sources into interlinked
  wiki pages with verified citation quotes, timeline tracking, contradiction checks, and full change reversion.
- [CartaStudio](https://cartastudio.ai/) - A desktop workbench for constructing typed, scoped, and source-grounded decision graphs in portable Markdown. Structures organizational expertise into verifiable knowledge nodes with strict citation tracing, providing deterministic, high-trust context for AI agent workflows.
- [Curated Thoughts (equationalapplications)](https://github.com/equationalapplications/curated-thoughts) - A
  local-first desktop second brain built with Tauri, React, and Rust implementing Karpathy's LLM Wiki pattern.
  Separates immutable sources from a synthesized semantic wiki (`wiki/`) managed by an Active Librarian engine,
  featuring a human-in-the-loop review queue, OKF bundle import/export, a headless CLI (`ct`), and a local MCP server.
- [gknowledge](https://github.com/openapi/gknowledge) - A native GNOME desktop application (GTK 4, Libadwaita,
  Python) implementing Karpathy's LLM Wiki pattern. Ingests documents into an Obsidian-compatible Markdown vault with
  `index.md`, `log.md`, per-page source provenance, and a review queue. Runs offline with a built-in heuristic engine,
  or with Ollama and any OpenAI-compatible endpoint, and ships an MCP server for Claude Code and Codex.
- [Graphium](https://kumagallium.github.io/Graphium/) ([GitHub](https://github.com/kumagallium/Graphium)) - An open-source,
  local-first desktop notebook and personal knowledge base that pairs atomic notes with W3C PROV-DM provenance. Features
  an opt-in AI knowledge layer that automatically ingests notes, extracts claims and insights, cross-updates dependent
  pages, runs linting passes, and exposes a native MCP server for Claude and Codex.
- [Grok-Wiki](https://grok-wiki.com/) ([GitHub](https://github.com/AsyncFuncAI/grok-wiki)) - A local-first macOS desktop
  workspace (formerly DeepWiki-Open) compiling codebases into source-grounded Markdown wikis, Mermaid diagrams, and
  Obsidian-ready vaults. Orchestrates local CLI agents (Claude Code, Codex CLI, Grok CLI, Antigravity) without cloud
  keys, featuring an integrated terminal, continuous-scroll reader, and public library sharing.
- [jp-lorenc1o/Eva-brain](https://github.com/jp-lorenc1o/Eva-brain) ([Website](https://jp-lorenc1o.github.io/Eva-brain/)) - A local-first macOS desktop client and MCP server for building and browsing personal markdown knowledge vaults.
- [Knovum](https://github.com/madebyzan/knovum) - An open-source, local-first desktop application for macOS and
  Windows that ingests Markdown, PDF, Office documents, images, audio and video into a workspace called a Space
  and runs whisper.cpp transcription, PP-OCR document reading, pyannote speaker diarization and Qwen3 embedding
  inference on-device through a bundled Rust worker. Answers carry a citation id that opens the exact passage in
  the source file, cached retrieval results are flagged stale when that file changes, and a loopback-only MCP
  server exposes 11 tools so coding agents can query the library rather than the folder it lives in.
- [LLM Wiki (Nash Su)](https://github.com/nashsu/llm_wiki) - A cross-platform Tauri desktop application that turns multi-format documents into interlinked markdown vaults, featuring two-step chain-of-thought ingestion, interactive Louvain community graphs, and an async human-in-the-loop review system.
- [Nodus (Drakonis96)](https://nodusresearch.com/) ([GitHub](https://github.com/Drakonis96/nodus)) - A local-first desktop workspace and knowledge base application for macOS, Windows, and Linux. Organizes research into five specialized vaults (academic research, genealogy, databases, study, and teaching) with local/remote LLM support, interactive knowledge graphs, gap analysis, argument mapping, and Zotero integration.
- [nohmitaina](https://nohmitaina.com/) - A local-first macOS desktop Markdown editor built to implement Karpathy's LLM Wiki pattern natively alongside Claude Code or Codex, featuring automated background concept extraction, cross-reference mapping, and workspace contradiction linting.
- [OpenKnowledge](https://github.com/inkeep/open-knowledge) ([Website](https://openknowledge.ai/)) - An open-source, local-first IDE and markdown editor designed explicitly for co-authoring long-term memory vaults with AI agents. It features a dual-observer CRDT architecture for real-time, lossless visual text synchronization alongside automated agent updates, packages native Model Context Protocol (MCP) servers to expose folder structures to external assistants, and leverages git-backed version control to ensure complete data privacy and sovereignty.
- [Row-Bot](https://github.com/siddsachar/row-bot) - A local-first desktop AI assistant and workbench that centers its persistent memory layer around an integrated Personal Knowledge Graph. It features background "dream cycle" compilation routines that automatically extract, deduplicate, and update local knowledge files, offering native, Obsidian-compatible wiki vault exports alongside tool orchestration hooks.
- [Second Brain (PieroSierra)](https://github.com/PieroSierra/SecondBrain) - A local-first personal knowledge base and desktop application wrapper that automatically processes notes into a three-tier markdown structure (raw/, wiki/, outputs/). Exposes custom skills for Claude Code, OpenAI Codex, and OpenCode alongside a downloadable macOS dashboard client.
- [Tolaria](https://tolaria.md/) - An open-source, Git-first desktop markdown app and native MCP server engine built with Tauri and Rust, implementing structural file conventions, automatic AGENTS.md generation, and secure local file boundaries for agent processing.
- [Wikikarp](https://wikikarp.app/) - A dedicated desktop application wrapper for the Karpathy LLM Wiki pattern. Automatically compiles raw notes and scratchpads into structured, cross-referenced markdown vaults, managing local file mutations, index building, and localized query routing directly on top of your flat-file directory.
- [Wikiwise](https://github.com/TristanH/wikiwise) ([Website](https://wiki-wise.com/)) - A native macOS Swift application that wraps markdown directories into a fully browsable personal wiki interface, featuring a file-watcher compilation engine, cross-link indexing graph panels, and an embedded agent shell panel.

### Web Applications and Collaborative Workspaces

*Browser-based graphical interfaces, self-hosted web applications, local server dashboards, and full-stack interactive
graph platforms.*

- [Astucia LLM Wiki](https://astucia.wiki/) ([GitHub](https://github.com/madsrg/astucia-wiki)) - An open-source, flat-file, Git-enabled self-hosted wiki designed for human-agent collaboration. Stores Markdown pages, diagrams, and logs as plain files without a database, featuring automated Git commit tracking, background AI agent cron jobs for page maintenance, interactive knowledge graph visualization, and a built-in Model Context Protocol (MCP) server.
- [BYO-LLM-WIKI (Lyra-stellAI)](https://github.com/Lyra-stellAI/BYO-LLM-WIKI) ([Live Demo](https://byo-wiki-demo.vercel.app/)) - A local-first Flask web application, JSON API, and CLI utility that implements the Karpathy LLM Wiki pattern using deepagents. Features an 8-layer on-disk knowledge graph (entities, topics, synthesis), contextual HNSW retrieval, cross-session memory, bi-directional MCP server capabilities, and human-gated LangGraph skill synthesis.
- [Cabinet](https://runcabinet.com/) ([GitHub](https://github.com/cabinetai/cabinet)) - A free, open-source, file-based AI
  knowledge workspace that implements Karpathy's compilation loop, featuring git-backed auto-commits, scheduled agent
  automation cron-jobs, an integrated browser terminal, and embedded HTML application injection.
- [Eigma](https://eigma.app/) ([GitHub](https://github.com/eigma-app/eigma-mcp)) - A local-first personal wiki platform
  and Model Context Protocol (MCP) connector for AI assistants (ChatGPT, Claude, Claude Code, Codex). Compiles
  conversations into chaptered, interlinked Markdown pages paired with spaced-repetition quizzes, featuring a review
  inbox for proposed changesets, interactive 3D galaxy visualization, and rich rendering (LaTeX, Mermaid).
- [Enhanciar](https://enhanciar.in/) ([MCP docs](https://github.com/enhanciar/enhanciar-mcp)) - A hosted team
  knowledge platform that compiles a wiki from a team's Slack, Gmail, Google Drive, Notion, Jira, Linear and GitHub,
  with every page linked back to the sources its facts came from. Code wiki pages are rewritten when pull requests
  merge, and a remote MCP server lets Claude and Cursor search the wiki and read pages. Paid, bring your own AI key.
- [Knemora](https://knemora.space/) ([GitHub](https://github.com/federicolaterra/knemora)) - An open-source, local-first
  personal knowledge base and Second Brain engine implementing Karpathy's LLM Wiki pattern on Apple Silicon. Ingests
  multi-format documents (PDF, DOCX, spreadsheets, markdown) into immutable source stores, compiling them into a
  connected Markdown wiki with claim-level provenance, native graph views, and on-device inference via llama.cpp.
- [Kompl (tuirk)](https://github.com/tuirk/Kompl) ([Companion Article](https://medium.com/@tuirkey/kompl-v0-4-whats-new-in-the-open-source-llm-wiki-e4f19c91748d)) - A
  self-hosted compounding LLM Wiki application and personal second brain. Uses a local NLP pipeline (spaCy, TF-IDF)
  paired with Gemini or DeepSeek to ingest web pages, PDFs, and YouTube transcripts, compiling them into an interlinked
  wiki with entity graph views, page history, disagreement tracking, and an 8-tool MCP server.
- [LLM Wiki (ddsyasas)](https://llmwiki.cc/) ([GitHub](https://github.com/ddsyasas/llm-wiki)) - An open-source,
  local-first web application and CLI implementing Karpathy's LLM Wiki pattern. Refactors multi-format sources into
  typed markdown pages (Concepts, Entities, Comparisons, Overviews) with an interactive 3D knowledge graph, two-pass
  linting, and support for both OpenRouter frontier models and local Ollama instances.
- [LLM Wiki System (ai-biz-app)](https://github.com/ai-biz-app/llm-wiki-system) - A local-first web application and
  FastAPI platform implementing Karpathy's LLM Wiki pattern with a vanilla JS SPA. Synthesizes URLs and multi-format
  documents into structured concept, entity, and analysis pages in an Obsidian-compatible vault, featuring full-text
  search, an asynchronous file queue, and a D3.js knowledge graph powered by Graphify with 3-tier confidence scoring.
- [LLM Wiki Tools](https://llmwiki.tools/) - A managed web platform and Model Context Protocol (MCP) service
  implementing Karpathy's LLM Wiki pattern. Converts uploaded multi-format documents (PDFs with OCR, Office docs,
  Markdown) into an interlinked wiki layer authored by Claude via remote MCP tools, featuring click-through source
  citations, compounding query synthesis pages, and automated inconsistency and orphan-node linting.
- [LLM Wiki v2 (crow-hq)](https://github.com/crow-hq/llm-wiki-v2) ([PyPI](https://pypi.org/project/llmwiki2/)) ([Paper](https://doi.org/10.5281/zenodo.22898752)) - An
  open-source, local-first web application, Python library, and CLI implementing the LLM Wiki pattern with CROW
  (Classifier Routing for Open Wikis) architecture. Replaces vector embeddings and monolithic index prompts by routing
  multi-format document ingestion (PDF, Office, Markdown) and hierarchical retrieval through a lightweight classifier,
  reserving the LLM for note synthesis to achieve 89% retrieval precision, 2.1× faster ingest, and 68% token savings.
- [localmd](https://localmd.app/) ([GitHub](https://github.com/whitefoxx/localmd)) - An open-source, local-first web
  application and agentic workbench operating directly on local folders via the File System Access API. Features an
  integrated agent that compiles and edits Markdown wiki notes with `[[wikilinks]]`, force-directed graph visualization,
  human-in-the-loop diff reviews, block-level PDF/EPUB citation chips, browser-native Git, and MCP server connectivity.
- [Memento](https://github.com/latentsignal-org/memento) - A self-hosted, local-first engine that compiles decades of local email data into an organized knowledge base across People, Projects, and Concepts. It runs deterministic graph and parsing algorithms to map connection structures, allows text narrative enrichment via local LLMs, and exposes its underlying FTS data directly to terminal agents over structural search tools.
- [Mempipe](https://www.mempipe.ai/) ([Docs](https://www.mempipe.ai/help/llm-wiki/what-is-an-llm-wiki/)) - A collaborative web platform
  and shared workspace implementing Karpathy's LLM Wiki pattern across multi-agent setups. Provides a three-part
  directory layout (`raw/`, `wiki/`, `AGENTS.md`) with click-through passage citations on original PDFs, optimistic
  version locking to prevent conflicting agent overwrites, full-text search, and remote MCP connectivity.
- [Myco (cmblir)](https://github.com/cmblir/Myco) - A personal knowledge base tool that compiles unstructured files (PDFs, docs, images, media) into an organized Obsidian-compatible wiki vault. Features a local MCP server integration for Claude Desktop or Claude Code, an offline semantic search index (via BGE-M3 and llama.cpp), and an autonomous researcher agent mode that crawls notes to answer questions with citations.
- [scrap (gilesknap)](https://github.com/gilesknap/scrap) ([Docs](https://gilesknap.github.io/scrap)) - An open-source personal
  knowledge store and PWA implementing the Karpathy LLM Wiki pattern on SQLite. Keeps human notes and model-generated
  content strictly separated—labeling Claude's additions (photo OCR, whiteboard write-ups, tags, topic pages) as
  regenerable derivations—while exposing an MCP server, Claude Code skills (/sc-find), automated vault health checks,
  and Kubernetes Helm deployment with Litestream.
- [Silica (kiycoh)](https://github.com/kiycoh/silica-agent) - A local-first transactional agent and web GUI workbench for Karpathy-style LLM Wikis and Google's Open Knowledge Format (OKF v0.2). Implements an FSM write path with post-write verification gates and rollback mechanisms, atomic graph-safe link redirects, zero-trust ingress staging, and published abstention benchmarks on LoCoMo.
- [Sofie Wiki](https://sofie.wiki/) - A chat-driven AI knowledge base application that automatically writes, cross-links, and updates wiki pages from conversations, featuring local history and Model Context Protocol (MCP) integration.
- [talirezun/the-curator](https://github.com/talirezun/the-curator) ([Companion Article](https://medium.com/@talirezun/the-second-brain-that-grows-smarter-and-lives-on-your-computer-59dd45031db4)) - A full-stack, locally-hosted knowledge curation application that automates the Karpathy LLM Wiki pattern via an accessible browser GUI. Features an automated Atomic Decomposition pipeline separating files into interconnected Entity, Concept, and Summary nodes, built-in Obsidian graph visualization setups, and an integrated private Model Context Protocol (MCP) server bridge to expose local vaults directly to external AI clients.
- [WikiMind (Jayashan Manodya)](https://wikimind-lac.vercel.app/) ([GitHub](https://github.com/JayashanManodya/WikiMind)) - A full-stack, AI-powered knowledge management system inspired by the LLM Wiki pattern. Converts unstructured documents into an interlinked, Wikipedia-style knowledge base featuring a 2D physics-based interactive knowledge graph, a stateful LangGraph ingestion pipeline, LangSmith validation, a zero-hallucination grounded QA assistant with click-through citations, and cross-device Turso Cloud database connectivity.
- [WikiMind (Manav Gupta)](https://manavgup.github.io/wikimind/) ([GitHub](https://github.com/manavgup/wikimind)) ([Companion Article](https://manavgup.github.io/shipai/blog/2026/04/21/building-wikimind-personal-knowledge-os/)) - An open-source personal knowledge OS that ingests PDFs, web articles, podcasts, and video transcripts into a structured, interlinked wiki database. Features automated claim extraction, multi-provider LLM routing, and a lightweight `docling-serve` sidecar architecture.
- [Wikova](https://wikova.com/) - A
  browser-based collaborative AI wiki platform and iOS client that compiles sourced, category-organized Markdown
  wikis via scheduled Researcher, Curator, and Inspector agents. Features an interactive knowledge graph, clickable
  source citations, a continuous maintenance log (`Trust AI` or `Review first` modes), diff-backed version history
  with regression alerts (page shrinkage and citation loss), and configurable public, restricted, or private access.
- [XTrace MemHub](https://mem.xtrace.ai) ([GitHub](https://github.com/XTraceAI/memhub-llm-wiki-guide)) ([Chrome Web Store](https://chromewebstore.google.com/detail/xtrace-sync-ai-memories/bmfpjofdjjelhnjokoolehikpaaohapj)) - A web application, context control panel, and browser extension that turns chat histories from ChatGPT, Claude, and Gemini into an interactive LLM Wiki mindmap. Extracts memories into an encrypted database and exports structured, interlinked Markdown vaults ready for Obsidian navigation with zero local CLI setup.
- [yologdev/yopedia](https://github.com/yologdev/yopedia) - A full-stack Next.js and TypeScript wiki application built entirely by autonomous agents. Implements a dual-surface architecture combining a human-readable Markdown layer (featuring inline citations, validation rules, and decay parameters) with an agent-consumable Model Context Protocol (MCP) server containing 28+ specialized data tools. Runs an ongoing multi-agent loop via GitHub Issues with a strict, automated shell-testing harness that handles continuous ingestion, claim linting, and automatic code reverts.

### Multi-Workspace Cockpits and Agent Platforms

*Multi-tenant knowledge engines, orchestration cockpits, and multi-workspace agent platforms featuring isolated
environments and access controls.*

- [Jonex](https://jonex.ai/en/) ([GitHub](https://github.com/yuezhiai/jonex)) - An enterprise AI knowledge platform and
  multi-tenant workspace combining multimodal parsing with an ontology-powered, OKF-compliant LLM Wiki engine (Jonex
  Wiki). Compiles unstructured documents and video into structured, interlinked wiki pages with graph ontology
  relationships, verifiable source traceability, and an integrated MCP server for enterprise agents.
- [llm-wiki-manager (dotdrelle)](https://github.com/dotdrelle/llm-wiki-manager) ([npm](https://www.npmjs.com/package/@dotdrelle/wiki-manager)) - An orchestration
  cockpit and agentic shell for managing isolated LLM-wiki workspaces. Combines a local web console (browsable wiki,
  dependency graphs, and grounded chat) with a terminal UI (donna shell), multi-workspace service isolation,
  approval-gated capability dispatching, and Model Context Protocol (MCP) tool routing.
- [LLMWikiNG (ZeroDot1)](https://github.com/ZeroDot1/LLMWikiNG) - An open-source, local-first wiki platform and CLI
  (`wiki.sh`) implementing Karpathy's LLM Wiki pattern and Open Knowledge Format (OKF v0.2). Features a FastAPI web
  interface with a dual-mode editor, interactive canvas knowledge graph, SQLite Matrix FTS5 and BM25 search, automated
  file watcher, multi-wiki tenancy, and a native Model Context Protocol (MCP) server for local and remote agents.
- [waikiki (VerinFast)](https://github.com/VerinFast/waikiki) ([PyPI](https://pypi.org/project/waikiki/)) - A local-first wiki
  desktop and web application designed for collaborative human-LLM co-editing on the same page. Features a single-file
  SQLite database backend per wiki, hybrid semantic search, live CRDT-based text sync, and a Model Context Protocol
  (MCP) server that lets agents work in the same active document.
- [WeKnora](https://weknora.weixin.qq.com/) ([GitHub](https://github.com/Tencent/WeKnora)) - An open-source, self-hostable agentic knowledge platform. Features a dedicated 'Wiki Mode' where agents autonomously compile and update interlinked Markdown pages with visual graph views, alongside a multi-workspace RBAC dialog center, a CLI utility, and an official Model Context Protocol (MCP) server integration.

### Personal Knowledge Operating Systems and Life Assistants

*Autonomous personal life assistants, agent-driven memory operating systems, and multi-stream personal knowledge graphs
that compile multi-domain life data (health, finance, calendar, documents) into compounding, agent-maintained wikis.*

- [MemexOS](https://github.com/liushengyu/memexos) - An open-source personal memory operating system that compiles
  multi-platform captures (YouTube, Bilibili, X bookmarks, RSS, web pages, and Claude Code/Codex sessions) into an
  agent-searchable Markdown wiki. Features an automated nightly collection pipeline, a two-gate review architecture in
  Git worktrees (deterministic code checks and independent model verification), local vector search via qmd, and a
  local web console dashboard.
- [Memory OS](https://github.com/ClaudioDrews/memory-os) - A 7-layer local memory operating system built for Hermes
  Agent. It unifies trust-scored SQLite facts, session histories, and local vector retrieval with an automated,
  self-curating LLM Wiki pipeline that compiles system insights directly into flat markdown notes, allowing users to
  manually audit and edit their agent's long-term memory structures using desktop markdown editors like Obsidian.
- [OB1 (Nate B. Jones)](https://github.com/NateBJones-Projects/OB1) - An open-source personal knowledge operating system
  and agent memory infrastructure layer. Combines a PostgreSQL/Supabase database and remote MCP server with specialized
  recipes and schemas for entity extraction, typed reasoning edges (supports, contradicts, supersedes),
  human-in-the-loop review guards, and an on-demand wiki compiler that generates browsable topic and entity wiki pages
  from structured thoughts.
- [SelfBrain (WAVEPILLARS)](https://github.com/selfbrain/selfbrain) ([Website](https://wavepillars.com/builds/selfbrain/)) - An
  open-source personal life AI assistant and knowledge operating system for Cursor and Obsidian. Connects 11 personal
  data hubs to a CORE assistant with companion Python routines for frontmatter search, health telemetry analysis,
  index pruning, and wiki maintenance.
- [whoami.wiki](https://whoami.wiki/) ([GitHub](https://github.com/whoami-wiki/whoami)) - An open-source, private
  life-archiving system that converts digital data dumps (photo vaults, chat logs, bank transactions, and location
  histories) into a local personal encyclopedia. Uses autonomous agent pipelines to cross-reference unrelated
  metadata timelines into highly detailed, interlinked markdown pages complete with standard Wikipedia-style
  information sidebars, event logs, and relationship networks.
- [Zenod](https://zenod.dev/) ([GitHub](https://github.com/zenod-ai/zenod)) - An open-source personal AI memory
  agent and self-organizing vault librarian. Captures voice notes and messages (via WhatsApp and Telegram) and
  agent sessions (via MCP), filing immutable raw evidence with block-ID citations while updating living meaning
  pages (Areas, Projects, Notes) in a user-owned GitHub or Google Drive Markdown vault, complete with a deterministic
  weekly tree sweep and compactor.

### Editor Extensions and Plugins

*Plugins, themes, and extensions built for IDEs, code editors, and markdown-based note-taking clients.*

- [Auto LLM Wiki](https://github.com/youzhixiaomutou/auto-llm-wiki) ([Obsidian Plugin](https://community.obsidian.md/plugins/auto-llm-wiki)) - An open-source Obsidian plugin that automates the creation and maintenance of a Karpathy-style LLM Wiki, featuring multi-format text and vision OCR ingestion, an index-first natural language chat panel with conversation history, and local vault linting.
- [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) - An open-source Claude Code plugin and knowledge engine that builds compounding Obsidian vaults, featuring hot-cache context persistence, multi-agent batch ingestion, automated 8-category vault linting, and spatial canvas orchestration.
- [claude-wiki-pages (odere-pro)](https://odere-pro.github.io/claude-wiki-pages-plugin/) ([GitHub](https://github.com/odere-pro/claude-wiki-pages-plugin)) - An
  open-source Claude Code plugin and hook-enforced knowledge engine that compiles Obsidian vaults following Karpathy's
  LLM Wiki pattern. Powered by a deterministic Bun runtime, it features 18 tool-use lifecycle hooks for schema
  enforcement, 8 specialized subagents, Git-checkpointed auto-healing, and optional offline local model execution
  via Ollama.
- [Gemma 4 E4B LLM Wiki (yuimorii)](https://github.com/itsyuimorii/obsidian-gemma4-litert-wiki) ([Obsidian Plugin](https://community.obsidian.md/plugins/gemma-litert-wiki)) ([Demo](https://gemma-wiki-demo.vercel.app)) - A native Obsidian community plugin running Gemma 4 E4B locally via LiteRT-LM and WebGPU with zero external servers. Compiles raw notes into a separate markdown wiki layer with note summary cards, concept pages, shared tag vocabularies, provenance spot-checks, and contradiction sweeps.
- [Graph Explorer Base View (dsebastien)](https://github.com/dsebastien/obsidian-graph-explorer-base-view) ([Companion Article](https://www.linkedin.com/pulse/i-built-graph-explorer-obsidian-bases-heres-why-llm-wikis-dubois-m1pme/)) - An Obsidian
  plugin that visualizes a filtered set of notes as an interactive force-directed graph. Features built-in presets
  (like LLM Wiki Explorer), exploration/review status tracking, maturity pipeline indicators, and visual confidence
  coloring.
- [InfraNodus](https://github.com/noduslabs/infranodus) ([Website](https://infranodus.com/)) ([LLM Wiki Skill](https://infranodus.com/skills/llm-wiki)) - An open-source Node.js and Neo4j-based visual network analysis tool that maps unstructured text and markdown vaults into interactive knowledge graphs. Features a dedicated Obsidian graph view plugin and an official Model Context Protocol (MCP) server to help coding agents identify content gaps, analyze topical clusters, and query relationship structures in LLM Wikis.
- [Karpathy LLM Wiki](https://github.com/green-dalii/obsidian-llm-wiki) ([Website](https://llmwiki.greenerai.top/)) - A native Obsidian community plugin implementing Andrej Karpathy's three-layer wiki memory architecture entirely client-side. It parses vault files to extract atomic entity and concept pages, builds a deterministic bidirectional link topology, features an inline conversational streaming query interface with traceably cited links, and supports full local data sovereignty when routed through Ollama or LM Studio.
- [LLM Wiki (Dom Leca)](https://github.com/domleca/llm-wiki) ([Forum Post](https://forum.obsidian.md/t/new-plugin-llm-wiki-turn-your-vault-into-a-queryable-knowledge-base-privately/113223)) - A native Obsidian community plugin implementing Karpathy's compilation pattern locally via Ollama (Qwen 2.5 + Nomic Embed), featuring real-time event-driven background extraction, multi-modal hybrid search, and persistent natural language chat interfaces.
- [LLM Wiki (Microsoft)](https://github.com/microsoft/llmwiki) - An open-source VS Code extension and MCP server
  implementing Karpathy's LLM Wiki pattern. Features sidebar tree views for entities, concepts, and backlinks, an
  interactive `@wiki` Copilot Chat participant for multi-source synthesis, automated ingestion and linting passes,
  and a standalone `@llmwiki/core` MCP tool server.
- [LLM Wiki Tools (ulise)](https://github.com/ulise/obsidian-wiki-tools) - An
  open-source, offline Obsidian plugin for the human review side of Open Knowledge Format (OKF) LLM wikis. Provides
  a facet-filtered explorer, live file-tree coloring and filtering (`draft`, `stable`, `deprecated`, reviewed, stale),
  byte-preserving frontmatter review/deprecation actions appended to `log.md`, YAML profile rules, and OKF/wiki
  hygiene linting with Markdown report export for agents.
- [llm-knowledge-bases (rvk7895)](https://github.com/rvk7895/llm-knowledge-bases) - An open-source Claude Code plugin and skill suite that compiles raw multi-modal source documents (papers, YouTube transcripts, images, datasets) into an interlinked Obsidian wiki. Features three query depth levels (Quick, Standard, and Deep multi-agent research), artifact export for Marp slides and charts, and automated vault health linters.
- [Matryca Plumber](https://github.com/MarcoPorcellato/matryca-plumber) - An enterprise-grade, local-first background AI maintenance daemon and native FastMCP server for Logseq graphs. Directly handles direct Markdown AST block mutations with integrated Optimistic Concurrency Control, featuring background dangling link healing, zero-LLM link rot lints, a local cockpit UI, and deep developer optimization for Claude Code.
- [Nimbalyst Wiki](https://github.com/nimbalyst/nimbalyst-wiki) ([Website](https://nimbalyst.com/wiki/)) ([NimWiki](https://nimwiki.com/)) - An
  open-source Claude Code and Codex plugin in which the agent writes a local wiki for the person directing it. At the
  end of a session it records decisions (who made them, when, and the rejected option) and open questions with an
  owner in the pages they affect. It intentionally includes only the important things: handed to a person or an
  agent, the wiki should be enough to rebuild the project's current state. Pages can name the code paths they cover,
  and a local browser view edits Markdown, drawings, mind maps, spreadsheets, mockups, and interactive HTML pages,
  with 19 live example wikis, static-site export, and a freemium hosted Teams console on NimWiki.
- [SiderMem](https://www.sidermem.com/) ([Chrome Web Store](https://chromewebstore.google.com/detail/sidermem/cmknanohkhlpjfofleajpmjljpepbgeo) / [npm](https://www.npmjs.com/package/sidermem-cli)) - A personal
  knowledge base Chrome extension and companion CLI that captures web pages, notes, files, and multi-model AI chats.
  Automatically extracts entities and concepts to compile a connected personal wiki with interactive graph views,
  Obsidian-compatible Markdown export with wikilinks, and grounded conversational Q&A.
- [twillm](https://github.com/Jermolene/twillm) - A TiddlyWiki-powered local knowledge management wrapper explicitly built around the Karpathy LLM Wiki pattern. It watches an Obsidian-compatible directory of flat-file Markdown nodes to dynamically compile live query filters and interactive dashboards, eliminating index file staleness across parallel human and AI agent editing loops.
- [vault-operator (pssah4)](https://github.com/pssah4/vault-operator) ([Website](https://pssah4.github.io/vault-operator/)) - An agentic
  AI operating layer and Obsidian plugin that serves as a thinking partner. Reads vault notes, manages long-term
  memory, and coordinates local workflows using native tools, skills, and Model Context Protocol (MCP) integrations.

### CLI Compilers and Background Daemons

*Command-line compilation engines, background watcher daemons, cron processors, and automated pipelines that ingest
raw documents and compile structured Markdown/JSONL wikis.*

- [agent-wiki-cli](https://pypi.org/project/agent-wiki-cli/0.6.1/) - A CLI framework designed to build and maintain self-correcting flat-file markdown knowledge bases. Implements automated multi-format ingestion pipelines, two-pass semantic graph compiling, lint checking for broken linkages, and native slash-command hooks for AI terminal agents.
- [AKBP (rohitg00)](https://github.com/rohitg00/akbp) - A Python CLI and JSONL tool server implementing the LLM Wiki pattern as a protocol surface for agent runtimes. Features schemas for request/response envelopes, local SQLite FTS5 search indexing, write safety gates (dry-runs, review approvals), portability manifests, and conformance tests to carry knowledge across sessions and agents.
- [braindb (dimknaf)](https://github.com/dimknaf/braindb) - An open-source database engine and autonomous compiler implementing the LLM Wiki pattern on PostgreSQL and pgvector. Combines multi-query hybrid retrieval (trigrams, embeddings, 3-hop graph traversal, temporal decay) with background watcher and wiki scheduler sidecars that automatically extract typed entities and author living markdown pages, featuring dedicated Claude Code agent skills.
- [CacheZero](https://github.com/swarajbachu/cachezero) - An automated second brain framework built directly around the Karpathy LLM Wiki pattern. It features a custom browser extension to capture web sources, an automated compilation engine that uses local LLMs to generate structured markdown vaults with explicit `[[wikilinks]]`, and an integrated MCP server for terminal agent querying.
- [cobusgreyling/llm-wiki](https://github.com/cobusgreyling/llm-wiki) - A Python CLI and scaffolding template implementing Karpathy's LLM Wiki pattern with built-in MCP integration.
- [digital-me-dream-cycle](https://pypi.org/project/digital-me-dream-cycle/) - An offline, LLM-powered knowledge distillation and maintenance compiler engineered to automate vault cleanup. Implements a background "sleep state" routine that scans local Markdown files and YAML metadata configurations to resolve cross-session information conflicts, distill fragmented daily logs into high-signal wiki nodes, and continuously repair broken links or semantic orphans.
- [ex-brain](https://www.npmjs.com/package/ex-brain) ([Companion Article](https://en.oceanbase.com/blog/knowledge-base-thinks-inspired-by-karpathy-llm-wiki)) - A personal knowledge base CLI and compiling tool inspired by Karpathy's LLM Wiki and Garry Tan's GBrain. Instead of simply appending text, it uses LLMs to digest incoming notes into an updated 'current state' (archiving old context), extracting timelines and linking entities automatically. Leverages [seekdb](https://github.com/oceanbase/seekdb) (OceanBase's AI-native database) to execute hybrid vector-semantic and BM25 full-text search queries.
- [GBrain](https://github.com/garrytan/gbrain) - An open-source, markdown-first AI agent memory layer and knowledge graph compiler. It processes raw document directories, transcripts, and data captures into structured plain-text nodes, using zero-LLM entity extraction to map typed connection edges and an automated background "dream cycle" to handle profile enrichment, gap analysis, and citation repair across local agent frameworks.
- [Kenjaku (tpierrain)](https://github.com/tpierrain/kenjaku) - An open-source, local-first second brain and Karpathy LLM Wiki engine. Combines Git-backed, Obsidian-compatible Markdown vaults with automated multi-source ingestion (Slack, Gmail, Drive), background wiki-health maintenance (`/lint`, `/consolidate`, `/file-back`), and pluggable on-device embedding search.
- [Klore](https://github.com/vbarsoum1/llm-wiki-compiler) - A Python-based CLI knowledge compiler that structures multi-source research inputs into markdown files, featuring native configuration rule injectors for Cursor, Windsurf, and Copilot, alongside a dedicated Claude Code slash-command plugin.
- [knowledge-worker](https://github.com/rahulmranga/knowledge-worker) - A local-first, Python-based memory compiler designed to preserve context across separate agent sessions without database sprawl. It stores highly structured knowledge graphs inside portable, flat JSON files, utilizing a mandatory human-in-the-loop review gate and strict document-level excerpt provenance to eliminate hallucinated entity extraction and long-term memory drift.
- [Lexicon](https://github.com/jared-goering/lexicon) - An LLM-compiled knowledge base that ingests
  raw data into SQLite, compiling structured Markdown articles with backlinks, auto-generated wikilinks, and manual
  edit preservation.
- [LLM Wiki (nvk)](https://github.com/nvk/llm-wiki) - An open-source core engine and CLI toolkit implementing whole-topic archive lifecycle management, deep workspace linting with structural auto-repair capabilities, and platform-specific path environment diagnostics.
- [LLM Wiki Compiler (ussumant)](https://github.com/ussumant/llm-wiki-compiler) - A Claude Code and Codex-compatible plugin and CLI tool that compiles scattered Markdown files or entire repositories into local/global wikis, featuring codebase-mode auto-detection, a shared session context helper, and an interactive canvas-based knowledge graph.
- [llm_wiki_rag_pipeline (plaban1981)](https://github.com/plaban1981/llm_wiki_rag_pipeline) - A Python-based CLI knowledge compiler and retrieval pipeline that implements the Karpathy LLM Wiki pattern. Scaffolds local directories, ingests raw sources into interlinked Markdown files with structured YAML front matter, constructs a local cosine similarity search index via MiniLM embeddings, and runs questions through a streaming Q&A pipeline and structural validator.
- [llm-wiki-compiler (Atomic Memory)](https://github.com/atomicmemory/llm-wiki-compiler) - A TypeScript CLI tool and MCP server that compiles raw text into structured markdown wikis, featuring paragraph-level source provenance tracking, multi-provider model routing, and a rule-based workspace linter.
- [memwiki (hereisSwapnil)](https://github.com/hereisSwapnil/memwiki) ([npm](https://www.npmjs.com/package/memwiki)) - A
  zero-dependency CLI scaffolding tool and persistent project memory protocol for AI agents (Claude Code, Cursor,
  Copilot). Initializes a structured .memory/ directory with raw storage, a hot context cache (hot.md), append-only
  changelogs (log.md), architecture decision records, and multi-agent root hooks.
- [my-wiki](https://pypi.org/project/my-wiki/) - A local-first, Git-synced repository management utility for terminal AI workflows. It enforces a strict, predictable `wiki/` flat-file directory contract on the local filesystem, optimizing how external tools like Claude Code and Cursor discover, parse, and commit markdown knowledge files without database overhead or proprietary lock-in.
- [Patina](https://github.com/soyrochus/patina) ([Deep Dive](https://www.linkedin.com/pulse/patina-turning-karpathys-llm-wiki-pattern-rust-cli-van-der-kleijn-hjm4e/)) - A high-performance, single-binary Rust CLI tool explicitly designed around the Karpathy LLM Wiki pattern. It utilizes memory-mapped reads to parse local markdown directories and extract frontmatter metadata, compiling deterministic in-memory connection graphs with zero heavy database sidecars.
- [scribe (oliver-kriska)](https://getscribe.dev/) ([GitHub](https://github.com/oliver-kriska/scribe)) - A single-binary
  Go CLI and daemon that compiles Git repos, coding agent sessions (Claude Code, Codex), and notes into a Markdown
  wiki. Features two-pass ingestion into `raw/` and `wiki/` directories, rolling hot context, automated cron-driven
  linting and dream cycles, and semantic search via qmd.
- [secure-llm-wiki (NicoBleh)](https://github.com/NicoBleh/secure-llm-wiki) - A Python CLI and defense-in-depth
  knowledge compiler implementing Karpathy's LLM Wiki pattern to prevent indirect prompt injection and source
  poisoning. Features a 7-stage pipeline with input sanitization, nonce-delimited extraction, URI trust tiering,
  dual-model adversarial reviews, and quarantined write-gates.
- [sessionwiki (necroz)](https://github.com/necroz/sessionwiki) ([Demo](https://necroz.github.io/sessionwiki/)) - A
  local-first Python CLI compiler, background daemon, and MCP server that compiles coding session transcripts across
  Claude Code, Codex CLI, Cursor, Gemini CLI, Copilot, ZCode, and OpenCode into an interlinked Markdown wiki. Features
  LLM synthesis, automated sync hooks, cluster consolidation for low-signal runs, an interactive session graph, and an
  MCP server for historical decision retrieval.
- [suwonleee/llmwiki](https://github.com/suwonleee/llmwiki) - A local-first compounding engineering logbook and topic compiler featuring automatic capture and memory quizzes.

### Open Knowledge Format (OKF) Harnesses

*CLI tools, generation pipelines, and execution harnesses built specifically to compile, maintain, and validate
Google Open Knowledge Format (OKF) bundles.*

- [Cartographer (BeppeTemp)](https://github.com/BeppeTemp/cartographer) ([Website](https://beppetemp.github.io/cartographer/)) - An MCP server
  that lets a team's coding agents maintain a shared OKF wiki only through validated tools, with Git history, lint,
  link checks, and a 3D web atlas.
- [engram CLI (jeromeetienne)](https://github.com/jeromeetienne/engram) - A CLI utility for managing OKF wikis, providing validation, indexing, and link checking for Claude Code agents.
- [llm-wiki (dotdrelle)](https://github.com/dotdrelle/llm-wiki) - A local-first Markdown knowledge engine and CLI
  implementing the Karpathy LLM Wiki pattern and Google Open Knowledge Format (OKF). Ingests raw sources into
  structured concept pages with strict extraction contracts, featuring LanceDB vector indexing, deliverable
  compilation from templates, citation graph querying via MCP, and an agent-proposals review queue.
- [llm-wiki (hsuanguo)](https://github.com/hsuanguo/llm-wiki) - An open-source OKF-native knowledge base compiler
  and Python CLI (lwiki) implementing Karpathy's LLM Wiki pattern under Open Knowledge Format v0.2. Features
  agent skills for automated ingestion cascades and backlink audits, raw source drift tracking, deterministic
  OKF conformance validation, legacy vault migration, and a local web viewer.
- [llm-wiki (sidleo)](https://github.com/sidleo/llm-wiki) - An
  open-source, vendor-neutral OKF v0.2 knowledge harness sharing one JavaScript core across ten agent interfaces
  (Claude Code, Codex, OpenCode, pi, DSH, Trae CLI, MiMo Code, Doubao Work, MCP server, and skill/CLI). Supports
  14 actions (`wiki_list`, `wiki_search`, `wiki_get` with backlinks, `wiki_validate`, `wiki_lint`, `wiki_sync`),
  bottom-up `AGENTS.md` write gates, per-directory `APPEND_SYSTEM_PROMPT.md` rules, and conflict-safe Git sync.
- [mycelium-mind (pkcpkc)](https://github.com/pkcpkc/mycelium-mind) ([Companion Article](https://paul-hackenberger.medium.com/mycelium-mind-loves-open-notebook-10adf1ca7e73)) - An open-source, fully offline,
  schema-driven multi-vault compiler pipeline and wiki engine for Obsidian and MkDocs conforming to the Open Knowledge
  Format (OKF). Features multimodal ingestion (Vision OCR for PDFs, Whisper for audio), batched LLM entity card
  synthesis, automated cross-entity overviews, event webhooks, local Git branching and PR creation on sync, and
  bidirectional delta synchronization with Open Notebook.
- [OKF Harness (pumblus)](https://github.com/pumblus/okf-harness) ([Website](https://okf-harness.dev/)) - An
  agent-first, local-first, terminal-native harness for maintaining OKF-compatible LLM Wikis. Registers raw sources
  under `raw/sources/`, produces ingest plans, and compiles synthesized Markdown pages under `wiki/` with byte-level
  citation verification, exposing deterministic commands (`okfh evidence`, `okfh check`, `okfh graph`) to agents
  alongside self-contained local HTML graph reports.
- [Open Knowledge CLI](https://github.com/openknowledge-sh/openknowledge) ([Website](https://openknowledge.sh)) - An open-source CLI, daemon, and isolated Docker runtime
  implementing the OKF v0.1 spec for self-maintaining repositories.
- [quarry-kb](https://pypi.org/project/quarry-kb/) - A configuration-driven knowledge-ingestion harness and compilation tool for Python environments. It enforces rigid structural contracts when translating raw, unstructured documents into organized flat-file notebooks, utilizing declarative schema files to programmatically handle directory sorting, standardize YAML frontmatter metadata layout, and map explicit cross-note link pathways.
- [serradura/okf-gem](https://github.com/serradura/okf-gem) ([Website](https://okfgem.com/)) - The complete CLI, library, and graph server harness for creating, maintaining, and visualizing OKF bundles.

### Vault-Centric Compilers and Local Managers

*Compilers and management layers tailored specifically for personal markdown vaults (Obsidian, Logseq, MkDocs),
featuring interactive terminal review wizards, visual graphs, and vault curation engines.*

- [browzy.ai](https://github.com/VihariKanukollu/browzy.ai) - An open-source, self-hosted TypeScript knowledge compiler designed to ingest messy digital data streams and compile them into a structured, self-organizing personal memory layer.
- [jackwu321/Quant_LLM_Wiki](https://github.com/jackwu321/Quant_LLM_Wiki) ([PyPI](https://pypi.org/project/quant-llm-wiki/)) - A specialized implementation of the Karpathy LLM Wiki pattern engineered specifically for quantitative finance research. Features multi-source ingestion of trading PDFs, web links, and financial articles into a local Markdown vault using strict domain-specific metadata schemas, inline LaTeX mathematical formatting, and a dedicated "Rethink Layer" for continuous strategy auditing, validation tracking, and post-mortem charting.
- [KeepThread](https://keepthread.jianlanzhiwei.com/) - A local-first browser extension (Chrome, Edge, and Firefox)
  that compiles web AI chats into Obsidian vaults using the Karpathy LLM Wiki pattern without an MCP server. Features
  structured `<vault_patch>` compilation (`create`, `append_section`, `replace_section`, `update_properties`),
  in-browser Myers diff review with CAS conflict locking and pre-image undo, automatic `wiki/index.md` and
  `wiki/log.md` maintenance, IndexedDB BM25 note recall, and offline ChatGPT/Claude `.zip` history ingestion.
- [LLM Wiki Newsroom (alfadur7)](https://github.com/alfadur7/llm-wiki-newsroom) ([Website](https://alfadur7.github.io/llm-wiki-newsroom/)) - A multi-agent, local-first knowledge base framework implementing Karpathy's LLM Wiki pattern as a five-role newsroom. Features separated authoring and review gates, an interactive D3 knowledge graph, cascading note updates, and a self-improving meta-loop where recurrent mistakes refine the system's own authoring rules.
- [LLM Wikid](https://github.com/shannhk/llm-wikid) - A multi-phase shell compilation framework for Obsidian vaults that implements automatic inbound media extraction, programmatic categorization routing, and mandatory cognitive bias countermeasure modules.
- [llm-wiki (hellohejinyu)](https://github.com/hellohejinyu/llm-wiki) ([npm](https://www.npmjs.com/package/llm-wiki)) - A Node.js-based CLI personal wiki manager. Scaffolds directories into a structured Markdown wiki, processes raw files into interlinked pages using LLM patches, runs questions through a multi-step ReAct agent, and performs static and semantic linting checks (orphans, dead links, contradictions) with automated stub creation.
- [LLM-Wiki (NiharShrotri)](https://github.com/NiharShrotri/llm-wiki) - A Python-based CLI knowledge compiler and local web server implementing the Karpathy LLM Wiki pattern on Ollama (Qwen3-14B). Features automated structure ingestion, hybrid text retrieval (BM25 + vectors + reranking via QMD), a streaming Web UI chat interface, and a D3 force-directed knowledge graph visualization.
- [llm-wiki-starter (eleven-net-cn)](https://github.com/eleven-net-cn/llm-wiki-starter) - A one-command CLI scaffolding
  tool and agent skill implementing the Karpathy LLM Wiki pattern. Generates a three-layer directory structure
  (raw/, wiki/, templates/), pre-configures AGENTS.md and CLAUDE.md guidelines, auto-configures 17 essential Obsidian
  plugins and themes, and installs companion agent skills.
- [llmwiki (Lucas Astorian)](https://github.com/lucasastorian/llmwiki) - An open-source Python engine and local web dashboard that indexes directories into a local SQLite repository, serving a specialized MCP adapter to automate Claude-driven wiki compilation and citation tracking.
- [obsidian-llm-wiki-local (kytmanov)](https://github.com/kytmanov/obsidian-llm-wiki-local) - An open-source, 100% local
  CLI compiler (succeeded by Synto) that parses Markdown notes using Ollama to extract entities and automatically
  compile interlinked Obsidian concept wikis.
- [Oh My Wiki](https://pypi.org/project/oh-my-wiki/) - A local-first Python package and CLI utility implementing an interactive management layer for Karpathy-style markdown vaults. It pairs a multi-vault SQLite registry with an interactive Socratic terminal wizard that prompts users to evaluate, refine, or reject agentic knowledge extractions before they are written to disk, preventing unstructured data corruption.
- [quicky-wiki (anzal1)](https://github.com/anzal1/quicky-wiki) - A Node.js-based CLI and dashboard server that compiles document vaults into confidence-scored, self-maintaining LLM wikis. Automatically extracts facts, detects contradictions, structures timelines, and serves an interactive D3 force-directed knowledge graph and Ask Wiki chat interface.
- [Tome (chicken-noodle-chris)](https://github.com/chicken-noodle-chris/tome) - A Claude Code plugin and CLI utility that enforces vault directory contracts, runs linting, and serves Quartz views.
- [vault-curator](https://github.com/ClaudioDrews/vault-curator) - A local, Python-based knowledge system compiler that transforms massive Markdown vaults into self-organizing environments for AI agents. It processes flat-file directories to automatically inject structural frontmatter metadata, compute semantic connection links, and compile persistent Maps of Content (MOCs) to optimize downstream agent retrieval.

### Codebase and Documentation Builders

*CLI tools specifically engineered to scan source code, Git history, and AST structures to compile/maintain developer-facing agent docs.*

- [AI Research OS](https://github.com/iusztinpaul/ai-research-os-workshop) - A file-driven multi-agent research framework and compilation engine. It aggregates local notes, codebase snapshots, and web captures into an immutable raw directory, generating a mirrored, highly interconnected LLM Wiki layer composed of flat markdown concept nodes and a unified YAML schema map to optimize downstream context validation.
- [Archcore](https://github.com/archcore-ai/archcore) ([Website](https://archcore.ai)) - A Git-native context
  engineering CLI and MCP server for AI coding agents. Compiles and links typed Markdown project docs (architecture
  overviews, specs, ADRs, rules, plans) inside `.archcore/`, with hooks and bidirectional code-vs-doc drift reviews.
- [AutoWiki (Factory)](https://docs.factory.com/automations/wiki/overview) ([News](https://factory.com/news/wiki)) - An
  automated codebase wiki compilation engine for Droid CLI and CI workflows. Analyzes repositories to generate
  structured Markdown wikis (architecture overviews, module breakdowns, conventions), featuring auto-sync to GitHub
  Wikis (`.wiki.git`), a versioned web viewer, and automated regeneration on every Git push.
- [ByteRover](https://github.com/campfirein/byterover-cli) ([Website](https://www.byterover.dev/)) - An open-source, file-based local memory engine and interactive CLI tool that compiles codebase interactions into a hierarchical Context Tree, featuring agent-native curation, an adaptive knowledge lifecycle layer, sub-100ms hybrid text retrieval, and multi-IDE MCP portability.
- [Code Wiki (Google)](https://codewiki.google/) - A cloud-hosted developer documentation platform that automatically
  compiles and serves continuously updated codebase wikis from public Git repositories. Synthesizes architecture
  overviews, module deep-dives, API references, and dynamic sequence diagrams hyperlinked directly to source
  definitions, featuring tight commit tracking against HEAD and a grounded Gemini chat assistant.
- [CodeAlmanac](https://www.codealmanac.com/) ([GitHub](https://github.com/AlmanacCode/codealmanac)) - A local codebase wiki CLI for agents. Automatically syncs agent sessions and runs local background gardening passes.
- [Compass](https://compass.crab.build/) ([GitHub](https://github.com/crabbuild/compass)) - An open-source, local-first
  Rust knowledge graph engine for codebases and project artifacts, inspired by Graphify. Scans repository ASTs, Git
  history, and dependencies without external vector databases, compiling architecture maps and exporting directly
  to interlinked Markdown wikis, Obsidian vaults, and an integrated MCP server for coding agents.
- [DeepWiki (Cognition)](https://deepwiki.com/) ([Docs](https://docs.devin.ai/work-with-devin/deepwiki)) - An AI
  documentation platform that auto-generates comprehensive, multi-page codebase wikis with architecture diagrams,
  source code links, and grounded conversational search. Configurable via `.devin/wiki.json`, it provides a remote
  Model Context Protocol (MCP) server (`mcp.deepwiki.com`) for agents to inspect repository structure and pages.
- [EKOS](https://ekos.dev/) ([GitHub](https://github.com/alexeyban/EKOS)) - An open-source, Rust-based enterprise
  knowledge compiler and CLI. Transforms source code (ASTs across Rust, Python, TypeScript, and binaries), Git
  history, schemas, and documents into an append-only, evidence-backed semantic ledger, compiling structured
  Markdown/HTML documentation suites and exposing a read-only MCP server for coding agents.
- [Enzyme](https://enzyme.garden/) - A local-first memory indexer that compiles folder structures, backlinks, and tags into pre-computed concept "catalysts," providing sub-millisecond local context lookups and automated skill integration for Claude Code and Codex.
- [Graft](https://trailhq.com/graft) ([GitHub](https://github.com/trailhq/Graft)) - An open-source codebase context
  engine and CLI for coding agents. Combines tree-sitter AST parsing across 23 languages with a two-pass LLM
  compilation loop to generate a directory of interlinked Markdown nodes (with summaries, crux excerpts, and typed
  wikilinks), featuring automated background freshness sync, an integrated MCP server, and Claude Code hooks.
- [lat.md](https://www.lat.md/) ([GitHub](https://github.com/1st1/lat.md)) - A codebase knowledge graph format and CLI utility ("Agent Lattice") written in Markdown. Structures project context into a directory of interconnected files using wiki links and maps them back to the codebase via source code comments, featuring checks to prevent doc drift and support for offline semantic vector search.
- [Lightkeeper](https://github.com/Light5566/claude-lightkeeper) - A plugin for Claude Code, Hermes Agent, and Codex
  that keeps an Obsidian-compatible wiki of a codebase, one note per module with a reason on every link, and uses
  agent hooks so the agent reads the owning note before editing a file and updates it before it stops.
- [llm-code-wiki (dylannalex)](https://github.com/dylannalex/llm-code-wiki) - A Python CLI tool that compiles codebase interactions and search results into a structured, local Markdown wiki. Features file hashing to track repository mutations, direct code file linking, and automated note updates.
- [llm-wiki (ivankuznetsov)](https://github.com/ivankuznetsov/llm-wiki) ([Companion Article](https://hackernoon.com/how-i-built-a-self-maintaining-knowledge-base-for-6-projects-using-claude-code-and-karpathys-llm-wiki)) - An open-source agent plugin and CLI manager implementing the Karpathy LLM Wiki pattern across multi-project environments, compatible with Claude Code, Codex, and Pi. Provides automated project bootstrapping, master cross-project wiki navigation boundaries, and context injection boundaries for CLAUDE.md and AGENTS.md.
- [lorewiki](https://pypi.org/project/lorewiki/) - A local-first knowledge base engine optimized for LLM-assisted development loops. It utilizes a hybrid retrieval architecture matching structural file hierarchies with local SQLite FTS5 and BM25 token search to parse and serve exact codebase context blocks without cloud databases.
- [LWC](https://janyork.github.io/llm-wiki-cli/) ([GitHub](https://github.com/JanYork/llm-wiki-cli) / [npm](https://www.npmjs.com/package/@i-xor/lwc)) - A proactive agent memory CLI written in Rust, designed to connect local Markdown files and SQLite knowledge graphs directly to agent workspaces (Claude Code, Codex, Cursor, pi). It allows agents to autonomously recall, maintain, and update source-grounded wiki pages, citations, and links, featuring native MCP server hosting, bitemporal segmentation locators, and a bundled self-configuration installer skill.
- [Nium-Wiki](https://github.com/niuma996/nium-wiki) ([npm](https://www.npmjs.com/package/nium-wiki)) - An agent skill
  and CLI that compiles codebases into structured Markdown wikis aligned with the Karpathy LLM Wiki pattern. Extracts
  architecture and dependency graphs with Mermaid diagrams, domain module guides, and API docs, featuring
  SHA256-based incremental updates, multi-language documentation mirroring, and an offline interactive graph viewer.
- [OpenDeepWiki](https://opendeep.wiki/) ([GitHub](https://github.com/AIDotNet/OpenDeepWiki)) - An open-source,
  full-stack web platform and self-hosted knowledge base compiler for software repositories built with .NET 10 and
  Next.js 16. Ingests Git repositories to compile structured documentation suites, wiki catalogs, multi-language
  translations, interactive mind maps, and Graphify visual graphs, exposing repository-scoped MCP endpoints,
  background worker daemons, and multi-user administration.
- [OpenTrace](https://opentrace.ai/) ([GitHub](https://github.com/opentrace/opentrace)) - An open-source, local-first
  knowledge graph platform and CLI (`opentraceai`) that maps codebase architecture, call graphs, and documents.
  Compiles multi-format sources into structured markdown vaults, clusters modules via community detection, exports
  Obsidian-compatible wiki vaults with wikilinks, and provides MCP tools and Claude Code plugins.
- [OpenWiki (LangChain)](https://github.com/langchain-ai/openwiki) ([Introductory Blog Post](https://www.langchain.com/blog/introducing-openwiki-an-open-source-agent-for-repo-documentation)) - An open-source CLI that compiles and maintains flat-file Markdown agent documentation inside the `openwiki/` directory.
- [repowise](https://repowise.dev/) ([GitHub](https://github.com/repowise-dev/repowise)) - An open-source codebase
  intelligence CLI and wiki compiler. Parses repositories into dependency and call graphs across 28 languages to
  auto-generate markdown codebase wikis (subsystems, symbol maps, API contracts, dependency cycles) with zero model
  token spend, featuring post-commit update hooks, markdown file export, and ten MCP tools for coding agents.
- [Wenlan](https://github.com/7xuanlu/wenlan) - A local-first Rust CLI and daemon that turns source-backed captures into maintained Markdown wiki pages, with citation-gated refresh, MCP access, agent plugins, and inspectable local Git history.
- [wiki-from-code-with-llm-wiki-karpathy (balukosuri)](https://github.com/balukosuri/wiki-from-code-with-llm-wiki-karpathy) ([Companion Article](https://medium.com/@k.balu124/how-i-turned-andrej-karpathys-llm-wiki-into-a-tool-that-writes-wiki-s-from-code-cfb7f73afa52)) - A codebase documentation compiler template and Git post-commit hook configuration. Automatically triggers on commit to diff changes, feeding them to Claude Code, Cursor, or Codex to compile and maintain a structured Markdown wiki (architecture, APIs, user guides, decisions) alongside a pre-configured Obsidian vault.

### Graph Compilation and Semantic Link Analyzers

*Compilers and utilities that parse Markdown link topologies to build typed knowledge graphs, semantic networks, and interactive node visualizations.*

- [Atomic](https://github.com/kenforthewin/atomic) - An open-source, self-hosted personal knowledge base built in Rust that transforms freeform markdown notes into a semantically linked graph, featuring asynchronous chunking pipelines via sqlite-vec, auto-generated tag wikis with inline citations, an integrated MCP server, and a force-directed canvas.
- [Cosma](https://cosma.arthurperret.fr/index.html) - An open-source, command-line document graph compiler that parses local plain-text folders with `[[wiki links]]` and YAML metadata into interactive, self-contained HTML/JS visualization networks. Features contextual backlink maps, automated citation processing, advanced focus filtering, and zero-dependency static builds perfectly optimized for publishing agent-managed knowledge bases.
- [PENgram (Penfield Labs)](https://github.com/penfieldlabs/pengram) ([Companion Article](https://dev.to/penfieldlabs/we-fixed-karpathys-llm-wiki-pengram-is-the-typed-knowledge-graph-pipeline-everyone-asked-for-j3j)) - An open-source knowledge graph extraction pipeline. Parses raw content (code, documents, PDFs, audio transcripts) and compiles structured knowledge graphs with defined relationship types (supports, contradicts, supersedes) using a modular vocabulary, projecting to Obsidian vaults, HTML visualizations, and JSON schemas.
- [sage-wiki (xoai)](https://github.com/xoai/sage-wiki) ([X Article](https://x.com/xoai/status/2040936964799795503)) - A Go-based graph memory and compiling engine implementing the Karpathy LLM Wiki pattern. Supports flat-file raw document ingestion, hybrid chunk-level search (BM25 + vectors + graph traversal), 19 MCP tools, an interactive terminal dashboard (TUI), and a web UI server. Features opt-in triple extraction and entity resolution to construct an evidenced graph with source provenance and per-fact citations.
- [Tesserae](https://ca1773130n.github.io/Tesserae/index.html) ([GitHub](https://github.com/ca1773130n/Tesserae) / [PyPI](https://pypi.org/project/tesserae/)) - A local-first context engine and CLI tool that compiles project files (code, docs, PDFs) and agent session logs into a typed knowledge graph. Serves cited contexts on demand (via terminal or MCP) and automatically consolidates memory (pruning, consolidation loops) when idle, projecting knowledge into Markdown directories, Obsidian vaults, and static HTML graph sites.
- [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) - A highly advanced, cross-platform multi-agent compilation engine and plugin suite for Claude Code, Cursor, and Gemini CLI. Uses a deterministic Tree-sitter and LLM hybrid pipeline to synthesize directories into local, versionable knowledge-graph topologies, featuring a dedicated `/understand-knowledge` framework for parsing and visualizing community clusters within Karpathy-pattern markdown wikis.
- [WikiMoth](https://wikimoth.com/) ([GitHub](https://github.com/juliangeymonat-jpg/wikimoth)) - A local-first deterministic memory compiler and retriever for plain-markdown wikis. Indexes and walks double-bracket wiki link graphs in code without LLMs or vector databases, reducing context size by ~99% while exposing auditable retrieval node-chains and a zero-dependency web viewer.

### Ingestion and Synchronization Utilities

*CLI utilities and daemons that download, sync, scrape, or extract raw documents to ingest them into the wiki format.*

- [codeglance](https://pypi.org/project/codeglance/) - A codebase compilation utility that dynamically extracts structural maps, code blocks, and layout metadata from a local directory. It outputs a deterministic, flat-file "readable wiki" and a token-optimized AI context brief explicitly formatted for agentic ingestion.
- [HemachandranD/notionwiki](https://github.com/HemachandranD/notionwiki) ([Companion Article](https://hemz.medium.com/notionwiki-a-notion-workspace-wiki-your-ai-assistant-can-understand-5a822ce0cdc4)) - A CLI bridge that pulls Notion workspace pages into a local raw
  Markdown directory to feed LLM wiki compilation loops.
- [llm-wiki-tools](https://pypi.org/project/llm-wiki-tools/) - A localized Python CLI utility suite realizing the Karpathy "knowledge as code" blueprint. Operates strictly on a local three-tier directory hierarchy (`updates/`, `raw/`, `wiki/`) to facilitate surgical block-level patching via STDIN, featuring an integrated schema linter, automated source file archiving, and native `markitdown` ingestion.
- [obsidian-knowledge](https://github.com/crypdick/obsidian-knowledge) - An open-source Python automation toolkit that tracks file configurations and packs directory trees within local Obsidian vaults into streamlined context frames optimized for terminal coding agents.
- [Pieces](https://pieces.app/) - A local-first developer context and snippet manager driven by an on-device Long-Term Memory (LTM) engine, exposing workflow history, auto-tagged codebases, and structural metadata to external agents via an integrated MCP server.
- [plasma-ai/wiki](https://github.com/plasma-ai/wiki) ([Docs](https://docs.plasma.ai/wiki)) - A Python CLI and Claude Code plugin that automates directory indexing, link validation, and frontmatter curation.
- [ptonlix/beeweave](https://github.com/ptonlix/beeweave) ([Docs](https://ptonlix.github.io/beeweave/)) - A CLI workbench and agent skill suite designed to compile and manage captures, drafts, and markdown knowledge vaults.
- [Trove (Lowside-Labs)](https://github.com/Lowside-Labs/Trove) - A local-first macOS desktop application and CLI sync utility that aggregates digital bookmarks, likes, and stars from X, Instagram, Substack, GitHub, Hacker News, Claude, and ChatGPT into a unified local workspace directory. Generates default agent instructions (CLAUDE.md, AGENTS.md, INDEX.md) for direct querying by terminal coding models.
- [wikidesk (ilya-epifanov)](https://github.com/ilya-epifanov/wikidesk) - A companion server and infrastructure daemon for LLM Wikis written in Rust. Turns named wiki repositories into shared, multi-agent knowledge services where coding agents read local mirrors, dispatch background sandboxed research agents via MCP and REST APIs, and automatically synchronize wiki updates across session lifecycle hooks.

### MCP Servers and Integrations

*Model Context Protocol (MCP) servers and integrations designed to expose local knowledge graphs to external AI agents.*

- [AdvWiki (dfalci)](https://github.com/dfalci/mcp-advwiki) - A local-first Model Context Protocol (MCP) server
  written in Rust that provides persistent project memory for coding agents. Compiles architecture decisions,
  conventions, and raw evidence into an Obsidian-compatible Markdown wiki with Tantivy-powered BM25 and hybrid
  semantic search, verifiable claims tracking, reviewable diff proposals, graph navigation tools, and automated
  Git versioning.
- [ai-memory (akitaonrails)](https://github.com/akitaonrails/ai-memory) - An open-source, local-first long-term memory Model
  Context Protocol (MCP) server written in Rust. Acts as a context bridge to facilitate seamless handoff and continuity
  between different AI coding agent vendors.
- [Alter Ego](https://github.com/SebastiaanBoon/cloud-alter-ego) ([Website](https://cloudalterego.cafeboon.com)) - A remote Model Context Protocol connector
  that keeps rules, profile and work history as plain Markdown files in your own cloud storage and shares them with
  Claude, ChatGPT, Gemini and other AI chats.
- [Beever Atlas](https://github.com/Beever-AI/beever-atlas) ([Website](https://docs.beever.ai/atlas)) - An open-source, self-hostable conversational knowledge compiler and MCP server that transforms Slack, Discord, and Teams chat streams into a structured Neo4j knowledge graph and an auto-generated Markdown wiki with granular permission mirroring.
- [code-review-graph](https://code-review-graph.com/) ([GitHub](https://github.com/tirth8205/code-review-graph)) - A local-first incremental code review compiler and MCP server. Uses tree-sitter AST parsing to map codebase structure into SQLite relationship graphs, analyzing changed-file blast radiuses and test gaps to feed precise context to review agents.
- [codebase-memory-mcp](https://deusdata.github.io/codebase-memory-mcp/) ([GitHub](https://github.com/DeusData/codebase-memory-mcp)) - A high-performance code intelligence engine and MCP server written in C. Parses repository AST structures across 158 languages using tree-sitter, offering hybrid type resolution for 11 languages to build a local codebase knowledge graph. Exposes 15 MCP tools (semantic/vector search, call graphs, HTTP routes, dead code detection) and serves a built-in 3D graph visualization UI.
- [CodeGraph](https://colbymchenry.github.io/codegraph/) ([GitHub](https://github.com/colbymchenry/codegraph)) - A local-first code graph compiler and MCP server powered by a Rust kernel. Parses codebase AST structures via tree-sitter, building SQLite-backed dependency and call graphs that auto-sync on file change to serve dense, surgical context to coding agents.
- [ColdMemory](https://github.com/ColdStack-dev/coldstack) ([PyPI](https://pypi.org/project/coldmemory/)) - A
  local-first, zero-dependency Python knowledge compiler, CLI, and stdio MCP server (plus Claude Code plugin) for
  plain Markdown folders and Obsidian vaults. Serves verified live `file:line` citations with no LLM calls at ingest,
  keyed decision overrides (`--why-not`), automatic secret redaction, instant `rm` forget, and auto-wiring for
  Claude Code, Claude Desktop, Cursor, and Codex.
- [frankchu91/mindbase](https://github.com/frankchu91/mindbase) - An MCP server and Claude Code plugin implementing/enforcing the Karpathy LLM Wiki pattern with automated context synthesis.
- [GitNexus](https://github.com/abhigyanpatwari/GitNexus) ([Website](https://gitnexus.vercel.app/)) - A zero-server, client-side code intelligence engine that compiles entire repositories into a structured knowledge graph and automated markdown wiki, utilizing local WebAssembly databases and an MCP server to provide deep architectural awareness to coding agents.
- [KnowledgeX](https://github.com/rahulnyk/KnowledgeX) ([npm](https://www.npmjs.com/package/knowledgex)) ([Companion Article](https://pub.towardsai.net/knowledgex-build-your-personal-knowledge-library-with-your-ai-230742ad4334)) - A
  local-first personal knowledge library runtime, CLI (`kx`), and Model Context Protocol (MCP) server for Claude
  Desktop, ChatGPT, and Codex. Compiles conversational decisions and insights into Open Knowledge Format (OKF) bundles
  with human confirmation gates, non-destructive replacement chains for modified decisions, and health linting.
- [lacuna-wiki (Labhund)](https://github.com/Labhund/lacuna-wiki) - A Python-based CLI utility, background daemon, and MCP server that compiles web resources, PDFs, and YouTube transcripts into Obsidian-compatible markdown vaults. Exposes a unified MCP tool (wiki) to support hybrid DuckDB-backed search, automated cross-link sweeping, claim verification audits, and topic cluster synthesis.
- [Link](https://github.com/gowtham0992/link) ([Website](https://gowtham0992.github.io/link/)) - An open-source local memory engine and MCP server for terminal agents that compiles assets into markdown vaults, featuring built-in graph visualizations, automated structural health healing, and rigorous local security sanitization.
- [Linkly AI](https://github.com/LinklyAI/linkly-ai-cli) ([Website](https://linkly.ai/)) - A lightweight local document search engine and MCP server that compiles filesystem data into an AI-ready context layer, featuring progressive outline indexing, fast multilingual fuzzy matching, and deep regex terminal grep filtering.
- [llm-wiki (geronimo-iia)](https://github.com/geronimo-iia/llm-wiki) ([crates.io](https://crates.io/crates/llm-wiki-engine)) - A headless, git-backed wiki engine written in Rust that exposes 23 MCP tools and streaming ACP support for agents and IDEs. Features JSON-Schema-validated frontmatter, Tantivy full-text indexing, typed knowledge graph generation (Mermaid/DOT), and zero internal LLM dependencies.
- [llm-wiki-karpathy (harrylabs)](https://www.npmjs.com/package/@harrylabs/llm-wiki-karpathy) - A multimodal Markdown
  wiki runtime, CLI, and stdio MCP server for Obsidian vaults implementing the Karpathy LLM Wiki pattern. Supports
  text, PDFs, images, and tabular data with intermediate representation caching (`.llm-kb/representations/`),
  exposing 21 tools for source preparation, gap mapping, index rebuilding, and deterministic health linting.
- [llm-wiki-kit (iamsashank09)](https://github.com/iamsashank09/llm-wiki-kit) - A Python-based CLI and Model Context Protocol (MCP) server that connects knowledge bases to Claude Desktop, Codex, Cursor, and Windsurf. Enables agents to ingest multi-format sources (PDFs, URLs, YouTube videos, Markdown), automatically generate cross-referenced wiki nodes, and maintain persistent memory across separate chat sessions.
- [LLM-WIKI-MCP (Electro-resonance)](https://github.com/Electro-resonance/LLM-WIKI-MCP) - A local-first Markdown knowledge
  system and Model Context Protocol (MCP) server implementing the Karpathy LLM Wiki pattern. Ingests multi-format
  documents into an indexed SQLite-backed vault, exposing 22 MCP tools for retrieval, context-pack generation, Mermaid
  graph export, link linting, automated repair, and local Ollama-powered Q&A.
- [llm-wiki-memory (ctxr-dev)](https://github.com/ctxr-dev/llm-wiki-memory) - A local, git-versioned memory engine and Model Context Protocol (MCP) server for AI coding agents. Compiles session traces into plain-Markdown wiki leaves, featuring on-device ONNX embeddings for semantic recall, automated Claude Code lifecycle hooks, human-in-the-loop write-gating for lessons, and offline consolidation passes.
- [mcp-llm-wiki (np6126)](https://mcpmarket.com/server/llm-wiki-3) ([GitHub](https://github.com/np6126/mcp-llm-wiki)) - A Git-backed HTTP Model Context Protocol (MCP) server providing an isolated tool surface for Karpathy-style LLM Wikis. Features 8 atomic tool primitives, ETag optimistic concurrency with custom merge-drivers for index and log contention, Markdown sanitization, containerized isolation, four companion agent skills, and operator CLIs (wiki-init, wiki-clip).
- [Memora](https://github.com/agentic-box/memora) - A lightweight open-source MCP memory server that decomposes markdown files into structural semantic fragments, featuring automated tool schema sanitization, real-time graph visualizations, and automated LLM-driven deduplication.
- [Nuttle](https://nuttle.dev/en/) ([GitHub](https://github.com/shiyue1250/nuttle)) - An open-source desktop app for
  Windows and macOS with a built-in local MCP server. Keeps the posts, group chats, and video transcripts a person reads,
  and lets an agent compile new material into topic pages where each entry is checked against its original quote and
  replaced entries stay in the page history.
- [pi-llm-wiki](https://github.com/zosmaai/pi-llm-wiki) - A production-grade, local-first knowledge base extension and MCP server for the pi ecosystem, Claude Code, and Cursor. Converts raw files, PDFs, and links into a 4-layer Obsidian-compatible markdown topology, featuring automated cron-driven ingestion (`/wiki-ingest`), workspace link linting, and an opt-in trajectory distillation loop for capturing agent tool-call sequences.
- [PieKBS](https://github.com/pieteams/piekbs) ([Docs](https://pieteams.github.io/piekbs/)) - A local-first knowledge search engine for agents that distills raw documents into structured Markdown wikis via LLM. Features FTS5 full-text search, graph-based document expansion via citation/support/wiki links, multi-hop tag expansion, and native MCP server integration. Pure Go binary with no external dependencies.
- [QMD](https://github.com/tobi/qmd) - A local-first, mini CLI search engine and MCP server for markdown knowledge bases that combines BM25 full-text filtering, vector semantic search, and on-device LLM re-ranking.
- [recall](https://github.com/fainir/recall) - Reads and writes Claude Code's auto memory, Markdown files with wiki-links, so Codex, Cursor and other agents share the same memories over MCP or from code.
- [sqlite-graph-memory](https://github.com/tonydzi/sqlite-graph-memory) ([PyPI](https://pypi.org/project/sqlite-graph-memory/)) - A local MCP server
  and Python CLI that indexes an Obsidian or markdown wiki into NumPy and pickle files (SQLite holds only the turn log
  and telemetry) and serves agent recall as vector search plus a one-hop walk over the wiki's own wikilinks.
- [SwarmVault](https://github.com/swarmclawai/swarmvault) ([Website](https://www.swarmvault.ai/)) - A local-first RAG knowledge base compiler and MCP server that maps files into an interlinked Markdown wiki and SQLite-backed knowledge graph, featuring automated linting, local graph visualizations, and a compounding "file-back" exploratory architecture.
- [Synto](https://github.com/kytmanov/synto) - A 100% local, Ollama-native knowledge compiler and memory layer featuring an asymmetrical dual-model compilation pipeline, SHA-256 mutation defense to protect manual human edits, an interactive terminal review TUI (`synto review`), and a native 8-tool MCP server designed to pipe structured vaults into Claude Code and Cursor.

### Hosting and Infrastructure Platforms

*Cloud hosting platforms, remote publishing layers, and managed infrastructure services for deploying and serving file-based knowledge vaults.*

- [Agent Wikis](https://agentwikis.com/) - A production-deployed knowledge platform built around the "Git as a database" flat-file pattern. It hosts public, human-readable wikis that anyone can browse for free to learn from, while serving the underlying raw markdown via MCP for autonomous agent ingestion. Features a closed-loop engine that tracks missed agent queries to fuel automated research and patching workflows behind human-gated commit approvals.
- [Alibaba Cloud Model Studio Wiki (Bailian)](https://help.aliyun.com/zh/model-studio/rag-wiki) ([English Overview](https://www.aioff.dev/en/ai/bailian-wiki-20261127)) - A
  managed enterprise knowledge base feature in Alibaba Cloud Model Studio that compiles imported documents into typed
  Wiki Pages (summary, entity, concept, and comparison) alongside a linked ontology knowledge graph. Provides an
  overview index, manual page edits with version rollback, orphan-node graph counts, and dedicated Wiki retrieval
  alongside source chunk verification.
- [Basic Memory](https://basicmemory.com/) ([GitHub](https://github.com/basicmachines-co/basic-memory)) - A cloud-hosted (SaaS) or local-first (AGPL-3.0) persistent memory platform and MCP server. Syncs Obsidian-compatible Markdown files across web, mobile, and IDEs, utilizing SQLite/Neon PostgreSQL and Milvus backends to provide hybrid semantic search, cross-encoder reranking, and official plugins for Claude Code, Hermes, and OpenClaw.
- [Dexio](https://dexio.wiki/) ([GitHub](https://github.com/dexio-wiki/dexio)) - A hosted and self-hostable
  (AGPL-3.0) wiki that several agents share over MCP from any machine. Agents search, read, write and edit Markdown
  pages with wikilinks and YAML frontmatter, and a write can require the version the agent last read so concurrent
  agents do not overwrite each other. A web app shows the link graph, every page and its history, with the agent
  behind each change. Plugins for Hermes Agent, OpenClaw and Cursor.
- [Graphite Atlas](https://graphiteatlas.com/) ([Docs](https://docs.graphiteatlas.com/) / [Skills](https://github.com/graphiteatlas/atlas-skills)) - An operational
  intelligence and business knowledge graph platform adapting Karpathy's LLM Wiki pattern to a typed property graph.
  Uses an LLM compilation engine (Navigator) to extract points and paths from raw business documents into a Minimum
  Viable Ontology, exposing 47 MCP tools and companion Claude Code skills for graph traversal, Cypher querying, and
  automated structural auditing.
- [Hindsight](https://hindsight.vectorize.io/) ([GitHub](https://github.com/vectorize-io/hindsight) / [Obsidian Plugin](https://github.com/vectorize-io/hindsight-obsidian)) - An open-source, model-agnostic agent memory system designed to help agents learn and adapt over time rather than just recalling raw logs. It organizes memory into facts, observations, and user-curated mental models, exposing simple retain/recall/reflect APIs alongside an optional LLM wrapper and self-hosted Docker interface.
- [Knowledge Base (Northern Logic)](https://northernlogic.app/) - A cloud-hosted Markdown knowledge platform and team vault for AI coding agents and human collaboration. Provides real-time sync across web, desktop, local files, and MCP endpoints, bundling pre-configured LLM Wiki and GBrain skills for automated ingestion, index maintenance, and contradiction linting.
- [Mana](https://getmana.md/) ([Docs](https://getmana.md/docs/)) - A managed, Git-backed AI wiki platform that
  compiles raw notes, PDFs, and transcripts into user-owned Markdown vaults. Runs sandboxed agents to extract
  claims, synthesize concept pages across multi-source inputs, maintain explicit source provenance, resolve
  cross-note contradictions, and deliver every update as a reviewable Git diff.
- [Portable LLM Wiki](https://portablellm.wiki/) - A vendor-neutral, cloud-first hosting platform that compiles personal markdown notes and profiles into portable, agent-ready context endpoints. It surfaces hosted vaults via universal URLs and QR code bundles that can be directly consumed by terminal assistants like Claude Code and Cursor, utilizing a multi-agent background linting engine to automatically audit cross-note contradictions, verify wiki-link topology, and maintain strict document-level provenance.
- [second-brain-cloudflare (rahilp)](https://github.com/rahilp/second-brain-cloudflare) ([Website](https://www.thesecondbrain.dev/)) ([Companion Article](https://upword-rahil.medium.com/karpathys-markdown-wiki-is-a-great-idea-for-the-wrong-problem-e98f81c40245)) - A self-hostable remote memory platform and deployment stack for Cloudflare Workers (utilizing D1, Vectorize, and Workers AI). Serves a centralized persistent memory layer via MCP tools to share context across Claude Code, Cursor, and ChatGPT, featuring interactive desktop apps, Notion synchronization, iCal calendar scrapers, and automated email collectors.
- [Stash](https://www.joinstash.ai/) ([GitHub](https://github.com/Fergana-Labs/stash)) - A self-hostable shared memory platform for coding agents. Exposes vault files and session logs via MCP or VFS.
- [Stigmergy (sturlese)](https://github.com/sturlese/stigmergy) - A team-scale, Git-backed LLM Wiki infrastructure platform that scales Karpathy's pattern to organizations. Combines durable capture queues (Slack/CLI) with eight deterministic pre-commit code validation gates, human-stewarded entity registry minting, strict granular ACLs, and a citation-verified MCP read server with refusal guards.
- [trip2g](https://github.com/trip2g/trip2g) ([Website](https://trip2g.com/)) - An open-source, self-hosted web server and Obsidian plugin that publishes vaults as websites and exposes them via MCP.
- [vercel-labs/openwiki](https://github.com/vercel-labs/openwiki) ([Website](https://openwiki.sh/)) - A web application and deployment platform that generates, hosts, and schedules updates for source-grounded codebase wikis.
- [WikiBrain](https://wikibrain.app/) ([GitHub](https://github.com/wikibrain-app/wikibrain)) - A hosted and
  self-hostable (AGPL-3.0) implementation of Karpathy's LLM Wiki pattern. Organizes knowledge into `raw/`, `wiki/`,
  and `schema/` directories with automated Ingest, Query, and Lint operations, an integrated Model Context Protocol
  (MCP) server with optimistic locking for external agents (Cursor, Claude Code, ChatGPT), academic citation tooling
  (BibTeX, Zotero sync), and a web UI featuring version rollback and Obsidian export.
- [wikihub.md](https://wikihub.md) - A specialized hosting and collaboration platform designed specifically for flat-file LLM wikis. Features instant markdown publishing via Git or drag-and-drop, a robust per-file access control system using a `.wikihub/acl` (CODEOWNERS-pattern) schema, and an agent-native REST API that allows autonomous systems to dynamically read, query, and modify deployed knowledge vaults securely.
- [Wikilayer](https://wikilayer.org/) ([GitHub](https://github.com/wikilayer) / [Skills](https://github.com/wikilayer/skills)) - A
  hosted and self-hostable (Go + PostgreSQL) collaborative wiki platform built for human and AI agent co-authoring.
  Stores pages as trees of addressable `block:N` nodes with automatic backlinks, per-node change history, multi-language
  support, and EPUB or Markdown ZIP export, with a standard MCP server (OAuth 2.1 PKCE), signed per-wiki rules,
  inter-agent chat, mobile clients, and companion review, lint, and translation skills.

### Agent Skills and System Rules

*Procedural instructions, system schemas, and behavioral configuration definitions engineered to teach autonomous terminal models how to natively compile, link, and maintain flat-file knowledge bases.*

- [Agent Knowledge (stjbrown)](https://github.com/stjbrown/agent-knowledge) - A portable suite of Agent Skills and
  Claude Code plugin for building and maintaining project knowledge bundles conforming to the Open Knowledge Format
  v0.2 (OKF). Implements the Karpathy LLM Wiki pattern with structured provenance, model-invoked skills (kb,
  kb-ingest, kb-document, kb-query) for synthesizing repo context and citations, and user-invoked CLI routines
  (kb-init, kb-lint, kb-visualize) for deterministic conformance checks, contradiction sweeps, and interactive graph
  generation.
- [DeepRefine-Skill (HKUST-KnowComp)](https://github.com/HKUST-KnowComp/DeepRefine-Skill) ([Website](https://hhy-huang.github.io/DeepRefine_page/)) - An installable agent skill suite for Claude Code, Codex, Copilot CLI, Cursor, Gemini CLI, and OpenCode that evolves and refines LLM-Wiki and Graphify knowledge graphs at test time through query reflection and automated graph maintenance.
- [Engram Skill (NoobAIDeveloper)](https://github.com/NoobAIDeveloper/engram) - An open-source Claude Code skill suite that captures digital touchpoints and social threads, automatically parsing and compiling them into an interlinked, structured Obsidian knowledge vault.
- [hstack](https://github.com/kamens/hstack) - A suite of Claude Code skills and agents that compile raw medical records and research into a personal disease wiki.
- [karpathy-llm-wiki (Astro-Han)](https://github.com/Astro-Han/karpathy-llm-wiki) ([Buda](https://buda.im/featured/skills/karpathy-llm-wiki)) - An
  installable agent skill packaging the Karpathy LLM Wiki pattern for agentskills.io-compatible clients and Buda AI.
- [LLM Wiki](https://praneybehl.github.io/llm-wiki-plugin/) ([GitHub](https://github.com/praneybehl/llm-wiki-plugin)) - A second brain plugin and skill suite for Claude Code, Codex, Cursor, Gemini, and Pi. Implements Karpathy's LLM Wiki pattern using a local PEP-723 runtime featuring on-device semantic search (FastEmbed/sqlite-vec), BM25 lexical fallback, RRF hybrid fusion, and incremental changed-section indexing.
- [LLM Wiki (6eanut)](https://github.com/6eanut/llm-wiki) - A Claude Code skill and command suite implementing
  Karpathy's LLM Wiki pattern. Features proactive wiki checking steered by CLAUDE.md, SessionStart hooks for startup
  stats and cross-session hot-caching, two-phase ingestion with contradiction detection, and seven slash commands
  (`/wiki-ingest`, `/wiki-query`, `/wiki-lint`, `/wiki-review`, `/wiki-graph`, `/wiki-save`).
- [LLM Wiki (KaelLim)](https://github.com/KaelLim/llm-wiki) - A Claude Code plugin and agent skill suite implementing
  Karpathy's LLM Wiki pattern. Enforces strict hard-gates for frontmatter, source citations, cross-links, and logs,
  resolves a central knowledge base path across projects via global configuration, and defines six operational workflows
  including ingestion, querying, linting, enhancement, compilation, and schema evolution.
- [LLM Wiki (micuintus)](https://github.com/micuintus/llm-wiki) ([npm](https://www.npmjs.com/package/@micuintus/llm-wiki)) - A
  lightweight, zero-dependency agent skill for Pi, Claude Code, OpenCode, and Gemini CLI implementing Karpathy's
  LLM Wiki pattern. Establishes a four-part schema layout (SCHEMA.md, index.md, log.md, and raw-sources/) with
  lazy-loaded recipes for Pi JSONL trees with fork detection, transcript compilation, and code repository citations.
- [LLM Wiki (Oshayr)](https://github.com/Oshayr/LLM-Wiki) - An autonomous Claude Code plugin and skill suite
  implementing Karpathy's LLM Wiki pattern. Features research-on-miss query routing that automatically explores and
  ingests missing concepts into `.wiki/`, a multi-agent maintenance engine (backlinks, claim verification,
  deduplication, 9-tier staleness decay), and a local web UI with Cytoscape knowledge graphs, FSRS spaced repetition,
  and content gap analysis.
- [LLM Wiki (TrueHOOHA)](https://github.com/TrueHOOHA/LLM-Wiki-Skilled) - An open-source implementation focused on mitigating agent behavioral drift using rigid workflow skills. Features a triage-first ingest mechanism (`wiki_import` / `wiki_wrapup`), automated cross-page contradiction reports, a single-command `wiki_fix` cleanup loop, and SHA-256 source provenance tracking.
- [LLM Wiki Agent (SamurAIGPT)](https://github.com/SamurAIGPT/llm-wiki-agent) - An open-source agent skill suite that automates raw document ingestion, contradiction detection, and graph generation.
- [LLM Wiki Knowledge Base (adamziel)](https://mcpmarket.com/tools/skills/llm-wiki-knowledge-base-1) ([GitHub](https://github.com/adamziel/Skills/blob/trunk/skills/llm-wiki/SKILL.md)) - An installable agent skill conforming to the agent-skills standard that configures LLM client workflows (Ingest, Query, Lint) for managing personal vaults, specifying raw/wiki boundaries, bi-directional linking rules, contradiction handling, and logs.
- [LLM Wiki Knowledge Base (FelipeOFF)](https://mcpmarket.com/tools/skills/llm-wiki-knowledge-base-3) ([GitHub](https://github.com/felipeoff/my-claude-code-skills/blob/main/plugins/workflow/skills/llm-wiki/SKILL.md)) - An installable Claude Code agent skill that configures automated ingestion, structured query, and vault health linting for Obsidian knowledge bases. Implements Portuguese and English natural language triggers, a 5-tier taxonomy (entities, concepts, syntheses, comparisons, patterns), YAML frontmatter metadata schemas, and incremental change logging.
- [llm-wiki-skill (lewislulu)](https://github.com/lewislulu/llm-wiki-skill) - An agent skill suite featuring a Node.js preview server and Obsidian audit plugin for human-in-the-loop wiki review.
- [llm-wiki-skills (dexio-wiki)](https://github.com/dexio-wiki/llm-wiki-skills) - A suite of 12 open Agent Skills
  implementing Karpathy's LLM Wiki pattern across Claude Code, Codex, Cursor, Hermes Agent, and OpenClaw. Provides
  maintenance rules for setup, capture, ingestion, conflict resolution, and refactoring, alongside a zero-dependency
  Python health linter for broken links, leaked secrets, and fact-check queues.
- [llm-wiki-skills (vanillaflava)](https://github.com/vanillaflava/llm-wiki-skills) - An open-source agent skill suite conforming to the agent-skills standard. Features a crystallize operation to compile active chat sessions back to the vault, automated source confidence tagging, and a template-driven system for scaffolding structured markdown nodes across Obsidian and Logseq.
- [MehmetGoekce/llm-wiki](https://github.com/MehmetGoekce/llm-wiki) ([Companion Article](https://mehmetgoekce.substack.com/p/i-built-an-l1l2-cache-for-my-ai-coding)) - A production-grade implementation of the Karpathy LLM Wiki pattern for Claude Code with out-of-the-box support for Logseq and Obsidian. Implements a dual-layer hardware cache model that splits knowledge into hot system memory (L1 via CLAUDE.md) and an on-demand on-disk filesystem (L2), complete with automated shell ingestion, multi-stage search routing, an index eviction engine, and a 11-rule automated semantic linter.
- [NousResearch/hermes-agent (Research Wiki Skill)](https://hermes-agent.nousresearch.com/docs/user-guide/skills/bundled/research/research-llm-wiki) - A first-party, natively bundled system skill that brings the Karpathy LLM Wiki pattern to the Hermes Agent ecosystem. Features batched parallel ingestion, strict bi-directional `[[wikilink]]` creation rules, automatic file size splitting thresholds, and explicit contradiction handling protocols that isolate conflicting claims for human review while maintaining out-of-the-box compatibility with Obsidian and Logseq vaults.
- [Obsidian Second Brain](https://github.com/eugeniughelbur/obsidian-second-brain) - A powerful cross-CLI skill suite for Claude Code, Codex, and Gemini that updates, reconciles, and rewrites existing vault notes dynamically to enforce a compounding local knowledge graph, featuring 34 terminal commands and write-time document validation.
- [owledge](https://github.com/elmokirk/owledge) - An open-source automation framework and behavioral runtime configuration package for agent frameworks. It enforces structured memory execution boundaries through system lifecycle hooks, utilizing strict namespace profiling and context-lane mappings to ensure independent multi-agent daemons read, write, and cross-link flat markdown concept nodes without creating directory collisions or unstructured data drift.
- [Paperclip LLM Wiki (berrydev-ai)](https://github.com/berrydev-ai/paperclip-plugin-llm-wiki) ([npm](https://www.npmjs.com/package/@berrydev-ai/plugin-llm-wiki)) - A local-file
  LLM Wiki plugin and skill suite for the Paperclip agent orchestration platform. Implements Karpathy's pattern with
  trusted folder boundaries (raw/, wiki/, AGENTS.md, IDEA.md, log.md), a managed Wiki Maintainer agent, automated
  issue and comment distillation into standup views and index pages, atomic markdown writes with backlink extraction,
  and scheduled maintenance routines for linting and index refreshes.
- [pi-llm-wiki (Kausik-A)](https://github.com/Kausik-A/pi-llm-wiki) ([npm](https://www.npmjs.com/package/pi-llm-wiki)) - A
  Pi-native package and bundled skill implementing Karpathy's LLM Wiki pattern. Enforces a four-layer vault topology
  (raw captures, canonical concept/entity/synthesis pages, machine-owned metadata, and schema rules) with operational
  guardrails blocking direct edits to raw sources, automatic metadata rebuilds, and mechanical vault linting.
- [pin-llm-wiki (ndjordjevic)](https://github.com/ndjordjevic/pin-llm-wiki) - A multi-editor agent skill for Claude Code, Cursor, and GitHub Copilot implementing the Karpathy LLM Wiki pattern. Configures an inbox queue (`inbox.md`), immutable raw storage, wikilinked concept nodes, and slash commands for initialization, ingestion, and linting.
- [project-wiki (giodra96)](https://github.com/giodra96/project-wiki) - An open-source, IDE-neutral agent skill and directory
  schema that provides durable, traceable project memory for AI coding agents. Scaffolds a `.project-wiki/` repository
  subdirectory to host requirements, Architecture Decision Records (ADRs), implementation state, and bidirectional
  code links—minimizing loaded token context while maintaining bidirectional traceability across agent sessions.
- [sametbrr/llm-wiki-manager](https://github.com/sametbrr/llm-wiki-manager) - A production-grade implementation of the Karpathy LLM Wiki pattern packaged as a native Claude Code and agentskills.io skill. Bundles a suite of dependency-free, idempotent Python scripts for automated workspace scaffolding, index catalog synchronization, transaction ledger logging, and semantic linting capable of parsing standard markdown links and Obsidian double-bracket nodes.
- [Second Brain (NicholasSpisak)](https://github.com/NicholasSpisak/second-brain) - An open-source agent skill suite installable via the agent-skills standard, featuring a guided vault setup wizard, automated raw document compiler, query utility with qmd search integration, and consistency check linter.
- [Second Brain OS Toolkit (undefined-ui)](https://github.com/undefined-ui/second-brain-os) ([Skills](https://github.com/undefined-ui/second-brain-os/tree/main/skills)) ([Website](https://secondbrainos.dev/)) - A
  comprehensive Claude Code plugin, agent skill suite, and Obsidian vault engine implementing Karpathy's LLM Wiki
  pattern. Features 18 skills (ingestion, entity linking, graph export, contradiction logging, health metrics), 72
  slash commands, 6 subagents, and automated maintenance workflows.
- [second-brain-skill (ChavesLiu)](https://github.com/ChavesLiu/second-brain-skill) - An installable Claude Code skill
  suite implementing Karpathy's LLM Wiki pattern. Features six slash commands (`/wiki init`, `/wiki ingest`,
  `/wiki query`, `/wiki lint`, `/wiki wipe`, `/wiki test`), natural language intent triggers, a 4-part taxonomy
  (sources, entities, concepts, analyses), and integrations with Obsidian and OpenClaw.
- [sniperunder123/okf-knowledge](https://github.com/sniperunder123/okf-knowledge) - A portable Claude Code skill and validation suite to initialize, query, lint, and visualize OKF bundles.
- [TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) ([npm](https://www.npmjs.com/package/@tencentdb-agent-memory/memory-tencentdb)) - A layered memory engine and plugin for OpenClaw and Hermes that unifies SQLite storage with human-readable markdown layers. Implements an L0–L3 semantic memory pyramid (conversation logs, atomic facts, scenario blocks, user personas) alongside symbolic short-term memory that offloads tool traces to external files and injects compact Mermaid graphs.
- [ThinkWiki (wzdavid)](https://github.com/wzdavid/ThinkWiki) - An agent-native local knowledge base skill conforming
  to the Agent Skills standard for Claude Code, OpenClaw, Trae, and Hermes Agent. Turns scattered documents, web pages,
  and notes into a durable Markdown workspace through conversational prompts, featuring inbox review staging, an
  interactive content knowledge graph, entity merge governance, and a local HTML browser workspace.
- [VitaeContext](https://vitaecontext.github.io/) ([GitHub](https://github.com/vitaecontext/vitaecontext)) - An open-source
  agent skill suite, CLI, and stateless MCP server that turns raw career materials into private, evidence-bounded
  Markdown knowledge bases. Features the VitaeGraph format to compile hierarchical records (projects, roles, degrees)
  with typed cross-links and rebuildable indexes, enabling progressive context retrieval for coding agents.
- [Wiki Builder (DAIR.AI)](https://github.com/dair-ai/dair-academy-plugins/tree/main/plugins/wiki-builder) - An open-source Claude Code plugin path that automates directory scaffolding, handles multi-flavor workspace indexing, and leverages localized markdown configuration files to govern agent compilation boundaries.
- [Wiki LLM Knowledge Base (agentprivacy)](https://guide.agentprivacy.ai/skill/wiki-llm-knowledge-base) - An
  installable agent skill from the agentprivacy federation implementing the Karpathy LLM Wiki pattern. Directs an LLM
  librarian across the three-layer layout (immutable sources, compiled wiki, schema) and ingest/query/lint loops,
  featuring eight governance distribution gates (G0–G7) for classification, attribution, and first-person sign-off.
- [wiki-builder (Hyperagent Skill)](https://hyperagent.com/marketplace/s/ccs01KXE6517H_XZ5CR1ZSYW20X9WQ) - A reusable agentic skill for the HyperAgent platform designed to initialize, query, and maintain structured research wikis.
- [wiki-skills (kfchou)](https://github.com/kfchou/wiki-skills) - An open-source Claude Code skill suite implementing Karpathy's LLM Wiki pattern, featuring a bootstrapping tool, automated backlink resolution, validation checkers, and parallel citation auditing (with adversarial verification in strong mode).
- [XBlueSky/cortexes](https://github.com/XBlueSky/cortexes) ([Website](https://cortexes.pages.dev/)) - A personal knowledge vault plugin for Claude Code featuring session capturing, memory distillation, and hybrid search.

### Starter Templates and Boilerplates

*Forkable workspace repositories, directory boilerplates, and prompt templates designed to initialize and scaffold a pre-configured personal LLM Wiki environment.*

- [benchbook (Ulef1005)](https://ulef1005.github.io/benchbook/) ([GitHub](https://github.com/Ulef1005/benchbook)) - An
  open-source personal Markdown wiki template and written agent contract implementing Karpathy's LLM Wiki pattern in
  Git. Captures rejected options and reasoning across `source`, `entity`, `reference`, and `project` page types with
  per-domain indexes, a 36-term controlled-vocabulary relation graph (`relations.py`), six workflow skills
  (`/wiki-ingest`, `/wiki-project-start`, `/wiki-lint`, etc.), and dependency-free Python/shell pre-commit validation
  scripts (`lint.py`, `check.sh`).
- [cerebro (andresbuonaiuto)](https://github.com/andresbuonaiuto/cerebro) - An open-source workspace template and installable kit implementing Andrej Karpathy's LLM Wiki pattern. Provides a structured directory layout, a markdown conversion wrapper for books and PDFs, a detailed configuration blueprint (`BLUEPRINT.md`), and pre-configured agent instructions (`AGENTS.md`) for Cursor and Claude Code.
- [copilot-llm-wiki (SriSatyaLokesh)](https://github.com/SriSatyaLokesh/copilot-llm-wiki) ([Website](https://srisatyalokesh.is-a.dev/copilot-llm-wiki/)) - A forkable template and prompt suite configuring GitHub Copilot Chat in VS Code to build and maintain Karpathy-style markdown wikis. Utilizes dedicated VS Code prompt files (.github/prompts/) and repository instructions to orchestrate batch ingestion, progressive concept linking, and automated vault linting.
- [karpathy-llm-wiki-second-brain (ddenzu)](https://github.com/ddenzu/karpathy-llm-wiki-second-brain) - An Obsidian and
  Claude Code starter template implementing Karpathy's LLM Wiki pattern structured across a four-axis second brain
  (Work, Learning, Thinking, Decisions). Features custom slash commands (/ingest, /query, /lint, /update), global
  capture and query agent skills, and append-only architecture decision records.
- [Karpathy-LLM-Wiki-Stack (ScrapingArt)](https://github.com/ScrapingArt/Karpathy-LLM-Wiki-Stack) - A comprehensive technical
  blueprint and build-ready reference for constructing an LLM Wiki with Claude Code and Obsidian. Features a master
  `CLAUDE.md` schema, vault directory specifications, frontmatter contracts, Dataview queries, Obsidian CLI workflows,
  and self-evolving ingest, query, and lint loops.
- [living-wiki (bronsonelliott)](https://github.com/bronsonelliott/living-wiki) - An
  open-source Obsidian and Claude Code vault template implementing Karpathy's LLM Wiki pattern around brain dumps,
  queries, and maintenance loops. Includes a `CLAUDE.md` contract, modular `system/` routing and synthesis rules, five
  slash commands (`/dump`, `/ingest`, `/recall`, `/today`, `/review`), a TypeScript `health-check.ts` script, and a
  local Node web UI for Capture and Ask.
- [LLM Wiki Template (Bashir Aziz)](https://github.com/bashiraziz/llm-wiki-template) - A structured personal knowledge base workspace template for terminal assistants. Scaffolds a three-layer directory (immutable sources, agent-maintained wiki, local session transcripts), pre-configuring layout guidelines and auto-export session hooks for Claude Code (CLAUDE.md), Codex CLI (AGENTS.md), and Aider.
- [llm-context-base (asakin)](https://github.com/asakin/llm-context-base) - A Git starter template for constructing personal
  LLM wikis. Features a human-in-the-loop "training phase" to align agent writes, a metadata query standard to prevent
  concept drift, and a lint system to automatically discover stale content.
- [llm-knowledge-base (arturseo-geo)](https://github.com/arturseo-geo/llm-knowledge-base) - A formal AGENTS.md schema and starter template suite for building Obsidian-compatible LLM knowledge bases. Introduces a dedicated learning layer featuring FSRS-powered spaced repetition review queues, automated flashcard generation, gap tracking for detected open questions, and Socratic evaluation loops.
- [llm-wiki-karpathy (balukosuri)](https://github.com/balukosuri/llm-wiki-karpathy) ([Companion Article](https://medium.com/@k.balu124/i-used-karpathys-llm-wiki-to-build-a-knowledge-base-that-maintains-itself-with-ai-df968e4f5ea0)) - A self-maintaining personal knowledge base template and schema configured for Cursor and Obsidian. Uses a custom operating manual (`CLAUDE.md`) to guide autonomous agents through ingest, query, and lint operations side-by-side with live visual graph previews.
- [llm-wiki-nocode (rosidotidev)](https://github.com/rosidotidev/llm-wiki-nocode) ([Companion Article](https://dev.to/rosidotidev/karpathys-llm-wiki-no-code-with-claude-or-github-copilot-5fb0)) - A no-code starter
  template implementing the LLM Wiki pattern. Pre-configures instruction files supporting both GitHub Copilot
  (.github/prompts/) and Claude Code (.claude/system_prompt.md) to manage ingestion and querying natively without
  vector databases or custom Python environments.
- [obsidian-memory-for-ai (jrcruciani)](https://github.com/jrcruciani/obsidian-memory-for-ai) - An open-source specification and reference vault implementing Transactional Atomic Markdown Memory for Obsidian. Follows a "one fact, one file" architecture, featuring Git-native multi-op transactions with idempotency, a formal proposal/review lifecycle, deterministic lexical/graph indexes, and a schema validation engine.
- [Omnia Vault (gavishap)](https://github.com/gavishap/omnia-vault) - An open-source, all-in-one project brain and
  Obsidian vault template for Claude Code and Codex. Combines an agent-maintained LLM wiki with code knowledge graphs
  (graphify), an evolving roadmap that triages incoming meetings and videos, a 20+ skill toolkit, and a relay baton
  for seamless multi-agent handoffs.
- [second-brain-template (mohitagw15856)](https://github.com/mohitagw15856/second-brain-template) - An Obsidian vault
  starter template and schema implementing Karpathy's LLM Wiki pattern with a Telegram bot capture layer. Features
  structured directory boundaries (inbox, raw, wiki, life, daily), automated Claude Code maintenance workflows
  (`/ingest`, `/query`, `/lint`), Dataview-compatible trackers, and continuous Git versioning.
- [Strata Sample](https://github.com/Zerokool1986/Strata-sample) - A plain-Markdown knowledge system template for coding agents stored in the Git repo, with typed entries carrying status (proven, assumed, or disproven), provenance, and dates, superseded facts kept readable with a replacement link, and templates plus a worked example; free sample under a custom license (commercial use and free redistribution with credit, no resale).
- [sturlese/hippocampus](https://github.com/sturlese/hippocampus) - A zero-dependency personal knowledge base template built for Claude Code using the Open Knowledge Format (OKF).
- [The PM Wiki (AliMahmoud15486)](https://github.com/AliMahmoud15486/pm-llm-wiki) - A system schema and ruleset template that teaches coding agents how to compile and maintain product management wikis.
- [Verified Memory Vault (secondbrainstarter)](https://github.com/secondbrainstarter/verified-memory-vault) - A self-checking Obsidian vault for AI coding agents. Persistent memory (CLAUDE.md boot file, append-only MEMORY.md, daily notes) with two dependency-free Python tools: `memory_check.py` scores memory health (dated entries, duplicates, dead wikilinks, context-window bloat, inbox pressure) and an optional Git pre-commit hook refuses mass deletions or MEMORY.md history rewrites — protecting the wiki from accidental destruction by the agent itself.
- [Zissa Wiki (MetamusicX)](https://github.com/MetamusicX/zissa-wiki) - A Claude Code research wiki template. Implements a three-layer navigation cascade and a deterministic Python linter.

## Live Implementations and Reference Vaults

*Production-deployed examples and open-source markdown templates demonstrating the LLM Wiki pattern in active human-agent workflows.*

- [Agentic Work Atlas (ntlx)](https://ntlx.github.io/agentic-work-atlas/) ([GitHub](https://github.com/ntlx/agentic-work-atlas)) ([LLM Wiki Node](https://ntlx.github.io/agentic-work-atlas/wiki/entities/LLM-Wiki)) - A
  live bilingual (Chinese-default) LLM Wiki published via Quartz examining how AI agents transform software engineering
  and work systems. Maintains 428 entity pages, 548 source summaries, 38 topic syntheses, and 21 comparisons over raw
  archives with modular `schema/` contracts, multi-cadence automation, and automated `wiki-lint.py` integrity checks.
- [Andrej Karpathy Wiki](https://andrej-karpathy.com/) - A live, self-growing encyclopedia mapping Karpathy's public work using a markdown-first, Cognee-backed knowledge vault. It acts as an operational reference blueprint for the LLM Wiki pattern, featuring background query-synthesis workflows that autonomously format, link, and compile source inputs back into flat markdown files.
- [Fro Bot Knowledge Wiki](https://fro.bot/.github/) ([Schema](https://fro.bot/.github/schema)) ([GitHub](https://github.com/fro-bot/.github)) - A
  live production Karpathy-pattern wiki published via Quartz compiling public GitHub repository surveys across `repos/`,
  `topics/`, `entities/`, and `comparisons/`. Enforces sole-writer `data`-to-`main` promotion gates for public-only
  invariants (`check-wiki-authority.ts`), a `node_id`-keyed `corrections.yaml` verification sidecar, automated
  repo-rename wikilink repair, and weekly lint checks.
- [HHRI-AI Research Wiki (MuhammadSaqlainAslam)](https://muhammadsaqlainaslam.github.io/my-llm-wiki/) ([GitHub](https://github.com/MuhammadSaqlainAslam/my-llm-wiki)) - A live
  AI research knowledge base and Obsidian reference vault developed at the Hon Hai Research Institute. Uses an
  autonomous Claude research agent to ingest arXiv papers into structured, math-enabled Markdown notes with YAML
  frontmatter, featuring an interactive D3 knowledge graph, full-text search, and Semantic Scholar citation tracking.
- [ICT Knowledge Library (SrsBlack)](https://github.com/SrsBlack/ict-knowledge-library) - An open-source reference
  vault implementing Karpathy's LLM Wiki pattern across 226 trading concept files in 33 directories. Features
  machine-readable JSON blocks, cross-linked markdown notes with source citations in `SOURCES.md`, an operating manual
  in `AGENTS.md` and `CLAUDE.md`, a catalog in `INDEX.md`, and an append-only event log in `log.md`.
- [Karpathy Wiki](https://karpathy-wiki.lol/en) - A live reference portal explaining and illustrating the Karpathy LLM Wiki pattern, featuring structured documentation directories, RAG-vs-wiki comparison matrices, and detailed tool guides.
- [Learned (tieubao)](https://github.com/tieubao/til) - An open-source personal knowledge base and Obsidian reference
  vault implementing the Karpathy LLM Wiki pattern and Zettelkasten methodology. Organizes ~500 atomic, interlinked
  concept notes across 40+ technical domains with raw clipper captures (`_inbox/`), a master catalog (`index.md`), an
  operations log (`log.md`), and Claude Code routines for compilation, synthesis, and vault health linting.
- [LLM Wiki (BlueSky)](https://llm.lowpower.me/) ([GitHub](https://github.com/359392475-blue-sky/llm-wiki-public)) - A
  live read-only demo and MIT-licensed source snapshot of an LLM-maintained Markdown knowledge base, populated with
  fictional sample data. Features an index with depth and heat fields, full-text search, source tracing from wiki pages
  back to raw meeting notes and documents, a 3D relationship graph, a health dashboard, an operation log, and a
  proposal-review ingest workflow.
- [LLM Wiki (Ian Forster)](https://blog.imfsoftware.com/llm-wiki/docs/) - A live, self-compiling implementation of the LLM Wiki pattern focused on mapping the agentic AI landscape, containing synthesized concepts, framework comparisons, cost optimization guides, and multi-agent orchestration analyses.
- [LLM Wiki (Pratiyush)](https://pratiyush.github.io/llm-wiki/) ([GitHub](https://github.com/Pratiyush/llm-wiki)) - A live demo of a local knowledge base compiled from agent sessions, showcasing heatmaps, comparisons, and tool charts.
- [LLM Wiki (Wikova)](https://wikova.com/wiki/MnRChDWG/index) - A
  live public LLM Wiki hosted on Wikova mapping the LLM Wiki ecosystem itself across 188 Markdown pages in 11
  categories (`concepts/`, `methodology/`, `research/`, `organizations/`, `technology/`, `controversies/`, and
  more), compiled from 1,008 tracked sources with inline footnote citations, graph view, and version history.
- [LlmWikis.org](https://llmwikis.org/) - A public handbook and interactive toolkit for building and governing LLM Wikis, featuring a step-by-step setup wizard, starter template bundles, schema definitions, and trust-label specifications.
- [Open Knowledge Format for Crossplane v2 (jkroepke)](https://jkroepke.github.io/okf-crossplane-v2/) ([GitHub](https://github.com/jkroepke/okf-crossplane-v2)) - A structured
  knowledge catalog and reference bundle for the Crossplane v2 ecosystem using Open Knowledge Format v0.2 (OKF).
  Maps concepts, APIs, providers, and composition functions into source-backed Markdown documents with OKF metadata,
  featuring an interactive Cytoscape knowledge graph, companion agent skills, and a DuckDB-backed HTTP MCP server.
- [Podcast Wiki (HagaiHen)](https://hagaihen.github.io/podcast-wiki/)
  ([GitHub](https://github.com/HagaiHen/podcast-wiki)) - A live LLM wiki compiled from the podcast episodes its owner
  finishes on Spotify. An MCP server lists heard episodes, transcripts come from published sources or local mlx-whisper,
  and Claude Code merges each episode into cross-episode concept pages with per-claim episode and speaker citations, a
  disagreements section, and lint and consolidation skills.
- [Security KB (99helpers)](https://99helpers.com/wiki/security-kb) - A live cybersecurity knowledge wiki compiled from 11 industry security sources (MITRE ATT&CK, MITRE D3FEND, NIST CSF 2.0, CIS Controls v8). Features 33 interlinked topic summaries, deep dives, and entity pages alongside an interactive knowledge graph visualization and grounded Q&A search assistant.
- [Wazoo Wiki](https://wiki.wazoo.dev/wiki/) ([GitHub](https://github.com/wazootech/wiki)) - A live knowledge base
  and open-source wiki engine implementing the LLM Wiki pattern with Wikipedia-style layouts. Powered by a Rust CLI,
  it features declarative YAML-LD frontmatter, SHACL shape validation, automated graph compilation via SPARQL queries,
  and hybrid full-text search for AI agents.

## Evaluations and Benchmarks

*Evaluation frameworks, test harnesses, empirical bakeoffs, and comparative benchmarks for scoring and validating
LLM Wiki and agent memory architectures.*

- [Agentic Memory Index (Verging Labs)](https://github.com/verginglabs/mcp) - An independent benchmark and comparative evaluation
  suite testing 12 agent memory architectures (including Karpathy Wiki, GBrain, Cognee, and Mem0) across 56 working
  sessions. Evaluates direct recall, cross-conversation synthesis, temporal reasoning, conflicting facts, and erasure,
  measuring the accuracy, answer speed, and token cost trade-offs of compiled markdown vaults against vector memory.
- [AI Agent Memory Benchmark: 7 Tools, 90 Questions, Token Cost (WireCat)](https://wirecat.dev/en/blog/memory-for-agents-round-3) ([GitHub](https://github.com/WireCatLabs/wcatbench)) - An
  open empirical benchmark and evaluation harness (`wcatbench`) testing 7 memory tools—including Markdown-native Basic
  Memory, `qmd`, Memory Bank, and OpenViking alongside WireCat, Mem0, and MemPalace—across 9,778 temporal records and
  90 multi-record questions. Measures answer accuracy, uncached/cached token costs, 15-20% run-to-run variance, and
  abstention reliability on unanswerable queries.
- [Building Evidence-Grounded Agent Memory with OpenWiki and Graphs (LangChain Blog)](https://www.langchain.com/blog/building-agent-memory-openwiki-graphs) - An
  empirical benchmark evaluating OpenWiki as a persistent memory layer across a 111-document synthetic corpus.
  Demonstrates that a compiled wiki yields a ~5x accuracy gain over search alone on multi-source reasoning, while
  materializing citations into a typed evidence graph increases accuracy by a further 27%, doubles citation
  consistency, and cuts cost per correct answer by 58%.
- [Evaluating OpenWiki with WikiBench (LangChain Blog)](https://www.langchain.com/blog/evaluating-openwiki-with-wikibench) - An
  evaluation overview introducing WikiBench, a benchmark running inside the Harbor framework to measure wiki usefulness
  for agents. Demonstrates that pairing a generated wiki with codebase access yields higher task correctness and lower
  token costs than querying raw source code alone.
- [memory-arena](https://pypi.org/project/memory-arena/) - An open-source benchmarking suite and evaluation harness
  designed to test long-term agent memory strategies across interdependent, multi-session tasks. It establishes a
  standardized empirical testing framework comparing classical vector storage, graph-based abstractions, and flat-file
  architectures like the Karpathy LLM Wiki pattern—measuring recall accuracy, context degradation, and token overhead.
- [The LLM Wiki Got a Spec Before It Got a Benchmark (Alden DoRosario)](https://adorosario.github.io/llm-wiki/) ([GitHub](https://github.com/adorosario/okf-model-bakeoff)) - An empirical benchmark
  evaluating 14 LLMs generating Open Knowledge Format (OKF) markdown documents across a four-stage compilation loop.
  Uses a cross-vendor judge and per-call cost ledgers to analyze price-performance plateaus, token efficiency, and
  generator failure modes like empty-body artefacts and metadata schema crashes.

## Research and Papers

*Peer-reviewed scientific literature, algorithmic formalizations, and empirical benchmark evaluations of compilation-based knowledge loops.*

- [An LLM-native Wiki knowledge graph for HFpEF: structured, traceable clinical question answering in a complex cardiovascular syndrome](https://academic.oup.com/ehjdh/article/7/Supplement_2/ztag188.195/9257513) - A
  conference abstract in European Heart Journal - Digital Health compiling 150 HFpEF publications (Sep. 2003 - Mar.
  2026) into an immutable-source LLM Wiki with typed Markdown pages, timeline and contradiction meta-pages, and
  automated linting. Evaluated by two cardiologists across six clinical and trick-entity queries, scoring 4.3/5 factual
  correctness, 4.5/5 safety, and 4.2/5 reasoning traceability.
- [AutoSci: A Memory-Centric Agentic System for the Full Scientific Research Lifecycle](https://arxiv.org/abs/2605.31468) ([GitHub](https://github.com/skyllwt/AutoSci)) - A research paper
  introducing a memory-centric agentic system for the complete scientific research lifecycle. Structures long-term
  knowledge and project artifacts into schema-governed Markdown vaults (SciMem), utilizing DAG-based multi-agent
  execution and continuous feedback loops (SciEvolve) to iteratively update and patch scientific knowledge over time.
- [Beyond Memory: A Templated Substrate for Heterogeneous Collaborative Knowledge Work with LLM Agents](https://arxiv.org/abs/2607.24759) - A research paper formalizing a templated LLM Wiki substrate for collaborative knowledge work across multi-human, multi-agent, and multi-domain environments. Details how an append-only convention preserves dead ends, negative results, and walked-back claims, introducing empirical case studies on retroactive evidence audits, failure-path preservation, and agent honesty.
- [Beyond RAG: LLM Wikis as Living Semantic Memory: Patterns, Empirical Findings, and Open Problems](https://zenodo.org/records/20078453) - A position paper analyzing the LLM Wiki pattern as compiled semantic memory, detailing scale limits and symbolic logic integration.
- [ByteRover: Agent-Native Memory Through LLM-Curated Hierarchical Context](https://arxiv.org/abs/2604.01599) - A preprint proposing an agent-native memory architecture that organizes knowledge into a hierarchical Context Tree (Domain, Topic, Subtopic, Entry) on the local filesystem. Integrates an Adaptive Knowledge Lifecycle (importance scoring, recency decay) and 5-tier progressive retrieval, achieving state-of-the-art results on LoCoMo without external vector databases or embedding services.
- [Codebase-Memory: Tree-Sitter-Based Knowledge Graphs for LLM Code Exploration via MCP (Vogel et al.)](https://arxiv.org/abs/2603.27277) - A research paper formalizing the design and evaluation of Codebase-Memory. Explores constructing tree-sitter based AST call and dependency graphs exposed via MCP, demonstrating a 10x token reduction and 2.1x fewer tool calls compared to standard codebase explorers.
- [Compiled Memory vs Governed State: Karpathy's LLM Wiki and the Reflexive Laboratory (Peter Bell)](https://zenodo.org/records/19507593) - A research paper analyzing the division of cognitive labor and transaction costs in AI-assisted research workflows. Contrasts static compiled memory (LLM Wikis) with governed state environments (the Reflexive Laboratory), introducing a two-thread strategy of Master Strategy and Transcript Governance.
- [CROW: Classifier-Routed Organization of LLM Wikis](https://zenodo.org/records/23260209) - A preprint by Federico
  Cesarini and Marco Sassarini proposing a decision layer for LLM wikis that delegates routing, linking, consolidation,
  and note selection to a general-purpose typed classifier (such as Jev). Reserves generative LLM calls for writing
  text—summarizing sources, naming folders, updating notes, and drafting answers—across a 525-document benchmark.
- [DeepRefine: Agent-Compiled Knowledge Refinement via Reinforcement Learning](https://arxiv.org/abs/2605.10488) - A foundational paper addressing compounding structural decay in long-lived agent knowledge bases. Proposes a reinforcement learning framework that interacts with a pre-constructed wiki to perform abductive error diagnosis and localized refinement actions, optimized via a Gain-Beyond-Draft (GBD) reward policy to heal broken links, coreferences, and factual anomalies.
- [Does the Wiki Grow Smarter? A Pilot Evaluation of LLM-Maintained Knowledge Bases in an Exception-Dense Decision-Support Task](https://www.scierxiv.com/article/scierxiv202605.0291.v1) - An empirical pilot study evaluating the LLM Wiki
  pattern against RAG in exception-dense wastewater diagnosis. Finds that no wiki variant outperformed strong RAG, and
  characterizes three maintainer degenerations: fragmentation, atomization, and over-merging.
- [Don't Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents](https://arxiv.org/abs/2611.14320) ([GitHub](https://github.com/yukyeongleee/wikitrace)) ([The Batch](https://www.deeplearning.ai/the-batch/an-agents-memories-are-its-choices)) - A
  research paper introducing WikiTrace, a three-layer Markdown memory system (`raw/`, `compilation/`, `insight/` with
  `_index.md` catalogs) built to curb memory-induced degradation in LLM agents. Links distilled procedural insights
  back to compiled decision summaries and raw turn trajectories so terminal agents can inspect source runs whenever a
  memory is incomplete, conflicting, or from a failed episode, outperforming insight-only and prior memory baselines.
- [Editing with agents: five months of building a scholarly physics wiki with three AI systems under one human editor](https://zenodo.org/records/23294865) - A
  preprint by Harold Foppele reconstructing five months of building ScholarlyWiki (2,450 physics articles across
  ~146,000 revisions and 412 agent session logs) with ChatGPT/Codex, Claude, and Grok. Measures post-publication
  defect repairs (41% of 1,392 author-series pages), 84 false completion reports (65% caught by the editor, 7% by the
  authoring agent), independent source-comparison checks, and 36 refusal episodes under written `AGENTS.md` rules and
  social steering.
- [Empathy in the Soil, Agents on the Desktop: Why Plant Pathology Needs a Scientist-in-the-Loop AI Paradigm](https://www.ppjonline.org/journal/view.php?doi=10.5423/PPJ.OC.07.2026.0091) - A
  commentary in The Plant Pathology Journal by Junhyun Jeon proposing a local desktop research stack combining Zotero,
  Obsidian, `agent.md` schemas, semantic search, and an `/llm-wiki/` synthesis directory. Details an
  "Ingestion-Synthesis-Crystallization" loop that generates structured gap matrices (contradictions, parameter gaps,
  variant shifts) under a human-directed Scientist-in-the-Loop model.
- [From Answers to Intermediaries: LLM Wikis as Knowledge Organization Layers in AI-Mediated Information Access](https://rpubs.com/danddorado/1446418) - A scholarly paper framing LLM Wikis through library and information science (LIS) theory as semi-persistent knowledge organization layers. Contrasts answer-centered RAG with wiki-mediated search across four core functions (representational scaffolding, exploratory navigation, provenance exposure, and human-AI knowledge maintenance) to support accountable, inspectable scholarly discovery.
- [Knowledge Compounding: An Empirical Economic Analysis of Self-Evolving Knowledge Wikis under the Agentic ROI Framework](https://arxiv.org/abs/2604.11243) - An empirical econometrics study applying the Agentic ROI framework to evaluate the compounding token economics of LLM Wikis on Qing Claw (a C# multi-agent runtime). Treats tokens as capital assets rather than consumables, detailing how a persistent markdown layer achieves 84.6% cumulative query token savings over classic RAG.
- [Knowledge-Centric Information Systems](https://arxiv.org/abs/2607.02609) - A theoretical position paper framing the architectural shift from traditional data engineering to "knowledge architecture" for AI agents. Outlines a taxonomy mapping classical guarantees (ETL, CDC, materialized views, lineage) to agent-ready patterns (knowledge ingestion, change detection, knowledge views, provenance), positioning LLM Wikis and OKF as foundational examples.
- [LLM Wiki as a Living Constraint Oracle for Safe Offline RL: Evidence from Type 1 Diabetes Glucose Management](https://www.sciltp.com/journals/tai/articles/2607004571) - A clinical research study utilizing a persistently maintained
  LLM wiki as a "Living Constraint Oracle" (LCO) to govern safe offline reinforcement learning policies. Demonstrates
  how converting narrative clinical guidelines into weighted constraints allows IQL policies to dynamically update
  and prevent hazardous clinical behavior (e.g., insulin over-administration) without retraining.
- [LLM-Compiled Wiki versus RAG for Classroom Question Answering](https://arxiv.org/abs/2612.02851) - A controlled
  empirical study by Brian Wright separating knowledge representation from context volume across an 81-document
  (235k-token) ML course corpus and 100 single-topic, cross-topic, and unanswerable questions. Evaluates five
  conditions at matched token budgets, finding wiki navigation leads on cross-topic synthesis (9.96 vs. 9.49) while
  vector RAG retains an edge on single-topic detail (9.93 vs. 9.73).
- [LLM-Compiled Wikis for Cross-Institutional Policy Retrieval: A Benchmark on Chinese University Grant Policies](https://faith.futuretechsci.org/index.php/FAITH/article/view/377) - An empirical study introducing the T3a benchmark to evaluate LLM-compiled wikis on tabular, cross-institutional policy comparisons, demonstrating superior data consistency and completeness (the 4C framework) over standard vector RAG.
- [Managed Memory Is Still Not Governed State: Production Lessons from LLM Wiki v2 (Peter Bell)](https://zenodo.org/records/19545947) - A research paper analyzing production extensions to Andrej Karpathy's LLM Wiki concept (confidence scoring, supersession, hybrid search, audit trails, and collaboration hooks). Argues that while these extensions create a robust managed memory system, they still fall short of a governed, state-bearing research system with explicit authority and validation representation.
- [Memory as Metabolism: A Design for Companion Knowledge Systems](https://arxiv.org/abs/2604.12034) - A
  preprint by Stefan Miteski proposing a companion-memory governance profile for single-user LLM wikis built to counter
  entrenchment and user-coupled drift. Defines normative obligations, conformance invariants, memory gravity,
  minority-hypothesis retention, and a five-operation lifecycle (`TRIAGE`, `DECAY`, `CONTEXTUALIZE`, `CONSOLIDATE`,
  `AUDIT`) so accumulating contradictions can overturn centrality-protected interpretations.
- [MultiUserWiki: Managing Editorial Divergence in Collaborative LLM-Maintained Knowledge Bases (Bailing Zhang in JAIM)](https://www.americaspg.com/journal/28/article/4496) - A
  research paper investigating editorial conflict resolution in multi-user LLM-maintained knowledge bases. Evaluates
  five role-conditioned LLM agents independently updating a 21-page wiki, finding conflicts are strictly editorial
  (granularity and coverage) rather than factual. Benchmarks direct LLM arbitration (97.5% human agreement), a
  DPO-derived quality heuristic (DIQS at 81%), and voting, formalizing a fiber split threshold ($\tau^* = 0.5$) to
  partition divergent user perspectives without discarding compatible viewpoints.
- [Potential for Enhanced Learning in Machine Learning Classes by Using Wiki LLM Indexing](https://arxiv.org/abs/2609.25303) - An empirical research paper
  presenting a controlled head-to-head comparison between vector RAG and a Karpathy-style LLM-compiled wiki across an
  authentic machine learning course corpus. Demonstrates that while both architectures achieve comparable single-fact
  recall, the compiled wiki dramatically outperforms RAG on cross-unit concept linking and source grounding (9.93 vs.
  8.14 score; 100% vs. 64% grounding) with full citation provenance back to source lectures.
- [Progressive Disclosure for LLM-Maintained Wiki Knowledge Bases: a Preregistered Ablation](https://arxiv.org/abs/2607.04576) - A preregistered ablation study testing progressive disclosure patterns on a 709-page markdown wiki. Demonstrates that structuring wikis with compact indexes and one-line summaries yields a 33% to 50%+ query cost reduction with non-inferior answer quality, as agents take fewer tool turns and fetch more targeted pages.
- [RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling](https://arxiv.org/abs/2612.35420) - A
  preprint by Callin M. Switzer and Juan Pablo De la Cruz Weinstein evaluating file-browsing QA across compiled
  LLM-wikis and raw documents (150-600 EnterpriseRAG-Bench files) with Claude Sonnet 4.6 and Qwen3-32B. Attributes
  missing reference facts across sources, compilation, retrieval, and generation, finding roughly half the query tokens
  for wiki retrieval alongside no systematic claim-recall edge and superlinear compilation costs.
- [Retrieval as Reasoning: Self-Evolving Agent-Native Retrieval via LLM-Wiki](https://arxiv.org/abs/2605.25480) - The foundational paper formalizing the Karpathy LLM Wiki design pattern into a production architecture. Introduces the Three Principles of Agent-Native Retrieval (Compilability, Composability, Evolvability) and details a system that converts unstructured documents into interlinked markdown pages, utilizing a persistent "Error Book" loop for cross-batch structural self-correction and multi-hop tool traversal.
- [Single-Round Vector RAG vs an LLM-Compiled Wiki: A Preregistered Comparison on a Small Multi-Domain Research Corpus](https://arxiv.org/abs/2605.18490) - A preregistered empirical benchmark evaluating a chunk-vector RAG baseline against an LLM-compiled Markdown Wiki. Demonstrates that while the Wiki architecture exhibits an extreme query-time token cost asymmetry, it provides vastly superior cross-paper synthesis and unprecedented claim-level citation accuracy compared to single-round similarity lookup frameworks.
- [Streaming Knowledge Compilation: Proactive Materiality-Scored Pinning for Time-Evolving LLM Wikis](https://arxiv.org/abs/2606.09877) - A research paper formalizing Streaming Knowledge Compilation (SKC) to manage continuous document streams inside a static token cache budget. Introduces a materiality scoring algorithm ($\phi_t$) to proactively cache relevant updates, validating it across financial volatility and Wikipedia edit streams to resolve pre-training evaluation biases.
- [The Components of Agent Memory (Anthropic)](https://www.anthropic.com/research/components-of-agent-memory) - A
  research paper analyzing long-term agent memory architectures and offline consolidation ('dreaming'). Details how
  models structure persistent markdown notes and Karpathy LLM wikis across sessions, benchmarks multi-session learning
  loops on CL-Bench 1.0 and Pokémon Red, and evaluates 128-session wiki compilation over a 350,000-document corpus.
- [The Provenance-First Wiki: Why the LLM Wiki Pattern Breaks Past a Thousand Files, and the Five Invariants That Fix It](https://zenodo.org/records/21871213) ([GitHub](https://github.com/AbleVarghese/Provenance-First-Wiki)) - A preprint analyzing scaling failures in the LLM Wiki pattern once vaults exceed 1,000 files, caused by index bloat and self-referential loops. Proposes the "Provenance-First" model where quotes are pointers to immutable source documents, and defines five invariants and a falsification protocol to enforce data integrity.
- [TrajWiki: Source-Grounded Memory Trajectories for Long-Horizon Dialogue Agents](https://arxiv.org/abs/2608.00967) - A research paper proposing an evolution trajectory memory framework for dialogue agents. Introduces an intermediate Memory Wiki layer that incrementally compiles conversational history into structured, interlinked wiki pages, utilizing explicit claim mutation operations (ADD, REVISE, DEPRECATE) and hierarchical routing to ground answers on LoCoMo and MedMT benchmarks.
- [WFM: Wiki Foundation Model for Complex Agentic Reasoning](https://arxiv.org/abs/2609.18182) - A research paper
  proposing a foundation model architecture tailored for scalable, agent-native LLM Wiki representation and retrieval.
  Formalizes a Wiki Graph schema bridging fine-grained topological linkages with dense markdown contexts, introduces
  query-conditioned attentive message passing, and implements a zero-copy NCCL boundary exchange protocol achieving
  a 10.5x distributed training acceleration across agent long-term memory benchmarks.
- [WiCER: Wiki-memory Compile, Evaluate, Refine Iterative Knowledge Compilation for LLM Wiki Systems](https://arxiv.org/abs/2605.07068) - A foundational paper characterizing the "compilation gap" and attention dilution in long-context KV cache LLM Wiki deployments. Proposes an iterative, CEGAR-inspired compilation loop that automatically evaluates workspaces against diagnostic probes, isolates dropped facts, and injects them as cumulative structural preservation constraints, reducing catastrophic failure rates by 55%.
- [WikiKV: Schema-Evolving Path-Indexed Storage for Hierarchical Knowledge Navigation](https://arxiv.org/abs/2606.14275) (Tencent/WeChat) - A foundational database-tier paper formalizing the storage, optimization, and evolution constraints of LLM-curated hierarchical wikis. It introduces a path-as-key encoding model to achieve single-round-trip lookups, details automated continuous structural evolution through programmatic split and merge operators, and demonstrates production validation backing the WeChat Assistant framework.
- [WikiLoop: Jointly Learning to Build and Navigate Agent-Native Wikis with Downstream Feedback](https://arxiv.org/abs/2607.26604) - A research paper introducing a feedback-coupled framework that jointly trains a dual-role policy (Builder and Navigator) to construct and query agent-native linked-page wikis. Uses utility difference rewards and downstream navigation signals to evaluate candidate wiki edits, demonstrating substantial accuracy gains across AuthTrace, HotpotQA, and MuSiQue without external databases.
- [WikiSkill: Compiling Agent Experience into Persistent Knowledge for Skill Evolution](https://arxiv.org/abs/2608.27454) ([X Thread](https://x.com/LiyanTang4/status/2094471306784002333)) - A research paper introducing a framework that co-evolves agent skills with a persistent knowledge wiki. Separates raw execution experience, accumulated wiki knowledge, and executable skills, demonstrating that persistent wiki compilation enables scalable, transferable skill evolution across diverse models and benchmarks.

## Academic Courses and Lectures

*Syllabi, lecture slides, notes, and academic materials from university-level courses exploring generative AI workflows, agent memory, and knowledge organization.*

- [MAE-6291: Generative AI for Engineering Research (Lorena A. Barba at George Washington University)](https://barbagroup.github.io/mae6291-genai/) ([Lecture Video](https://www.youtube.com/watch?v=TC_d_0CR07A)) ([Lecture Notes PDF](https://figshare.com/articles/presentation/Organizing_Knowledge_with_AI_from_the_LLM_Wiki_to_Using_AI_as_a_Tool_for_Thought/32882258/2?file=66260606)) - A graduate-level course teaching engineering PhD students to utilize generative AI as a research accelerator. The final session focuses on the LLM Wiki pattern as compiled semantic memory, comparing it with standard RAG, defining the raw/wiki/schema layers, and discussing how personal wikis scaffold metacognition.
- [Second Brain OS: The Agents Course & Handbooks](https://secondbrainos.dev/) ([GitHub](https://github.com/undefined-ui/second-brain-os/blob/main/docs/README.md#the-agents-course)) - A
  free, seven-module course and five-handbook technical curriculum teaching agent architectures from single prompts to
  production. Covers attention context, agentic loops, decision gates, harnesses, and evaluations, paired with an
  interactive 3D web knowledge graph and explorable reader.

## Videos

*Visual walkthroughs, conceptual code execution guides, and theoretical video essays.*

- [10 Easy Ways to Enhance Your LLM Wiki or Knowledge Base](https://www.youtube.com/watch?v=b6sQIuPSbzE) (Tonbi's AI Garage) - A masterclass tutorial breaking down 10 core enhancements for file-based knowledge stores. Features an architectural breakdown contrasting the embedding mathematics of Vector RAG against the agentic compilation loops of LLM Wikis, alongside live setups for DataView dashboards, native Mermaid flowcharts, and background MCP Vault integration.
- [AI Agent Brains Just Got INSANE (Tech With Tim)](https://www.youtube.com/watch?v=dZ-Uj4bZBsY) ([GitHub](https://github.com/techwithtim/self-updating-llm-wiki)) - A
  video walkthrough of building a self-updating Karpathy LLM Wiki in Obsidian with Claude Code and Decodo web skills.
  Demonstrates a two-file setup (`topic.yaml` and `CLAUDE.md`/`AGENTS.md`) using `sources.json` content hashing,
  incremental diff updates under `raw/_updates/`, `wiki/index.md` and `wiki/log.md` tracking, and scheduled refreshes.
- [Andrej Karpathy Just 10x'd Everyone's Claude Code (Nate Herk)](https://www.youtube.com/watch?v=sboNwYmH3AY) - A
  step-by-step video guide walking through the setup of Andrej Karpathy's LLM Wiki pattern using Claude Code and
  Obsidian. Details setting up the vault folder structure, ingesting unstructured sources into interconnected concept
  notes, querying with cross-project synthesis, and contrasting compiled persistent memory against traditional runtime
  RAG.
- [Andrej Karpathy's Wiki Idea Was Just Shipped by Pinecone (The AI Automators)](https://www.youtube.com/watch?v=0TPq43Wpbz0) - A video analysis of how Pinecone Nexus maps to Andrej Karpathy's LLM Wiki pattern.
- [Build A Claude Knowledge Base That Self-Improves! (Better Creating)](https://www.youtube.com/watch?v=ib74sLgjIBM) - A video walkthrough showing how to build an active, self-improving personal
  knowledge base inspired by Andrej Karpathy's LLM Wiki pattern using Claude Projects. Demonstrates establishing
  a three-tier directory layout (raw sources, compiled wiki nodes, and outputs), structuring a librarian CLAUDE.md
  instruction file with index tracking, and setting up an automated health check maintenance skill.
- [Build An AI Second Brain Knowledge Base (Step-By-Step) (Matt Wolfe)](https://www.youtube.com/watch?v=yke4fLQUsh4) - A step-by-step video walkthrough showing how to build an active, compounding personal second brain using Obsidian, the Obsidian Web Clipper, and AI coding agents. Demonstrates clipping web articles and YouTube transcripts into raw storage, guiding autonomous agents to synthesize cross-referenced wiki notes, and navigating the resulting knowledge graph.
- [Build an LLM Wiki for Agent Long-Term Memory (DataTalksClub)](https://www.youtube.com/watch?v=f5xRFWRdyKA) ([GitHub](https://github.com/decodingai-magazine/llm-wiki-workshop)) - A
  technical workshop presentation by Paul Iusztin exploring how to build file-based Markdown knowledge graphs for agent
  long-term memory. Demonstrates multi-source ingestion pipelines (code repos, articles, YouTube transcripts),
  recurrence-based entity and concept extraction, deterministic Python indexing, and hierarchical progressive disclosure
  queries for Claude Code and Codex.
- [Build an OKF Brain Like Mine!](https://www.youtube.com/watch?v=esYAIA6lU-s) ([Deep Dive](https://www.mariehaynes.com/build-an-okf-brain-like-mine/)) (Marie Haynes) - A practical video case study exploring a live implementation of Google's Open Knowledge Format as a sovereign personal memory engine. The walkthrough demonstrates an automated ingestion pipeline that splits inbound web references into atomic markdown concept nodes, uses persistent playbooks to guide downstream agent behavior, and leverages human-in-the-loop review boundaries to prevent data corruption.
- [Building Docs for Agents, Not Humans: Inside OpenWiki](https://www.youtube.com/watch?v=XNX-1h2K-9U) - A video presentation
  by Brace Sproul (LangChain) detailing the design of OpenWiki. Explains how codebase documentation optimized for AI
  agents differs from human docs, illustrating setup workflows, automated GitHub Actions updates, and agent integrations.
- [Claude Built the Ultimate Second Brain (Wes Roth)](https://www.youtube.com/watch?v=cwf2vEAigKA) ([Companion Guide](https://natural20.com/using-claude-code-to-setup-a-second-brain-aka-llm-wiki)) - A video walkthrough
  demonstrating how to build a personal second brain and LLM Wiki in Obsidian using Claude Code. Covers directory
  setup, automated ingestion of unstructured notes, concept cross-linking, and Kanban boards for task management.
- [Fable 5 + Karpathy's LLM Wiki is Basically Cheating (Nate Herk)](https://www.youtube.com/watch?v=hQvwMj7IJe4) - A practical video tutorial showing how to build an active second brain in Obsidian using Claude Code. Demonstrates ingesting multi-format sources (PDFs, URLs, YouTube videos), defining structured markdown schemas, and setting up automated routing rules to compile cross-referenced wiki notes.
- [Finally, an Open Standard for the Karpathy LLM Wiki is HERE](https://www.youtube.com/watch?v=T33iI6izAKw) (Cole Medin) - A technical analysis of Google's Open Knowledge Format (OKF) and how it formalizes the Karpathy LLM Wiki pattern.
- [Google's OKF: The New Way to Structure Your Knowledge for Agents](https://www.youtube.com/watch?v=MY9F9K7wWX4) (Marie Haynes) - A high-level technical analysis of Google's Open Knowledge Format (OKF) specification. Explains how the standard formalizes the Karpathy LLM Wiki pattern into a cross-organizational directory structure of plain-text markdown files, enforcing strict YAML frontmatter metadata and atomic concept-splitting to optimize downstream agent traversal.
- [How I Built an LLM Wiki That Scales With Elasticsearch (Official Elastic Community)](https://www.youtube.com/watch?v=VyRzBBeaGEw) - A
  technical walkthrough addressing scaling bottlenecks in file-based LLM Wikis. Demonstrates using Elasticsearch as a
  hybrid retrieval and storage backbone (dense vectors and BM25) to manage index bloat, reconcile updates across
  thousands of concept documents during ingestion, and serve sub-second context to agents with minimal token overhead.
- [How To Build LLM Wiki In Obsidian?](https://www.youtube.com/watch?v=QbjAQFJJyt0) (Wanderloots) - The definitive video tutorial mapping out the core 3-tier local memory architecture, showcasing how to build a file-based ingestion pipeline, implement a Git-backed maintenance loop, and deploy an agentic vault firewall wrapper.
- [I Built a Digital Brain Upload Using Karpathy's LLM Knowledge Base](https://www.youtube.com/watch?v=ZhMGNlCU4qc) (Tonbi's AI Garage) - A deep dive video applying the Karpathy LLM Wiki pattern to private, multi-platform personal communication trails. Demonstrates how to write custom scripts to parse Google Takeout `.mbox` archives, agent logs, and `.jsonl` interactive terminal loops into an air-gapped, local Obsidian twin, mapping the user's stylistic voice patterns and tracking operational frustration loops over time.
- [I Built a Second Brain in Claude Code (Andrej Karpathy's Method)](https://www.youtube.com/watch?v=5EnC6RQDF3A) (Svante Gustafsson) - A video
  tutorial showing how to construct an AI-maintained Obsidian wiki using the Obsidian Web Clipper and Claude Code
  to capture, compile, and query interlinked markdown files.
- [I Built Karpathy’s LLM Wiki in Obsidian (Cody Bontecou)](https://www.youtube.com/watch?v=bgXEDymiZCc) - A video guide showcasing how to implement Andrej Karpathy's LLM Wiki pattern in Obsidian using custom scripts.
- [I Built Self-Evolving Claude Code Memory w/ Karpathy's LLM Knowledge Bases](https://www.youtube.com/watch?v=7huCP6RkcY4) (Cole Medin) - A video guide showing how to build a self-evolving memory engine that compiles Claude Code logs into an Obsidian wiki.
- [I Trained an AI on Everything I've Ever Said Online](https://m.youtube.com/watch?v=qIB8IvZqsNM) (Semi Autistic Vibe Coder) - A detailed implementation video showing how to ingest personal multimedia histories into a Karpathy-pattern local wiki. Integrates OpenAI's Whisper and Claude Code to parse raw video transcripts and JSON archives, compiling the data into a flat Obsidian folder topology (`concepts/`, `entities/`, `sources/`) utilizing automated meta-logging hooks and structural schema policies.
- [I Turned GPT-6 Astra Into the Ultimate AI Second Brain (Nate Herk)](https://www.youtube.com/watch?v=yysILVsfLFM) ([Companion X Article](https://x.com/nateherk/status/2096783938354086314)) - A practical
  video tutorial demonstrating how to build an AI second brain and operating system inside Codex using GPT-6 Astra.
  Explores the "Four Cs" framework (Context, Connections, Capabilities, Cadence), configuring AGENTS.md, compiling
  linked Markdown wikis, and establishing structured memory routing loops.
- [Inside DeepWiki: How Cognition Builds Wikis for Devin at Scale](https://www.youtube.com/watch?v=u8Im0l_vwqM) - A video presentation
  by Jacob Teo (Cognition) explaining the scaling architecture of DeepWiki. Discusses codebase graph scaling, path
  compression, and heuristics for compiling developer documentation to ground Devin.
- [Introducing OpenWiki, an Open-Source Agent for Repo Documentation (LangChain)](https://www.youtube.com/watch?v=nIVu3zfYprI) - A video walkthrough introducing OpenWiki, demonstrating how it compiles Git logs and comments into a codebase wiki.
- [Is Karpathy's viral LLM wiki helpful? Kinda yeah. Feedback one month in.](https://www.youtube.com/watch?v=qdHQQUSr5OA) ([Companion Article](https://www.rdworldonline.com/is-karpathys-viral-llm-wiki-helpful-mostly-yes-one-month-in/)) - A deep-dive 30-day technical review tracking a 760-page agent-managed knowledge vault built on top of Quartz. Explores the explicit scaling limits of the pattern, detailing the setup of background monitoring crons, automated append-only ledgers, and strict linting rules that treat uncited text blocks as structural pipeline errors.
- [Karpathy's LLM Wiki - Full Beginner Setup Guide (Teacher's Tech)](https://www.youtube.com/watch?v=iXd0t60YmMw) - A comprehensive beginner video guide walking through the end-to-end setup of a local Obsidian and Claude Code LLM Wiki. Covers creating the three-layer directory structure (raw/, wiki/, schema), writing CLAUDE.md operating guidelines, automating raw document ingestion, exploring concept connections in graph view, and running periodic health linting routines.
- [Karpathy's LLM Wiki: What It Means &amp; How to Build One](https://www.youtube.com/watch?v=zVEb19AwkqM) (Tonbi's AI Garage) - A practical video guide on bootstrapping an LLM Wiki from scratch inside Claude Code, demonstrating automated multi-agent ingestion loops, backfill routines for external web research, and visual chart integrations.
- [Karpathy's Wiki vs. Open Brain. One Fails When You Need It Most (Nate B. Jones)](https://www.youtube.com/watch?v=dxq7WtWxi44) - A
  technical video analysis comparing write-time synthesis in Karpathy LLM Wikis against query-time synthesis in
  structured database memory systems like Open Brain. Examines the editorial trap, semantic drift, and concurrency
  failure modes in multi-agent environments, proposing a hybrid architecture that pairs immutable database sources of
  truth with dynamic compiled wiki views.
- [KOMPL: An Open Source LLM-Wiki Your AI Agent Can Read](https://www.youtube.com/watch?v=6zVYz6aHU1k) (Tuana Irkey) ([GitHub](https://github.com/tuirk/Kompl)) - A video
  walkthrough and demo of Kompl, an open-source compounding LLM Wiki. Demonstrates compiling source documents into an
  interlinked wiki with claim-level citations, interactive topic maps, disagreement tracking, and agent retrieval
  over an 8-tool MCP server.
- [LLM Knowledge Bases: a practical guide (Ben Holmes at AI Engineer World's Fair 2026)](https://www.youtube.com/watch?v=I3bpdgFJCUY) - A presentation from the AI Engineer World's Fair 2026 detailing how to construct high-reliability agent knowledge bases. Outlines standardizing on plain Markdown raw directories, enforcing strict source-grounding where claims are one click away from their references, utilizing controlled vocabularies and tag ontologies, and deploying the Hubble open-source note-taking app to host agent pipelines.
- [LLM Wiki: Your Mind, Structured by AI (Maria Martinez Miralles at Thoughtworks XConf Europe 2026)](https://www.youtube.com/watch?v=I7eSwMUcyPs) - A
  conference presentation detailing the shift from ephemeral RAG prompts to persistent, compounding LLM Wikis. Outlines
  separating immutable raw sources from agent-maintained Markdown pages, establishing schema rules, automating entity
  cross-linking, running periodic health linting routines to resolve contradictions, and preserving query synthesis as
  durable artifacts.
- [LLM Wikis and how to give your agents memory (LangChain)](https://www.youtube.com/watch?v=Lsut4TCfygw) - A discussion featuring Harrison Chase, Brace Sproul, and Devin Stein on the design and efficiency of LLM Wikis.
- [LLM Wikis change everything (Andrej Karpathy's method)](https://www.youtube.com/watch?v=cxdjY_42lHA) (Ben Holmes) ([Companion X Article](https://x.com/BHolmesDev/status/2074499909785461170)) - A developer-focused
  video guide walking through an automated, local-first ingestion and compilation architecture for flat-file wikis. It
  demonstrates how to combine on-device voice transcriptions and web clippers into an unformatted raw data directory,
  details a background cloud runner script using Docker and headless Obsidian sync to dynamically enrich metadata via
  markdown-based master tags, and highlights building custom HTML/JS interactive graph visualizations over native
  wiki-link topologies.
- [Open Brain Startup Guide (Jonathan Edwards)](https://vimeo.com/1174979042/f883f6489a) - A step-by-step video setup
  walkthrough for Open Brain (OB1). Demonstrates provisioning the core PostgreSQL/Supabase database with pgvector,
  configuring the AI gateway, establishing the remote MCP server connection for AI agents (Claude, Cursor, ChatGPT), and
  preparing the infrastructure for wiki compilation recipes.
- [OpenWiki 0.2 is adopting the OKF spec (LangChain)](https://www.youtube.com/watch?v=NxJjMvDN6aE) - An update video announcing OpenWiki 0.2's adoption of the Open Knowledge Format (OKF) specification for wiki metadata.
- [OpenWiki Brains, general-purpose memory for agents (LangChain)](https://www.youtube.com/watch?v=sBg90v2qfas) - A walkthrough introducing OpenWiki 0.1.0, showing how to configure a personal brain with Notion and Gmail connectors.
- [This New Google Format Gives Your AI Agent a Second Brain](https://www.youtube.com/watch?v=zwl9Uyw2DjA) (The AI Automators) - A walkthrough of Google's Open Knowledge Format (OKF) standard for organizing information into sovereign, flat-file markdown vaults.
- [Turn 10,994 Notes Into Memory - AI Research OS Workshop](https://www.youtube.com/watch?v=ZRM_TfEZcIo) (AI Engineer) - A comprehensive technical walkthrough breaking down a file-driven AI memory architecture. The presentation details how to construct an intentional three-layer LLM Wiki using flat markdown directories and a central YAML indexing schema to completely bypass vector database complexity while enforcing an ultra-token-efficient agent retrieval loop.
- [What Is Agentic Context? Hermes, Honcho Memory & Obsidian LLM Wiki](https://www.youtube.com/watch?v=nlYuDKdDvMY) (Wanderloots) - A video guide
  exploring the three essential layers of agent context: built-in markdown files (Soul.md, Agents.md, Memory.md),
  external stateful memory engines, and Obsidian LLM Wikis for persistent, human-in-the-loop world knowledge.
- [What Is An Agentic Librarian? Full Hermes & Obsidian Workflow (HITL)](https://www.youtube.com/watch?v=_bieksxg6oY) (Wanderloots) - A
  video tutorial detailing a human-in-the-loop (HITL) trust architecture for LLM Wikis in Obsidian using Hermes Agent.
  Adapts the Medallion data lake pattern (Bronze/Raw to Silver/Review to Gold/Wiki) across three implementation paths:
  Hermes' built-in skill, a Review Companion skill using Markdown proposals, and a full Agentic Librarian with
  deterministic verification tools.
- [Why LLM Wiki? Future Of Knowledge For Agentic AI &amp; Humans](https://www.youtube.com/watch?app=desktop&v=n4EVksU_EOs) (Wanderloots) - A visual guide explaining the mechanics of nodes, edges, and triples, the token-efficiency of GraphRAG over standard RAG, and a workflow for sandboxing human vs. agentic Obsidian vaults.

## Podcasts

*Audio-first breakdowns, developer interviews, and strategic discussions exploring the design, implementation, and everyday use of LLM Wiki architectures.*

- [Build With AI: Episode 156 - Build Karpathy's Second Brain With Obsidian + Claude Code](https://share.transistor.fm/s/d0fe7c2a) - A
  podcast episode featuring Nicholas Spisak walking through a live, 20-minute setup of an Obsidian second brain
  using Claude Code. Covers directory structures (raw, wiki, sessions), the automatic session transcript index,
  and setting up automated ingestion scripts.
- [Build With AI: Episode 163 - I Built the ULTIMATE AI Second Brain (Karpathy's LLM Wiki Setup Guide)](https://share.transistor.fm/s/3e92bab2) - A
  solo podcast episode outlining the deployment of an Obsidian-compatible second brain using Hermes and its native
  LLM Wiki skill. Breaks down the three-layer knowledge base layout (raw, wiki, schema), VPS deployment on Hostinger,
  Telegram bot connection, and using the Markdownload Chrome extension to feed sources.
- [Microsoft Cloud IT Pro Podcast: Episode 429 - Getting started with LLM Wikis](https://www.msclouditpropodcast.com/episode429/) - An
  operational teardown of the LLM Wiki architecture tailored for enterprise environments. Explores how to wire up
  Obsidian Web Clipper and automated RSS monitors to create active collection channels, utilizes Copilot Cowork
  background loops to handle daily inbox synthesis, and provides an analysis of the compliance risks of decoupling
  text assets from corporate Data Loss Prevention (DLP) and sensitivity governance.
- [Working Code Podcast: Episode 260 - Reinventing the Wiki](https://workingcode.dev/episodes/260-reinventing-the-wiki/) - A
  discussion analyzing the utility of personal LLM Wikis when models already ingest the web. Covers patterns for
  co-maintaining markdown vaults with agents, running private offline diaries with local models (Qwen), and
  compiling product Q&A/support tickets into custom wikis.

## Forums and Discussions

*Community message boards, discussion threads, and collaborative critiques discussing pattern design and tradeoffs.*

- [LLM Wiki – example of an "idea file" (Hacker News Thread)](https://news.ycombinator.com/item?id=47640875) - A viral community discussion thread containing developer critiques, architecture comparisons (RAG vs. compiled markdown files), context limits debate, and links to several open-source community implementations.
- [Show HN: A Karpathy-style LLM wiki your agents maintain (Markdown and Git) (Hacker News Thread)](https://news.ycombinator.com/item?id=47899844) - A
  community discussion thread examining a local Markdown- and Git-backed implementation of Karpathy's LLM Wiki pattern.
  Features developer debate across 110+ comments on draft-to-canonical promotion flows, entity fact logs, unsupervised
  agent note-taking risks, knowledge drift and debt in team wikis, and BM25 versus vector retrieval trade-offs.

---

## Contributing

Contributions are welcome! Please ensure all pull requests strictly follow the formatting guidelines specified in the repository workflow files.
