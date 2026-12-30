# CCAR-F Sample Questions with Answers

20 worked practice questions for the **Claude Certified Architect – Foundations (CCAR-F)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CCAR-F practice questions](https://www.savemycert.com/practice/claude-certified-architect-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide) on SaveMyCert.

## Question 1

*Agentic Architecture & Orchestration*

**You are writing the control loop for a customer support agent that calls the Messages API directly, with get_customer, lookup_order and process_refund defined as tools. After every API response your code has to decide whether to run tools and call again or to return an answer. Which part of the response should drive that decision?** Choose one.

- **a.** Whether the reply text names a tool to be run
- **b.** The usage.output_tokens count on the response
- **c.** The stop_reason value on each response
- **d.** The number of text blocks in the content array

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Tool requests arrive as structured tool_use blocks, not as tool names in prose; reading the text is the natural-language anti-pattern.
- **b** ❌ Token usage measures how much was generated, not why generation stopped; a short response can still be a tool call.
- **c** ✅ stop_reason is the structured field the API sets to say why Claude stopped: "tool_use" means run the tools and continue, "end_turn" means the turn is finished.
- **d** ❌ Text blocks can appear in both intermediate and final responses, so counting them says nothing reliable about whether Claude wants a tool run.

**The concept.** The agentic loop is driven by stop_reason: "tool_use" continues the loop, "end_turn" ends it.

**Why this is correct.** Every Messages API response carries a stop_reason. When it is "tool_use", the content holds one or more tool_use blocks that your code must run and answer; when it is "end_turn", Claude has finished its turn. Counting text blocks, reading token usage or scanning prose for tool names are all indirect guesses at information the API already states explicitly.

**How to reason it out**

1. Ask what the API itself reports about why Claude stopped.
2. Recognise stop_reason as that field.
3. Reject signals that are side effects (text, tokens) rather than the stated reason.

> **Exam tip:** Branch on stop_reason, not on what the response happens to contain.

</details>

📖 Learn this topic: [CCAR-F Agentic Loops: stop_reason, Tool Results and Loop Termination](https://www.savemycert.com/revision/claude-certified-architect-foundations/ccar-f-agentic-loops-stop-reason-tool-results/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 2

*Agentic Architecture & Orchestration*

**In your multi-agent research system, the web search subagent's loop receives a response with stop_reason "tool_use". The content holds a short text block and one tool_use block asking for search_web with a query string. What should the loop do next?** Choose one.

- **a.** Ask Claude in a new user message to confirm the search should run
- **b.** Resend the same request unchanged so Claude can finish its answer
- **c.** Return the text block to the caller as the subagent's answer
- **d.** Run search_web, return its tool_result, and call the API again

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The tool_use block is already the request; an extra confirmation turn adds latency and leaves the tool_use unanswered, which the API rejects.
- **b** ❌ Without the tool's result Claude has nothing new to reason over; resending the same request just asks for the same tool call again.
- **c** ❌ The text is a preamble to the tool call; returning it ends the loop before Claude has the search results it asked for.
- **d** ✅ "tool_use" means Claude is waiting for the tool's output; the loop runs it, sends a tool_result and continues.

**The concept.** stop_reason "tool_use" is the signal to execute the requested tool and continue the loop.

**Why this is correct.** When a response stops with "tool_use", Claude has paused mid-task and expects the result of the call it described. The loop runs the tool, appends the assistant content and a matching tool_result, and sends the next request. Returning the preamble text, resending unchanged or asking for confirmation all leave Claude without the information it requested.

**How to reason it out**

1. Read stop_reason: "tool_use".
2. Find the tool_use block and run that tool with its input.
3. Send the tool_result back and call the API again.

> **Exam tip:** "tool_use" means: run it, return the result, loop again.

</details>

📖 Learn this topic: [CCAR-F Agentic Loops: stop_reason, Tool Results and Loop Termination](https://www.savemycert.com/revision/claude-certified-architect-foundations/ccar-f-agentic-loops-stop-reason-tool-results/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 3

*Agentic Architecture & Orchestration*

**In your multi-agent research system, a developer proposes letting the web search subagent send its results straight to the synthesis subagent to save a step. The lead architect wants every exchange between subagents visible in one place and handled the same way. Which architecture meets that requirement?** Choose one.

- **a.** Peer-to-peer, where each subagent calls the next subagent directly and records the exchange in its own log
- **b.** Shared scratchpad, where every subagent writes results to a common store that the other subagents poll
- **c.** Hub-and-spoke, where the coordinator receives every subagent's result and routes it to the next subagent
- **d.** Fixed chain, where each subagent's output is piped automatically into the next stage of a set sequence

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Direct calls spread the hand-offs across subagents, so there is no single place to see or govern them; per-agent logs must be stitched together.
- **b** ❌ A shared store lets subagents pick up each other's output without anyone controlling what flows where, which breaks controlled information flow.
- **c** ✅ Correct. With the coordinator as the hub, every hand-off passes through one component that can log it and apply one error policy.
- **d** ❌ A fixed pipe moves data without a decision point, so nothing can inspect results, handle failures consistently or choose a different next step.

**The concept.** Hub-and-spoke orchestration: the coordinator manages all communication between subagents.

**Why this is correct.** The requirement has two parts: one place where every exchange is visible, and consistent handling. A hub-and-spoke design meets both because subagents never talk to each other; each returns to the coordinator, which routes information onward. Peer-to-peer calls and shared stores both create side channels the coordinator never sees, and a fixed chain has no decision point at all.

**How to reason it out**

1. Note the requirement: every exchange visible in one place and handled the same way.
2. Ask which design forces all hand-offs through a single component.
3. Reject designs where subagents exchange data without the coordinator.
4. Choose the coordinator-as-hub design.

> **Exam tip:** Subagents talk to the coordinator, never to each other: that is what makes the system observable and consistent.

</details>

📖 Learn this topic: [CCAR-F Coordinator-Subagent Orchestration: Hub-and-Spoke Routing, Subagent Selection, Partitioning and Refinement Loops](https://www.savemycert.com/revision/claude-certified-architect-foundations/ccar-f-coordinator-subagent-orchestration/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 4

*Agentic Architecture & Orchestration*

**In your multi-agent research system, the coordinator has AgentDefinitions for web search, document analysis and synthesis subagents. In testing it replies "I'll delegate the searches now", yet no subagent ever runs and the logs show its spawning tool calls being denied. Its allowedTools lists Read, Grep and the MCP tools. What change fixes this?** Choose one.

- **a.** Add "Task" to the tools list in each subagent's AgentDefinition
- **b.** Add each subagent's name to the coordinator's allowedTools
- **c.** Add the "Task" tool to the allowedTools list of the coordinator
- **d.** Force a tool call on each coordinator request via tool_choice

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A subagent's tools list controls what that subagent may use. The denied calls come from the coordinator, so the coordinator's configuration is what needs Task.
- **b** ❌ Subagent names are values passed to the Task tool, not tools in their own right. Listing them in allowedTools does not permit the Task call that spawns them.
- **c** ✅ Correct. Subagents are spawned through the Task tool, so the coordinator's allowedTools has to include it before its spawning calls can run.
- **d** ❌ Forcing a tool call (tool_choice "any" or a named tool) makes the model call some tool, but the coordinator is already calling one. The call is denied because Task is not allowed, which tool_choice does not change.

**The concept.** In the Claude Agent SDK, a coordinator spawns subagents by calling the Task tool, so Task has to be among the coordinator's allowed tools.

**Why this is correct.** The logs show the coordinator trying to spawn and being denied, which points at the coordinator's own tool permissions. The Task tool is the single mechanism for spawning a subagent, so the coordinator's allowedTools must include "Task". Listing subagent names does nothing because they are arguments to Task. tool_choice only controls whether a tool is called, and a subagent's tools list governs the subagent, not its parent. Current Agent SDK releases call this tool Agent (it was named Task before Claude Code v2.1.63, and the system:init tool list still shows Task); the exam guide uses the name Task.

**How to reason it out**

1. Notice who is being denied: the coordinator, when it tries to spawn.
2. Recall that spawning a subagent is a Task tool call.
3. Check whether the coordinator's allowedTools includes Task. It does not.
4. Add Task to the coordinator, not to the subagents or the model's tool_choice.

> **Exam tip:** No "Task" in the coordinator's allowedTools, no subagents.

</details>

📖 Learn this topic: [CCAR-F Subagents: Spawning with the Task Tool, Passing Context, AgentDefinition and Forks](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-agent-sdk-subagents-task-tool-context-passing/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 5

*Agentic Architecture & Orchestration*

**Your customer support agent must call verify_identity before update_payment_method. The system prompt states this rule clearly, yet an audit finds that about 3% of payment-method changes happened with no verification call in the conversation. Which change makes the step order hold in every conversation?** Choose one.

- **a.** Block update_payment_method in code until verify_identity has returned a verified result
- **b.** Add few-shot conversations that verify identity before each update to a customer's payment method
- **c.** Lower the sampling temperature so the agent follows the system prompt's step order more consistently
- **d.** Restate the verify-before-update rule at the top of the system prompt and again at the very end

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. A code-level prerequisite runs outside the model, so the change cannot happen before verification no matter what the agent decides on a given turn.
- **b** ❌ Examples make the right order more likely, not certain. The audit already shows a prompt-level rule failing a small share of the time.
- **c** ❌ Temperature changes how varied the output is, not whether a required step is enforced. The skip is still possible at any temperature.
- **d** ❌ Position and emphasis can raise compliance, but the rule is still an instruction the model follows probabilistically; some conversations will still skip it.

**The concept.** Step ordering that must hold every time is enforced in code (a prerequisite gate or hook), not requested in the prompt.

**Why this is correct.** The deciding fact is that prompt instructions, examples and sampling settings all act on the model's behaviour, which is probabilistic. A prerequisite gate in the application checks state before the downstream tool runs, so the order is guaranteed. Prompt changes may reduce the 3% but cannot take it to zero, and identity checks before payment changes are exactly the kind of rule that needs zero.

**How to reason it out**

1. Notice the requirement: the order must hold in every conversation.
2. Sort the options into prompt-level changes and code-level controls.
3. Recall that prompt-level changes only make compliance more likely.
4. Choose the code-level block on the downstream tool.

> **Exam tip:** Must happen every time? Enforce it in code. Should usually happen? Guide it in the prompt.

</details>

📖 Learn this topic: [CCAR-F Workflow Enforcement: Prerequisite Gates, Multi-Concern Requests and Human Handoffs](https://www.savemycert.com/revision/claude-certified-architect-foundations/agent-workflow-enforcement-and-human-handoffs/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 6

*Tool Design & MCP Integration*

**In your multi-agent research system, the document analysis subagent has two tools: fetch_pdf_text, described as "Gets text", and fetch_page_text, described as "Gets text from a source". Traces show it picks between them almost at random. Which part of the tool definitions does Claude rely on most when choosing between them?** Choose one.

- **a.** The tool_choice value that the request sends alongside the tools array
- **b.** The data types declared for each property in the input schemas
- **c.** The plain-language description written for each of the two tools
- **d.** The order in which the two tools are listed in the request's tools array

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ tool_choice controls whether a tool must be called (auto, any or a named tool), not which of two similar tools fits a request.
- **b** ❌ Property types shape the arguments, but both tools likely take a similar string input, so types cannot tell Claude which tool to use.
- **c** ✅ Correct. Claude reads each tool's description to decide which one fits the request; two vague, near-identical descriptions give it nothing to choose by.
- **d** ❌ List order is not a selection signal Claude is designed to follow; reordering the array would not explain or fix random choices.

**The concept.** Tool descriptions are the primary signal Claude uses for tool selection.

**Why this is correct.** When Claude decides which tool to call, the description is the main thing it reads: what the tool does, what it takes, when to use it. Here both descriptions say almost the same thing in a few words, so selection becomes a guess. Array order and tool_choice do not decide between similar tools, and schemas that take the same kind of input cannot separate them either.

**How to reason it out**

1. Note the symptom: random choice between two tools that do similar jobs.
2. Look at what differs between the two definitions: almost nothing in the descriptions.
3. Recall that the description is the main input to tool selection.
4. Conclude the descriptions must say what each tool is for.

> **Exam tip:** If Claude can't tell two tools apart, read their descriptions first: that is what it chooses by.

</details>

📖 Learn this topic: [CCAR-F Tool Interface Design: Descriptions, Boundaries, Naming and Splitting Tools](https://www.savemycert.com/revision/claude-certified-architect-foundations/ccar-f-tool-descriptions-naming-and-boundaries/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 7

*Tool Design & MCP Integration*

**Your support agent's lookup_order tool is described as "Looks up an order." Customers type order numbers as "#A-10293" or "A10293", and some paste a carrier tracking number instead. The agent passes tracking numbers to lookup_order, which returns not found, even though a track_shipment tool exists. What change would most effectively fix this?** Choose one.

- **a.** Describe the order-number formats lookup_order accepts, with examples, and say that tracking numbers go to track_shipment
- **b.** Rename lookup_order's input parameter from id to order_identifier and keep its one-line description exactly as it is today
- **c.** Add a system prompt line asking the agent to try track_shipment first whenever it is unsure what number it was given
- **d.** Have lookup_order return a longer not-found message asking the customer to recheck the order or tracking number they gave

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. Listing accepted input formats with examples, and saying where the look-alike input belongs, gives the agent what it needs to route the tracking number correctly.
- **b** ❌ A clearer parameter name helps a little, but it still says nothing about which formats count as order numbers or that tracking numbers go elsewhere.
- **c** ❌ Trying track_shipment first is a guess order, not a rule; the agent still doesn't know what an order number looks like, so order numbers now misroute too.
- **d** ❌ A friendlier error after the failure doesn't tell the agent the input was a tracking number or that another tool handles it.

**The concept.** A good tool description states the input formats it accepts, gives examples, and names the boundary with similar tools.

**Why this is correct.** The agent cannot tell an order number from a tracking number because nothing tells it what an order number looks like. Adding the accepted formats with examples, plus a boundary sentence that sends tracking numbers to track_shipment, fixes the cause at the place Claude reads when it picks a tool. A renamed parameter, a vague double-check line or a longer error message all leave that gap open.

**How to reason it out**

1. Identify the misrouted input: tracking numbers reaching lookup_order.
2. Ask what the agent lacks: a description of valid order-number formats.
3. Add formats, examples and the boundary to the other tool.
4. Reject changes that don't tell the agent what each input looks like.

> **Exam tip:** Descriptions should say what valid input looks like and where look-alike input belongs.

</details>

📖 Learn this topic: [CCAR-F Tool Interface Design: Descriptions, Boundaries, Naming and Splitting Tools](https://www.savemycert.com/revision/claude-certified-architect-foundations/ccar-f-tool-descriptions-naming-and-boundaries/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 8

*Tool Design & MCP Integration*

**A customer support agent calls an MCP tool, lookup_order. When the order database is down, the tool returns the text "Error: database connection refused" as an ordinary result. Transcripts show the agent sometimes telling customers that their order status is "database connection refused". What change would most effectively fix this?** Choose one.

- **a.** Add a system prompt rule telling the agent to scan each tool result for the word Error
- **b.** Add few-shot examples that show the agent apologising when a lookup returns no order details
- **c.** Raise the tool's database timeout so that fewer lookups fail before the database responds
- **d.** Return the failure as a tool result with isError set to true and a structured error body

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The failure still arrives as ordinary data, so the agent has to spot it by wording; the rule lowers the error rate but cannot guarantee it.
- **b** ❌ Examples about empty lookups do not teach the agent that this text is a failure; it still arrives looking like a successful result.
- **c** ❌ A longer timeout does nothing when the database refuses connections, and any failure that remains is still presented as data.
- **d** ✅ isError marks the result as a failed call rather than data, and the structured body tells the agent what went wrong, so it stops reading the message as an order status.

**The concept.** The MCP isError flag tells the agent that a tool call failed, as opposed to returning data.

**Why this is correct.** The root cause is that a failure is returned as if it were a successful result, so the model treats the error text as the order's data. Setting isError: true in the tool result, with a structured description of the failure, signals the failure explicitly in the protocol. A prompt rule or examples leave the model to infer failure from wording, which stays probabilistic, and a longer timeout does not address a refused connection.

**How to reason it out**

1. Notice the agent is quoting error text as if it were data.
2. Ask how the agent can tell a failed call from a successful one.
3. MCP tool results carry an isError flag for exactly this purpose.
4. Signal the failure in the result itself rather than through prompt wording.

> **Exam tip:** Failures go back as tool results with isError: true, never as ordinary content the agent might read as data.

</details>

📖 Learn this topic: [CCAR-F MCP Tool Errors: isError, Error Categories, Retryable Flags and Empty Results](https://www.savemycert.com/revision/claude-certified-architect-foundations/mcp-tool-structured-error-responses-iserror/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 9

*Tool Design & MCP Integration*

**Your multi-agent research system started as one generalist agent holding all 18 tools from four MCP servers. Logs show it often picks the wrong search tool and sometimes calls tools no step needs. Each research role uses only four or five of the tools. What change would most effectively improve tool selection?** Choose one.

- **a.** Add few-shot examples of correct tool picks for each of the 18 tools to the generalist agent's system prompt
- **b.** Raise the agent's reasoning effort so it weighs the 18 tools longer before choosing the four or five a step needs
- **c.** Add a system prompt section that ranks the 18 tools by how often each research role should call them
- **d.** Split the work into role subagents that each receive only the four or five tools their role uses

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Examples help a model with similar tools, but 18 tools need many examples and the agent still faces the same oversized choice on every turn.
- **b** ❌ More reasoning does not remove the 18-way choice. The agent still sees every tool on every turn, so the cause of the misselection stays.
- **c** ❌ A ranking is guidance layered on the same crowded tool list. It can bias choices but leaves the agent deciding among 18 tools each time.
- **d** ✅ Correct. Each agent now chooses among a handful of relevant tools, which cuts the decision complexity that was causing wrong picks.

**The concept.** Too many tools per agent degrades selection reliability; scoping tools to roles reduces decision complexity.

**Why this is correct.** The guide states that giving an agent many tools (18 instead of 4-5) degrades selection because every call becomes a choice among all of them. Since each role needs only a few tools, splitting into role subagents with scoped tool sets removes most of the options each agent has to weigh. Extra reasoning, a ranking or few-shot examples all leave the 18-way decision in place.

**How to reason it out**

1. Note the symptom: wrong tools picked by an agent holding 18 tools.
2. Note the fact in the stem: each role uses only four or five of them.
3. Prefer the change that shrinks the choice over changes that coach the same large choice.
4. Give each role subagent only its own tools.

> **Exam tip:** Fewer, role-relevant tools per agent beat better coaching over a long tool list.

</details>

📖 Learn this topic: [CCAR-F Tool Distribution and tool_choice: Scoped Tools per Agent (Task 2.3)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-agent-tool-distribution-and-tool-choice/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 10

*Claude Code Configuration & Workflows*

**Your team uses Claude Code for code generation in a shared repository. The tech lead wrote the team's naming and error-handling standards in ~/.claude/CLAUDE.md on her laptop, and Claude follows them in her sessions. A developer who joined this week says Claude ignores those standards in his. What is the most likely cause?** Choose one.

- **a.** The standards are in the lead's user-level file, which stays on her machine and is not in the repository
- **b.** The new developer's CLAUDE.local.md loads last and replaces the lead's team standards from earlier files
- **c.** The new developer starts Claude Code in a subfolder of the repository, and that skips the CLAUDE.md files above it
- **d.** The new developer has not run /memory yet, and a new session needs it before a CLAUDE.md is loaded

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. ~/.claude/CLAUDE.md is personal configuration. It is not committed, so a teammate's clone never contains it.
- **b** ❌ Wrong. Memory files are concatenated, not replaced. A later file cannot remove instructions that were never in his context in the first place.
- **c** ❌ Wrong. CLAUDE.md files in the directories above the working directory load at launch, so starting in a subfolder does not skip them.
- **d** ❌ Wrong. Memory files load automatically at session start. /memory lists and opens them; it is not a step that loads them.

**The concept.** The CLAUDE.md hierarchy has a user level (~/.claude/CLAUDE.md) that applies only to that user.

**Why this is correct.** Instructions in ~/.claude/CLAUDE.md apply to every project for that one user and are never shared through version control. The lead's sessions see them; nobody else's do. Files above the working directory still load at launch, /memory does not load anything, and CLAUDE.local.md adds to the context rather than replacing earlier files.

**How to reason it out**

1. Notice that the standards work for one person only.
2. Ask where that person keeps them: a file in her home directory.
3. Recall that user-level files are not part of the repository.
4. Conclude the new developer simply never received them.

> **Exam tip:** If an instruction works for one developer only, check whether it lives in ~/.claude/CLAUDE.md.

</details>

📖 Learn this topic: [CCAR-F CLAUDE.md Hierarchy, @imports and .claude/rules/ (Task 3.1)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-claude-md-hierarchy-imports-rules/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 11

*Claude Code Configuration & Workflows*

**The tech lead's naming and error-handling standards live in her ~/.claude/CLAUDE.md, so new developers never get them in their Claude Code sessions. The team wants every current and future developer to receive the standards automatically, with the least ongoing effort and one copy to maintain. What should the team do?** Choose one.

- **a.** Move the standards into CLAUDE.local.md at the repository root, so they load in each session started there
- **b.** Move the standards into the repository's CLAUDE.md and commit it, so each clone loads them at launch
- **c.** Add an @~/.claude/CLAUDE.md import line to the project CLAUDE.md so it pulls in the lead's standards file
- **d.** Ask each developer to paste the standards into their own ~/.claude/CLAUDE.md as part of onboarding

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Wrong. CLAUDE.local.md is meant for personal notes and is gitignored, so it reaches nobody else, the same problem as the user-level file.
- **b** ✅ Correct. The project-level file travels with the repository, so every developer who clones it gets the same instructions with no extra steps.
- **c** ❌ Wrong. ~ resolves to each developer's own home directory, so the import loads their personal file, not the lead's.
- **d** ❌ Wrong. It works only if every person remembers, and each copy drifts whenever the standards change, which breaks the one-copy requirement.

**The concept.** Team-wide instructions belong at the project level, which is shared through version control.

**Why this is correct.** The project CLAUDE.md (./CLAUDE.md or ./.claude/CLAUDE.md) is committed, so every clone loads it. Copying into personal files needs ongoing effort and creates many copies, CLAUDE.local.md is personal and gitignored, and a ~ import points at whoever is running the session.

**How to reason it out**

1. Identify the requirement: shared, automatic, one copy.
2. Rule out every location that is personal: user-level files and CLAUDE.local.md.
3. Note that ~ in an import means the current user's home.
4. Choose the committed project-level CLAUDE.md.

> **Exam tip:** Shared standards go in the committed project CLAUDE.md, never in a personal file.

</details>

📖 Learn this topic: [CCAR-F CLAUDE.md Hierarchy, @imports and .claude/rules/ (Task 3.1)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-claude-md-hierarchy-imports-rules/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 12

*Claude Code Configuration & Workflows*

**Your team uses Claude Code for code generation. New hires report that /release-notes is missing, although senior developers run it daily. You find the command file in each senior developer's ~/.claude/commands/ folder. The team wants one copy that stays in sync for everyone as it changes. What should you do?** Choose one.

- **a.** Paste the command's prompt into the root CLAUDE.md under a release notes heading
- **b.** Move the command file into the repository's .claude/commands/ folder and commit it
- **c.** Copy the command file into each new hire's ~/.claude/commands/ folder at setup
- **d.** Reference the command file from each new hire's ~/.claude/settings.json file

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ CLAUDE.md holds instructions that load into every session; it does not define a /release-notes command for anyone to run.
- **b** ✅ Correct. Files in the project's .claude/commands/ folder are version-controlled, so every clone or pull receives the same command and its later edits.
- **c** ❌ This gives new hires a command today, but every machine keeps its own copy, so later edits never reach the others.
- **d** ❌ User settings configure permissions and behaviour for one person; they neither share the file nor keep a single copy in sync.

**The concept.** Project-scoped commands in .claude/commands/ are shared through version control; user-scoped commands in ~/.claude/commands/ are personal.

**Why this is correct.** The command exists only in personal folders, so nobody else receives it. Committing it to the repository's .claude/commands/ folder makes the repository the single copy: each pull delivers the current version to every developer. Copying the file to each laptop fixes today's gap but leaves many copies to drift; CLAUDE.md and user settings do not define shared commands.

**How to reason it out**

1. Note where the file lives now: a personal folder on some machines.
2. Note the requirement: one copy that reaches everyone and stays current.
3. Version control is the only channel that delivers one copy to every clone.
4. Put the command in the project's .claude/commands/ folder and commit it.

> **Exam tip:** Team commands go in the repo's .claude/commands/; personal ones stay in ~/.claude/commands/.

</details>

📖 Learn this topic: [CCAR-F Claude Code Slash Commands and Skills: Scopes, Frontmatter and context: fork (Task 3.2)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-custom-slash-commands-and-skills/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 13

*Claude Code Configuration & Workflows*

**Your team uses Claude Code across a repository whose infra/ folder holds Terraform. The Terraform conventions run to 300 lines, and developers want them in context only when Claude edits something under infra/, never in sessions about the application code. Which file setup achieves this?** Choose one.

- **a.** Create .claude/commands/terraform.md that opens with YAML frontmatter setting paths to "infra/**/*"
- **b.** Create .claude/rules/terraform.md whose first line reads "Scope: files under the infra/ folder"
- **c.** Create .claude/rules/terraform.md that opens with YAML frontmatter setting globs to "infra/**/*"
- **d.** Create .claude/rules/terraform.md that opens with YAML frontmatter setting paths to "infra/**/*"

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Files in .claude/commands/ are slash commands that run when someone types them. They are not loaded by file path, so nothing applies automatically.
- **b** ❌ A sentence in the body is just more instructions. With no paths frontmatter the rule loads at launch in every session, Terraform work or not.
- **c** ❌ Claude Code reads only the paths field from a rule's frontmatter. An unknown field such as globs is ignored, so the file loads in every session.
- **d** ✅ Correct. A paths field in a rule's frontmatter makes the rule conditional: it loads only when Claude works with a file matching infra/**/*.

**The concept.** Path-scoped rules: a paths field in .claude/rules/ frontmatter makes a rule load only for matching files.

**Why this is correct.** A rule file in .claude/rules/ becomes conditional when its YAML frontmatter has a paths field listing glob patterns. Claude Code ignores any other frontmatter field, so a misnamed field like globs leaves the rule unconditional. A note in the body changes nothing about loading, and the commands folder holds slash commands, which are invoked by name rather than by file path.

**How to reason it out**

1. Note the need: conventions present only when infra/ files are edited.
2. Recall the mechanism that loads by file path: rules with paths frontmatter.
3. Check the field name: paths is the only field Claude Code reads.
4. Check the folder: .claude/rules/, not .claude/commands/.

> **Exam tip:** A rule is path-scoped only when its frontmatter says paths: with glob patterns.

</details>

📖 Learn this topic: [CCAR-F Path-Specific Rules: Conditional Loading with .claude/rules/ Globs (Task 3.3)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-code-path-scoped-rules-glob-patterns/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 14

*Prompt Engineering & Structured Output*

**Your team runs Claude Code in CI to review every pull request. The prompt says "Review the code for problems and report anything that looks wrong." Developers say each review mixes real bugs with naming opinions, formatting notes and speculative refactors, and they want only findings they would act on. What change most effectively improves precision?** Choose one.

- **a.** Append "Report a problem just when you are confident it is real" to the end of the existing instruction
- **b.** Replace the instruction with criteria that name which issue types to report and which to skip
- **c.** Tell Claude to act as a careful senior reviewer who keeps the number of review comments low
- **d.** Ask Claude to rank its findings by importance and post just the top five for each pull request it reviews

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A confidence instruction does not say what is in scope. Claude can be quite sure a name breaks a convention, so the naming and formatting notes keep coming.
- **b** ✅ Correct. Precision improves when the prompt states what counts as a finding. Named report and skip categories remove the naming, formatting and refactor notes at the source.
- **c** ❌ A persona and a wish for fewer comments leave the definition of a finding unchanged, so the mix of real and unwanted findings stays roughly the same.
- **d** ❌ A fixed cap hides findings by rank, not by type. A pull request with six real bugs loses one, and one with no bugs still posts five opinions.

**The concept.** Explicit review criteria: state what to report and what to skip instead of a vague goal.

**Why this is correct.** "Report anything that looks wrong" gives Claude no line between a bug and a preference, so it reports both. Replacing it with explicit categories of what to report and what to skip changes what counts as a finding, which is what precision depends on. Confidence wording, a top-N cap and a persona all leave the definition untouched: they shrink or reorder output without separating wanted findings from unwanted ones.

**How to reason it out**

1. Identify the symptom: wanted and unwanted finding types are mixed together.
2. Ask what decides whether something is a finding: the instruction's definition.
3. Pick the change that redefines findings by category.
4. Reject changes that only filter, cap or restyle the same output.

> **Exam tip:** Precision comes from defining what counts as a finding, not from asking for fewer or surer ones.

</details>

📖 Learn this topic: [CCAR-F Explicit Review Criteria: Cutting False Positives with Report, Skip and Severity Rules (Task 4.1)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-prompt-explicit-criteria-false-positives/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 15

*Prompt Engineering & Structured Output*

**A developer-productivity agent comments on pull requests that touch dependencies. Its prompt says "Flag dependency changes that could be risky." It flags almost every version bump, and developers now ignore it. The team only wants to hear about upgrades that cross a major version and about packages that are new to the project. Which prompt revision best fits that goal?** Choose one.

- **a.** "Flag a dependency change only when it raises any version number or adds a package the project has not used before."
- **b.** "Flag dependency changes that carry major risk to the project, and stay conservative about what you treat as a risky change."
- **c.** "Flag a dependency change only when it raises a major version or adds a package the project has not used before."
- **d.** "Flag dependency changes that could be risky, but only when you are more than 80 percent sure of the risk."

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ This keeps the new-package condition but triggers on any version raise, so every minor and patch bump is flagged again, which is the noise developers ignore.
- **b** ❌ Major risk and conservative are still judgments, not conditions. Claude has no rule for when a bump is risky, so it keeps flagging most of them.
- **c** ✅ Correct. The revision turns the team's two concerns into conditions Claude can check on each change, so minor and patch bumps of existing packages are no longer flagged.
- **d** ❌ A confidence bar does not say what risk means here. Claude can be very sure that any upgrade carries some risk, so routine bumps still pass the bar.

**The concept.** Explicit criteria: turn a vague goal into conditions that can be checked on each change.

**Why this is correct.** The original instruction names a goal (risky) without saying what makes a change risky, so Claude flags almost everything. The team already knows its conditions: a major-version upgrade or a package new to the project. Writing exactly those conditions into the prompt is what improves precision. Softer wording and a confidence threshold keep the vague definition, and a concrete condition that is broader than the team's (any version raise) brings back every routine bump.

**How to reason it out**

1. Find the vague word in the instruction: risky.
2. Find what the team actually acts on: two specific conditions.
3. Check each concrete revision against both conditions, not just whether it is concrete.
4. Reject revisions that keep the vague word or that trigger on more than the team asked for.

> **Exam tip:** If you can name the conditions you act on, put them in the prompt as the trigger.

</details>

📖 Learn this topic: [CCAR-F Explicit Review Criteria: Cutting False Positives with Report, Skip and Severity Rules (Task 4.1)](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-prompt-explicit-criteria-false-positives/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 16

*Prompt Engineering & Structured Output*

**Your CI pipeline runs Claude Code to review every pull request. The prompt contains a detailed paragraph describing how a finding should be written, yet reviewers say the findings change shape from run to run: some arrive as prose, some as bullets, and some leave out the file. What change would most effectively make the findings consistent?** Choose one.

- **a.** Expand the formatting paragraph with a fuller description of each part a finding needs
- **b.** Tell Claude to keep a uniform style across findings and to check each one before posting
- **c.** Move the formatting paragraph to the end of the prompt so it is the last thing Claude reads
- **d.** Add two or three complete example findings to the prompt, each laid out exactly as wanted

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The prompt already has detailed instructions and they are not producing consistent output. More of the same description is the approach that is failing.
- **b** ❌ A general request for uniformity gives Claude no concrete target to match, so each run can still settle on a different layout.
- **c** ❌ Placement may change emphasis slightly, but the paragraph still describes the format rather than showing it, so the variation in shape remains.
- **d** ✅ Correct. When detailed instructions still give inconsistent output, a few examples of the exact format are the most effective way to make the shape repeat.

**The concept.** Few-shot examples are the strongest lever for consistent format when instructions alone are not enough.

**Why this is correct.** A description of a format leaves room for interpretation; an example of the format does not. The guide names few-shot examples as the most effective technique when detailed instructions produce inconsistent, hard-to-act-on output. Longer descriptions, moving the paragraph, or asking for uniformity all keep describing rather than showing.

**How to reason it out**

1. Notice that detailed instructions already exist and are not working.
2. Ask what gives Claude a concrete pattern to copy.
3. Choose a small set of complete example findings in the wanted layout.

> **Exam tip:** If instructions are detailed and output still varies, show the format with examples.

</details>

📖 Learn this topic: [CCAR-F Few-Shot Prompting: Examples for Consistent Format, Judgement and Extraction](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-few-shot-prompting-examples-output-consistency/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 17

*Prompt Engineering & Structured Output*

**Your structured data extraction system asks Claude, in the system prompt, to reply only with JSON that matches a supplied schema. About 3% of replies still fail to parse: some have a sentence before the JSON, others an unescaped quote inside a string. Which approach most reliably produces output that matches the schema?** Choose one.

- **a.** Define an extraction tool whose input schema is the target schema, then read the call's input
- **b.** Run each reply through a JSON repair library before the downstream parser receives the result
- **c.** Add one complete example of a valid JSON reply directly after the schema in the system prompt
- **d.** Tell Claude to check that its JSON is valid and complete before it finishes writing each reply

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. Tool use with a JSON schema (with strict tool use enabled) constrains the arguments to the schema, so there is no surrounding prose and no malformed JSON to parse.
- **b** ❌ Repair guesses at what was meant and treats the symptom after the fact. It cannot recover a field placed in prose, and it adds a fragile layer.
- **c** ❌ An example makes the right shape more likely but is still a request in the prompt; nothing stops prose or a broken quote from appearing.
- **d** ❌ A self-check instruction is still probabilistic. The schema is not enforced, so the same small failure rate remains.

**The concept.** Tool use with JSON schemas is the most reliable way to get schema-compliant structured output.

**Why this is correct.** Asking for JSON in the prompt leaves the format to the model's compliance, so a small share of replies carry prose or syntax errors. Defining an extraction tool whose input_schema is the target schema, and reading the tool call's input, moves the structure into the API contract; with strict tool use the input is validated against the schema. Examples, repair libraries and self-check instructions all keep the format probabilistic.

**How to reason it out**

1. Notice the failures are syntax and stray prose, not wrong values.
2. Ask which option moves the schema from a request into the API.
3. Choose the extraction tool and read its input.

> **Exam tip:** Need JSON that always parses? Put the schema in a tool, not in the prompt.

</details>

📖 Learn this topic: [CCAR-F Structured Output: Tool Use, tool_choice and JSON Schema Design for Extraction](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-structured-output-tool-use-json-schemas/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 18

*Context Management & Reliability*

**Your support agent, built on the Claude Agent SDK, replaces older turns with a running summary once a conversation passes 30 turns. In long billing disputes it later offers "a partial refund of around $200" when the customer had disputed $212.40, and forgets that they were promised a call back by Friday. What is the most likely cause?** Choose one.

- **a.** Summarisation condensed the exact figure and the call-back commitment into approximate wording
- **b.** The lookup_order tool returned a rounded amount that the agent then repeated to the customer
- **c.** The model's sampling temperature is high enough to make it vary amounts between replies
- **d.** The conversation outgrew the context window and the API silently dropped the earliest turns

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. Progressive summarisation tends to turn precise figures, dates and customer expectations into approximate phrases, and once the original turns are replaced the exact values are gone.
- **b** ❌ The customer stated the amount in the conversation, and the promised call-back date is not order data at all, so a tool result cannot explain both losses.
- **c** ❌ Sampling variation would not consistently replace a specific figure with an approximate one and drop a commitment; the pattern points at the summary step.
- **d** ❌ The scenario already replaces old turns with a summary to stay within budget. The specifics were lost in that summary, not by the API dropping turns.

**The concept.** Progressive summarisation compresses history, and the details it blurs first are numbers, percentages, dates and what the customer was told to expect.

**Why this is correct.** Each summarisation pass rewrites history in fewer words. Exact amounts become "around $200" and specific commitments become "follow up later". Once the original turns are replaced, nothing in context still holds the precise values, so the agent repeats the vague version. The API does not quietly drop turns, a tool cannot explain a lost promise, and sampling does not systematically round figures.

**How to reason it out**

1. Note that the errors appear only after the summary threshold.
2. Ask which component rewrites earlier turns.
3. Recognise that amounts and promised dates are what summaries blur.
4. Rule out causes that cannot explain both the amount and the promise.

> **Exam tip:** Summaries blur numbers, dates and promises; keep those facts somewhere summarisation cannot touch.

</details>

📖 Learn this topic: [CCAR-F Context Management: Preserving Critical Facts Across Long Claude Conversations](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-long-conversation-context-management/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 19

*Context Management & Reliability*

**In your multi-agent research system, the coordinator compresses its own history into a rolling summary after each subagent returns. The logged output of the document analysis subagent says costs "fell 18% between 2023 and 2025", yet the final report says costs "fell sharply in recent years". Synthesis worked from the coordinator's context. What is the most likely cause?** Choose one.

- **a.** The report subagent's max_tokens limit cut the detailed version of the sentence short
- **b.** Condensing the coordinator's history turned the exact figure and period into general wording
- **c.** The document analysis subagent paraphrased the source rather than quoting its exact figure
- **d.** The synthesis subagent rounded the figures off while reading the coordinator's history

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A token limit truncates the end of a response; it does not rewrite a precise statistic into a vaguer one in the middle of a report.
- **b** ✅ Correct. The subagent produced the precise figure, so it was lost later, when the coordinator compressed its history before passing findings to synthesis.
- **c** ❌ The logged subagent output contains the exact figure and dates, so the subagent did preserve them.
- **d** ❌ Synthesis can only use what it receives. It received the coordinator's compressed context, where the figure had already become vague.

**The concept.** Compressing findings between agents has the same risk as summarising a conversation: numbers, percentages and dates become vague.

**Why this is correct.** The evidence locates the loss. The subagent's output has the 18% figure and the dates, and synthesis worked from the coordinator's context, which by then held only a rolling summary. That summary is where "fell 18% between 2023 and 2025" became "fell sharply". Blaming the subagent contradicts the log, synthesis cannot restore detail it never received, and a token limit truncates rather than paraphrases.

**How to reason it out**

1. Find the last place the exact figure appears: the subagent's logged output.
2. Trace what synthesis actually received: the coordinator's compressed context.
3. Identify the step between them that rewrites content in fewer words.

> **Exam tip:** Locate the lost detail by tracing it: the step that compresses is usually the step that blurs.

</details>

📖 Learn this topic: [CCAR-F Context Management: Preserving Critical Facts Across Long Claude Conversations](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-long-conversation-context-management/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

## Question 20

*Context Management & Reliability*

**Your customer support agent, built on the Claude Agent SDK, receives this opening message: "I don't want a bot. Put me through to a person, please." The customer has not described the problem yet, and the agent has the get_customer, lookup_order, process_refund and escalate_to_human tools. What should the agent do?** Choose one.

- **a.** Look up the customer's recent orders first so the human agent receives a fuller case record
- **b.** Call escalate_to_human straight away and tell the customer a person will take the case
- **c.** Ask what the problem is so it can check whether the case can be solved without a person
- **d.** Explain that most questions are resolved faster here, then escalate if the customer insists

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Investigating before escalating delays the person the customer asked for. The handoff carries what is already known; the agent should not start an investigation the customer declined.
- **b** ✅ Correct. The customer has explicitly asked for a human. That request is itself an escalation trigger, so the agent honours it immediately rather than trying to handle the case first.
- **c** ❌ This makes the customer argue for the person they already asked for. An explicit request is honoured at once; triage questions belong to the human or the handoff, not a gate before it.
- **d** ❌ Offering to resolve first and escalating on a repeat request is the pattern for a frustrated customer who has not asked for a person. Here the request is explicit, so it is honoured the first time.

**The concept.** An explicit customer request for a human is one of the three real escalation triggers, and it is honoured immediately.

**Why this is correct.** The customer has said plainly that they want a person. The agent does not need to know what the problem is, how simple it would be, or whether it could solve it: the request alone decides the case. Asking for details, looking up orders or pitching the agent's speed all postpone what the customer asked for, and "escalate if they insist" turns an explicit request into one that has to be repeated.

**How to reason it out**

1. Spot that the customer explicitly asked for a human.
2. Recall that an explicit request is an escalation trigger on its own.
3. Reject every option that does work or persuades before escalating.
4. Escalate now and tell the customer what happens next.

> **Exam tip:** Explicit request for a human: escalate now, no investigation first.

</details>

📖 Learn this topic: [CCAR-F Escalation and Ambiguity Resolution: When a Claude Support Agent Should Hand Off to a Human](https://www.savemycert.com/revision/claude-certified-architect-foundations/claude-agent-escalation-and-ambiguity-resolution/?utm_source=github&utm_medium=readme&utm_campaign=ccar-f-study-guide)

---

[← Back to the CCAR-F study guide](README.md)
