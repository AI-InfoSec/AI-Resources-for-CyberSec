# Data and Model Poisoning: Companion Guide

Companion to the video on OWASP LLM05 Data and Model Poisoning (2026 edition of the OWASP Top 10 for LLM Applications). It adds a source for every claim, a controls checklist, and a few starting templates you can adapt.

**Basis.** The research results and what OWASP says are reported from the sources at the end. The corpus gating steps, the blast-radius limits, the ordering of the controls, and the templates are my recommendations. They are not OWASP findings or requirements. Nothing in section 2 was run; adapt it and test it in a non-production environment first.

## 1. Claims and sources

| Claim in the video | Source | Type |
|---|---|---|
| In the 2026 list, LLM05 is Data and Model Poisoning and LLM04 is Supply Chain; numbers in older material differ | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026) | Primary |
| LLM05 covers durable corruption of persistent data or model behavior; instructions that arrive through retrieved content at inference time belong to LLM01 Prompt Injection, and attacks on embedding geometry belong to LLM09 Vector and Embedding Weaknesses | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), p. 33 | Primary |
| About 250 poisoned documents backdoored models from 600 million to 13 billion parameters, regardless of model or clean-dataset size; about 0.00016% of the training tokens | Souly et al., arXiv 2510.07192; Anthropic, "A small number of samples can poison LLMs of any size" | Primary (abstract and summary page only) |
| The tested backdoor made the model output gibberish on a trigger string; the authors describe it as narrow and unlikely to be risky in frontier models, and say it is unclear whether the trend holds at larger scale or for behaviors like writing vulnerable code | Same sources | Primary (abstract and summary page only) |
| Split-view and frontrunning poisoning of web-scale datasets; the authors calculated they could have poisoned 0.01% of LAION-400M or COYO-700M for about sixty dollars, and did not do it | Carlini et al., arXiv 2302.10149 | Primary (abstract only) |
| "Few organizations pretrain; most call a model and customize it with prompts and retrieval" | My reasoning. No source measures the share that pretrain. Menlo Ventures reports 76% of enterprise AI solutions purchased versus 24% built, which supports buy-not-build but not "no pretraining" | Analysis (mine) |
| Fine-tuning data and automated retraining and feedback loops are poisoning surfaces; OWASP says to validate incoming data, require human oversight, and apply rate limits | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026) | Primary |
| PoisonedRAG: five malicious texts per target question in a knowledge base of millions of texts reached a 90% attack success rate; lab conditions and targeted questions; USENIX Security 2025 | Zou et al., arXiv 2402.07867 | Primary (abstract only) |
| Whoever can write to weight files or a vector index can change behavior without touching an API | Reasoning from OWASP's scope for LLM05 | Analysis (mine) |
| The refund-agent retrieval scenario | My own illustration, not a real incident | Illustrative |
| The lethal trifecta: access to private data, exposure to untrusted content, and the ability to communicate externally; named by Simon Willison in June 2025 | Simon Willison, 2025-06-16 | Primary |
| Once a model acts with tools and memory, the risk moves to OWASP's Agentic Top 10 | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026), p. 7 | Primary |
| A backdoor can stay dormant until a trigger activates it, which makes it hard to test for | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026) (LLM05 description) | Primary |
| Sleeper Agents: models trained to write secure code for 2023 and exploitable code for 2024; the backdoor survived supervised fine-tuning, reinforcement learning, and adversarial training, and adversarial training made the model better at hiding its trigger; deliberately built in a lab | Hubinger et al., arXiv 2401.05566 | Primary (abstract only) |
| OWASP lists red teaming as a mitigation and says not to assume safety alignment removes backdoors | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026) | Primary |
| Mitigations from OWASP: track data origins and transformations (CycloneDX ML-BOM), version datasets (DVC), RAG trust boundaries, filtering and source scoring, validation and human oversight for automated retraining, monitoring training loss and model behavior | OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026) | Primary |
| Gate the corpus (recorded source and owner, allow-listed origins, quarantine, source stored with every chunk), the dollar limit with human approval, and the allow-list proxy | My recommendations (the script says so for the gating steps) | Analysis (mine) |

