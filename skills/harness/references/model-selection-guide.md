# Claude Model Selection Guide

Choose the model for an agent by four criteria of the work: **complexity, expected duration, required autonomy, and response speed**. You can set the model in `model:` in the YAML front matter of the agent definition file, in the `model` parameter of the `Agent` tool, or in `opts.model` passed to `agent()` in `Workflow`. Leave the reason for your choice as a comment in the agent definition or the orchestration skill.

## Summary Decision Table

| Model | Selection criteria | Typical tasks |
|------|----------|----------|
| **fable** | A long-running, autonomous model that plans on its own from a complex goal and chains many steps through to the final output | Hard reasoning, creative work, agent orchestration, very hard tasks that you must hand over from planning through long-running execution |
| **opus** | A reasoning-focused model that analyzes specialized, complex problems in depth and reaches precise judgments and conclusions | Design and architecture, code generation, complex analysis, cross-verification, creative writing |
| **sonnet** | A general-purpose model that handles most everyday work, such as writing, coding, analysis, and research, in a balanced way | General writing, coding, and research; log parsing; format conversion; static file checks; running deployment scripts; simple collection |

## 1. Fable

**Main role:** Suits very hard tasks that need a plan and long autonomous execution. It does not stop at answering a question directly. It understands the goal, plans several steps, and carries them through to the final output.

### Good fit

**① Long tasks with many chained steps** — Use it when one answer is not enough and several tasks must run in sequence.
- Market research → competitor analysis → strategy development → report writing
- Requirements analysis → service architecture design → development plan → output production
- Review several documents, then derive an overall conclusion and an action plan
- Design the full process of a long-term project

The key point is that the steps are not separate: **the result of each step affects the next step**.

**② Review of large, complex material** — Use it when you must review large, complex material together, such as papers, reports, meeting minutes, and technical documents. This is for cases that need more than a simple summary, namely:
- Analyze similarities and differences across sources
- Identify conflicting claims
- Separate core evidence from surrounding information
- Synthesize a lot of material into one logical output

**③ Turning a vague idea into a concrete output** — Work where the requirements are not fixed and only a rough idea is given, so the model must decide the needed details on its own and produce the output.
- Develop an idea like "a service with this kind of feel" into a business plan
- Design the structure and content of a presentation from only a rough topic
- Turn an incomplete product idea into a feature list and a development plan
- Produce a finished report or content with no draft to start from

Choose it when **the ability to judge and fill in the gaps** matters more than the ability to follow set instructions exactly.

**④ Problems that need deep reasoning together with planning, coordination, and long-running execution** — Fable does not always reason more deeply than Opus. Fable is the better fit for problems that need planning, coordination, and long-running execution in addition to deep reasoning.

### When to choose Fable

- When reaching the result takes many steps
- When it is hard for the user to specify every procedure
- When the model must plan the order of work on its own
- When you must produce a finished output from a large body of material
- When you need a project-level result rather than a short answer

## 2. Opus

**Main role:** A high-performance reasoning model that analyzes and solves hard problems in depth. Where Fable suits long-term planning and autonomous execution, Opus suits digging deep into a problem with a defined scope and analyzing it logically.

### Good fit

**① Complex research and analysis** — Work that does not stop at finding information but must weigh several pieces of evidence and reach a logical conclusion.
- In-depth research into a complex industry or market
- Comparative analysis of several research results
- Evaluation of the pros and cons of a policy or business strategy
- Cause-and-effect analysis based on data and documents
- A conclusion that synthesizes different perspectives

**② Review of long technical documents** — Reading and understanding documents with much specialized terminology and a complex structure. Examples are software design documents, system architecture documents, research papers, technical specifications, product requirements documents, and complex API and development documentation. It suits **grasping the logical structure and technical meaning** more than shortening a document.

**③ Review of research methodology** — Work that checks not only the research results but also whether the method used to get them is valid.
- Check whether the research design is suitable, the sample is large enough, and the sample is free of bias
- Check the measurement method and the statistical conclusions for problems
- Check whether the conclusion overstates the actual evidence and whether other interpretations are possible

**④ Coding that runs several development steps on its own** — It does not stop at writing a line or two of code. It understands the goal and carries out several development tasks in sequence.
- Analyze an existing codebase and find the cause of errors
- Change code across multiple files, implement features, and write tests
- Improve code structure and decide the next task on its own during development

### When to choose Opus

- When the problem is specialized and hard but **its scope is relatively clear**
- When you need in-depth logical analysis and review
- When you must understand technical documents or papers accurately
- When you must find weaknesses in research or analysis
- When you must solve complex coding or technical problems

## 3. Sonnet

**Main role:** A balanced, general-purpose model that reliably handles most everyday work. Unless a task is very complex or needs specialized judgment, you can use it broadly for writing, coding, research, and analysis.

### Good fit

**① Writing and content creation** — Suits emails, blog posts, report drafts, ad copy, proofreading and rewriting, presentation scripts, social media content planning, and brainstorming.

**② General coding work** — Suits writing functions, fixing code errors, developing simple programs, explaining existing code, refactoring, writing test code, and building data-processing scripts.

**③ Analysis and research** — Suits topic overviews, product and service comparisons, document content analysis, simple competitor research, extracting key claims, pros-and-cons comparisons, and organizing analysis results into tables or reports.

**④ Problem solving in several steps** — It splits a clearly scoped task into several steps. Examples are summarizing material and then writing a presentation, analyzing requirements and then making code examples, or analyzing data and then explaining the results. Keep this separate from the long-running, autonomous projects that you hand to Fable.

**⑤ Repetitive and operational work** — Suits log parsing, format conversion, static file checks, running deployment scripts, and simple collection.

### When to choose Sonnet

- Use it when you are not sure which model to choose. If it is hard to decide, make sonnet the default.
- Use it when you must handle everyday work quickly and reliably.
- Use it when you do several kinds of work together, such as writing, coding, and research.
- Use it for problems that are neither too simple nor overly complex.
- Use it when you must weigh both speed and output quality.

## How to Tell Fable and Opus Apart

- **Fable**: Plans the whole job and executes it autonomously for a long time.
- **Opus**: Reasons through and analyzes a complex problem with a defined scope in depth.

For example, **Opus** suits an in-depth critique of one paper, and **Fable** suits reviewing dozens of papers, developing a research strategy, and producing the final report. Use Fable when the result of each step affects the next and the model must carry several steps forward on its own. Use Opus when you must analyze one clearly scoped problem in depth.

## Rules for Applying This in a Harness

1. **Decide by the work** — Do not pick a model because "this is an important agent." Pick the model by weighing the complexity, expected duration, required autonomy, and response speed of the work the agent will do.
2. **Do not assign the same model to everything without a reason** — Setting every agent to fable or opus only raises cost. Choose a suitable model for each agent and leave the reason as a comment.
3. **Separate the orchestration layer from the execution layer** — Even if the layer that plans and orchestrates (the main session or a supervisor agent) uses fable, set a model for each worker agent below it that fits its own work. A fable orchestrator does not mean the worker agents must also be fable.
4. **Choose a model for each workflow phase** — In a `Workflow` script, `opts.model` sets a different model for each phase. Use sonnet for repetitive collection and conversion phases, opus for in-depth verification, judging, and design phases, and fable for phases that build the overall plan and run for a long time.
