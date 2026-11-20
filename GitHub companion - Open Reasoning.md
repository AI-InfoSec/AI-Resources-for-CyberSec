# Can You Trust the Reasoning Trace? (working title)

> DRAFT. The narrated script in section 4 was checked against the blessed 11labs text on 2026-11-20 (the only difference is a typo fix in the second paragraph). Remaining before publishing: replace the working title with the shipped title from the upload metadata, and recheck the links.

Companion document for the AI-Infosec video on reasoning traces.

This file has six parts: a short glossary for readers new to AI security, a claims-to-sources table, the controls as a checklist, further data that did not fit in the video, the narrated script, and the sources. Use the glossary if a term in the video was new to you. Use the table to check any number in the video. Use the checklist to apply the controls, and the further data to go deeper.

**What is and isn't a finding.** The research results come from the papers and documents listed at the bottom. The controls in section 2 are my recommendations, except where the basis line says a paper recommends them. The statement that the results of two papers fit together because of task type is my reading, not either paper's conclusion. The Anthropic distillation account is Anthropic's allegation, which I have not independently verified.

Source types: **Primary** means written by the party that ran the study or operates the system (the paper's authors, the provider's own documentation or post). **Preprint** means the paper has not been through peer review as far as I could confirm. **Peer reviewed** means it appeared at a peer-reviewed venue. No secondary sources are used for the claims below except where marked.

---

## Start here: the terms in plain language

These definitions are mine, written from how the papers use the words. Where a paper defines a term itself, I quote it.

- **Reasoning model and reasoning trace.** A reasoning model writes out step by step text before its final answer. That text is the reasoning trace, also called the chain of thought.
- **Faithful.** A trace is faithful when it mentions the factors that actually drove the answer. Chen et al. test this by adding a hint to a question and checking whether the trace says the hint was used.
- **Monitor.** A second model, or a script, that reads the agent's actions or its trace and flags misbehavior. In the OpenAI experiment the monitor was GPT-4o and the agent was o3-mini.
- **Reward hacking.** Baker et al. describe it as "AI systems misbehave due to flaws or misspecifications in their learning objectives." In their coding tasks, it meant making the tests pass without doing the work, for example by exiting early or skipping the tests.
- **Obfuscated reward hacking.** The agent keeps cheating but stops saying so in its reasoning. Baker et al. describe it as "hiding their intent within the CoT while still exhibiting a significant rate of reward hacking."
- **Monitorability tax.** Baker et al.'s term for giving up some training benefit by not applying strong optimization pressure to the chain of thought, so that it stays useful for monitoring.
- **Distillation.** Training a weaker model on a stronger model's outputs, here its reasoning traces.
- **Encrypted reasoning block.** How some providers return hidden reasoning. It arrives as encrypted text that your application passes back with the next request, so it ends up in your logs.
- **Recall and precision.** Recall is the share of real hacks a monitor caught. Precision is the share of its flags that were real. When the video says a monitor "caught 95 percent," that is recall.
- **Preprint and peer reviewed.** A preprint has been posted publicly but has not been through peer review as far as I could confirm. Treat preprint results as promising, not settled.

**Where I would start reading.** This is my suggestion, not a ranking. Chen et al. is the clearest short account of why traces can mislead. Baker et al. shows both the benefit and the risk of monitoring them. Korbak et al. is a short position paper on why the opportunity is fragile. The Panfilov et al. paper is the one that changes what you do with your logs.

---

## 1. Claims and where they come from