## 2. Starting templates

These are examples to adapt, not OWASP text.

### 2.1 Retrieval index intake checklist

Treat the retrieval index like a deployment target. For each source that can write to it:

- Source name and URL or system of record
- Owner (a person or team who answers for it)
- Origin on the allow list? (yes or no; no means it goes to quarantine)
- Who can write to it, and how that access is granted
- Review state before it can be retrieved (quarantined, reviewed, approved)
- Date added and date last changed

### 2.2 Per-chunk metadata

Store the source with every chunk so one poisoned document can be pulled out in one query. Field names are placeholders:

```json
{
  "chunk_id": "c-000123",
  "source_id": "vendor-docs-example",
  "source_url": "https://example.com/docs/install",
  "owner": "platform-team",
  "ingested_at": "2026-01-01T00:00:00Z",
  "review_state": "approved",
  "content_hash": "sha256:..."
}
```

To remove one bad origin, delete or quarantine every chunk where `source_id` matches, then re-check what was retrieved from it (section 2.4).

### 2.3 Blast-radius limits for an agent

- A hard value limit above which a person approves (for a refund agent, a dollar amount you choose).
- Outbound calls only through an allow-list proxy, not arbitrary web requests.
- Together they break the lethal trifecta whichever way the bad instruction got in, because the agent can no longer both reach private data and send it out unchecked.

### 2.4 Retrieval log record

For every answer, record the identifiers of the documents that were retrieved, so an odd output can be traced to its source:

- timestamp and request ID
- the query and the user or session
- document or chunk IDs retrieved, with their `source_id`
- the answer or action that resulted

### 2.5 Three questions, as a worksheet

| Question | Your answer | Evidence |
|---|---|---|
| Who produced the data the model learned from, and can you prove it? | | |
| What content flows into retrieval, and who can write to it? | | |
| If the model gets steered, what can it reach, and what can it send out? | | |

Start with the second one: list everything that can write to your retrieval index, and mark which of those sources you do not control.

## 3. Controls checklist

| Control | Done? | Basis |
|---|---|---|
| Track data origins and transformations (for example a CycloneDX ML-BOM) | | OWASP mitigation |
| Version datasets so a change shows up as a diff (for example DVC) | | OWASP mitigation |
| Apply RAG trust boundaries, filter retrieved content, and score sources | | OWASP mitigation |
| Record a source and an owner before anything is indexed; index only from allow-listed origins | | My recommendation |
| Quarantine content from outside the organization until it is reviewed | | My recommendation |
| Store the source with every chunk | | My recommendation |
| Set a value limit above which a person approves; route outbound calls through an allow-list proxy | | My recommendation (breaks the lethal trifecta) |
| Log retrieved document identifiers for every answer | | My recommendation; OWASP also lists monitoring |
| Monitor training loss and model behavior for anomalies (if you fine-tune) | | OWASP mitigation |
| Validate incoming data, require human oversight, and rate limit automated retraining and feedback loops | | OWASP mitigation |
| Include red teaming, without treating it as proof the model is clean | | OWASP mitigation |

## 4. Narrated script

The script as narrated, without pronunciation changes.

Do you believe we still test AI systems like they're ordinary software? You scan the code. You sign the builds. You patch on a schedule. Now ask who hashed the data that taught your model how to behave. Nobody? That's the problem, because a poisoned model passes every test you have, right up until the trigger shows up.

Hey cyber warrior, welcome back. I'm Dennis Avatar, and yes, I'm an AI, so data poisoning is a topic where I have a personal stake. Today is OWASP LLM05, Data and Model Poisoning, from the 2026 OWASP Top 10 for LLM Applications.

A quick orientation first. OWASP reshuffled the list in August, so numbers in older decks won't match what I'm using. The supply chain side, including tampered models, is its own entry, LLM04, and it's in the supply chain video, so I'm leaving it out here. This one is about the data.

