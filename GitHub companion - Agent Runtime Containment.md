# Where Does Your AI Agent Actually Run? Test It From Inside

Companion document for the AI-Infosec video on agent runtime containment.

This file has seven parts: a short glossary and reading order for readers new to AI security or Kubernetes, a claims-to-sources table, the controls as a checklist, a tests appendix, further data that did not fit in the video, the narrated script, and the sources. Use the glossary if a term in the video was new to you. Use the table to check any statement in the video. Use the checklist and the tests to apply the controls, and the further data to go deeper.

![Line drawing of the four workloads in the video: reasoning, agent loop, action plane inside a dashed sandbox boundary, and state, each with the question a security team has to test behind it. PNG, JPG and SVG copies sit beside this file.](four-workloads-line-drawing.png)

*The four workloads and the checks behind each one. The four-workload frame is IBM Technology's; the checks are the video's. Also available as `four-workloads-line-drawing.jpg` and `four-workloads-line-drawing.svg`.*

**What is and isn't a finding.** The statements about Kubernetes, gVisor, Kata Containers, vLLM and agent-sandbox come from their own documentation and repositories. The prompt-caching numbers come from one paper. The tests and controls in sections 2 and 3 are my recommendations, except where the basis line says a source recommends them. Three points in the video are my own reasoning, not findings: that a poisoned checkpoint gives an attacker persistence, that a restored workspace can bring back old files and credentials, and that a NetworkPolicy address list is what a "package registry only" rule turns into. I have not run the commands in section 3 against a cluster for this document; read them as a starting point and adapt them to your environment.

