# CCAR-F Study Guide: Claude Certified Architect – Foundations

A free, open study guide for the **Claude Certified Architect – Foundations (CCAR-F)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide) are a one-time paid upgrade.

## Contents

- [What is free and what is paid for CCAR-F](#what-is-free-and-what-is-paid-for-ccar-f)
- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Agentic Architecture & Orchestration](#domain-1-agentic-architecture--orchestration)
  - [Domain 2: Tool Design & MCP Integration](#domain-2-tool-design--mcp-integration)
  - [Domain 3: Claude Code Configuration & Workflows](#domain-3-claude-code-configuration--workflows)
  - [Domain 4: Prompt Engineering & Structured Output](#domain-4-prompt-engineering--structured-output)
  - [Domain 5: Context Management & Reliability](#domain-5-context-management--reliability)
- [How to study for CCAR-F](#how-to-study-for-ccar-f)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## What is free and what is paid for CCAR-F

- **In this repo:** 20 original [sample questions](sample-questions.md), with every option explained.
- **On SaveMyCert, no account:** [25 sample questions](https://www.savemycert.com/practice/claude-certified-architect-foundations/sample-questions/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide) with every option explained, plus 2 more practice questions a day.
- **Free account:** every lesson, 5 practice questions a day and one 10-question timed mock.
- **Pro, $29 once:** unlimited practice and full-length mocks. You pay once for this exam. It is not a subscription.

These questions follow the CCAR-F [exam guide, version 1.2](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf), in effect since December 2026. None are copied from the real exam.

## Exam at a glance

| | |
|---|---|
| Exam code | CCAR-F |
| Level | Associate |
| Questions | 60 |
| Time limit | 120 min |
| Passing score | 720/1000 |
| Format | Scenario-based multiple choice |
| Exam fee | $125 |
| Valid for | 12 months |

Exam details change. Always confirm them in the official [Claude Certified Architect – Foundations (CCAR-F) exam guide, v1.2](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf) from Anthropic.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Agentic Architecture & Orchestration](#domain-1-agentic-architecture--orchestration) | 27% | 7 |
| 2 | [Tool Design & MCP Integration](#domain-2-tool-design--mcp-integration) | 18% | 5 |
| 3 | [Claude Code Configuration & Workflows](#domain-3-claude-code-configuration--workflows) | 20% | 6 |
| 4 | [Prompt Engineering & Structured Output](#domain-4-prompt-engineering--structured-output) | 20% | 6 |
| 5 | [Context Management & Reliability](#domain-5-context-management--reliability) | 15% | 6 |

That is 5 domains and 30 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Agentic Architecture & Orchestration

**Weight: 27%.** Agentic loops driven by stop_reason, coordinator–subagent systems, subagent spawning and context passing, enforced multi-step workflows, Agent SDK hooks, task decomposition and session state.

- [ ] **Design and implement agentic loops for autonomous task execution**
  <br>The agentic loop: send a request, inspect stop_reason ("tool_use" continues, "end_turn" stops), run the requested tools and append their results to the conversation for the next turn. Model-driven tool choice versus fixed decision trees, and the termination anti-patterns: parsing natural-language "done" signals, iteration caps as the main stop, or treating any assistant text as completion.
  - 📖 Lesson: [CCAR-F Agentic Loops: stop_reason, Tool Results and Loop Termination](https://www.savemycert.com/revision/claude-certified-architect-foundations/ccar-f-agentic-loops-stop-reason-tool-results/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: The loop branches on stop_reason: "tool_use" means run the tools and call again; "end_turn" means return the answer and make no further call.
  - Must know: The Messages API is stateless: append every assistant response unchanged (thinking blocks included) and every set of tool results, in order.
- [ ] **Orchestrate multi-agent systems with coordinator-subagent patterns**
  <br>Hub-and-spoke orchestration where a coordinator owns decomposition, delegation, routing, error handling and aggregation. Subagents run with isolated context. Choosing which subagents a query needs instead of always running the full pipeline, partitioning scope to avoid duplicated work, the risk of over-narrow decomposition, and iterative refinement loops in which the coordinator re-delegates to close coverage gaps.
  - 📖 Lesson: [CCAR-F Coordinator-Subagent Orchestration: Hub-and-Spoke Routing, Subagent Selection, Partitioning and Refinement Loops](https://www.savemycert.com/revision/claude-certified-architect-foundations/ccar-f-coordinator-subagent-orchestration/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: In hub-and-spoke orchestration subagents talk only to the coordinator; any path that moves data between subagents without it is a side channel the coordinator cannot see.
  - Must know: Routing everything through the coordinator gives one trace of delegations and results, so a bad value can be traced to the step that introduced it.
- [ ] **Configure subagent invocation, context passing, and spawning**
  <br>Spawning subagents with the Task tool (allowedTools must include "Task"), AgentDefinition descriptions, system prompts and tool restrictions. Context must be passed explicitly in the subagent prompt, ideally as structured data that keeps content apart from source metadata. Parallel spawning via several Task calls in one response, goal-and-criteria coordinator prompts rather than step-by-step scripts, and fork-based sessions for divergent approaches.
  - 📖 Lesson: [CCAR-F Subagents: Spawning with the Task Tool, Passing Context, AgentDefinition and Forks](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-agent-sdk-subagents-task-tool-context-passing/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Within a conversation, every subagent is spawned by a Task call with the subagent type as an argument, so the coordinator's allowedTools must include Task; subagent names never go in allowedTools.
  - Must know: Current Agent SDK releases call the spawning tool Agent in tool_use blocks (since Claude Code v2.1.63) while system:init still lists Task; detection code should match both.
- [ ] **Implement multi-step workflows with enforcement and handoff patterns**
  <br>Programmatic enforcement (prerequisite gates, hooks) versus prompt guidance for step ordering, and why prompt-only rules have a non-zero failure rate when compliance must be deterministic (for example identity verification before a refund). Splitting multi-concern requests into parallel investigations with shared context, and structured handoff summaries for human agents who cannot see the transcript.
  - 📖 Lesson: [CCAR-F Workflow Enforcement: Prerequisite Gates, Multi-Concern Requests and Human Handoffs](https://www.savemycert.com/revision/claude-certified-architect-foundations/agent-workflow-enforcement-and-human-handoffs/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Prompt rules, few-shot examples, CLAUDE.md, REVIEW.md, skills and tool descriptions are guidance; only a check in code before the tool executes enforces step order.
  - Must know: Prompt-only rules have a non-zero failure rate: clean tests and evaluation suites measure the rate but cannot remove it, and adversaries can retry until a skip happens.
- [ ] **Apply Agent SDK hooks for tool call interception and data normalization**
  <br>PostToolUse hooks that transform tool results before the model sees them (normalising timestamps, date formats and status codes from different MCP tools) and hooks that intercept outgoing tool calls to block policy-violating actions and redirect to another workflow such as human escalation. Choosing hooks for guaranteed business rules over probabilistic prompt instructions.
  - 📖 Lesson: [CCAR-F Agent SDK Hooks: Tool Call Interception and Data Normalization (Task 1.5)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-agent-sdk-hooks-tool-interception-normalization/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: PreToolUse runs before the tool executes and is where you block or rewrite calls; PostToolUse runs after and is where you transform results.
  - Must know: Prompt instructions, examples and sampling settings give probabilistic compliance; a hook gives a guarantee, so use one when a single miss is unacceptable.
- [ ] **Design task decomposition strategies for complex workflows**
  <br>Fixed sequential pipelines (prompt chaining) for predictable multi-aspect work versus dynamic, adaptive decomposition for open-ended investigation. Per-file analysis plus a separate cross-file integration pass to avoid attention dilution, and mapping structure first, then building a prioritised plan that adapts as dependencies appear.
  - 📖 Lesson: [CCAR-F Task Decomposition: Prompt Chaining vs Dynamic Plans (Task 1.6)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-task-decomposition-prompt-chaining-strategies/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Prompt chaining fixes the steps and their order in code; use it when every run needs the same steps
  - Must know: Dynamic decomposition generates subtasks from intermediate findings; use it when the path depends on what is discovered
- [ ] **Manage session state, resumption, and forking**
  <br>Named session resumption with --resume, fork_session to branch from a shared analysis baseline, telling a resumed session which files changed so it re-analyses only those, and when to start a fresh session with an injected structured summary instead of resuming over stale tool results.
  - 📖 Lesson: [CCAR-F Session State: Resuming, Naming and Forking Claude Sessions (Task 1.7)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-sessions-resume-fork-session-state/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: A session persists the conversation, including every tool result, but not the filesystem or external state; a resumed session reasons from what it saw then.
  - Must know: Name sessions with -n at startup, /rename during a session or Ctrl+R in the picker, and return with claude --resume ; claude --continue only reopens the most recent session.

### Domain 2: Tool Design & MCP Integration

**Weight: 18%.** Tool descriptions and boundaries, structured MCP error responses, tool distribution and tool_choice, MCP server configuration in Claude Code and agents, and the built-in file and search tools.

- [ ] **Design effective tool interfaces with clear descriptions and boundaries**
  <br>Tool descriptions as the main signal for tool selection: input formats, example queries, edge cases and when to use one tool over a similar one. Fixing misrouting by renaming overlapping tools, splitting a generic tool into purpose-specific tools with clear contracts, and checking system prompts for keyword-sensitive wording that overrides good descriptions.
  - 📖 Lesson: [CCAR-F Tool Interface Design: Descriptions, Boundaries, Naming and Splitting Tools](https://www.savemycert.com/revision/claude-certified-architect-foundations/ccar-f-tool-descriptions-naming-and-boundaries/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Claude chooses tools mainly from their descriptions, which also guide parameter values, including when each enum value fits; one-line descriptions make similar tools hard to tell apart.
  - Must know: A complete description covers purpose, input formats with examples, example queries, outputs, edge cases, when to use a similar tool and what the tool does not return.
- [ ] **Implement structured error responses for MCP tools**
  <br>The MCP isError flag, and error categories — transient, validation, business-rule and permission — returned as structured metadata (category, retryable flag, readable description) so the agent can choose a recovery. Why a generic "operation failed" blocks recovery, local retry inside subagents with only unresolved errors propagated, and telling access failures apart from valid empty results.
  - 📖 Lesson: [CCAR-F MCP Tool Errors: isError, Error Categories, Retryable Flags and Empty Results](https://www.savemycert.com/revision/claude-certified-architect-foundations/mcp-tool-structured-error-responses-iserror/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Return a tool failure as a result with isError: true and a structured description; in the Messages API it becomes is_error: true on the tool_result for the same tool_use id, never a dropped result or a loose text block.
  - Must know: Use JSON-RPC protocol errors only for unknown tools, malformed requests and server faults; API failures, timeouts, bad arguments and policy refusals are isError tool results the model can read.
- [ ] **Distribute tools appropriately across agents and configure tool choice**
  <br>Why too many tools per agent degrades selection, and why agents misuse tools outside their role. Scoped tool sets per subagent, constrained replacements for generic tools, limited cross-role tools for frequent needs, and tool_choice: "auto", "any" (must call some tool) and forced selection of a named tool to make a specific step run first.
  - 📖 Lesson: [CCAR-F Tool Distribution and tool_choice: Scoped Tools per Agent (Task 2.3)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-agent-tool-distribution-and-tool-choice/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: More tools per agent means a harder choice on every call; split work into role subagents holding four or five tools each
  - Must know: If a role should not do something, do not give it the tool that does it; prompts and descriptions do not remove access
- [ ] **Integrate MCP servers into Claude Code and agent workflows**
  <br>Project-scoped servers in .mcp.json (shared, with environment-variable expansion for credentials) versus user-scoped servers in ~/.claude.json. All configured servers are discovered at connection time and available together. Writing MCP tool descriptions good enough that the agent prefers them to built-in tools, choosing community servers for standard integrations, and exposing content catalogs as MCP resources to cut exploratory calls.
  - 📖 Lesson: [CCAR-F MCP Servers in Claude Code and Agents: .mcp.json, Scopes and Resources (Task 2.4)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-mcp-server-configuration-and-resources/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Shared team servers belong in a project-scoped .mcp.json at the repository root, committed to version control; claude mcp add needs --scope project to write it.
  - Must know: claude mcp add defaults to local scope (~/.claude.json, this project only); --scope user makes a private server available in every project.
- [ ] **Select and apply built-in tools (Read, Write, Edit, Bash, Grep, Glob) effectively**
  <br>Grep for searching file contents, Glob for matching file paths, Read and Write for whole files, Edit for targeted changes anchored on unique text (with Read + Write as the fallback when the anchor is not unique). Building understanding incrementally — find entry points with Grep, then follow imports with Read — and tracing usage through wrapper modules by exported name.
  - 📖 Lesson: [CCAR-F Built-in Tools: Read, Write, Edit, Bash, Grep and Glob in Claude Code (Task 2.5)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-built-in-tools-read-write-edit-grep-glob/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Grep searches what files contain; Glob matches what files are called. Restate the request as a content rule or a naming rule before choosing.
  - Must know: Grep's default output is file paths only; content mode adds line numbers, count mode gives totals per file without loading code.

### Domain 3: Claude Code Configuration & Workflows

**Weight: 20%.** CLAUDE.md hierarchy and modular rules, custom slash commands and skills, path-scoped rules, plan mode versus direct execution, iterative refinement, and Claude Code in CI/CD pipelines.

- [ ] **Configure CLAUDE.md files with appropriate hierarchy, scoping, and modular organization**
  <br>The CLAUDE.md hierarchy — user (~/.claude/CLAUDE.md, never shared), project and directory level — @import for modular standards, and .claude/rules/ topic files instead of one large file. Diagnosing instructions that live at the wrong level, checking loaded memory with /memory, and choosing between CLAUDE.md (preference), settings permission rules (prohibition) and hooks (an action that must always run).
  - 📖 Lesson: [CCAR-F CLAUDE.md Hierarchy, @imports and .claude/rules/ (Task 3.1)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-claude-md-hierarchy-imports-rules/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: ~/.claude/CLAUDE.md applies to one user in all projects and is never shared; team instructions belong in the committed ./CLAUDE.md or ./.claude/CLAUDE.md.
  - Must know: CLAUDE.md files in the working directory and above load at launch; a subdirectory's CLAUDE.md loads once Claude reads, writes or edits a file there.
- [ ] **Create and configure custom slash commands and skills**
  <br>Project commands in .claude/commands/ (shared through version control) versus personal ones in ~/.claude/commands/. Skills in .claude/skills/ with SKILL.md frontmatter: context: fork to run in an isolated sub-agent, allowed-tools to restrict what the skill may do, argument-hint to prompt for parameters. Personal skill variants, and skills (on demand) versus CLAUDE.md (always loaded).
  - 📖 Lesson: [CCAR-F Claude Code Slash Commands and Skills: Scopes, Frontmatter and context: fork (Task 3.2)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-custom-slash-commands-and-skills/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Committed .claude/commands/ and .claude/skills/ reach every developer on their next pull; ~/.claude/ commands and skills follow one developer to every project on that machine and nobody else
  - Must know: A command is shared only once Git tracks and pushes it: check personal folders and ignore rules when teammates do not get it
- [ ] **Apply path-specific rules for conditional convention loading**
  <br>.claude/rules/ files with a YAML paths field of glob patterns, which load only when matching files are edited, saving context and tokens. Glob rules for conventions that span directories (test files everywhere, Terraform folders) versus directory-level CLAUDE.md files.
  - 📖 Lesson: [CCAR-F Path-Specific Rules: Conditional Loading with .claude/rules/ Globs (Task 3.3)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-path-scoped-rules-glob-patterns/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: A rule in .claude/rules/ becomes conditional only through a paths field of glob patterns in its YAML frontmatter; paths is the only field read, and other fields are ignored
  - Must know: Quote globs that start with *: frontmatter that fails to parse makes the rule load in every session as if it had no paths
- [ ] **Determine when to use plan mode vs direct execution**
  <br>Plan mode for large, multi-file or architectural changes with several valid approaches; direct execution for small, well-scoped fixes. The Explore subagent to keep verbose discovery out of the main context, and combining plan mode for investigation with direct execution for the planned implementation.
  - 📖 Lesson: [CCAR-F Plan Mode vs Direct Execution in Claude Code, with the Explore Subagent (Task 3.4)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-plan-mode-vs-direct-execution/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Plan mode lets Claude read files and run shell commands, then propose a plan; file-tool edits wait for approval, but a shell command that is allowed to run while planning can still change files.
  - Must know: Use plan mode when reach, size or design is undecided: architectural changes, several valid approaches with different infrastructure, and library migrations across dozens of files.
- [ ] **Apply iterative refinement techniques for progressive improvement**
  <br>Concrete input/output examples when prose is read inconsistently, test-driven iteration that feeds back test failures, the interview pattern (Claude asks questions first in unfamiliar domains), targeted test cases for edge cases, and sending interacting problems together in one message while fixing independent ones in sequence.
  - 📖 Lesson: [CCAR-F Iterative Refinement in Claude Code: Examples, Tests First and the Interview Pattern (Task 3.5)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-iterative-refinement-tests-examples-interview/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: When prose is read inconsistently, show 2–3 real inputs with their exact outputs; rewording, capitals, CLAUDE.md placement and restatements add no information
  - Must know: Good examples target the cases Claude gets wrong and always show the full expected output, never a comment such as 'handle correctly'
- [ ] **Integrate Claude Code into CI/CD pipelines**
  <br>Non-interactive runs with -p/--print, structured findings with --output-format json and --json-schema, turn and spend caps with --max-turns and --max-budget-usd, and --system-prompt versus --append-system-prompt. CLAUDE.md for project context and REVIEW.md for review-only instructions, an independent instance to review generated code, passing prior findings so re-reviews report only new issues, and existing tests in context to avoid duplicate test generation.
  - 📖 Lesson: [CCAR-F Claude Code in CI/CD: Print Mode, Structured Output, Limits and Independent Review (Task 3.6)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-ci-cd-pipelines-headless-mode/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: -p runs Claude Code non-interactively and exits; without it, -c, -r, --verbose and print-mode flags such as --max-turns still leave a session waiting for input
  - Must know: Pipe the diff into claude -p on stdin when the job may not run shell commands; in a -p run, a tool call that needs approval is denied unless something approves it

### Domain 4: Prompt Engineering & Structured Output

**Weight: 20%.** Explicit criteria to cut false positives, few-shot prompting, structured output through tool use and JSON schemas, validation and retry loops, batch processing, and multi-instance review.

- [ ] **Design prompts with explicit criteria to improve precision and reduce false positives**
  <br>Specific categorical criteria (what to report, what to skip) instead of vague instructions such as "be conservative" or confidence filtering. How false-positive-heavy categories erode trust in the accurate ones, temporarily disabling a noisy category while its prompt improves, and severity definitions backed by concrete code examples.
  - 📖 Lesson: [CCAR-F Explicit Review Criteria: Cutting False Positives with Report, Skip and Severity Rules (Task 4.1)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-prompt-explicit-criteria-false-positives/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Precision comes from defining what counts as a finding, not from asking for fewer or surer findings.
  - Must know: A good criterion is checkable: two people reading a finding can agree whether it meets the condition.
- [ ] **Apply few-shot prompting to improve output consistency and quality**
  <br>Few-shot examples as the strongest lever for consistent format and judgement when instructions alone are not enough: a few targeted examples of ambiguous cases with the reasoning behind the choice, examples of the exact output format, acceptable patterns versus real issues, and varied document structures to reduce empty or invented extractions.
  - 📖 Lesson: [CCAR-F Few-Shot Prompting: Examples for Consistent Format, Judgement and Extraction](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-few-shot-prompting-examples-output-consistency/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Detailed instructions plus inconsistent output is the signal for few-shot examples: an example shows the shape that a description leaves open.
  - Must know: A format example is a template: every part it shows (file and line, issue, severity, fix) appears in the output, and every part it lacks goes missing.
- [ ] **Enforce structured output using tool use and JSON schemas**
  <br>Extraction tools with JSON-schema inputs as the most reliable way to get schema-valid output, and tool_choice "auto" versus "any" versus a forced named tool. Strict schemas remove syntax errors but not semantic ones. Schema design: nullable optional fields so the model does not fabricate, enums with "unclear" and "other" plus a detail field, and normalisation rules in the prompt.
  - 📖 Lesson: [CCAR-F Structured Output: Tool Use, tool_choice and JSON Schema Design for Extraction](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-structured-output-tool-use-json-schemas/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: An extraction tool whose input schema is the record, with strict: true, is the most reliable way to get schema-valid output; better prompts, temperature 0, repair libraries and retries only lower the failure rate.
  - Must know: The record is the input of the tool_use block: find it by type and name, never by position, and end the exchange; an extraction tool needs no function and no tool_result.
- [ ] **Implement validation, retry, and feedback loops for extraction quality**
  <br>Retry with error feedback — the original document, the failed extraction and the specific validation errors — and knowing when a retry cannot help because the information is absent. Semantic versus syntax errors, self-check fields (calculated versus stated totals, conflict flags), and a detected_pattern field to analyse which findings developers dismiss.
  - 📖 Lesson: [CCAR-F Validation, Retry and Feedback Loops for Claude Extraction Quality](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-extraction-validation-retry-feedback-loops/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: A retry works when it tells Claude something new: the validator's specific errors, naming the field, the value produced and the rule it broke.
  - Must know: Report every validation failure for a result in one retry; a validator that stops at the first failure fixes one field per round trip.
- [ ] **Design efficient batch processing strategies**
  <br>The Message Batches API: about half the cost, up to a 24-hour window, no latency guarantee, no multi-turn tool calling inside a request, custom_id to match requests to results. Batch for latency-tolerant work (overnight reports, weekly audits), synchronous calls for blocking checks; sizing submission frequency against an SLA, resubmitting only failed items, and refining the prompt on a sample first.
  - 📖 Lesson: [CCAR-F Batch Processing: Message Batches API, custom_id, SLAs and Failure Handling](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-message-batches-api-batch-processing-strategies/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: The Message Batches API charges 50% of the standard price for all usage, in exchange for asynchronous processing with no latency guarantee.
  - Must know: Most batches finish within an hour, but only the 24-hour bound is promised; unprocessed requests expire at 24 hours.
- [ ] **Design multi-instance and multi-pass review architectures**
  <br>Why a model reviewing its own work in the same session rarely questions its decisions, and why an independent instance without the generator's reasoning catches more. Per-file local passes plus a cross-file integration pass for large reviews, and verification passes that report confidence per finding to route review effort.
  - 📖 Lesson: [CCAR-F Multi-Instance and Multi-Pass Review: Independent Reviewers, Integration Passes and Confidence Routing (Task 4.6)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-multi-instance-multi-pass-review-architecture/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Self-review in the same session is anchored by the reasoning that produced the output, so it tends to approve its own mistakes
  - Must know: Instructions, personas, checklists, compaction, read-only modes, more effort and extended thinking all leave the review in the generating context

### Domain 5: Context Management & Reliability

**Weight: 15%.** Preserving critical facts across long interactions, escalation and ambiguity handling, error propagation between agents, context in large codebase exploration, human review and confidence calibration, and source provenance in synthesis.

- [ ] **Manage conversation context to preserve critical information across long interactions**
  <br>Where long contexts lose information: progressive summarisation blurring amounts and dates, the "lost in the middle" effect, verbose tool results crowding the window, and the context tool definitions consume. Persistent case-facts blocks outside summarised history, trimming tool output to relevant fields, key findings first with clear section headers, and upstream agents returning structured facts instead of long reasoning.
  - 📖 Lesson: [CCAR-F Context Management: Preserving Critical Facts Across Long Claude Conversations](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-long-conversation-context-management/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: The Messages API is stateless: resend every earlier user and assistant turn, including tool_use and tool_result blocks, because whatever is not in a request does not exist for it.
  - Must know: Progressive summarisation keeps the gist and drops specifics: amounts, percentages, dates, identifiers and stated expectations become vague wording.
- [ ] **Design effective escalation and ambiguity resolution patterns**
  <br>Real escalation triggers — the customer asks for a human, policy is silent or ambiguous, or no progress is possible — versus unreliable proxies like sentiment or self-reported confidence. Honouring explicit requests at once, offering resolution first when the issue is simple, explicit criteria with few-shot examples, and asking for more identifiers when a lookup returns several matches.
  - 📖 Lesson: [CCAR-F Escalation and Ambiguity Resolution: When a Claude Support Agent Should Hand Off to a Human](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-agent-escalation-and-ambiguity-resolution/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Escalate for three reasons: the customer explicitly asks for a person, the request is outside policy (a gap, an exception or an ambiguity), or no available step can move the case forward.
  - Must know: An explicit request for a human is honoured in the same turn, with no investigation first; pass on what the agent already knows, even if the issue looks simple.
- [ ] **Implement error propagation strategies across multi-agent systems**
  <br>Structured error context — failure type, what was attempted, partial results, alternatives — so the coordinator can recover. Access failures versus valid empty results, why generic statuses, silently swallowed errors and aborting the whole workflow on one failure are all anti-patterns, and synthesis output annotated with coverage gaps.
  - 📖 Lesson: [CCAR-F Error Propagation in Multi-Agent Systems: Structured Error Context, Recovery and Coverage Gaps](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-multi-agent-error-propagation-recovery/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: A useful failure report carries four things: the failure type, what was attempted, partial results (with where the work stopped) and alternatives to try.
  - Must know: Structured error context means decision-ready fields, not stack traces, raw responses or full transcripts, which cost context and still hide the decision inputs.
- [ ] **Manage context effectively in large codebase exploration**
  <br>Context degradation in long sessions and how to counter it: subagents for focused questions while the main agent coordinates, scratchpad files for key findings, summaries injected before the next exploration phase, /compact for verbose discovery, and structured state exports (manifests) that a coordinator reloads to recover from a crash.
  - 📖 Lesson: [CCAR-F Large Codebase Exploration: Managing Context with Subagents, Scratchpads, Manifests and /compact](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-large-codebase-exploration-context/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Context degradation shows as inconsistent answers and generic "typical patterns" where Claude earlier named specific classes and files; the test is whether it is losing ground it already covered.
  - Must know: A scratchpad file holds confirmed findings outside the context window, so compaction, /clear and new sessions cannot blur them.
- [ ] **Design human review workflows and confidence calibration**
  <br>Why a high aggregate accuracy can hide weak document types or fields. Stratified random sampling of high-confidence output, accuracy broken down by document type and field before automation is widened, field-level confidence calibrated on a labelled validation set, and routing low-confidence or contradictory cases to limited reviewer time.
  - 📖 Lesson: [CCAR-F Human Review Workflows and Confidence Calibration for Claude Extraction](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-human-review-confidence-calibration/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Overall accuracy is a volume-weighted average: a rare document type or a single field can be badly wrong while the headline stays at 97%.
  - Must know: Measure accuracy per document type and per field, and automate only the segments that meet the bar on their own; review can be removed field by field.
- [ ] **Preserve information provenance and handle uncertainty in multi-source synthesis**
  <br>Keeping claim-to-source mappings (URLs, document names, excerpts, dates) intact through summarisation and synthesis. Annotating conflicting figures with their sources instead of picking one, dates to stop time differences reading as contradictions, separating established from contested findings, and rendering each content type in a fitting form (tables for financial data, prose for news).
  - 📖 Lesson: [CCAR-F Source Provenance: Citations, Conflicting Data and Dates in Multi-Source Synthesis](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-multi-source-synthesis-provenance-citations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
  - Must know: Attribution is lost at steps that rewrite findings as prose; condense the wording but keep each claim's source and excerpt attached
  - Must know: Citations rebuilt at the end by matching sentences to documents are estimates; carry the mapping forward from the subagents instead

## How to study for CCAR-F

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [CCAR-F revision notes](https://www.savemycert.com/revision/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide), free with an account.
2. **Practice straight after reading.** Answer [CCAR-F practice questions](https://www.savemycert.com/practice/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CCAR-F mock exam](https://www.savemycert.com/mocks/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CCAR-F cheat sheet](https://www.savemycert.com/cheat-sheet/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CCAR-F questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Claude Certified Architect – Foundations (CCAR-F) exam guide, v1.2](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf): the official source (Anthropic)
- [CCAR-F certification overview](https://www.savemycert.com/certifications/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)
- [CCAR-F revision notes](https://www.savemycert.com/revision/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide): every lesson, free with an account
- [CCAR-F practice questions](https://www.savemycert.com/practice/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide): with an explanation on every option
- [CCAR-F mock exams](https://www.savemycert.com/mocks/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [CCAR-F cheat sheet](https://www.savemycert.com/cheat-sheet/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Anthropic. Claude Certified Architect – Foundations and CCAR-F are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