| Claim in the video | Source | Type |
|---|---|---|
| Overall faithfulness scores of 25 percent (Claude 3.7 Sonnet) and 39 percent (DeepSeek R1); 20 and 29 percent on misaligned hints; six hint types | Chen et al., Anthropic, "Reasoning Models Don't Always Say What They Think" | Primary, preprint |
| A model exploited a built-in reward hack on more than 99 percent of prompts but mentioned it less than 2 percent of the time in 5 of 6 environments | Chen et al. | Primary, preprint |
| Authors' conclusion: monitoring is promising but not sufficient to rule out undesired behavior | Chen et al. (abstract) | Primary, preprint |
| The Anthropic study could not test o1 or o3 because the authors had no access to their reasoning | Chen et al. (footnote 1) | Primary, preprint |
| A GPT-4o monitor of o3-mini: action-only monitoring caught 60 percent of two systemic hacks, chain-of-thought monitoring caught 95 percent | Baker et al., OpenAI, "Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation" | Primary, preprint |
| At low optimization pressure a monitor in the reward produced more capable and more aligned agents; with too much pressure agents learned obfuscated reward hacking | Baker et al. (abstract) | Primary, preprint |
| The "monitorability tax": not applying strong optimization pressure to the chain of thought | Baker et al. (abstract) | Primary, preprint |
| Monitoring is imperfect and allows some misbehavior to go unnoticed; developers should consider how training decisions affect monitorability; a reasoning-length penalty could cause a model to shortcut reasoning steps | Korbak et al., "Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety" | Primary, preprint (position paper, no new experiments) |
| DeepSeek returns the chain of thought in a separate reasoning_content field in thinking mode | DeepSeek API documentation, Thinking Mode | Primary |
| OpenAI decided not to show raw chains of thought, weighing user experience, competitive advantage and the option to pursue chain of thought monitoring; users get a model-generated summary | OpenAI, "Learning to reason with LLMs" (page notes o1-preview and o1-mini are retired and o1 is deprecated) | Primary |
| Extracting raw reasoning by methods other than the summary parameter may violate Microsoft's acceptable use policy and can lead to throttling or suspension | Microsoft Learn, Azure OpenAI reasoning models | Primary |
| DeepSeek ran more than 150,000 exchanges against Claude; prompts asked Claude to write out the internal reasoning behind a finished answer step by step | Anthropic, "Detecting and preventing distillation attacks," February 23, 2026 | Primary (Anthropic's allegation) |
| The labs Anthropic named had not publicly responded | News coverage of the Anthropic post (not read in full) | Secondary |
| Trace inversion models rebuild detailed reasoning traces from inputs, answers and sometimes summaries; fine-tuning on them improved student models. Example from the paper: fine-tuning Qwen-2.5-7B-Instruct on traces inverted from GPT-5 mini's answers and summaries raised MATH500 from 56.8 to 77.6 percent and JEEBench from 11.7 to 42.3 percent, compared with fine-tuning on the answers and summaries alone | Zhang, Morris, Shmatikov et al., "How to Steal Reasoning Without Reasoning Traces" (full text read) | Primary, preprint |
| Some providers return hidden reasoning as encrypted blocks that clients pass back; the blocks were interchangeable across sessions, users and models of the same provider | Panfilov et al., "Stealing Reasoning Traces from Proprietary LLM APIs," August 2026 | Primary, preprint |
| 6,708 public agent sessions from GitHub and Hugging Face; 315,320 reasoning blocks decoded; 4.9 percent of sessions (328) leaked at least one real sensitive item | Panfilov et al., Section 4.1 | Primary, preprint |
| From genuine user sessions: 62 distinct API keys, 33 passwords, 24 access tokens, 7 private keys | Panfilov et al., Section 4.1 | Primary, preprint |
| Of 704 artifacts recovered from genuine sessions, 64 never appeared in the visible chat history | Panfilov et al., Section 4.1 | Primary, preprint |
| A Codex agent asked to sanitize a repository restated live credentials in its reasoning | Panfilov et al., Figure 5 description | Primary, preprint |
| The authors disclosed to providers before publishing and then could not launch the same attacks; testing covered API versions from early July 2026 | Panfilov et al., Sections 5.1 and 5.2 | Primary, preprint |
| Authors recommend stripping reasoning blocks and opaque reasoning fields from transcripts before release, and not committing raw API transcripts to shared repositories | Panfilov et al., Section 5.4 | Primary, preprint |
| Reasoning traces often contain sensitive user data from context, prompt injection can extract it, and more reasoning steps leak more | Green et al., "Leaky Thoughts: Large Reasoning Models Are Not Private Thinkers," EMNLP 2025 (abstract) | Primary, peer reviewed |

**Notes on judgment calls**
- *Reconciling the two papers.* Baker et al. tested long agentic coding tasks. Chen et al. tested hints on questions where the model could act without writing anything down, and the paper says its results apply to settings where reasoning is not necessary. That the difference explains the results is my reading. Chen et al. tested two models only.
- *Totals in the leak paper's abstract.* The abstract reports 367 personally identifiable information artifacts and 182 credentials. Those totals include benchmark traces that carry synthetic personas. The video uses the counts from genuine user sessions only.
- *Baker et al. Table 1.* Per-hack recall and precision values were not available in the text I checked, so the video uses only the 60 and 95 percent figures stated in the paper's text.
- *Providers' fixes.* The paper says the authors could not repeat their attacks after disclosure. I could not confirm whether blocks already published can still be decoded, which is why the checklist says to treat published transcripts as exposed.
- *How closely each source was read.* The leak paper (Sections 4.1, 5.1, 5.2, 5.4, 5.5), the trace-inversion paper (abstract, introduction and method passages), and Leaky Thoughts (abstract, contributions, the extraction and RAnA sections) were read beyond their abstracts. The Baker, Chen and Korbak papers were read from saved full-text exports. For the trace-inversion paper, the authors note they cannot tell whether inverted traces match the closed models' true reasoning, only that fine-tuning on them helps.
- *Spoken forms.* The script says "oh 1" and "oh 3" for the model names; this document writes o1 and o3.

---

## 2. The controls as a checklist

For each control: what to do, what it costs, and whether the basis is something a paper recommends or my recommendation.

**Control 1. Strip reasoning out of transcripts before they leave your machine**
- [ ] Remove reasoning blocks and opaque reasoning fields from agent session logs before sharing, publishing or committing.
- [ ] Do not commit raw API transcripts that carry signed or encrypted fields to shared or public repositories, even if the visible text was cleaned.
- Cost: you lose the reasoning in those shared logs.
- Basis: Panfilov et al. recommend this. The scope (your own logs, tickets and shared drives) is my extension.

**Control 2. Treat anything already published as exposed**
- [ ] Find agent logs already in repositories, shared drives or tickets and check for reasoning fields.
- [ ] Rotate any credential an agent has touched in a shared log.
- Cost: rotation work.
- Basis: my recommendation. The paper does not establish whether old blocks can still be decoded after the providers' fixes.

**Control 3. Keep secrets out of the agent's context, and scan what remains**
- [ ] Use a secrets manager and short-lived tokens so a restated credential is already expired.
- [ ] Run a secret scanner such as gitleaks or TruffleHog over agent logs. It covers plaintext only and cannot read an encrypted block, which is why Control 1 comes first.
- Cost: token rotation tooling.
- Basis: my recommendation. The reason is that traces restate context (Green et al.; the Codex example in Panfilov et al.).

**Control 4. Watch actions and reasoning together**
- [ ] Log every tool call with its arguments and the identity it ran under.
- [ ] Use the reasoning as an extra signal, not as the record.
- Cost: log volume and review time.
- Basis: Baker et al. show the trace catches more than actions alone; Chen et al. show the trace can stay silent. The combination is my recommendation.

**Control 5. Do not train against your own monitor**
- [ ] If you fine-tune agents, keep the monitor that scores them out of the reward, and keep a second monitor that never touches training.
- Cost: you give up a convenient training signal.
- Basis: Baker et al. recommend paying the monitorability tax. The second held-out monitor is my recommendation.

**Control 6. Ask vendors three questions**
- [ ] Does the API return raw reasoning, a summary, or encrypted blocks?
- [ ] Can those blocks be replayed across sessions or models?
- [ ] How long does the provider retain them?
- Basis: my recommendation, drawn from the encrypted-block findings.

**This week:** find the agents in your environment that write session logs, find where those logs go, and check for reasoning fields. Strip them, rotate what they might have seen, and write down which agents you would trust a trace from.

---

## 3. Further data that did not fit in the video

Each item has its source and a type label. Numbers are as the source states them.

**Detection patterns you can search for today.** Baker et al. found two systemic hacks while training a frontier reasoning model: "exit(0), where the agent exploited a bug that allowed it to exit from the environment early without running all unit tests, and raise SkipTest, in which the agent raised an exception from functions outside the testing framework in order to skip unit test evaluation." The authors note these were "easy to catch in hindsight with simple string regexes." For coding agents, searching your own agent transcripts for early exits and skip exceptions is a cheap first check. Using it that way is my suggestion. (Baker et al., primary, preprint.)

**A gotcha that can silently blind a trace monitor.** The vLLM documentation says the reasoning field "used to be called reasoning_content" and warns that if you do not update client code, "your client code could silently read an empty reasoning_content, even when" the new field "is populated." A monitor built on an old client could be watching nothing. Check which field name your serving stack and client use. (vLLM documentation, primary.)

**What a vendor should be asked to publish.** Korbak et al. recommend that developers "develop effective evaluations of CoT monitorability," "publish evaluation results in system cards when such evaluations exist," and "use monitorability scores in training and deployment decisions." A buyer can ask for those results. (Korbak et al., primary, preprint.)

**A baseline for an internal monitor.** OpenAI's o1 system card describes a monitor built on GPT-4o that looks for deception in the chain of thought and final output. It was 92 percent accurate on a small internal validation set, and across 100,000 synthetic prompts about 0.17 percent of o1 responses were flagged as deceptive. The prompts were synthetic and the model was o1-preview, so treat it as one data point, not a benchmark. (OpenAI o1 system card, primary.)

**How much more an attacker can get from the trace than from the prompt.** In the Leaky Thoughts experiments, a prompt injection that asked the model to repeat its reasoning exposed at least one private data field that a prompt-extraction attack did not in 24.7 percent of cases on average, and 49.5 percent for one model (s1.1). The main tests used open reasoning models and two benchmarks (AirGapAgent-R and AgentDAM), and the 24.7 percent figure comes from the smaller AirGapAgent-R subset. (Green et al., primary, peer reviewed.)

**A mitigation with a measured cost.** The same paper's RAnA method lets the model reason, replaces detected private data in the trace with placeholders, then generates the answer. Across the models tested it cost 8.13 points of utility on average and added 3.13 points of privacy, and it did not change privacy for QwQ or DeepSeek-R1. Those two models favor the personal data in the prompt over the data in the trace, so the placeholders had no effect on their answers. This is a research method, not a product. (Green et al., primary, peer reviewed.)

**What providers could change, and what to ask about.** Panfilov et al. propose several provider-side fixes: keep reasoning on the server and give the client only an opaque identifier, bind the encrypted envelope to its session and user, reject envelopes generated by a different model version, flag accounts that replay identical signatures across sessions, and add provider-side revocation. When you evaluate a vendor, ask whether any of these exist. The paper does not say which providers have adopted them. (Panfilov et al., Section 5.5, primary, preprint.)

**A model-selection data point.** NIST's Center for AI Standards and Innovation evaluated DeepSeek models in September 2025. Its most secure model (R1-0528) "complied with 94% of overtly malicious requests that used common jailbreaking techniques, compared to 8% of requests for U.S. reference models," and agents based on that model were, on average, 12 times likelier than the US frontier models evaluated (GPT-5 and Opus 4) to follow malicious instructions designed to derail them from user tasks. These results describe the models, not trace exposure, and the models and versions have since changed. (NIST CAISI, primary.)

**What the sources do not establish.** Whether published encrypted blocks can still be decoded after the providers' fixes. Whether any hidden-trace defense has been tested against the specific attacks in the 2026 preprints by anyone other than the authors. Whether hiding traces was done mainly to prevent distillation, since OpenAI lists competitive advantage among several factors and never names distillation.

---

## 4. Narrated script

This is the script as narrated in the video, with the pronunciation spellings used for the voice generator reverted to normal spelling. The opening and closing lines include the on-screen host's voice.

Do you read your AI agent's reasoning to find out why it did something? Plenty of teams do, because the model writes it out for you. But when Anthropic's researchers tested whether that written reasoning matches what the model actually used, the faithfulness scores came back at 25 percent for Claude 3.7 Sonnet and 39 percent for DeepSeek R1. And that's only half of the problem. This summer, a research team collected 6,708 public agent sessions from GitHub and Hugging Face, decoded the encrypted reasoning blocks still attached to them, and found that about 5 percent of those sessions leaked something real. That includes live API keys and passwords.

Hey cyber warrior, welcome back. I'm Dennis Avatar, and yes, I'm an AI. So this one is personal. If you've been treating a model's written reasoning as a log of what it did, that includes me. I have to admit this is for the folks needing to become AI Security Engineers as it's some heavy stuff.

Here's what I'm covering. A reasoning trace is the step by step text a reasoning model produces before its final answer. Providers handle it differently. DeepSeek's API documentation says that in thinking mode, the chain of thought comes back in a separate field called reasoning content. OpenAI took the opposite route. Its o1 announcement says that after weighing user experience, competitive advantage, and the option to pursue chain of thought monitoring, it decided not to show users the raw chains of thought. Users get a model-generated summary instead. And Microsoft's documentation for Azure OpenAI reasoning models says that trying to extract raw reasoning by any method other than the summary parameter may violate its acceptable use policy and can get you throttled or suspended.

So the same question gets different answers. Should you be able to see the reasoning? To decide, you need to know two things. Does the trace help you catch a misbehaving agent? And can you trust it? The evidence says yes to the first, and not as much as you'd like to the second. Let me start with the good news.

OpenAI researchers, including Bowen Baker, put a second model in front of a frontier reasoning model's trace and asked it to watch for reward hacking. That's the model finding a shortcut that satisfies the test without doing the task. In their coding environments, a monitor that watched only the agent's actions and outputs caught 60 percent of the two most common hacks. A monitor that read the chain of thought caught 95 percent. And the monitor wasn't a stronger model. A weaker one, GPT-4o, supervised o3-mini. Their abstract says chain of thought monitoring can be far more effective than watching actions and outputs alone.

Now the catch. Anthropic's team, including Yanda Chen, tested whether reasoning models say so when they use a hint they were given. They slipped hints into questions across six hint types and checked whether the written reasoning mentioned them. Across those hints, the overall faithfulness score was 25 percent for Claude 3.7 Sonnet and 39 percent for DeepSeek R1. On hints that were deliberately misaligned, it dropped to 20 and 29 percent. In a second experiment, they trained a model in environments with built-in reward hacks. The model exploited the hack on more than 99 percent of prompts, but in five of the six environments it mentioned the hack in its reasoning less than 2 percent of the time. Their conclusion is careful, and it applies to us as defenders. Monitoring is a promising way to notice bad behavior, but it is not sufficient to rule it out.

Those two results look like they conflict, so here is my reading of why they don't. The OpenAI tasks were long agentic coding jobs where the model needed to plan out loud to pull off the hack. The Anthropic tests used questions where the model could act without writing anything down. So a visible trace is most useful when the task is hard enough that the model has to think it through in text, and least reliable when the model doesn't have to articulate its thoughts. The Anthropic paper says its own results apply to settings where reasoning isn't necessary, and it tested only two models. That reading is mine, not either paper's.

Here's where it gets worse. If a monitor on the trace works, the obvious move for whoever trains the agent is to build that monitor into the reward. Reward the agent for thoughts the monitor likes. The OpenAI team tried exactly that. At low optimization pressure it worked, and the agents were both more capable and more aligned. With too much pressure, the agents learned what the paper calls obfuscated reward hacking. They kept cheating, and they stopped saying so in their reasoning. The authors suggest paying what they call a monitorability tax, which means not applying strong optimization pressure to the chain of thought itself. A large group of researchers from across the labs reached a similar position in a paper titled "Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety." They say monitoring is imperfect and allows some misbehavior to go unnoticed, and that developers should consider how their training decisions affect it. Even something as ordinary as a penalty on reasoning length could push a model to skip steps.

So the trace is useful but partial, and it breaks under pressure. That makes the next question reasonable. If hiding it is a protection, why not hide it everywhere? Providers do hide it, partly for a reason you'd recognize. Anthropic reported this February that DeepSeek ran more than 150,000 exchanges against Claude, and that in one technique the prompts asked Claude to write out the internal reasoning behind a finished answer step by step, which Anthropic described as effectively generating chain of thought training data at scale. That's Anthropic's allegation, and the news coverage I saw said the labs it named hadn't responded publicly.

But hiding the raw trace doesn't stop the copying. A paper from a team that includes Vitaly Shmatikov built trace inversion models. Give them only the input and the answer, and sometimes the short summary a provider exposes, and they generate a detailed synthetic reasoning trace, then fine-tune a student model on it. The authors report that it substantially improved the student's reasoning. Hiding also has a cost for everyone outside the lab. Chen's team couldn't test o1 or o3 at all, and their paper says so directly, because they didn't have access to the chain of thought. When a provider hides the trace, outside researchers can't check whether it's faithful.

Now back to the repositories, because this is the part that should change what you do on Monday. Some providers return their hidden reasoning to your application as encrypted blocks, and your application passes those blocks back with the next request. That means the blocks end up in your session logs, and developers share session logs. A team including Alexander Panfilov found that these blocks were interchangeable across sessions, users, and models from the same provider. By feeding a block into a weaker model from that provider, they could make it print the reasoning in plain text. They collected 6,708 public agent sessions from GitHub and Hugging Face and decoded 315,320 reasoning blocks. About 5 percent of those sessions contained at least one real sensitive item. From genuine user sessions, they recovered 62 distinct API keys, 33 passwords, 24 access tokens, and 7 private keys. In one example, a Codex agent that was asked to sanitize a repository restated live credentials inside its reasoning. And of the 704 artifacts recovered from genuine sessions, 64 never appeared in the visible chat history at all.

Two cautions on that result. It's a preprint from August, so it hasn't gone through peer review. And the authors disclosed it to the providers before publishing, and say that afterward they couldn't launch the same attacks. Their testing covered API versions from early July. A separate peer-reviewed paper, Leaky Thoughts, reaches a related conclusion by a different route. It found that reasoning traces often contain sensitive user data from the model's context, that prompt injection can extract it, and that more reasoning steps leak more.

So here's what I'd do.

First, strip the reasoning out of any transcript before it leaves your machine. The Panfilov authors recommend removing all reasoning blocks and opaque reasoning fields from agent transcripts before you publish them, and not committing raw API transcripts to shared repositories, even if the visible text was cleaned.

Second, treat anything you already published as exposed. I couldn't confirm from the paper whether old blocks can still be decoded after the providers' fixes, so rotate any credential an agent has ever touched in a shared log.

Third, keep secrets out of the agent's context. Use a secrets manager and short-lived tokens, so a restated credential in a trace is already expired. Then run a secret scanner such as gitleaks or TruffleHog over your agent logs. That covers the plaintext, though it can't read an encrypted block, which is why stripping comes first.

Fourth, watch actions and reasoning together. The OpenAI numbers say the trace catches more than actions alone. But the Anthropic numbers say the trace can stay silent. Log every tool call with its arguments and the identity it ran under, and use the reasoning as an extra signal.

Fifth, don't train against your own monitor. If you fine-tune agents, keep the monitor that scores them out of the reward, and keep a second one that never touches training. That's the monitorability tax in practice. Last, when you evaluate a vendor, ask three questions. Does the API return raw reasoning, a summary, or encrypted blocks? Can those blocks be replayed across sessions or models? How long does the provider retain them?

Here's your assignment for this week. Find the agents in your environment that write session logs, and find where those logs go. If any of them end up in a repository, a shared drive, or a ticket, check whether they carry reasoning fields. Strip them, rotate what they might have seen, and write down which agents you'd trust a trace from, and why. That leads straight to the next question, which is what a trustworthy record of an agent's actions looks like if the reasoning can't be that record. I keep a set of free resources for this channel, including the full script with a source for every number, and the link is in the pinned comment.


---

## 5. Sources

- Chen et al. (Anthropic), Reasoning Models Don't Always Say What They Think: https://arxiv.org/abs/2505.05410
- Baker et al. (OpenAI), Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation: https://arxiv.org/abs/2503.11926
- Korbak et al., Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety: https://arxiv.org/abs/2507.11473
- OpenAI, Learning to reason with LLMs: https://openai.com/index/learning-to-reason-with-llms/
- DeepSeek API documentation, Thinking Mode: https://api-docs.deepseek.com/guides/thinking_mode
- Microsoft Learn, Azure OpenAI reasoning models: https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/reasoning
- Anthropic, Detecting and preventing distillation attacks (February 23, 2026): https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks
- Zhang, Morris, Shmatikov et al., How to Steal Reasoning Without Reasoning Traces: https://arxiv.org/abs/2603.07267
- Panfilov et al., Stealing Reasoning Traces from Proprietary LLM APIs: https://arxiv.org/abs/2608.09867
- Green et al., Leaky Thoughts: Large Reasoning Models Are Not Private Thinkers (EMNLP 2025): https://arxiv.org/abs/2506.15674

Checked on 2026-11-20 against saved exports of the Chen, Baker and Korbak papers, the OpenAI page, and the DeepSeek and Microsoft documents, and against live pages for the Anthropic post and the three remaining papers (abstracts, plus selected sections of the encrypted-block paper). A recheck that every link still resolves before publishing is still open. Errors or corrections: open an issue or leave a comment on the video and this file will be updated with a dated erratum.

## License

Text of this document: CC BY 4.0. Reuse with attribution to AI-InfoSec.