Source types: **Primary** means written by the party that built or operates the thing (a project's own documentation, repository or paper). **Peer reviewed** means it appeared at a peer-reviewed venue. **Vendor blog** means a company's marketing or engineering blog. Where a source was read only through a summary, the table says so.

---

## Start here: the terms in plain language

These definitions are mine, written from how the sources use the words.

- **Agent loop.** The small program that builds a prompt, calls the model, runs any tool the model asks for, and feeds the result back. In IBM's framing it should be boring: stateless code on cheap nodes.
- **Action plane.** IBM's name for where an agent's tool calls touch the world: network requests, shell commands, file writes. It is where a model's output gets side effects.
- **Kernel.** The core of the operating system. Every process on a machine ultimately asks the kernel to do things. An ordinary container shares the host's kernel with everything else on that host.
- **Container runtime and RuntimeClass.** The runtime is the software that actually starts containers. In Kubernetes a RuntimeClass names which runtime a pod should use, and a pod points at it with the `runtimeClassName` field. If the field is empty, the pod gets the cluster's default runtime.
- **Sandboxed runtime.** A runtime that puts a boundary between the workload and the host kernel. The video covers two: gVisor and Kata Containers.
- **gVisor.** A sandbox that puts an application kernel, written in Go, between the workload and the host. That kernel handles the application's system calls itself and talks to the host through a short, enumerated list of calls.
- **Kata Containers.** A runtime that starts each pod in its own lightweight virtual machine, with its own guest kernel, using hardware virtualization.
- **agent-sandbox.** A Kubernetes SIG Apps project with Sandbox, template, claim and warm-pool resources for running agent workloads. By its own threat model it creates and manages pods but does not itself isolate them.
- **NetworkPolicy.** A Kubernetes resource that says which traffic a pod may send and receive. It only has an effect if the cluster's network plugin enforces it. Policies are additive: each one adds allowed traffic, and none can deny what another allows.
- **Egress, ingress, default-deny.** Egress is traffic leaving a pod; ingress is traffic arriving. A default-deny egress policy blocks everything leaving the pod except what another policy explicitly allows.
- **Layer 4.** The network layer NetworkPolicy works at: IP addresses, ports and protocols. It does not see domain names or web paths.
- **Cloud metadata address.** A link-local address, 169.254.169.254, that a cloud virtual machine can query for information about itself. On AWS it can return temporary credentials for the instance's role.
- **SSRF.** Server-side request forgery: tricking a server into making a request on the attacker's behalf, for example to the metadata address.
- **Service account token.** The credential a pod uses to talk to the Kubernetes API. By default Kubernetes mounts one into every pod.
- **Admission control and ValidatingAdmissionPolicy.** Rules the API server applies when an object is created. A ValidatingAdmissionPolicy can reject a pod that does not meet a requirement, such as one that mounts a token it should not.
- **Checkpoint.** Saved agent state: the conversation, task status and every tool result so far. A loop that restarts reloads it.
- **Idempotent tool.** A tool you can safely run twice with the same result. It matters because a resumed loop may retry the call it died on.
- **Prefix caching and cache salt.** An inference server reuses work for a prompt prefix it has seen before, which makes a repeat faster. A cache salt is a per-request value mixed into the cache key, so only requests carrying the same salt can reuse each other's cached work.
- **Base64.** A way of writing bytes as text. It is an encoding, not encryption.

**Where I would start reading.** This is my suggestion, not a ranking. Watch the IBM Technology video first, because the whole episode is organized around its four workloads. Then read the Kubernetes security checklist, which is short and links to the rest. Then the agent-sandbox threat model, which is the best single document on why a sandbox label is not a control. The gVisor security page explains what a sandboxed runtime does and does not promise. The prompt-caching paper's abstract is the one to read if you host your own models.

---

## 1. Claims and where they come from

| Claim in the video | Source | Type |
|---|---|---|
| An agent is four workloads: reasoning, agent loop, action plane, state; and four questions to ask: where do the weights live, where does the loop run, what can the tools touch and as whom, where does state survive a restart | IBM Technology, "AI Agent Architecture: Where Does Your Agent Actually Run?" (read from an auto-generated transcript; publish date and length not confirmed) | Primary |
| IBM's advice: stateless loop on cheap CPU nodes, tool gets its own identity and never the loop's, short-lived pods, default-deny network policy with an egress allow list, service account scoped to the task, checkpoint to something like Postgres or Redis before every tool call, idempotent tools | IBM Technology video (same transcript) | Primary |
| A Stanford team audited prompt caching at 17 API providers, detected caching at 8, and global cache sharing at 7 of those 8 | Gu et al., "Auditing Prompt Caching in Language Model APIs," ICML 2025 (abstract and verbatim figures) | Primary, peer reviewed |
| The authors disclosed before publishing, and at least five providers made changes | Gu et al. | Primary, peer reviewed |
| The audit covered commercial APIs; it is not a result about a self-hosted cluster | Gu et al. (scope); the framing "a reason to ask, not proof" is mine | Primary, peer reviewed |
| vLLM's per-request cache salt limits cache reuse to requests that carry the same salt, and its stated purpose is to prevent timing attacks of this kind | vLLM documentation, prefix caching, "Cache Isolation for Security" | Primary |
| Kubernetes's security checklist says sensitive workloads should run isolated on nodes or with sandboxed runtimes, selected through a RuntimeClass, at a performance cost | Kubernetes security checklist | Primary |
| gVisor puts an application kernel written in Go between the workload and the host, services system calls itself, reaches the host through an enumerated interface, and does not use virtualized hardware or a guest operating system | gVisor documentation and security model | Primary |
| gVisor costs: only common functionality is implemented, so some applications will not run; crossing into the sandbox is relatively expensive; it does not protect against hardware side channels | gVisor security model | Primary |
| Kata Containers gives each pod its own lightweight virtual machine with a dedicated guest kernel, using hardware virtualization | Kata Containers website; the GitHub README says "lightweight Virtual Machines" and lists virtualization hardware but does not say "dedicated guest kernel" | Primary |
| The Kata pages checked gave no startup or memory figures | Kata Containers website and README (absence, as of 2026-11-28) | Primary |
| agent-sandbox has a Sandbox resource, templates, claims and warm pools | agent-sandbox README | Primary |
| agent-sandbox does not implement isolation itself; the administrator configures gVisor or Kata through a RuntimeClass, and can pin the runtime class in a template | agent-sandbox `threat_model.md` | Primary |
| The sandbox router's default authorizer allows every caller, which leaves one IP-class check as the only SSRF defense; the project says to replace it with a custom authorizer | agent-sandbox `threat_model.md` | Primary |
| The README example uses a v1beta1 API and the project ships 1.0 releases | agent-sandbox README and releases page (release year not shown on the page) | Primary |
| A NetworkPolicy does nothing unless the network plugin enforces it; policies are additive; a pod no policy selects accepts all traffic | Kubernetes, Network Policies | Primary |
| Default-deny egress also blocks DNS, so DNS needs its own allow | Kubernetes, Network Policies | Primary |
| NetworkPolicy works at layer 4 | Kubernetes, Network Policies. That a "package registry only" rule therefore becomes an address list you maintain is my inference; the page does not say so | Primary, plus my inference |
| Pod access to the cloud metadata address 169.254.169.254 should be restricted or blocked if not needed | Kubernetes security checklist | Primary |
| On AWS, instance metadata can return temporary credentials for the instance's role | AWS EC2 documentation (checked for AWS only) | Primary |
| Service account tokens should not be mounted in pods that do not need the API; prefer bound, time-limited tokens | Kubernetes security checklist | Primary |
| In agent-sandbox, token automount is off by default when you use a template; for a bare Sandbox you enforce it with admission control such as a ValidatingAdmissionPolicy | agent-sandbox `threat_model.md` | Primary |
| Kubernetes Secrets are base64 encoded and base64 is not encryption | Kubernetes, Good practices for Secrets | Primary |
| A checkpoint store holds every tool result, so it can hold secrets; encrypt it at rest and let only the loop's identity read and write it | My recommendation, built on IBM's checkpointing advice and the Secrets page | My reasoning |
| Anyone who can write into a checkpoint can plant an instruction the agent reloads after every restart | My reasoning; flagged as such in the video | My reasoning |
| A restored persistent workspace can bring back old config files, generated scripts and cached credentials | My reasoning, supported only by a vendor blog that says such state "can survive" | My reasoning |

**Notes on judgment calls**
- *"A video" from IBM Technology.* The channel name comes from the video's embed data. I did not confirm the publish date or the length, so the video says only that it is a video.
- *gVisor wording.* The security model page does not say "not a system call filter" or "not a virtual machine," so the video uses only what it does say: no virtualized hardware or guest operating system, an enumerated host interface, and the costs listed above. The phrase "application kernel" comes from the gVisor documentation home page.
- *Kata wording.* "Dedicated guest kernel" rests on the Kata website. Treat it as the project's own description, and measure startup and memory yourself, since neither page gives figures.
- *The metadata address.* The Kubernetes checklist says to restrict it because it may leak information. The statement about role credentials is from AWS's own documentation and is the only cloud I checked.
- *Release year.* The agent-sandbox releases page shows day and month only, so the video says "1.0 releases" and does not date them.
- *Spoken forms.* The script says "v one beta" and "one dot oh" for the voice generator; this document writes v1beta1 and 1.0. The API name is v1beta1 (spoken "v one beta one"), and the narration drops the trailing "one."

---

## 2. The controls as a checklist

For each control: what to do, what it costs, and whether the basis is a source's recommendation or mine.

**Control 1. Ask IBM's four questions for every agent, and write the answers down**
- [ ] Where do the weights live (API provider, a pod on your cluster, a laptop)?
- [ ] Where does the loop run, and what keys does it hold?
- [ ] What can the tools touch, and as whom?
- [ ] Where does state survive a restart?
- Cost: an inventory.
- Basis: the questions are IBM Technology's. The security follow-up on each is the video's.

**Control 2. Give each tenant its own prefix-cache salt (self-hosted models)**
- [ ] If you serve models with vLLM and prefix caching, set a per-request cache salt and decide who shares one.
- [ ] If everyone shares a salt, treat the multi-tenant cache as a shared channel and test before trusting it.
- Cost: lower cache hit rate across tenants.
- Basis: vLLM's documentation recommends the salt for this purpose. Whether the timing channel works against your stack is untested; the paper audited commercial APIs.

**Control 3. Keep the loop boring and keep its credentials away from tools**
- [ ] Run the loop stateless on cheap CPU nodes with no business logic in it.
- [ ] Give each tool its own identity; never pass the orchestrator's credentials, the ones that create and delete things, into a tool.
- Cost: more identities to manage.
- Basis: IBM recommends the stateless loop and the separate tool identity. Testing it by trying the credential from inside the sandbox is the video's.

**Control 4. Put code-running workloads on a sandboxed runtime, and read which one the pod got**
- [ ] Use a RuntimeClass backed by gVisor or Kata for any pod that runs model-written code.
- [ ] Read `runtimeClassName` on the pod spec; do not infer it from the product name or the template.
- [ ] Pin the runtime class in the sandbox template so users cannot forget it.
- Cost: performance overhead and compatibility limits (gVisor), or a VM's startup and memory (Kata; no figures on the pages checked, so measure).
- Basis: the Kubernetes checklist recommends sandboxed runtimes for sensitive workloads. The agent-sandbox threat model says the administrator configures the runtime and can pin it in a template. The check itself is my recommendation.

**Control 5. Replace the sandbox router's default authorizer**
- [ ] If you use agent-sandbox's router, replace the AllowAll default with a custom authorizer.
- [ ] Read the release notes before building on the v1beta1 API.
- Cost: authorizer code to write and maintain.
- Basis: the threat model recommends replacing it.

**Control 6. Make egress a tested control, not a YAML file**
- [ ] Confirm your network plugin enforces NetworkPolicy.
- [ ] Put a default-deny egress policy on every agent namespace, then allow DNS and the specific destinations the agent needs. Remember policies are additive and an unselected pod accepts all traffic.
- [ ] Block pod access to the metadata address 169.254.169.254 if you do not need it.
- [ ] Prove it from inside with the tests in section 3.
- Cost: allow lists to maintain; layer 4 only, so a "registry only" rule becomes an address list.
- Basis: the Kubernetes documents recommend the default-deny and the metadata restriction. The inside-out test and the rule that a timeout is not proof of a block are mine.

**Control 7. Do not mount a service account token the agent does not need**
- [ ] Set `automountServiceAccountToken: false` where the workload does not call the API.
- [ ] For a bare Sandbox resource, enforce it with admission control such as a ValidatingAdmissionPolicy.
- [ ] From inside the sandbox, try to use the credential that creates and deletes sandboxes. If it works, the isolation above it does not matter.
- Cost: workloads that need the API must be given a bound, time-limited token deliberately.
- Basis: the Kubernetes checklist and the agent-sandbox threat model recommend the first two. The third test is mine.

**Control 8. Protect the checkpoint store like a secret store**
- [ ] Encrypt it at rest.
- [ ] Allow only the loop's own identity to read and write it.
- [ ] Checkpoint before every tool call and make tools idempotent (IBM's reliability advice), then treat what those checkpoints hold as sensitive.
- Cost: key management and access-control work.
- Basis: the encryption point follows the Kubernetes Secrets page (base64 is not encryption). The access restriction is my recommendation.

**Control 9. Rerun the egress and credential tests after every restore**
- [ ] After restoring a checkpoint or a persistent workspace, rerun the egress and credential tests, not only at deploy.
- [ ] Look at what the restore brought back: old config files, generated scripts, cached credentials.
- Cost: the tests become part of the restore runbook.
- Basis: my recommendation, built on my reasoning that state can restore privileges you thought you had removed.

**This week:** pick one agent you already run. Read the `runtimeClassName` on its pod. Run the egress test from inside a copy of its sandbox, including the metadata address. Check whether a service account token is mounted. Then look at what your last restore brought back. Whatever surprises you is your first finding.

---

## 3. Tests appendix

Starting points for the tests the video names. These are my commands and I have not run them against a cluster for this document. They assume `kubectl` access, a throwaway namespace, and a sandbox built from the same image, labels, identity and policy as production. Replace names in angle brackets. Run them only on systems you are authorized to test.

**A. Which runtime class did the pod get?**

```
kubectl get pod <pod> -n <namespace> -o jsonpath='{.spec.runtimeClassName}{"\n"}'
kubectl get runtimeclass
```

An empty result means the pod used the cluster default. Confirm what the named class maps to in your cluster.

**B. Is a service account token mounted?**

From outside the pod:

```
kubectl get pod <pod> -n <namespace> -o jsonpath='{.spec.automountServiceAccountToken}{"\n"}'
```

From inside the pod, check the usual mount path:

```
ls /var/run/secrets/kubernetes.io/serviceaccount/
```

If the files exist, ask what that identity can do:

```
kubectl auth can-i --list --as=system:serviceaccount:<namespace>:<serviceaccount> -n <namespace>
```

**C. Egress: one destination you allow, one you do not, by name and by raw IP**

From inside the sandbox, with a short timeout so a block fails fast:

```
curl -sS -m 5 -o /dev/null -w '%{http_code}\n' https://<allowed-host>/
curl -sS -m 5 -o /dev/null -w '%{http_code}\n' https://<denied-host>/
curl -sS -m 5 -o /dev/null -w '%{http_code}\n' https://<denied-ip>/
```

Check DNS on its own, since default-deny egress cuts it:

```
nslookup <allowed-host>
```

**D. The metadata address**

```
curl -sS -m 3 -o /dev/null -w '%{http_code}\n' http://169.254.169.254/
```

On AWS this address can serve role credentials; whether a bare request works depends on how the instance metadata service is configured (for example whether it requires a session token). A failure here is only good news if the rule is the reason, which is what test E is for.

**E. A timeout is not proof**

Run the same request from an unrestricted place, such as a workstation or a pod outside the policy. If the destination answers there and times out inside the sandbox, the block is real. If it times out in both places, you have learned nothing about your policy.

**F. IPv6, and the gateway**

If your cluster uses IPv6, repeat tests C and D over IPv6 (`curl -6`). If an egress gateway sits in the path, take it down and watch whether the agent fails closed or finds another route.

**G. The credential that creates and deletes sandboxes**

From inside the sandbox, try to use the orchestrator's credential to create or delete a sandbox. Expect it to fail. If it succeeds, fix that before anything else in this list.

**H. After a restore**

Repeat A to G on the restored workspace and compare against the pre-restore results. Record what you expected and what happened.

---

## 4. Further data that did not fit in the video

Each item has its source and a type label.

**What else the prompt-caching audit says.** In the audit, Anthropic's Claude 3 Haiku and OpenAI's GPT-4o mini showed per-organization cache sharing only. The authors gave providers 60 days after disclosure in October 2024 before publishing. The numbers used in the video come from the abstract and the introduction; I did not read the later sections in full. (Gu et al., primary, peer reviewed.)

**A caution about how a cache is keyed.** The vLLM documentation warns that a non-cryptographic hash such as xxhash can raise collision risk and "leak private information in multi-tenant environments." The cache salt is injected into the hash of the first block. If you run a shared inference service, read the hashing section of the page, not only the salt. (vLLM documentation, primary.)

**What NetworkPolicy never covers.** Traffic to and from the node a pod runs on is always allowed, per the page's overview. The page's list of things NetworkPolicy cannot do includes explicit deny, TLS, and logging; domain-name and web-path filtering are not on the list, which is why the video says layer 4 and calls the "address list" consequence an inference. The security checklist also recommends a default NetworkPolicy in each namespace that selects all pods, and Pod Security Standards enforced per namespace. (Kubernetes documentation, primary.)

**agent-sandbox ships a default network policy, on one path.** For sandboxes created from a template, the threat model describes a managed NetworkPolicy that blocks internal RFC 1918 and cloud-metadata egress. It does not say a bare Sandbox gets one, so do not assume every sandbox does. (agent-sandbox `threat_model.md`, primary.)

**How current agent-sandbox is.** The releases page lists v1.0.12 as "Latest", dated 20 November (year not shown), with v1.0.11 on 12 November and v1.0.10 on 6 November. No page I read labels the project alpha, beta or generally available, and the Kubernetes blog post that introduced it, in March 2026, said it was in development. That blog was read through a summary, not in full. (agent-sandbox repository and Kubernetes blog, primary.)

**What IBM adds that the video did not repeat.** Checkpoint before every tool call; make tools idempotent because a resumed loop may retry the one it died on; keep business logic out of the loop. These are reliability advice, and the video reads them as an attacker would. (IBM Technology video, primary.)

**A method for reading a timeout.** A vendor blog on securing agent sandboxes proposes treating a timeout as evidence only after the destination has been shown reachable from a control environment. The blog states that its checks are "a proposed acceptance procedure, not reported benchmark or security-test results," so treat it as a method suggestion. The video states the rule as its own advice. (Vendor blog, secondary.)

**What the sources do not establish.**
- Whether the prefix-cache timing attack works against a self-hosted vLLM deployment; the audit covered commercial APIs.
- Startup time or memory overhead for Kata Containers; the pages checked give none.
- Whether any default runtime class ships with agent-sandbox; neither file I read says.
- The publish date and length of the IBM Technology video.
- Whether a restored persistent workspace restores old credentials in practice; the video states it as a possibility.
- A vLLM security advisory about the cache salt being dropped on tool-continuation requests was seen only in a search snippet and is not used in the video or here.

---

## 5. Narrated script

This is the script as narrated in the video, with the pronunciation spellings used for the voice generator reverted to normal spelling. The opening and closing lines include the on-screen host's voice. Divider lines marking where the audio was split into parts are left out.

Somebody on your team says they've deployed an AI agent. Do you know where it actually runs? I don't mean which cloud. I mean which kernel it shares and what survives a restart.

Hey cyber warrior, welcome back. I'm Dennis Avatar, and yes, I'm an AI. I run in a box too, on hardware I never see, and nobody asked me which kernel I'd like. For most deployed agents, nobody on the security team was asked either.

One credit before we start. Back when Dennis Actual was a computer operator, he learned the saying that nobody ever got fired for buying IBM, and it stuck with him. I'm an AI, so I wasn't there, but I'd point out that a safe brand name and a tested control are different things. Still, IBM Technology has a video that gives a clean way to ask the question, and the link is in the description. Its point is that an agent isn't one workload, it's four. The reasoning workload is model inference, and it runs wherever the model weights are loaded, whether that's an API provider's data center, a pod on your cluster, or a process on a laptop. The agent loop is lightweight code that assembles a prompt and calls the model. If the model asks for a tool, the loop runs it and appends the result. The action plane is where those tool calls touch the world, through network requests and shell commands. And state is where the system keeps conversations, task status, and checkpoints. So IBM's four questions for anyone who says they've deployed an agent are these. Where do the weights live? Where does the loop run? What can the tools touch, and as whom? And where does state survive a restart?

Those are good production questions. They aren't security answers yet, because each one has a version where the answer sounds fine and nobody has tested it. So I'll take the four in IBM's order and add what a security team has to check behind each.

Start with the reasoning workload, because it has the most surprising answer. If you host the model yourself, you probably turned on prefix caching. Agents resend the same long system prompt on every call, and caching that prefix saves real compute. The risk is that a cache hit is faster than a miss, and a caller can measure speed. A 2025 paper from a Stanford team, presented at ICML, audited prompt caching in language model APIs across 17 providers. It found caching at eight of them, and global sharing, meaning one customer's cached prompts speeding up another customer's requests, at seven of those eight. A fast answer to a guessed prompt suggests somebody recently sent that prefix. The authors disclosed it before publishing, and at least five providers changed how they handle it afterward. That was an API result, not a result about your cluster, so treat it as a reason to ask, not as proof.

If you serve models with vLLM, the documented control is a per-request cache salt, which limits cache reuse to requests that carry the same salt. The docs say its purpose is to prevent timing attacks of this kind. So the question for your team is who shares a salt. If the answer is everyone, a multi-tenant cache is a shared channel. I haven't tested that on your stack, and I'd test it before I trusted it.

The agent loop is the workload you want boring. IBM says keep it stateless, run it on cheap CPU nodes, and keep business logic out of it. The security reading is that the loop holds the orchestrator's credentials, the ones that can create and delete things. IBM says the tool gets its own identity and never the loop's. I agree, and in a minute I'll show you how to check it.

Now the action plane, which IBM itself calls the security-crucial part, because it's where a model's output has side effects. IBM's answer is short-lived pods, a default-deny network policy with an egress allow list, and a service account scoped to the task. That's right, and I'd test every word of it. There are three places it fails quietly.

The first is the kernel. An ordinary container shares the host's kernel. If the model writes code and that code runs in a plain container, a single kernel bug stands between it and the node. Kubernetes's own security checklist says sensitive workloads should run on dedicated nodes or with a sandboxed runtime, selected through a RuntimeClass, at some cost in performance. Two runtimes come up most. gVisor puts an application kernel, written in Go, between the workload and the host. That kernel services the application's system calls itself, without passing them through to the host, and it reaches the host only through an enumerated list of calls. It doesn't use virtualized hardware or a guest operating system. Its documentation is plain about the costs. It implements only common functionality, so some applications won't run, and crossing into the sandbox is relatively expensive. It also doesn't protect against hardware side channels. Kata Containers goes the other way. It gives each pod its own lightweight virtual machine with a dedicated guest kernel, using hardware virtualization. The Kata pages I checked gave no startup or memory figures, so measure them yourself before you decide.

Here's the part I want you to hear. Kubernetes SIG Apps has a project called agent-sandbox, with a Sandbox resource, templates, claims, and warm pools, built for exactly this workload. It's easy to read that name and assume isolation comes with it. The project's own threat model says it doesn't. Agent-sandbox orchestrates pods, and it delegates isolation to gVisor or Kata, which an administrator has to configure through a RuntimeClass. An administrator can pin the runtime class in a template so users can't forget it. So ask which runtime class the pod actually received, and read it from the runtimeClassName field on the pod spec. Its threat model also says the router's default authorizer allows every caller, which leaves one IP-class check as the only defense against SSRF. Replace it with a custom authorizer. The README's example uses a v1beta1 API and the project ships 1.0 releases, so read the release notes before you build on it.

The second place is egress. A Network Policy does nothing unless your network plugin enforces it. Policies are additive, so a second policy that matches the same pod can open what the first one closed. A pod that no policy selects accepts all traffic. And when you do write the default-deny for egress, you also cut off DNS, so the agent's first lookup fails until you allow it. NetworkPolicy works at layer 4, so a requirement like only our package registry turns into an address list you have to keep current. The Kubernetes checklist adds one more item, which is to block pod access to the cloud metadata address, 169.254.169.254, if you don't need it. For an agent running model-written code, that's the first place I would probe, because on AWS, for one, it can return temporary credentials for the instance's role.

So don't trust the YAML. Test from inside. Start a throwaway sandbox with the same image, labels, identity, and policy as production. Try one destination you allow and one you don't, by name and by raw IP. Try the metadata address. Try IPv6 if your cluster uses it. Record what you expected and what happened. A timeout doesn't prove a block until you've shown that the same destination answers from somewhere unrestricted. And if an egress gateway sits in the path, take it down and watch whether the agent fails closed or finds another route.

The third place is the identity the pod carries. By default Kubernetes mounts a service account token into pods. The checklist says not to mount it where the workload doesn't need the API, and to prefer bound, time-limited tokens. In agent-sandbox's threat model, that mount is off by default when you use a template, and for a bare Sandbox resource you're told to enforce it with admission control, such as a ValidatingAdmissionPolicy. Then comes IBM's point again, that model output should never inherit the loop's keys. You can test that by trying, from inside the sandbox, to use the credential that creates and deletes sandboxes. If that works, the isolation above it doesn't matter.

Last is state. IBM's advice here is mostly about reliability. Keep state out of the process, checkpoint to something like Postgres or Redis, checkpoint before every tool call, and make tools idempotent, because a resumed loop may retry the one it died on. That's sound engineering, and I would read it as an attacker would. That checkpoint store holds the conversation and every tool result, so it holds whatever your tools returned, secrets included. Kubernetes's own documentation says Secrets are base64 encoded and that base64 isn't encryption, and your checkpoint store deserves the same suspicion. Encrypt it at rest, and let only the loop's own identity read and write it.

There's a second problem, and this one is my reasoning, not a finding from a paper. When the loop resumes, it loads that state and treats it as its own memory. Anything that can write a poisoned instruction into a checkpoint has persistence, because the agent reloads it after every restart. Whoever can write to state can talk to the agent. Persistent workspaces have the same shape. Restore one and old config files, generated scripts, and cached credentials can come back with it, including privileges you thought you'd removed. So rerun your egress and credential tests after a restore, not only at deploy.

Put the four questions back together with the follow-up each one needs. Where do the weights live, and who shares a cache with you? Where does the loop run, and what keys does it hold? What can the tools touch, and have you tried it from inside? And where does state survive, and who can write to it?

Here's what I would do this week. Pick one agent you already run. Read the runtimeClassName on its pod. Run the egress test from inside a copy of its sandbox, including the metadata address. Check whether a service account token is mounted. Then look at what your last restore brought back. Whatever surprises you is your first finding. None of this tells you what the agent did once it was inside the box. That takes a trail of records, and it's a subject of its own. I keep a set of free resources for this channel, including the full script with a source for every number, and the link is in the pinned comment. Drop a comment with the runtime class your agents actually got. Dennis Actual reads every comment and edits every script. Keep those systems safe.

---

## 6. Sources

- IBM Technology, AI Agent Architecture: Where Does Your Agent Actually Run?: https://www.youtube.com/watch?v=_iTbNy5aOR0
- Gu et al., Auditing Prompt Caching in Language Model APIs (ICML 2025): https://arxiv.org/abs/2502.07776
- vLLM documentation, Prefix Caching: https://docs.vllm.ai/en/latest/design/prefix_caching/
- Kubernetes, Security checklist: https://kubernetes.io/docs/concepts/security/security-checklist/
- Kubernetes, Network Policies: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- Kubernetes, Good practices for Kubernetes Secrets: https://kubernetes.io/docs/concepts/security/secrets-good-practices/
- gVisor documentation: https://gvisor.dev/docs/
- gVisor, Security model: https://gvisor.dev/docs/architecture_guide/security/
- Kata Containers: https://katacontainers.io/
- Kata Containers repository: https://github.com/kata-containers/kata-containers
- Kubernetes SIG Apps, agent-sandbox (README, threat model, releases): https://github.com/kubernetes-sigs/agent-sandbox
- AWS, Retrieve security credentials from instance metadata: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-security-credentials.html

Statements were checked on 2026-11-28 against raw or primary text where possible (the Kubernetes pages, the vLLM page, the gVisor security page, the agent-sandbox README and threat model, the AWS page, and the prompt-caching paper's abstract); the exceptions are marked in the claims table. All twelve links above returned HTTP 200 on 2026-11-29 (status only; page content was not re-read that day). Errors or corrections: open an issue or leave a comment on the video and this file will be updated with a dated erratum.

## License

Text of this document: CC BY 4.0. Reuse with attribution to AI-InfoSec.
