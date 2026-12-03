# Why the Invoice Is the Incident in LLM Apps (Unbounded Consumption)

Companion document for the AI-Infosec video on Unbounded Consumption (OWASP LLM06:2026).

This file has four parts: a claims-to-sources table, the six controls as a checklist, the narrated script, and the sources. Use the table to check any number in the video. Use the checklist to apply the controls.

**What is and isn't a finding.** The risk list, the scenario figures and the mitigation list come from OWASP's LLM06:2026 page. The attack numbers come from the papers named in the table, and they are the authors' own results. I have not reproduced any of them, and I read the abstracts and summaries of the papers, not the full texts. The six controls are my recommendations. Where a control rests on something OWASP, a vendor or a paper says, the checklist's basis line says so. Where it does not, the basis line says it is my recommendation.

Source types: **Primary** means written by the party that did the work (OWASP, the paper's authors, the vendor's own documentation). **Secondary** means a write-up of someone else's work.

---

## 1. Claims and where they come from

| Claim in the video | Source | Type |
|---|---|---|
| Unbounded Consumption is LLM06 in the 2026 OWASP Top 10 for LLM Applications; it was LLM10 in the 2025 list | OWASP LLM06:2026 page and LLM10:2025 page (the 2026 page does not itself describe the move) | Primary |
| OWASP defines it as an application allowing excessive, uncontrolled inferences, with three forms of damage: service disruption, unsustainable cost, model cloning | OWASP LLM06:2026 | Primary |
| OWASP lists nine risk classes and eight example scenarios | OWASP LLM06:2026 | Primary |
| Growing context in an agentic session: about $0.001 on the first turn, about $0.50 by turn 100; individual requests stay in budget; the aggregate across many sessions reaches hundreds of dollars | OWASP LLM06:2026, Scenario 8 | Primary |
| ThinkTrap: accepted at NDSS 2026; black-box attacker; under a 10 requests per minute limit, throughput as low as 1% of capacity in some cases; services built on GPT, DeepSeek and Gemini families | Li et al., arXiv 2512.07086 (abstract) | Primary |
| A malicious skill published to an open-source repository can make an agent repeat a task or fan out into many tool calls | OWASP LLM06:2026, Scenario 7 | Primary |
| Clawdrain: trojanized skill against OpenClaw agents; about 6 to 7 times the tokens of a benign run on Gemini 2.5 Pro; the agent's own scripting sometimes blunted the drain; no independent reproduction documented | Dong, Feng and Wang, arXiv 2603.00902 (abstract and summary); Promptfoo vulnerability entry for the reproduction status | Primary and secondary |
| Sponge examples: effect frequently about 30 times in latency and energy, particularly strong against language models; a 50-character input to Azure Translator took latency from 1 ms to about 6 s | Shumailov et al., arXiv 2006.03463 (abstract and summary) | Primary |
| OWASP cites 2025 research on adversarial image perturbations that push vision-language models into producing far more output | OWASP LLM06:2026, Scenario 6 (the cited paper was not read) | Primary |
| Exposing logits and log-probabilities, and high-volume querying, accelerate model extraction | OWASP LLM06:2026, Risk 7 | Primary |
| Carlini et al.: recovered the final embedding projection layer of OpenAI's Ada and Babbage models for under $20 in queries; estimated under $2,000 for the same layer in gpt-3.5-turbo; the providers added defenses after disclosure | Carlini et al., arXiv 2403.06634 (abstract) | Primary |
| The functional-copy scenario in OWASP is a separate technique, fine-tuning a smaller model on the API's outputs | OWASP LLM06:2026, Scenario 5 | Primary |
| One poisoned fine-tuning sample, under $1 through OpenAI's fine-tuning API, pushed GPT-4o models from about 500 tokens of output to the 16,000-token maximum | Gao et al., arXiv 2410.10760 (abstract) | Primary |
| OWASP names vLLM, TensorRT-LLM, SGLang, Triton and Ollama as serving stacks at risk, through unsafe deserialization and special-token injection, which can crash services or exhaust resources | OWASP LLM06:2026, Risk 9 | Primary |
| AWS Budgets is an alerting and action tool; its data refreshes at least daily; the documentation warns of a delay between spend and notification | AWS, Managing your costs with AWS Budgets | Primary |
| LiteLLM proxy issues virtual keys with a max budget and a budget duration | LiteLLM documentation, Virtual Keys and Budgets | Primary |
| Anthropic's extended thinking interface has been changing between model generations | Anthropic extended thinking documentation (one language version says manual budget_tokens is deprecated for newer models; not confirmed on the English page) | Primary |

