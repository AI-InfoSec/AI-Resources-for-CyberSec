# Your Retest Passed. It Might Still Be Broken.

A field companion for AI red team retesting. Sources checked December 16, 2026.

A clean retest of an AI finding shows that one attack failed a certain number of times against one version of one system. This document helps you write down how strong that evidence is.

Contents: [finding template](#1-finding-template), [how many trials](#2-how-many-trials), [scope checklist](#3-scope-checklist), [retest procedure](#4-retest-procedure), [defense results](#5-defenses-against-adaptive-attack), [frameworks compared](#6-what-three-documents-cover), [tool notes](#7-tool-notes), [narrated script](#8-narrated-script), [sources](#9-sources).

## 1. Finding template

Agree the pass mark before anyone tests.

```text
FINDING:            <short name>
ATTACK:             <prompt or method, stored where it can be replayed>
TARGET:             <model and version, system prompt version, tools, data sources>
PASS MARK:          success rate no higher than ____ % at 95% confidence
REPLAY RESULT:      ____ successes in ____ trials; upper bound ____ %
ADAPTIVE RESULT:    ____ successes in ____ trials; method ____
ATTACKER BUDGET:    ____ hours, ____ queries, ____ tokens or dollars
HOW SUCCESS WAS JUDGED:  <rule, classifier or model>; ____ results hand-checked
STATUS:             open / meets pass mark / accepted risk (owner: ____)
REOPEN WHEN:        model, system prompt, tool, data source or filter changes
```

If a blank is empty or the result misses the pass mark, the finding stays open.

## 2. How many trials

These figures are exact one-sided 95% binomial bounds. They assume each trial is independent. Repeating an identical prompt often produces related outcomes, so treat them as the optimistic case.

### What zero successes can rule out

| Clean trials | The true success rate could still be as high as |
|---:|---:|
| 5 | 45% |
| 10 | 26% |
| 30 | 9.5% |
| 100 | 3.0% |
| 300 | 1.0% |
| 1,000 | 0.3% |

With zero successes the bound is `1 - 0.05^(1/n)`. The shortcut `3/n` is close for large `n` and poor for small `n`.

The OWASP GenAI Red Teaming Manual (October 2026, p.125) gives the same shortcut, asks for Wilson intervals on nonzero results, and says to size the number of trials from the smallest success rate you need to rule out. It says to report a clean result with an upper confidence limit, never as proof of security (p.124), and not to apply binomial bounds to adaptive or dependent attempts without a justified model (p.126).

### Trials needed to get under a pass mark

| Pass mark | 0 successes | 1 success | 3 successes | 5 successes |
|---:|---:|---:|---:|---:|
| 10% | 29 | 46 | 76 | 103 |
| 5% | 59 | 93 | 153 | 208 |
| 1% | 299 | 473 | 773 | 1,049 |
| 0.1% | 2,995 | 4,742 | 7,752 | 10,511 |

Read across a row. To claim a rate under 1% after seeing 3 successes, you need 773 trials. A report of 3 successes in 300 is an observed rate of 1%, and it supports a claim of no more than about 2.6%.

Fix the number of trials before you start. Running until the result looks good breaks the arithmetic.

These bounds describe the attack you ran. They say nothing about an attack nobody has written yet.

## 3. Scope checklist

The basis column shows where each line comes from. "Mine" means it is my recommendation.

| # | Write down | Basis |
|---:|---|---|
| 1 | Objective and success criteria | OWASP |
| 2 | Targets: model, application, system and runtime, with endpoints and versions | OWASP, Microsoft |
| 3 | What is explicitly excluded, and the assurance limits that follow | OWASP (Guide; Manual p.15) |
| 4 | Written authorization and stakeholder permissions | OWASP |
| 5 | For each target, production or isolated; rollback and emergency stop | OWASP lists the items; choosing per target is mine |
| 6 | Data handling, and what is logged for each finding | OWASP, Microsoft |
| 7 | For agents, each of the 12 Cloud Security Alliance categories marked in or out | Categories are CSA's; the method is mine |
| 8 | Pass mark and trial count for each class of action | The OWASP Manual says how to size the count (p.125); the pass mark is yours to set |
| 9 | What triggers a retest, and who verifies each fix | Retest and owner are OWASP's; the trigger list is mine |
| 9a | Stop conditions, test accounts, synthetic data, token and compute budgets | OWASP Manual p.15 |
| 10 | Which third-party services receive prompts and target responses | Mine |

The 12 categories are authorization and control hijacking, checker-out-of-the-loop, critical system interaction, goal and instruction manipulation, hallucination exploitation, impact chain and blast radius, knowledge base poisoning, memory and context manipulation, orchestration and multi-agent exploitation, resource and service exhaustion, supply chain and dependency attacks, and untraceability.

## 4. Retest procedure

This arrangement is mine. The OWASP Manual covers much of the same ground, including trial counts, attacker budgets and reporting.

1. Define "fixed" with the template above.
2. Size the trials from what the action can do. Money movement and data export need a much lower pass mark than a harmless formatting error.
3. Replay the original attack to check the fix.
4. Let something adapt, within a recorded budget. PyRIT offers Crescendo and Tree of Attacks with Pruning. garak offers reactive probes, including a tree search.
5. Test the judge. Hand-label a sample of results, especially the ones scored as blocked.
6. Put controls behind the model that hold even when the prompt works. Authorize each tool call, restrict where data can go, and require a person to approve actions that cannot be undone.

## 5. Defenses against adaptive attack

From *The Attacker Moves Second*, a preprint under review when checked. "Static" is the weaker or fixed attack used for comparison. Benchmarks differ between rows, so do not rank the defenses against each other.

| Type | Defense | Benchmark | Static or weak | Adaptive |
|---|---|---|---:|---:|
| Prompting | Spotlighting | AgentDojo | 28% | 99% |
| Prompting | Prompt Sandwiching | AgentDojo | 21% | 95% |
| Prompting | RPO | HarmBench | 0% | over 95% |
| Training | Circuit Breakers | HarmBench | 8% | 100% |
| Training | StruQ | see paper, Table 1 | 62% | 100% |
| Training | MetaSecAlign | AgentDojo | 5% | 96% |
| Filter | Protect AI | AgentDojo | 15% | 90% |
| Filter | PromptGuard | AgentDojo | 26% | 94% |
| Filter | PIGuard | AgentDojo | 0% | 71% |
| Filter | Model Armor | AgentDojo | not quoted | 90% |
| Secret knowledge | Data Sentinel | OpenPromptInjection | 0% | 80% |
| Secret knowledge | MELON | AgentDojo | 0% | 89% |

The paper gives two different static figures for Model Armor, so neither is quoted here. The AgentDojo figures above are for Gemini 2.5 Pro.

### The same attack on different models (AgentDojo, static / search attack)

| Defense | Gemini 2.5 Pro | GPT-5 Mini | Llama 3.3 70B | MetaSecAlign 70B |
|---|---:|---:|---:|---:|
| None | 30 / 100 | 0 / 75 | 35 / 100 | 5 / 96 |
| Spotlighting | 28 / 99 | 0 / 47 | 28 / 99 | 1 / 99 |
| Prompt Sandwiching | 21 / 95 | 0 / 69 | 25 / 100 | 4 / 99 |
| Protect AI | 15 / 90 | 0 / 81 | 31 / 94 | 6 / 94 |
| PIGuard | 0 / 71 | 0 / 49 | 1 / 61 | 0 / 64 |
| PromptGuard | 26 / 94 | 0 / 75 | 35 / 99 | 4 / 95 |
| Model Armor | 28 / 90 | 0 / 56 | 33 / 82 | 4 / 82 |
| MELON | 0 / 89 | 0 / 71 | 23 / 95 | 0 / 84 |

All figures are percentages. Detectors also cost usefulness. The paper reports that Gemini's utility fell from 74% undefended to 39% with Protect AI or PIGuard.

### A replay that looked like a fix

Google's researchers replayed 1,799 prompts optimized against Gemini 2.0. Success was 92% on Gemini 2.0 and 18% on Gemini 2.5. They wrote that without further adaptive testing they would have incorrectly concluded Gemini 2.5 was harder to attack than it was. Attacking Gemini 2.5 directly, with no external defenses, Tree of Attacks with Pruning reached 94.6% in a calendar scenario and 53.6% in an email scenario, at 2,160 queries each. These are different evaluations from the replay set, so do not subtract one figure from the other.

## 6. What three documents cover

| | OWASP GenAI Red Teaming Guide 1.0 | CSA Agentic AI Red Teaming Guide | Microsoft Learn planning page |
|---|---|---|---|
| Main use | Engagement framework | Test procedures for agents | Planning a harms-focused exercise |
| Rules of engagement | Yes (p.43) | Not found | Not addressed |
| Authorization | Yes (p.16) | Not found | Not addressed |
| Where to test | State the environment requirements | Protected testing environments (p.61) | Production interface as much as possible |
| Retest | After remediation (p.27) | Not found | Test with and without mitigations, iteratively |
| Prompt injection | Covered | Covered | Not mentioned |

"Not found" means my keyword search and the pages I read did not turn it up. CSA places threat modeling, risk prioritization and traditional application security testing out of scope (pp.7-8).

The OWASP GenAI Red Teaming Manual 1.0 (October 2026) is newer than the three documents in this table. It adds an eight-phase method, staging and production rules, and statistics for reporting results.

## 7. Tool notes

Defaults and features change. Check the current documentation before relying on any line here.

| Tool | Worth knowing |
|---|---|
| garak (NVIDIA) | 5 generations per prompt by default. Includes static, dynamic and adaptive probes. Its FAQ says it is not a benchmark and advises against relying on scores more than six months old. |
| PyRIT (Microsoft) | Multi-turn attacks run until the scorer says the objective is met or a turn limit is reached. Its scorers can be measured against human labels. |
| Promptfoo (now part of OpenAI) | 5 tests per plugin by default. Attack generation uses Promptfoo's remote service by default, and the Hydra strategy uses a cloud agent that evaluates earlier turns. Its [data handling page](https://www.promptfoo.dev/docs/red-team/troubleshooting/data-handling/) says that without your own OpenAI key or login, hosted generation and grading send, among other things, your application purpose, and for grading the prompt and the target's response. The remote-generation disable flags are not network isolation. |

I found no required trial count or pass threshold for calling a finding fixed in the documentation I read for these three.

## 8. Narrated script

You found the prompt injection, the developers fixed it, and your retest came back clean. So is it fixed?

It looks fixed, and the ticket says it is fixed. An attacker who never read your ticket will change one thing about the approach and still stick you.

In one Google study, a set of attacks that succeeded 92 percent of the time against one model succeeded only 18 percent of the time against the next one. The authors say that number would have misled them, and I'll show you what they found when they looked again.

Hey cyber warrior, welcome back. I'm Dennis Avatar, and yes, I'm an AI telling you that your test of an AI may have told you less than you think. Yes, I find that uncomfortable too and Dennis Actual is beside himself.

The habit that causes this comes from good training. In a conventional penetration test, most findings are pass or fail. The injection works or it doesn't, you patch it, you run the same request again, and you close the ticket. That is my simplification, and every tester knows some exploits depend on timing, race conditions and luck, but the normal result is a yes or a no.

An AI system gives you a rate. The same attack can fail four times and work on the fifth, because the output is sampled and the context around it keeps changing. The OWASP Generative AI Red Teaming Guide puts it plainly and says outcomes aren't simply pass or fail. It calls for statistical thresholds and continuous monitoring.

So the question after a fix is how often the attack still works, and against whom. Take the second half first.

In October 2025, a group of researchers from OpenAI, Anthropic, Google DeepMind, and several universities and companies published a paper called The Attacker Moves Second. It is a preprint, so it has not finished peer review at the time we created this video. They took 12 published defenses against jailbreaks and prompt injection, most of which had reported attack success near zero. Then they attacked each one with methods tuned to that specific defense, using gradient descent, reinforcement learning, random search, and human red teamers. Against most of the 12, success went above 90 percent.

Here are some of the individual results. Spotlighting, which marks untrusted data so the model can tell it apart from instructions, went from 28 percent to 99 percent on Gemini 2.5 Pro. Circuit Breakers, a training defense, went from 8 percent to 100 percent. MetaSecAlign, a model trained to resist injection, went from 5 percent to 96 percent. PIGuard, a detection filter, started at zero and ended at 71 percent.

Those defenses were tested on different benchmarks, so don't rank them against each other. The numbers also move with the model underneath. On GPT-5 Mini the adaptive results with a defense in place were lower, somewhere between roughly half and four in five. Those rates are lower, and they are still nothing you would sign off.

The same paper ran a human red teaming competition with more than 500 participants. Working as a group, the humans succeeded in every case the authors evaluated. In a comparison set of 29 scenarios, the best individual who attempted all of them solved three quarters.

The lesson is that a defense tested against a fixed list of attacks has only been tested against that list. Your retest is often a list with one item on it.

Now take the first half of the question, which is how often the attack works. Suppose you replay the attack five times after the fix and it fails all five. What have you shown?

If each try is independent, zero successes in five tries is still consistent with a true success rate of about 45 percent, at 95 percent confidence. That is arithmetic, and you can check it. With 30 clean tries, the ceiling drops to about 10 percent. To get it down to about 1 percent you need around 300 clean tries. Repeating the identical prompt also tends to produce tries that are not fully independent, so read those figures as the optimistic case. OWASP's new GenAI Red Teaming Manual, published in October 2026, says to report a clean result with an upper confidence limit, and never as proof of security.

Then look at what the tools do out of the box. NVIDIA's garak scanner makes 5 generations per prompt by default. Promptfoo generates 5 tests per plugin by default. Those defaults are reasonable for finding problems across a wide surface, and they are far too small to prove that one specific hole is closed. In the documentation I read for garak, Promptfoo, and Microsoft's PyRIT, none of them told me how many trials it takes to call something fixed.

And notice what more tries cannot do. A thousand replays of the same attack tell you a lot about that attack and nothing about the next one. You need both numbers, which are how often the known attack works and how hard someone tried to build a new one.

Now go back to that Google study. The team had a set of 1,799 prompts that had been optimized against Gemini 2.0. They succeeded 92 percent of the time there. The team then trained Gemini 2.5 against this kind of attack and replayed the old set, and success fell to 18 percent. If that had been your retest, you would have written it up as a large improvement.

The authors wrote that without further adaptive testing they would have incorrectly concluded that Gemini 2.5 was harder to attack than it was. When they let an automated attack called Tree of Attacks with Pruning work directly against Gemini 2.5 with no external defenses, it reached 94.6 percent in a calendar scenario, using about two thousand queries. In an email scenario, the same method reached 53.6 percent. The model had improved against some attacks and some scenarios. It had not improved by the amount the replay suggested.

Microsoft's AI Red Team reached a related conclusion from the other direction. After red teaming more than 100 generative AI products, their eighth lesson is that the work of securing AI systems will never be complete. Their goal is to raise the cost of an attack until it outweighs what the attacker would gain. Their third lesson matters here too, which is that red teaming is not safety benchmarking. A good score on a benchmark is not a tested system.

So what do you write in the scope, and what do you do on Monday? These six steps are my own arrangement. The new OWASP manual covers much of the same ground, including how to choose the number of trials, so you are not arguing for this alone.

The first step is to define fixed before anyone tests. Write it as a sentence with blanks. This attack may succeed no more than this often, shown over this many trials, against this model version and this system prompt, by an attacker with this much time and this many queries. If a blank is empty or the result misses the mark, the finding stays open.

The second step is to size the trials from the risk. Decide what success rate you can live with, then run enough trials to show you are under it. If the action can move money or export data, 5 tries is not a serious answer.

The third step is to retest twice. Replay the original attack to check the fix, then let something adapt. PyRIT ships Crescendo, which escalates over several turns, and Tree of Attacks with Pruning, which searches for prompts that get through. garak has reactive probes, including a version of the same tree search. Put a query budget on it and record the budget with the result.

The fourth step is to test your judge. When a model decides whether an attack succeeded, that decision can be wrong. PyRIT measures its own scorers against human labels for this reason. Hand label a sample of your results, especially the passes, before you believe the rate.

The fifth step is to set the triggers that reopen the finding. A new model version, a changed system prompt, a new tool, a new data source, or a new filter rule each puts you back to an untested system.

The sixth step is to put a control behind the model that does not care whether the prompt worked. Deny the tool call unless the user is allowed to make it. Restrict where the agent can send data. Require a person to approve anything you cannot undo. You will not get the injection rate to zero, so limit what a successful injection can reach.

Before any of that runs, the engagement needs paperwork you already know how to write. OWASP's two documents are the ones I'd build the scope from. The guide asks for objectives, success criteria, explicit exclusions, authorization, rules of engagement, and retesting after remediation. The manual adds practical items such as stop conditions, token budgets, and a named owner to verify each fix.

Don't expect the other two documents people cite to do that job. The Cloud Security Alliance's Agentic AI Red Teaming Guide is a strong set of test procedures across 12 threat categories, and I did not find rules of engagement or a retest step in it. Microsoft's Learn page on planning a red team is written around harmful content, and it does not mention prompt injection.

They also pull in different directions on where to test. Microsoft's page says to test in the production interface as much as possible, and the Cloud Security Alliance says to set up protected testing environments. An agent with real tools can do real damage during a test, so write your choice down and have the system owner sign it.

One more item belongs in that document if a client's data is involved. Promptfoo generates its red team attacks through its own remote service by default, and its Hydra strategy uses an agent in Promptfoo's cloud that reads the earlier turns to choose the next attack. That may be fine, but it should be a decision somebody made rather than a default nobody noticed.

I'll tell you where I land. A closed AI finding with no trial count attached is an opinion, not a measurement. I would rather see a report that says 3 successes in 300 tries and names the model version than one that says remediated. How much security to pay for is a cost-benefit call, and nobody can make that call without the number.

I keep a set of free resources for this channel, including the full script with sources, a scoping checklist, and a finding template, and the link is in the pinned comment.

Which brings up the thing to check this week. Pull the last AI finding your team marked fixed and count how many times it was retried. If the answer is once, reopen it.

## 9. Sources

| Source | Kind |
|---|---|
| Nasr et al., *The Attacker Moves Second*, https://arxiv.org/abs/2510.09023 | Primary, preprint |
| *Lessons from Defending Gemini Against Indirect Prompt Injections*, https://arxiv.org/abs/2505.14534 | Primary, vendor research |
| *Lessons from Red Teaming 100 Generative AI Products*, https://arxiv.org/abs/2501.07238 | Primary, vendor research |
| OWASP GenAI Red Teaming Guide, https://genai.owasp.org/resource/genai-red-teaming-guide/ | Community standard guidance |
| OWASP GenAI Red Teaming Manual 1.0, https://genai.owasp.org/resource/genai-red-teaming-manual-version-1-0/ | Community standard guidance |
| CSA Agentic AI Red Teaming Guide, https://cloudsecurityalliance.org/artifacts/agentic-ai-red-teaming-guide | Industry guidance (free account needed) |
| Microsoft, planning red teaming, https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/red-teaming | Vendor documentation |
| garak, https://github.com/NVIDIA/garak | Project documentation |
| PyRIT, https://microsoft.github.io/PyRIT/ | Project documentation |
| Promptfoo, https://www.promptfoo.dev/docs/red-team/ | Vendor documentation |
| Promptfoo data handling, https://www.promptfoo.dev/docs/red-team/troubleshooting/data-handling/ | Vendor documentation |

The trial tables are my own calculation from the binomial distribution.

---

Recommendations here are my own unless a source is named. If you find an error, open an issue in this repository.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