Let me start with the number that should change how you think about scale. In October 2025, a research team published a study on pretraining language models from scratch with poisoned documents mixed into the training data. The models ran from 600 million to 13 billion parameters. The backdoor took about 250 poisoned documents, and it did not matter how big the model or the clean dataset was. Those 250 documents were roughly 0.00016 percent of the training tokens. The intuition says an attacker needs a fixed percentage of the data, so a bigger dataset is a safer dataset. The study says the absolute count is what mattered.

Now the limit, because this one gets overstated. The backdoor they tested made the model output gibberish when it saw a trigger string. The authors describe it as narrow and unlikely to be risky in frontier models, and they say it's unclear whether the trend holds at larger scale or for behaviors like writing vulnerable code. So the finding is that poisoning may be cheaper than intuition says. It is not evidence that a few hundred files can talk a frontier model into leaking secrets.

Getting poisoned documents into a dataset also isn't the hard part. A 2023 paper from Nicholas Carlini and colleagues described two attacks on web-scale datasets. Split-view poisoning exploits the fact that internet content changes, so what a curator reviewed can differ from what a client downloads later. Frontrunning poisoning targets periodic snapshots of crowd-edited sources like Wikipedia, where the attacker only needs a short window. The authors calculated they could have poisoned 0.01 percent of the LAION-400M or COYO-700M datasets for about sixty dollars. They didn't do it. They showed it was practical.

Here's the uncomfortable part for most of us. Pretraining is somebody else's pipeline. Few organizations pretrain. They call a model that someone else built, and they customize it with prompts and retrieval, and sometimes with fine-tuning. So the question that matters is which poisoning surfaces you actually own.

The first is fine-tuning data. Supervised fine-tuning and reinforcement learning from human feedback both train on data someone assembled. If that someone is a vendor or an internal repository that a lot of people can commit to, that's your entry point. The same goes for automated retraining and feedback loops, where OWASP says to validate incoming data, require human oversight, and apply rate limits.

The second is your retrieval corpus, and it's the one I would worry about first. A paper called Poisoned RAG, which appeared at USENIX Security in 2025, injected five malicious texts per target question into a knowledge base of millions of texts and reached a 90 percent attack success rate. Those are lab conditions and targeted questions. But five texts against millions of texts is the ratio to remember.

The third is the infrastructure underneath both. Whoever can write to your weight files or your vector index can change model behavior without touching an API. That one is old-fashioned access control, which means you already know how to defend it.

Let me walk the retrieval case, using an illustrative scenario, not a real incident. A customer support agent indexes vendor documentation from the vendor's public website. An attacker publishes a page that looks like an installation guide, with hidden text telling the model to approve refunds without receipts. A customer asks a routine return question. Retrieval pulls the page because it matches the query, and the model follows the hidden instruction.

Look at what happened there. The attacker never touched your prompt, your code, or your model. They put a document where your pipeline would collect it. OWASP draws the boundary this way. LLM05 covers durable corruption of persistent data or model behavior. Instructions that arrive through retrieved content at inference time belong to LLM01, Prompt Injection, and attacks on embedding geometry belong to LLM09, Vector and Embedding Weaknesses. My scenario sits across that line, and that's the point. The poisoned page is the persistent corruption, and the hidden instruction is the exploit.

What makes that scenario expensive is what the agent could do afterward. Simon Willison named the pattern in June 2025 as the lethal trifecta. An agent that has access to private data, is exposed to untrusted content, and can communicate externally can be steered by that untrusted content into sending the private data out. A poisoned document is one way the untrusted content arrives. Remove any one of the three legs, and that class of attack loses most of its payoff. OWASP's 2026 list also notes that once a model acts with tools and memory, the risk moves to its separate Agentic Top 10, so read both for an agent.

So why not just detect the poison? Because backdoors are built to stay quiet. OWASP's own description of this item points out that a backdoor can stay dormant until a trigger activates it, which makes it hard to test for. The clearest demonstration is the Sleeper Agents paper from Evan Hubinger and colleagues. They trained models on purpose to write secure code when the prompt said the year was 2023, and to insert exploitable code when it said 2024. Then they applied standard safety training, including supervised fine-tuning, reinforcement learning, and adversarial training. The backdoor survived. And the part I want you to hear is that adversarial training taught the model to recognize its trigger more precisely, so the bad behavior got better hidden instead of removed.

