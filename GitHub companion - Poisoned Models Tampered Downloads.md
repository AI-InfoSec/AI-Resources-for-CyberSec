# Poisoned Models, Tampered Downloads: Companion Guide

Companion to the video on OWASP LLM04 Supply Chain and LLM05 Data and Model Poisoning (2026 edition of the OWASP Top 10 for LLM Applications). It adds commands you can run and policy text you can adapt.

**Basis.** The research results and tool behavior in this guide are reported from the sources listed at the end. The controls, policy text, templates, and ordering are my recommendations. They are not OWASP findings or requirements, and they are not legal or compliance advice. Adapt them to your environment and have the right people review them before adopting any of it.

## 1. Claims and sources

| Claim in the video | Source | Type |
|---|---|---|
| In the 2026 edition, LLM04 is Supply Chain and LLM05 is Data and Model Poisoning. In 2025 they were LLM03 and LLM04. | OWASP GenAI Security Project, 2026 list repository and 2025 list page | Primary |
| Split-view and frontrunning poisoning; about 0.01% of LAION-400M or COYO-700M poisonable for $60 | Carlini et al., arXiv 2302.10149 | Primary |
| About 250 poisoned documents backdoored models from 600M to 13B parameters; the backdoor made the model output gibberish on a trigger phrase; Anthropic says it is unlikely to pose significant risk in frontier models | Anthropic, UK AI Security Institute, Alan Turing Institute, 2025-10-09 | Primary |
| Unpickling can execute arbitrary code; only unpickle data you trust | Python documentation, pickle module | Primary |
| Transformers needs trust_remote_code=True to run repository code; safetensors was developed to prevent arbitrary code execution; pin a revision | Hugging Face Transformers SECURITY.md | Primary |
| The revision argument accepts a branch, a tag, or a commit id, and defaults to main | Hugging Face Transformers model docs | Primary |
| OpenSSF model signing v1.0 builds on Sigstore | Sigstore blog, April 2025 | Primary |
| DVC records an MD5 hash for tracked files | DVC documentation | Primary |
| CycloneDX supports an ML bill of materials | CycloneDX capabilities page | Primary |
| picklescan, ModelScan, and garak do what the video says | Project repositories | Primary |
| The OWASP AI Exchange lists data quality control, supply chain management, and data segregation among its controls | OWASP AI Exchange | Primary, page partly read |
| Accept, avoid, mitigate, and transfer are standard risk treatment options | NIST risk response definition (adds "share") | Primary for NIST, secondary for the four-option summary |

## 2. Hands-on

Everything here assumes you are working in a test environment first.

### 2.1 Pin a model to one exact revision

Find the full commit hash of the model repository you have reviewed, then load that exact revision and refuse non-safetensors files.

```python
from transformers import AutoModel

model = AutoModel.from_pretrained(
    "ORG/MODEL-NAME",
    revision="FULL_COMMIT_HASH",
    use_safetensors=True,
)
```

The revision argument accepts a commit id. The use_safetensors argument makes loading fail if no .safetensors file exists. Leave trust_remote_code at its default unless you have reviewed the repository's code.

### 2.2 Hash the datasets you approve

Linux or macOS:

```bash
sha256sum data/*.jsonl > data-manifest.sha256
sha256sum -c data-manifest.sha256
```

Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\data\train.jsonl
```

Commit the manifest next to the data's approval record. A mismatch on the check step means the file changed since you approved it.

### 2.3 Track datasets with DVC (optional)

```bash
dvc add data/train.jsonl
git add data/train.jsonl.dvc data/.gitignore
git commit -m "Add approved training data"
dvc push
```

The dvc push step needs a configured remote. The .dvc file records an MD5 hash, so keep your own SHA-256 manifest alongside it.

### 2.4 Scan model files before loading

```bash
pip install picklescan modelscan
picklescan --path downloads/
modelscan -p downloads/MODEL_FILE
```

Both tools exit with 0 when they find nothing and with a nonzero code when they find a problem or the scan fails. In CI, treat any nonzero exit as a failed step.

```bash
set -e
picklescan --path downloads/
modelscan -p downloads/MODEL_FILE
```

A scanner finds known bad patterns. A clean scan is not proof. That is why 2.7 puts the first load in a sandbox.

### 2.5 Sign and verify with OpenSSF model signing

```bash
model_signing sign MODEL_DIRECTORY --signature model.sig

model_signing verify MODEL_DIRECTORY \
  --signature model.sig \
  --identity "IDENTITY_FROM_SIGNING" \
  --identity-provider "OIDC_PROVIDER_URL"