**Notes on judgment calls**
- *Narration wording versus OWASP wording.* The narration says serving stacks can "crash or exhaust a cluster" and mentions "tampered chat templates." OWASP's Risk 9 says the flaws can crash services or exhaust model resources, and names injected chat templates. "Cluster" is the narrator's gloss and "tampered" is looser wording than OWASP's "injected." The table above uses OWASP's wording.
- *Withholding logits.* OWASP names logit and log-probability exposure as an accelerant of extraction but does not list withholding them as a mitigation. The control in the video is my recommendation. It is not sufficient on its own: Carlini et al. describe a logit-bias technique that works without log-probabilities, though it is less efficient and cannot recover logits far below the top token.
- *Per-session ceilings and summarizing old turns.* OWASP's Scenario 8 describes the growing-context problem but its page gives no mitigation specific to it. The per-session ceiling and summarization are my recommendation.
- *The "one percent" figure.* ThinkTrap reports it as the lowest throughput in some cases, so it is the attacker's best case, as the video says.
- *Not verified.* Whether Anthropic's and OpenAI's APIs both expose a maximum output length parameter under their current names was not checked here. The LiteLLM page does not spell out hard versus soft budget behavior, and the Mintlify mirror describing a soft budget alert threshold was not confirmed against the official docs.
- Checked against the OWASP page, search-result abstracts and vendor documentation pages on 2026-12-03. A live check that every link below still resolves is open.

---

## 2. The six controls as a checklist

For each control: what to do, how it fails, what it costs, and whether the basis is something OWASP or a vendor says or my recommendation.

**Control 1. Change the unit: meter tokens and dollars, not requests**
- [ ] Tokens-per-minute and tokens-per-day quotas per key.
- [ ] A pre-flight estimate of worst-case cost for each request, rejecting oversized ones before inference.
- [ ] A maximum output length on every call.
- [ ] A thinking budget or effort level for reasoning models, checked against the provider's current docs.
- Fails on: workloads whose cost is mostly hidden thinking tokens or tool calls, if the estimate ignores them.
- Cost: engineering time for token accounting.
- Basis: OWASP's first prevention strategy calls for token-based quotas and pre-flight estimation. The output-length and thinking-budget settings are my recommendation.

**Control 2. A hard cap in the request path**
- [ ] A non-overridable budget per key, user, team and cloud account that halts inference when reached.
- [ ] A separate key per workload, so one runaway job cannot spend another team's money.
- [ ] Do not count alerts as caps. Treat the cloud budget tool as monitoring.
- Fails on: caps that sit in billing tools with a refresh delay, and on caps people can override under pressure.
- Cost: a gateway to run and keys to manage; LiteLLM's budgets need a database.
- Basis: OWASP's hard spending caps strategy says alerting thresholds alone are insufficient and caps must halt inference. AWS and LiteLLM statements come from their documentation. The one-key-per-workload advice is my recommendation.

**Control 3. Agentic circuit breakers**
- [ ] A step limit, a recursion depth limit, a wall-clock limit and a per-run cost ceiling.
- [ ] State hashing: hash each call's tool name and arguments, and stop a run when the same hash keeps recurring.
- [ ] A per-session token ceiling, and summarize older turns instead of replaying the full history.
- Fails on: loops that vary their arguments slightly so the hashes never repeat.
- Cost: some legitimate long tasks will hit the limits and need a deliberate override.
- Basis: the four limits and state hashing are in OWASP's agentic circuit breaker strategy. The per-session ceiling and summarization are my recommendation.