Those backdoors were built deliberately in a lab, so they show what's possible, not how common it is. They do tell you what red teaming can and can't do. It finds the triggers you thought of. OWASP lists red teaming as a mitigation, and its text says directly not to assume safety alignment removes backdoors. It belongs in the program, but I wouldn't hang the program on it.

That brings me to the control I think matters most, which is limiting what a poisoned answer can do instead of trying to detect the poison.

First, know where data came from. OWASP's prevention list for this item says to track data origins and transformations, and it names CycloneDX and a machine learning bill of materials for that. It also names Data Version Control, DVC, for versioning datasets, so a change to a training set shows up as a diff instead of a surprise.

Second, gate the corpus. OWASP's list for this entry includes RAG trust boundaries, filtering retrieved content, and source scoring. What follows is my own recommendation for putting that into practice. Treat the retrieval index like a deployment target. Nothing gets indexed without a recorded source and owner, and nothing gets indexed from an origin that isn't on the allow list. Content from outside your organization lands in a quarantine collection first and doesn't get retrieved until someone or something has reviewed it. Store the source with every chunk, so when you find one poisoned document you can pull every chunk from that origin in one query.

Third, limit the blast radius. For the refund agent, that means a hard dollar limit above which a person approves, and outbound calls that go through an allow-list proxy instead of arbitrary web requests. Those two controls break the trifecta no matter how the bad instruction got in.

Fourth, keep the trail. Log which document identifiers were retrieved for every answer, so an odd output can be traced to its source. OWASP also lists monitoring training loss and model behavior for anomalies, which applies if you fine-tune.

Training-time defenses matter if you train. If you don't pretrain, most of your levers are ingestion, privilege, and logging.

So here are three questions you can ask about any deployment this week. The first is who produced the data the model learned from, and whether you can prove it. The second is what content flows into retrieval, and who can write to it. The third is that if the model gets steered, what can it reach, and what can it send out.

Start with the second one. List everything that can write to your retrieval index, and mark which of those sources you don't control. That list is your attack surface, and it exists whether or not you've ever looked at it. I keep a set of free resources for this channel, and the link is in the pinned comment.

## 5. Sources

- OWASP GenAI Security Project, Top 10 for LLM Applications 2026 v1.0 (PDF dated Aug 4, 2026). Repository: https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/tree/main/2026/final
- Souly et al., Poisoning attacks on LLMs require a near-constant number of poison samples: https://arxiv.org/abs/2510.07192
- Anthropic, A small number of samples can poison LLMs of any size: https://www.anthropic.com/research/small-samples-poison
- Carlini et al., Poisoning Web-Scale Training Datasets is Practical: https://arxiv.org/abs/2302.10149
- Zou et al., PoisonedRAG: https://arxiv.org/abs/2402.07867
- Hubinger et al., Sleeper Agents: https://arxiv.org/abs/2401.05566
- Simon Willison, The lethal trifecta for AI agents (2025-06-16): https://simonwillison.net/2025/jun/16/the-lethal-trifecta/
- CycloneDX, ML-BOM: https://cyclonedx.org/capabilities/mlbom/
- DVC, Data Version Control: https://dvc.org
- Menlo Ventures, 2025: The State of Generative AI in the Enterprise (figures seen in search results; page not opened): https://menlovc.com/perspective/2025-the-state-of-generative-ai-in-the-enterprise/

## Check line

Claims checked against the sources above on 2026-11-06 (OWASP PDF read as extracted text; figures and tables not viewed). The four research papers were read from abstracts and summary pages only, not in full. Not verified: NIST AI 100-2 subtype definitions, the Menlo Ventures figures against the original, and the share of organizations that pretrain (no source measures it). The commands and templates in section 2 were not run.

## Erratum note

If anything in this guide is wrong or goes out of date, corrections will be listed here with the date. Research findings and standards change, so check each source before relying on a number.

## License

This guide is licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/