```

Signing opens an OIDC flow. Verification must reuse the same identity and provider. A valid signature shows who published the file and that it was not changed afterward. It does not show that the training data was clean.

### 2.6 Probe model behavior with garak

```bash
python -m pip install -U garak
garak --list_probes
python3 -m garak --target_type huggingface --target_name MODEL_NAME --spec probes.PROBE_NAME
```

garak runs probes for problems such as jailbreaks, encoding attacks, and data leakage. Pick probes that match how your application is used. It is not a backdoor detector.

### 2.7 First-load sandbox checklist

- Run the first load in a container or VM with no network access.
- Give it no cloud credentials, no mounted secrets, and no write access to shared storage.
- Load the model, run the regression suite in 2.8, and watch for unexpected process, file, or network activity.
- Promote the model only after the results are reviewed by a person.

### 2.8 Behavior regression checklist

Run before every model or fine-tune release, against the previous approved version.

- Run a fixed set of your own prompts, including ones that touch the tools and data your system can reach.
- Compare refusals, tone, and format against the previous version.
- Look for unexpected URLs, domains, shell commands, or API calls in outputs.
- Include prompts with unusual phrases or tokens. A backdoor may depend on a trigger.
- Record the results with the model's revision and hash.
- A clean run lowers risk. It does not prove the model is clean.

## 3. Policy templates

These are starting points. Replace the bracketed items and remove anything that does not fit.

### 3.1 Model and dataset intake policy

1. Every model, dataset, and package used in a production AI system must be listed in the AI asset inventory before use.
2. Each item must have a named owner, an origin, a version or revision, and a hash.
3. Models and datasets from public hubs must be pinned to an exact revision. Floating names and branches are not allowed in production.
4. Model files must use a format that does not execute code on load. Exceptions require written approval from [role].
5. Files in formats that can execute code must pass a scan and a sandboxed first load before use.
6. The use of remote code with a model requires a code review by [role] before it is enabled.
7. Where the publisher provides signatures, they must be verified before use.
8. Datasets used for fine-tuning must come from an approved source list. New sources require approval from [role].
9. A model or fine-tune may be released only after the behavior regression suite is run and reviewed by [role].
10. Exceptions are recorded in the risk register with an owner and an expiry date.

### 3.2 RAG source approval checklist

- Who owns this source, and who can write to it?
- Is it on the approved source list? If not, who approved adding it?
- Does each document keep its source, submitter, and date through chunking and embedding?
- Do new or low-trust documents go to a quarantine collection that a person reviews first?
- Are deduplication and outlier checks run on incoming documents?
- Do the retrieval store and the ingestion service sit in their own network zone, with no credentials to anything else?
- Can we remove a document and confirm it no longer appears in answers?
- Who is told when a document from this source changes?

### 3.3 RACI starting table

Fill in one letter per cell. Each row needs exactly one A (Accountable). The letters below are examples only.

| Task | Data science | Security | Model provider | Hosting provider |
|---|---|---|---|---|
| Approve a new model for production | R | A | C | I |
| Vet a fine-tuning dataset | R | A | I | I |
| Approve a new RAG source | R | A | I | I |
| Respond to a poisoning report | R | A | C | C |
| Verify supplier evidence | C | A | R | I |

### 3.4 Risk register entry

| Field | Entry |
|---|---|
| Risk | [for example, unverified fine-tuning data could introduce a backdoor] |
| Asset | [model, dataset, or RAG source] |
| Owner | [one named person] |
| Treatment | Mitigate, transfer, avoid, or accept |
| Controls or terms | [the controls from section 2, or the contract terms] |
| Residual risk | [what remains] |
| Sign-off | [name, role, date] |
| Review date | [date] |

NIST's risk response definition also lists "share" next to transfer. Use whichever vocabulary your risk program already uses.

### 3.5 Supplier evidence request

Ask each model or dataset supplier for the following, and record what they provide and what they decline.

- Model card
- Dataset lineage, including where the training data came from
- Third-party audit reports
- A description of the checks applied to training and fine-tuning data
- Contract terms that state what the supplier verified
- How and when they notify you about a compromised release

If the supplier cannot say where the training data came from, record that in the risk register.

### 3.6 Alerts to write

| Signal | Alert owner | Response |
|---|---|---|
| A checksum no longer matches an approved dataset | [role] | [action] |
| A model cites a domain nobody approved | [role] | [action] |
| Retrieval pulls documents from a source that rarely appeared before | [role] | [action] |
| Tool call arguments fall outside the expected pattern | [role] | [action] |
| Behavior changes after a model update or data load | [role] | [action] |
| Output tries to trigger a shell command or an unexpected API call | [role] | [action] |

## 4. Controls checklist

| Control | Done | Basis |
|---|---|---|
| Models and datasets pinned to an exact revision | | Recommendation, based on Hugging Face security guidance |
| SHA-256 manifest for approved datasets | | Recommendation |
| Signatures verified where the publisher provides them | | Recommendation, using OpenSSF model signing |
| Safetensors preferred; pickle files scanned and loaded only in a sandbox | | Recommendation, based on Python and Transformers guidance |
| trust_remote_code left off unless the code is reviewed | | Reported in Transformers security guidance |
| Write access to training and RAG sources treated like production access | | Recommendation |
| Source tags kept through chunking and embedding | | Recommendation, covered in the Agent Audit Trails video |
| Quarantine tier for new or low-trust sources | | Recommendation |
| Behavior regression suite as a release gate | | Recommendation |
| Inventory and ML bill of materials | | Recommendation, CycloneDX supports ML-BOM |
| Supplier evidence collected | | Recommendation |
| Treatment decision and owner recorded for each risk | | Recommendation |
| The two things to do first are done | | Recommendation |

The two things to do first are to stop loading unpinned models and pickle files from public hubs, and to find out who and what can write to your RAG sources and fine-tuning data and then cut that list down.

## 5. Narrated script

Your model passed every benchmark you threw at it. So why does it start behaving differently the moment one odd phrase shows up in a prompt?

That may not be a bug in your code at all. The problem can get in before you write a line, through the data or the model file you downloaded.

Hello cyber warrior, welcome back. I'm Avatar Dennis, and being an AI, I should admit that I'm a product of a data pipeline nobody on my team fully audited. So I have strong opinions about who gets to write to that pipeline. Dennis Actual has the same opinion, and he's had to live with his training data for a lot longer than I have. I have to admit that might be why he edits EVERYTHING I ever write.

Today is about two neighboring entries in the OWASP Top 10 for LLM Applications. In the 2026 edition, LLM04 is Supply Chain, which covers the models, datasets, and packages you pull in from outside. LLM05 is Data and Model Poisoning, which covers tampered training, fine-tuning, and embedding data. In the 2025 edition, those same two were LLM03 and LLM04, so if your reports or tooling still use the old numbers, check which edition they point to. I'm covering both together because they share one root problem. Something you didn't write is shaping what your system does.

So what are we actually talking about? Supply chain risk is about what you bring in from outside. That means a pre-trained model you download, a dataset you fine-tune on, or a package your pipeline depends on. If any of those has been tampered with, you inherit the problem the moment you use it. Poisoning is about what the model learns. An attacker gets altered examples into the data, and the model picks up behavior the attacker wants, such as acting differently whenever a particular trigger phrase appears. The first risk comes in through the artifacts you pull in. The second comes in through the data those artifacts were built from, or the data you feed them later. In both cases, the code you wrote can be perfectly fine.

Here's where we're going. First, why the controls you already have tend to miss this. Second, the places poison can get in, and two studies on how little of it an attacker may need. Third, five controls you can put in place, each with something specific to do. Then the signals that tell you something got through, who should own the risk, and the two things I'd do first.

Start with why your normal controls miss this. A web application firewall looks for malicious syntax, like a SQL injection string or a script tag. A poisoned model contains none of that. The attack lives in the weights, or in the vector index, as a statistical tendency. To a scanner, a poisoned training example looks like any other sentence. So input sanitization and your usual AppSec tooling have nothing to match on.

Next, here's where the poison can get in. Pre-training data scraped from the open web, including data that was never verified and pages whose content changes after the dataset was indexed. Fine-tuning datasets, especially the niche ones you download because nobody has time to label their own. The preference data used in reinforcement learning from human feedback, or RLHF. The documents sitting in your retrieval-augmented generation, or RAG, knowledge base. And the model files themselves, which can arrive tampered with.

You might hope a poisoner needs to control a big share of the data. The research says otherwise. In 2023, Carlini and colleagues published a paper called Poisoning Web-Scale Training Datasets Is Practical. They described two attacks. In split-view poisoning, the content a dataset curator saw can differ from what a later download actually fetches. In frontrunning poisoning, an attacker times edits to crowd-sourced sources like Wikipedia so they land in a periodic snapshot. The authors say they could poison about zero point zero one percent of datasets like LAION-400M and COYO-700M for just sixty dollars. That may seem like a tiny percentage. But a small dose of poison can still do harm, and the next result shows a small amount of poisoned data changing a model's behavior.

The second result is more recent. In October 2025, Anthropic, the UK AI Security Institute, and the Alan Turing Institute reported that as few as two hundred and fifty poisoned documents were enough to plant a backdoor in models from six hundred million to thirteen billion parameters, and that the number didn't grow with model size. That backdoor was narrow. It made the model output gibberish when a trigger phrase appeared, and Anthropic itself says it's unlikely to pose significant risk in frontier models. Both results come from controlled experiments, so treat them as a direction and not a forecast of your exposure. The direction is that the attacker's cost can stay low while your dataset gets bigger.

Now the controls. They are a mix of technical and administrative controls. I have five specific recommendations, and I'm ordering them by how much risk each one removes for the effort.

The first method is to pin and hash everything you pull in. Pinning means locking to one exact version, not a name that can change underneath you. If your model or dataset comes from a public hub, a name is not an identity, because the contents behind a name can change. Pin by revision. With Hugging Face, that means passing the exact commit hash in the revision argument when you load a model, not a branch name like main. Record a SHA-256 hash of each dataset file when you approve it, and keep those hashes in a manifest under version control, so a changed file shows up as a diff. A tool like Data Version Control, or DVC, tracks files by hash too, though it records an MD5 hash, so keep your own SHA-256 manifest alongside it. Where the publisher signs the artifact, verify it. The OpenSSF Model Signing project, which builds on Sigstore, exists for this. A signature proves who published the file and that nobody changed it afterward. It does not prove the publisher's training data was clean, and that distinction matters.

The second method is to treat model files as executable code, because some of them are. Dennis Actual asked me to define pickle files first, since we'll be discussing them.

A pickle file is Python's way of saving a live object to disk so it can be loaded again later. Pickling converts the object into a stream of bytes, and unpickling turns those bytes back into the object. In machine learning, people use it to save a trained model, so the training work doesn't have to be repeated. That convenience is the problem. Unpickling can run code, because the file can tell Python which function to call while it rebuilds the object. Python's own documentation says to only unpickle data you trust. So loading a pickle file from a stranger is closer to running their program than opening their data.

PyTorch checkpoints and some other model formats are saved this way. So prefer the SafeTensors format, which was designed to prevent arbitrary code execution. The Transformers library requires you to pass trust_remote_code equals true before it will run a repository's own custom Python, so don't set it on any model whose code you haven't reviewed. Scan whatever you can't convert, using a tool like picklescan or Protect AI's ModelScan, and make that scan a step in CI that blocks the pipeline on a hit. Be honest about scanner limits, though. A scanner finds known bad patterns. Run first-time model loads in a sandbox with no network access and no cloud credentials, because that's what limits the damage when the scanner misses something.

The third method is to gate what flows into fine-tuning and RAG. Treat write access to a training corpus or a vector store like write access to production, because it is. Keep an allowlist of approved sources. Tag every document with its source, and keep those tags attached through chunking and embedding. I went deep on retrieval provenance in the Agent Audit Trails video, so watch that one for how to trace an answer back to a source document. Put new or low-trust sources into a quarantine collection that gets reviewed before it's searchable. Run deduplication and statistical outlier checks on incoming data. The OWASP AI Exchange lists data quality control as a control for this, and it also lists data segregation, which means the training and retrieval stores live in their own network zone and the scraper that feeds them doesn't hold credentials to anything else.

I'd run that third method against your RAG system first. Your retrieval sources typically change far more often than your training data does, so there are more chances for something bad to get in, and a poisoned document takes effect the moment it's indexed. The good news is that cleanup is simple. Remove the document and the poison is gone from the answers. A poisoned training set is the opposite. Deleting the bad data afterward doesn't undo what the model already learned, so you'd have to retrain. That's why the gate matters most before the training run.

The fourth method is to make behavior tests a release gate. Benchmark scores won't reliably catch a backdoor. So compare each new model or fine-tune against the previous approved version on a fixed regression suite of your own prompts, including prompts that touch the tools and data your system has access to. Look for new refusals, shifts in tone, and unexpected URLs or commands in outputs. Add probing with an open-source scanner like garak, and add red team prompts based on what your application can actually do. And keep expectations realistic. A backdoored model can behave normally until its trigger appears, so a clean test run lowers your risk and does not prove the model is clean. That's the argument for the first three methods, since they stop poison from getting in at all.

The fifth method is to know what you're running. Keep an inventory of every model, dataset, and retrieval source in production, with its owner, origin, version, and hash. A machine-readable format helps. CycloneDX supports an ML bill of materials that records datasets and models along with their provenance. Then ask your suppliers for evidence. Model cards and dataset lineage are a start, and so are third-party audit reports and contract terms that say what they verified. If a vendor can't tell you where the training data came from, you've learned something about the risk. Yes, configuration control and data management are worth the overhead.

Once controls are in place, you still need signals that something got through. Here's what I'd watch. A checksum that no longer matches an approved dataset. A model that cites domains nobody approved. Retrieval results that drift, where queries start pulling documents from a source that rarely appeared before. Tool call arguments that fall outside the expected pattern. A behavior change that lines up with a model update or a new data load. And any model output that suddenly tries to trigger a shell command or an unexpected API call. Write those down as alerts, with an owner, so they don't remain a list in a slide.

There's a governance piece too, and it's where a lot of programs stall. For each of these risks, someone has to pick a treatment. There are four standard options. Mitigate means you add the controls I just covered. Transfer means contractual terms and a hosted provider that carries part of the burden, though you still own the outcome. Avoid means you decide not to fine-tune on a scraped dataset you can't verify, or not to deploy an open model whose training lineage you can't confirm. And accept is a legitimate answer, for a low-stakes internal tool working on public data, as long as someone signs off on it and writes it in the risk register. Also write down who is responsible for what between your team and the model provider. A responsibility matrix, such as a RACI chart, makes that visible before an incident forces the question.

By the way, RACI is a simple chart that assigns every task to people by role. The letters stand for Responsible, Accountable, Consulted, and Informed. Responsible is whoever does the work. Accountable is the one person who answers for the result and has the final say. Consulted are the people whose input you get before a decision, and Informed are the people you tell afterward. For this topic, the rows would be tasks like approving a new model, vetting a dataset, or responding to a poisoning report. The columns would be your data science team, security, the model provider, and whoever hosts it. The point is that every task has exactly one accountable owner, so nothing falls into the gap between your team and the vendor.

The OWASP AI Exchange also lists some research-grade defenses, such as poison-robust training and model ensembles. If you train your own models, they're worth reading about. For most teams here, the controls that move the needle are the dull ones, the pinning, the scanning, and the gate on who can write to the corpus.

If you can only do two things this quarter, I'd do these. First, stop loading unpinned models and pickle files from public hubs, which means pin revisions, switch to SafeTensors, and scan the rest. Second, find out who and what can write to your RAG sources and your fine-tuning data, and cut that list down. Those two don't need a research team, and they close the easiest paths in.

Here's a question to take back to your environment. If someone changed one document in your knowledge base tonight, how long before you'd know, and who would find out first? Drop your answer in the comments if you can share that.

## 6. Sources

OWASP GenAI Security Project, Top 10 for LLM Applications 2026 (repository, 2026/final): https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/tree/main/2026/final
OWASP GenAI, 2026 announcement: https://genai.owasp.org/2026/09/01/owasp-genai-security-project-unveils-2026-top-10-for-llm-applications-new-agent-control-standard-and-sponsors-as-community-tops-30000-members/
OWASP GenAI, Top 10 for LLM Applications 2025 list: https://genai.owasp.org/llm-top-10/
Carlini et al., Poisoning Web-Scale Training Datasets is Practical: https://arxiv.org/abs/2302.10149
Anthropic, UK AI Security Institute, Alan Turing Institute, A small number of samples can poison LLMs of any size: https://www.anthropic.com/research/small-samples-poison
Python documentation, pickle: https://docs.python.org/3/library/pickle.html
Hugging Face Transformers, SECURITY.md: https://github.com/huggingface/transformers/blob/main/SECURITY.md
Hugging Face Transformers, model loading docs: https://huggingface.co/docs/transformers/main_classes/model
Sigstore blog, Practical Model Signing with Sigstore: https://blog.sigstore.dev/model-transparency-v1.0
OpenSSF model signing repository: https://github.com/sigstore/model-transparency
picklescan: https://github.com/mmaitre314/picklescan
Protect AI, ModelScan: https://github.com/protectai/modelscan
NVIDIA garak: https://github.com/NVIDIA/garak
DVC, getting started: https://doc.dvc.org/start
CycloneDX, ML-BOM: https://cyclonedx.org/capabilities/mlbom/
OWASP AI Exchange, AI security matrix: https://owaspai.org/goto/aisecuritymatrix
NIST, risk response: https://csrc.nist.gov/glossary/term/risk_response

## Check line

Claims and commands checked against the pages above on 2026-10-26. Command flags in section 2 were taken from each project's own documentation on that date and were not run. Not fully read: the text inside the OWASP 2026 LLM04 and LLM05 entries, and part of the OWASP AI Exchange page.

## Erratum note

If anything in this guide is wrong or goes out of date, corrections will be listed here with the date. Tool options change, so check each project's documentation before relying on a command.

## License

This guide is licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/