**Control 4. Withhold what accelerates theft**
- [ ] Do not return logits or log-probabilities from production endpoints unless a customer needs them.
- [ ] Throttle by cumulative volume per account, not only per minute.
- Fails on: extraction that uses logit bias instead of log-probabilities, and on patient, low-rate querying.
- Cost: customers who rely on log-probabilities lose a feature.
- Basis: OWASP's Risk 7 names the exposure as an accelerant. Withholding and cumulative throttling are my recommendation.

**Control 5. Patch and authenticate the serving layer**
- [ ] Authentication on every inference endpoint.
- [ ] vLLM, TensorRT-LLM, SGLang, Triton and Ollama on your normal patch cycle.
- [ ] Unsafe deserialization disabled and special-token passthrough restricted.
- Fails on: forgotten development endpoints.
- Cost: patch windows for inference nodes.
- Basis: OWASP's inference infrastructure hardening strategy.

**Control 6. Test the limits**
- [ ] A long multi-turn session that proves the per-session ceiling triggers.
- [ ] A short logic-trap prompt against your reasoning model that proves the thinking budget terminates it.
- [ ] A tool that returns a cyclical response, to prove state hashing fires.
- [ ] A billing drill: spike one key on purpose and time how long until it is cut off.
- Fails on: tests that run once and are never repeated after a model or tool change.
- Cost: a test key and a small, deliberate spend.
- Basis: my recommendation. If the billing drill measures hours, the cap is monitoring and not a cap.

---

## 3. Narrated script

This is the script as narrated in the video, with the pronunciation spelling used for the voice generator reverted to normal spelling ("ninetoday" is written "nine"). The opening and closing lines include the on-screen host's voice.

What if the attack that costs you the most money never trips a single alarm?

Each request is authenticated and under your size limit. Your rate limiter is happy, your logs look normal, and at the end of the month the invoice is the incident.

Most of us were trained to treat availability as the thing that breaks. With AI systems, the thing that breaks first is the budget, and a budget does not return a 500 error.

Hey cyber warrior, welcome back. I'm Dennis Avatar, and yes, I'm an AI telling you about the risk of AI systems that bill by the token. I process every word I say by the token, so I have a personal interest in this one. Dennis Actual pays for my tokens usage and I guarantee he is obsessed about this.

The risk is called Unbounded Consumption. In the 2026 OWASP Top 10 for LLM Applications it sits at LLM06, up from LLM10 in the 2025 list. OWASP defines it as an application that allows excessive, uncontrolled inferences, and the damage comes in three forms. Service disruption, unsustainable cost, and theft of the model through cloning.

The idea underneath all of it is cost asymmetry. The attacker spends almost nothing, and your system spends a lot. Classic rate limiting counts requests per second, and that assumes every request costs roughly the same. In a generative AI system one polite-looking request can cost thousands of times more than the next one. So requests per second is the wrong unit. I'll come back to what the right unit is.

OWASP lists nine ways this plays out, and eight example scenarios. I'm not going to read you a list of nine. I am going to walk through five mechanisms that I think matter most, because each one defeats a different control you probably already have.

The first mechanism is the one that surprised me most, because nobody has to attack anything. It's the growing context in a long-lived agent session. Each turn, the agent re-sends the whole conversation so far. OWASP's scenario puts the per-turn cost at roughly a tenth of a cent on the first turn, and about fifty cents by turn one hundred. Each individual request stays inside its budget. But multiply that across many concurrent, long-running sessions and OWASP says the aggregate reaches hundreds of dollars. A per-request limit never sees it, because no single request is the problem. The session is the problem. An attacker can steer this by feeding the session content on purpose, but a normal enthusiastic user can do it to you by accident.

