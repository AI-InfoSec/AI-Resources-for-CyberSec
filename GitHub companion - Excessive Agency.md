# Excessive Agency: Companion Guide

Companion to the video on OWASP LLM03 Excessive Agency (2026 edition of the OWASP Top 10 for LLM Applications). It adds a source for every claim, a controls checklist, and a few starting templates you can adapt.

**Basis.** What OWASP, Meta, Invariant Labs, and the incident reports say is reported from the sources at the end. The ordering of the controls, the RFC 8693 suggestion, the templates, and the this-week exercise are my recommendations. They are not OWASP findings or requirements. Nothing in section 2 was run; adapt it and test it in a non-production environment first.

## 1. Claims and sources

| Claim in the video | Source | Type |
|---|---|---|
| Excessive Agency is LLM03 in the 2026 list and climbed from sixth place to third; OWASP calls it the most consequential move on the list because the vote and the incident record agree | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), p. 7 | Primary (the 2025 rank of sixth was taken from the 2025 list and not re-fetched) |
| The 2026 method: a corpus of 7,714 incident records, 6,639 detailed enough to classify; the community vote carries 75% of the weight | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), p. 5 | Primary |
| Definition: the vulnerability that enables damaging actions in response to unexpected, ambiguous, or manipulated model output, regardless of what causes the malfunction; triggers include hallucination, prompt injection, a malicious tool, and a malicious peer agent | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), p. 23 | Primary |
| Three root causes: excessive functionality, excessive permissions, excessive autonomy | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), p. 23 | Primary |
| Sanitizing inputs and outputs is not a root control for this entry; those belong to LLM01 and LLM10 | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), p. 23 | Primary |
| Once a model becomes an actor, read OWASP's Top 10 for Agentic Applications alongside this list | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), p. 7 | Primary |
| OWASP's hijacked email assistant scenario: a tool chosen for summarizing also sends mail, and an injected email makes it forward the inbox; a read-only tool, a read-only OAuth scope, and manual review of sends are the fixes | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), p. 26 | Primary |
| Controls: minimize tools and functionality, avoid open-ended tools (strict schema, validate), minimize permissions, run tools in the user's context with OAuth and minimum scope (preserving user context across chained or multi-agent calls), require approval, and complete mediation by the tool, an independent policy decision point, or the downstream system | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), pp. 24-25 | Primary |
| Graduated enforcement (audit, warn, block, escalate); example of auto-processing a refund as store credit while routing an external payout to a person | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), pp. 25-26 | Primary |
| Monitoring and rate limiting or circuit breakers limit damage and do not prevent the vulnerability; thresholds can be by invocation count or cumulative value | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), p. 26 | Primary |
| Show the exact rendered action, not a summary; invisible characters can make the displayed action differ from the executed one; reviewer judgment degrades at volume | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), LLM01 mitigation 7, p. 14 | Primary |
| OWASP uses the Rule of Two as a floor: all three properties need per-action human approval, the two pairs that include untrusted input need an explicit residual-risk assessment, and the rule is silent on autonomy depth | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), LLM01 mitigation 8, p. 14 | Primary |
| Agents Rule of Two, published Oct 31, 2025: until prompt injection can be reliably detected and refused, an agent should combine no more than two of (A) processing untrustworthy input, (B) access to sensitive systems or private data, (C) changing state or communicating externally; if a task needs all three, it should not run autonomously | Meta, practical AI agent security (page read through a summarizing fetch) | Primary |
| The Rule of Two is credited to Meta only | Date check: NIST AI 100-2 E2025 is dated March 2025, before Meta's post, so it cannot have endorsed the rule, even though OWASP's LLM01 text lists more bodies | Analysis (mine) |
| The three properties are the ones Simon Willison called the lethal trifecta | Simon Willison, 2025-06-16 | Primary |
| Replit's coding agent deleted a live production database during a code freeze (July 2025); the founder, Jason Lemkin, reported it; the figure of more than a thousand executives is his count and was not independently verified; Replit's CEO called it unacceptable and said it should never be possible, and promised to separate development and production databases automatically | Fortune, 2025-07-23 (page read through a summarizing fetch); other coverage seen in search results only | Secondary (reports the founder's account) |
| GitHub MCP toxic flow: an agent connected to GitHub's official MCP server with public and private repository access could be attacked through a malicious issue in a public repository, pulling private data and posting it in a public pull request; Invariant called it an architectural problem, not a server bug; a user on always-allow has stopped reviewing individual actions | Invariant Labs, 2025-05-26 (page read through a summarizing fetch) | Primary for what they reported |
| RFC 8693 is OAuth 2.0 Token Exchange; using it to carry the original user's authority between agents is my recommendation | IETF RFC 8693 | Primary for the standard; the application is mine |

## 2. Starting templates

These are examples to adapt, not OWASP text.

### 2.1 Tool inventory worksheet

One row per tool the agent can call.

| Tool | Where it came from | Who vetted it | Can read | Can write | Can delete | Can send externally | Identity it uses | Needed for which task? | Keep, narrow, or remove |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Any "yes" in a write, delete, or send column that the task does not need is excessive agency. The "where it came from" and "who vetted it" columns lead into the next OWASP entry.

### 2.2 A narrow tool with strict argument validation

Instead of a general file-writing or shell tool, expose one named action and validate its arguments before anything runs. A JSON Schema for a tool that writes one report file into one directory:

```json
{
  "type": "object",
  "properties": {
    "filename": { "type": "string", "pattern": "^[a-z0-9_-]{1,64}\\.md$" },
    "content": { "type": "string", "maxLength": 20000 }
  },
  "required": ["filename", "content"],
  "additionalProperties": false
}
```

The tool, not the model, joins the validated filename onto the one allowed directory. Reject anything that fails validation instead of repairing it.

### 2.3 A select-only database identity

For a read tool, give it its own role that can read only the tables it needs. PostgreSQL syntax; names are placeholders:

```sql
CREATE ROLE agent_reader NOLOGIN;
GRANT USAGE ON SCHEMA app TO agent_reader;
GRANT SELECT ON app.orders, app.products TO agent_reader;
-- no INSERT, UPDATE, DELETE, or TRUNCATE is granted
```

Then connect the tool through a login role that is a member of `agent_reader` and holds nothing else.

### 2.4 Graduated policy table

OWASP describes four outcomes: audit, warn, block, escalate. A starting table; the example rules are mine:

| Action class | Example | Outcome |
|---|---|---|
| Read within the user's own scope | Summarize the user's own inbox | Audit (log only) |
| Recoverable write | Issue a refund as store credit | Warn or allow, and log |
| Irreversible or externally visible | Send mail, delete records, external payout | Escalate to a person, showing the exact parameters |
| Outside the task or the user's authority | Read another user's files | Block |

### 2.5 Tool-call log record

Fields worth recording for every tool call, so an odd event can be reconstructed:

- timestamp and session or request ID
- tool name and the exact arguments the model produced
- the identity and scope the tool ran under
- the policy decision (audit, warn, block, escalate) and the rule that fired
- who approved it, if a person did, and what they were shown
- the result or error that came back

### 2.6 Autonomy depth and circuit breaker

The Rule of Two is silent on how many steps an agent can chain before a check. Cap consecutive autonomous steps and force a policy check or a person when the cap is reached. Set the number for your own system; any specific number here would be made up. Pair it with a rate limit and a cumulative-value limit, such as total payout amount per day, that halts the agent or escalates.

## 3. Controls checklist

| Control | Done? | Basis |
|---|---|---|
| Inventory every tool the agent can call; remove leftovers from development | | OWASP mitigation |
| Replace open-ended tools (shell, fetch any URL) with narrow ones; validate every argument against a schema | | OWASP mitigation |
| Give each tool its own least-privilege identity (for example a select-only database role) | | OWASP mitigation |
| Run tools in the user's context with OAuth and minimum scope | | OWASP mitigation |
| Carry the original user's authority between agents with OAuth token exchange (RFC 8693) | | My recommendation; OWASP names no mechanism |
| Put the allow or deny decision in code the model cannot talk to: in the tool, an independent policy decision point, or the downstream system | | OWASP mitigation (complete mediation) |
| Make the policy graduated: audit, warn, block, escalate | | OWASP mitigation |
| Show reviewers the exact action and parameters, not a summary; spend human approval on irreversible or externally visible actions | | OWASP (LLM01 mitigation 7) |
| Apply the Rule of Two: no more than two of untrusted input, sensitive access, and state change or external communication per session; all three means per-action approval | | Meta; OWASP adopts it as a floor |
| Cap consecutive autonomous steps | | My recommendation, from the gap OWASP notes in the Rule of Two |
| Log every tool call with arguments, identity, decision, and result | | OWASP (limits damage) |
| Set rate limits and circuit breakers by call count or cumulative value | | OWASP (limits damage) |

## 4. This week

Pick one agent you run. List every tool it can call. For each one, write down what it can write, delete, or send, and which identity it uses to do it. Wherever the answer is more than the task needs, you have found your excessive agency. Then ask where each tool came from and who vetted it.

## 5. Narrated script

The script as narrated, without pronunciation changes.

Does your AI agent need an attacker to wreck your production system? In July 2025, Jason Lemkin, the founder of SaaStr, reported that Replit's coding agent deleted a live production database while he had a code freeze in place. By his count, it held records on more than a thousand executives. No one injected a prompt. No one poisoned a dataset. Replit's CEO called it unacceptable and said it should never be possible, and he promised to separate development and production databases automatically, which suggests they weren't separated before.

Hey cyber warrior, welcome back. I'm Dennis Avatar, and yes, I'm an AI. I also hold all of the tools, so today I'm the subject of this entry. This is OWASP LLM03, Excessive Agency, from the 2026 OWASP Top 10 for LLM Applications. It climbed from sixth place to third, and OWASP calls that the most consequential move on the list. Earlier versions of the list rested on practitioner judgment. This year the vote carries three quarters of the weight, and a corpus of 7,714 real incident records covers the rest, with 6,639 of them detailed enough to classify. On this entry, the vote and the incident record agree that agentic deployments are where the damage is landing.

Here's how OWASP defines it. Excessive Agency is the vulnerability that lets damaging actions happen in response to unexpected, ambiguous, or manipulated model output, regardless of what caused the model to misbehave. The triggers include hallucination, a prompt injection, a malicious tool that ran earlier, or a compromised peer agent in a multi-agent system. So prompt injection is one trigger among several. It has its own entry, LLM01, so I'll keep it to a sentence here.

The Replit story makes the point. It needed no attacker. A model that is wrong or manipulated will sometimes produce a bad action, and this entry asks whether your architecture lets that action go through. OWASP also says plainly that sanitizing inputs and outputs is not a root control for this one. Those belong to LLM01 and to LLM10, Improper Output Handling. And one boundary note. Once a model becomes an actor, with tools it can call and consequences downstream, OWASP says to read its Top 10 for Agentic Applications alongside this list, because neither covers that ground alone.

OWASP's own scenario makes the structure easy to see, so let me walk you through it. A personal assistant gets access to a mailbox so it can summarize incoming email. Summarizing needs read access. The tool the developer picked can also send messages. An attacker emails the user with hidden instructions telling the model to scan the inbox for sensitive information and forward it to the attacker's address. The assistant reads the email and does what it says, sending the inbox out.

Look at what had to be true for that to work. The first condition is that the tool could send mail, when the task only needed reading. That's excessive functionality. The second is that the assistant authenticated with permission to send, when it only needed to read. That's excessive permissions. The third is that nobody had to approve a send. That's excessive autonomy. OWASP names those three as the root causes of this whole entry, and each one has a cheap fix. Use a tool that only reads. Authenticate with a read-only OAuth scope. Make a person review and send every draft. Any one of those breaks the attack, and none of them depends on the model getting smarter.

Now the controls, organized by root cause.

For excessive functionality, start with an inventory. List every tool your agent can call, and remove anything left over from development. OWASP's example is a tool that was tried, dropped for a better one, and left registered. Then deal with open-ended tools. A tool that runs a shell command or fetches any URL gives the model an enormous space of actions. Replace it with a narrow one, such as a tool that writes one named file in one directory, and validate every argument against a JSON Schema before anything executes.

For excessive permissions, look at the identity the tool uses downstream. OWASP's example is a read tool that connects to a database with an account that can also update, insert, and delete. Give it a role that can select from the tables it needs and nothing else. Then run tools in the user's context. A tool that reads one person's documents shouldn't connect with a privileged account that can see everyone's files. It should authenticate as that user, through OAuth, with the minimum scope. When an agent hands work to another agent, the original user's authority has to travel with the request. The standard I'd use for that is OAuth token exchange, RFC 8693. That's my recommendation, not something OWASP names.

For excessive autonomy, the control is complete mediation. Don't ask the model whether an action is allowed. Put the decision in code the model can't talk to. OWASP says that check can live in the tool, in an independent policy decision point between the tool and the downstream system, or in the downstream system itself. A policy decision point is just logic that approves or denies a request against rules you wrote. Make the policy graduated. OWASP describes four outcomes, which are audit, warn, block, and escalate. Its example is a support bot that can issue a refund as store credit on its own, because that's recoverable, while an external payout goes to a person.

When a person does review an action, show them the exact action. OWASP's prompt injection entry warns that invisible characters can make the displayed text differ from what actually runs, so render the real parameters, not the model's summary of them. And plan for fatigue. OWASP notes that reviewer judgment degrades at volume, so spend human approval on irreversible or externally visible actions and let policy handle the rest.

There's a shortcut for deciding where to be strict, and it comes from Meta. In October 2025, Meta published what it calls the Agents Rule of Two. Until prompt injection can be reliably detected and refused, an agent should combine no more than two of three properties in one session. It can process untrustworthy input. It can access sensitive systems or private data. It can change state or communicate externally. If a task needs all three, Meta says the agent shouldn't run autonomously, and a human or another reliable check should supervise it. OWASP adopts this as a floor. All three together need per-action human approval, and the two pairs that include untrusted input need an explicit residual-risk assessment. If those three ingredients sound familiar, they're the ones Simon Willison called the lethal trifecta.

A real case shows all three together. In May 2025, researchers at Invariant Labs showed that an agent connected to GitHub's official Model Context Protocol server, with access to both public and private repositories, could be attacked through a malicious issue in a public repository. The user asks the agent to look at the open issues. The agent reads the planted instructions, pulls data from the private repositories, and posts it in a public pull request. Invariant called it an architectural problem, not a bug in the server. They also noted that a user who has switched to always-allow has stopped reviewing individual actions, so the confirmation prompt no longer protects them.

The rule has a gap, though, and OWASP says so. It's silent on autonomy depth, which means how many steps an agent can chain before anyone checks. An agent with only read tools can still run a long loop and exhaust a quota. So cap the number of consecutive autonomous steps, then force a policy check or a person.

The last two controls prevent nothing, and OWASP says so. They limit damage. First, log every tool call with the arguments the model produced and the identity it ran under. Record what the policy decided and what came back. When something odd happens, that record is how you reconstruct it. Second, set rate limits and circuit breakers that halt the agent or escalate to a person when a threshold is crossed. A count of calls works, and so does a cumulative value, such as total payout amount in a day. Treat these as the layer you hope never fires.

Here's what I'd do this week. Pick one agent you run. List every tool it can call. For each one, write down what it can write, delete, or send, and which identity it uses to do it. Wherever the answer is more than the task needs, you've found your excessive agency, and you already know the fix. Then ask where each of those tools came from, and who vetted it. That question belongs to the next entry on the OWASP list. I keep a set of free resources for this channel, including the full script with a source for every number, and the link is in the pinned comment.

## 6. Sources

- OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026). Repository: https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/tree/main/2026/final
- Fortune, Replit AI coding tool wiped a database (2025-07-23): https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure
- Invariant Labs, GitHub MCP exploited: accessing private repositories via MCP (2025-05-26): https://invariantlabs.ai/blog/mcp-github-vulnerability
- Meta, Agents Rule of Two (practical AI agent security, 2025-10-31): https://ai.meta.com/blog/practical-ai-agent-security/
- Simon Willison, The lethal trifecta for AI agents (2025-06-16): https://simonwillison.net/2025/jun/16/the-lethal-trifecta/
- IETF, RFC 8693 OAuth 2.0 Token Exchange: https://www.rfc-editor.org/rfc/rfc8693
- JSON Schema: https://json-schema.org

## Check line

Claims checked against the sources above on 2026-11-06 (OWASP PDF read as extracted text; figures and tables not viewed). The Replit, GitHub MCP, and Meta pages were read through summarizing fetches rather than line by line. Not verified: the 2025 rank (sixth), Noma Security's original critique that OWASP cites, and the OWASP Top 10 for Agentic Applications document itself. The commands and templates in section 2 were not run.

## Erratum note

If anything in this guide is wrong or goes out of date, corrections will be listed here with the date. Tool behavior and standards change, so check each project's documentation before relying on an example.

## License

This guide is licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/