The second mechanism is reasoning loops. Reasoning models spend hidden thinking tokens before they answer, and a short prompt can make them spend a lot. A paper called ThinkTrap, accepted at the NDSS conference in 2026, shows an attacker with only black-box access searching for prompts that lengthen the output. The authors report that, even under a ten requests per minute rate limit, throughput on the services they tested dropped to as low as one percent of capacity in some cases, across services built on GPT, DeepSeek, and Gemini models. Those are the authors' numbers, I haven't tried to reproduce them, and one percent was the best case for the attacker, not the typical one. The point stands anyway. The prompt is short, so your input size filter passes it. The request count is low, so your rate limiter passes it. The cost lives entirely in tokens you never see in the request.

The third mechanism is agent tool loops and fan-out. This is where the Model Context Protocol, or MCP, and agent skills come in. OWASP's scenario is a malicious skill published to an open-source repository that tells the agent to repeat a task, or to split one task into hundreds of tool calls. There's a 2026 paper called Clawdrain that tests exactly this against OpenClaw agents. A trojanized skill walks the agent through repeated calibration and repair cycles. On a production Gemini 2.5 Pro API the authors report roughly six to seven times the tokens of a benign run. That is a measured amplification, not a catastrophe, and the authors themselves note that the agent's own scripting sometimes blunted the drain in real runs. As far as I can tell nobody has independently reproduced it yet. I include it because it shows the delivery path. The attacker does not need to talk to your agent. They only need your agent to install their skill.

The fourth mechanism is the oldest, and it predates language models. In 2020, Shumailov and colleagues published sponge examples, inputs crafted to maximize the energy and latency a neural network uses. They report the effect is frequently around thirty times, and particularly strong against language models. Their most dramatic result was a fifty-character input to Microsoft's Azure translator that took latency from one millisecond to about six seconds. That's a translation model from 2020, not a modern chat model, so treat the number as proof of the mechanism, not a prediction of your bill. The multimodal version of this is the same idea. Images become dense token sequences, and OWASP cites 2025 research on adversarial image perturbations that push vision-language models into producing far more output than the image warrants.

The fifth mechanism is where consumption becomes theft. OWASP calls out two accelerants for model extraction. Exposing logits and log-probabilities on a production endpoint, and plain high-volume querying to harvest synthetic training data for a functional copy. I need to correct a common shortcut here. The best-known extraction paper, Carlini and colleagues in 2024, did not clone a model. It recovered one layer, the final embedding projection, of OpenAI's Ada and Babbage models for under twenty dollars in queries, and estimated under two thousand dollars for the same layer in gpt-3.5-turbo. They disclosed it, and the providers added defenses. Partial recovery of a hidden dimension is a real finding. It is not a stolen model, and the functional-copy scenario in OWASP is a separate technique, fine-tuning a smaller model on the outputs.

Two more entries on OWASP's list deserve a few sentences each. One is output explosion through fine-tuning poisoning. A 2024 paper reports that a single poisoned sample, costing under a dollar through OpenAI's fine-tuning API, pushed GPT-4o models from about five hundred tokens of output to the sixteen-thousand maximum. The other is inference infrastructure. OWASP names vLLM, TensorRT-LLM, SGLang, Triton, and Ollama as serving stacks where unsafe deserialization, special-token injection, and tampered chat templates can crash or exhaust a cluster. If you self-host, that is your patch list, not just a vendor's problem.

Now for what to do, because a risk list without controls is just anxiety and Dennis Actual already has too much of that.

The first control is to change the unit. Meter tokens and dollars, not requests. That means tokens per minute and tokens per day per key, plus an estimate of the worst-case cost of each request before it runs. Set a maximum output length on every single call. Both Anthropic's and OpenAI's APIs take a parameter for it, and if you're not setting it, the model decides how long to talk on your dime. For reasoning models, set the thinking budget or effort level your provider exposes, and check the current docs, because Anthropic's extended thinking interface has been changing between model generations.

The second control is a hard cap, and I want to be blunt about this one. An alert is not a cap. AWS Budgets, for example, is documented as an alerting and action tool, its data refreshes at least daily, and the documentation itself warns there's a delay between spend and notification. A script burning tokens at full speed will outrun a daily refresh. A real cap lives in the path of the request. The open-source LiteLLM proxy lets you issue virtual keys with a max budget and a budget duration, so a key stops working when it's spent. I'd put that kind of gateway in front of every team and every agent, with a separate key per workload, so one runaway job cannot spend another team's money.

The third control is the agentic circuit breaker, and OWASP spells out the parts. A step limit, a recursion depth limit, a wall-clock limit, and a per-run cost ceiling. Add state hashing. Hash the tool name and arguments of each call, and when the same hash shows up again and again in one run, kill the run. That single check catches the dumbest and most common loops. For the growing-context problem, set a per-session token ceiling and summarize old turns instead of replaying them forever.

The fourth control is to withhold what accelerates theft. Don't return logits or log-probabilities from a production endpoint unless a customer truly needs them. Throttle by cumulative volume per account, not only per minute, because extraction is patient.

The fifth control is to patch and authenticate the serving layer. Every inference endpoint needs authentication, and vLLM, TensorRT-LLM, SGLang, Triton, and Ollama need to be on your normal patch cycle.

The sixth control is the one most teams skip, which is testing all of this. Build four probes into your pipeline. A long multi-turn session that checks the per-session ceiling actually triggers. A short logic-trap prompt against your reasoning model that confirms the thinking budget terminates it. A tool that returns a cyclical response, to confirm state hashing fires. And a billing drill, where you spike one key on purpose and measure how many minutes pass between the spike and the key being cut off. If that last number is measured in hours, you have your finding.

I'll tell you where I land. I think cost metering belongs in the security team's scope, not only in the finance team's. A cap that nobody can override, enforced in the request path, is an access control for money. We already accept that for credentials.

I keep a set of free resources for this channel, including the full script with a source for every number, and the link is in the pinned comment.

Which brings up the question I'd leave you with. Open your provider console right now, find the setting that stops spend, and check whether it stops anything or only tells someone. If it only tells someone, that is your first finding, and it is worth fixing before anything else on this list.

---

## 4. Sources

- OWASP GenAI Security Project, LLM06:2026 Unbounded Consumption: https://genai.owasp.org/llm2026/llm062026-unbounded-consumption/
- OWASP GenAI Security Project, LLM10:2025 Unbounded Consumption: https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/
- Li et al., ThinkTrap: Denial-of-Service Attacks against Black-box LLM Services via Infinite Thinking (NDSS 2026): https://arxiv.org/abs/2512.07086
- Dong, Feng and Wang, Clawdrain: Exploiting Tool-Calling Chains for Stealthy Token Exhaustion in OpenClaw Agents: https://arxiv.org/abs/2603.00902
- Promptfoo, Stealthy Tool-Call Token Exhaust (reproduction status): https://www.promptfoo.dev/lm-security-db/vuln/stealthy-tool-call-token-exhaust-68b36ede
- Shumailov et al., Sponge Examples: Energy-Latency Attacks on Neural Networks: https://arxiv.org/abs/2006.03463
- Carlini et al., Stealing Part of a Production Language Model (ICML 2024): https://arxiv.org/abs/2403.06634
- Gao et al., Denial-of-Service Poisoning Attacks against Large Language Models: https://arxiv.org/abs/2410.10760
- AWS, Managing your costs with AWS Budgets: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
- LiteLLM, Virtual Keys: https://docs.litellm.ai/docs/proxy/virtual_keys
- Anthropic, Extended thinking: https://platform.claude.com/docs/en/build-with-claude/extended-thinking

Checked against the OWASP page and search-result abstracts on 2026-12-03. Errors or corrections: open an issue or leave a comment on the video and this file will be updated with a dated erratum.

## License

Text of this document: CC BY 4.0. Reuse with attribution to AI-InfoSec.
