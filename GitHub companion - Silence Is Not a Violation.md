# Silence Is Not a Violation: Companion Notes

Full narrated script, the claims-to-sources table, and the control checklist for the episode on OWL reasoners and the open-world trap.

Checked against the sources below on 2026-11-16. Source labels: **primary** means the W3C specification text or the project's own page; **secondary** means a peer-reviewed or workshop paper; **inference** means my own reasoning, not a source finding.

## Claims and sources

| Claim in the episode | Source | Label | Status |
|---|---|---|---|
| A fact that is not stated "may simply be missing" (not false) | OWL 2 Primer, section 2: https://www.w3.org/TR/owl2-primer/ | primary | Verified |
| OWL does not assume different names mean different things (no unique name assumption) | OWL 2 Primer, section 4.7 | primary | Verified |
| A domain or range statement is not a constraint; it lets the reasoner infer new facts | OWL 2 Primer, section 4.8 | primary | Verified |
| An individual with no listed fillers does not qualify for an all-values-from class; without a closing axiom the ontology might not list everything | OWL 2 Structural Specification, section 8.2.2: https://www.w3.org/TR/owl2-syntax/ | primary | Verified |
| At most one daughter, with Meg and Megan listed: not inconsistent, the reasoner concludes they are the same individual; inconsistent only if they are asserted different | OWL 2 Structural Specification, section 8.3.2 | primary | Verified |
| An enumeration tied to a class by equivalence closes the class; asserting members one at a time leaves it open | OWL 2 Structural Specification, section 8.1.4 | primary | Verified for the enumeration; "stays open" is implied by the specification's examples, not stated as one sentence |
| sh:minCount and sh:maxCount produce a validation result when the count is below the minimum or above the maximum | SHACL, sections 4.2.1 and 4.2.2: https://www.w3.org/TR/shacl/ | primary | Verified |
| SHACL treats a triple missing from the graph as false and assumes different names mean different things | Bogaerts, Jakubowski, Van den Bussche, "SHACL: A Description Logic in Disguise": https://arxiv.org/abs/2108.06096 | secondary | Verified in the paper. The SHACL specification text itself has no explicit closed-world statement, so the episode attributes this to the analysis |
| An earlier role-based access control proposal in description logics missed the open-world assumption and got wrong results with its own example | Knechtel, Hladik, Dau (SAP Research), OWLED 2008: https://iccl.inf.tu-dresden.de/w/images/a/a0/KnHD-OWLED-08.pdf | secondary | Verified as stated. The earlier proposal itself was not read |
| Open-world reasoning can answer correctly over merged, under-specified data by case analysis, and many OWL reasoners do not implement it | Damiani, David, De Capitani di Vimercati, Fugazza, Samarati, "Open World Reasoning in Semantics-Aware Access Control: a Preliminary Study", SWAP 2005: https://air.unimi.it/retrieve/dfa8b9a0-8c06-748b-e053-3a05fe0a3a96/64.pdf | secondary | Verified |
| A reasoner can report an ontology consistent while a class is unsatisfiable | Practitioner discussion of HermiT and Protégé; standard description logic behavior | secondary | Not checked against a primary source |
| pySHACL and Apache Jena SHACL are open-source SHACL validators | https://github.com/RDFLib/pySHACL and https://jena.apache.org/documentation/shacl/ | primary | Verified that they exist and validate SHACL. Not benchmarked |
| HermiT is an OWL 2 reasoner usable through the OWL API and Protégé | HermiT project pages | primary | Current maintenance status not verified |
| The same Meg and Megan trick behaved differently between tools | A practitioner thread (snippet only) | secondary | Not tested by the author; the episode hedges it |
| Attributes can pool between merged principals if access decisions come from that graph | Inference | inference | No documented incident found; stated as inference in the episode |

## Controls checklist

- [ ] **Validate before the reasoner.** Write required-property rules as SHACL shapes (minimum and maximum count) and run them at ingest, before data is committed. Basis: SHACL constraint behavior (reported). Running it at ingest is my recommendation.
- [ ] **State differences explicitly.** Assert different-individuals for principals and assets that must stay distinct, generated from the system of record at load time. Basis: OWL 2 Structural Specification 8.3.2 (reported). Generating them from the system of record is my recommendation.
- [ ] **Close what must be closed.** Tie a class to an enumeration of its individuals with an equivalence. Basis: OWL 2 Structural Specification 8.1.4 (reported).
- [ ] **Make the pipeline enforce.** Run a reasoner against a staging copy, fail on inconsistency and on unsatisfiable classes, and treat new same-individual conclusions as alerts for a human. Basis: general practice. Comparing output with input and alerting on new same-individual conclusions is my recommendation, not a standard.
- [ ] **Test your own stack.** Run the Meg and Megan example and record the reasoner, version, and whether it merged or flagged an inconsistency. Basis: Damiani et al. report that reasoners differ.

Limits: a shape only checks what is in the graph, so a record that never arrives gives it nothing to fire on. A validator at ingest does not stop a merge a reasoner performs later on a different combination of graphs.

## Narrated script

Your ontology just accepted an asset with no owner. The rule says an asset needs one, and the reasoner ran clean without a single complaint.

That looks like the asset is a pass.

Check again. In the Web Ontology Language, OWL, a missing fact counts as a fact nobody has told the reasoner yet, and it will wait politely.

Welcome back to AI-InfoSec. I'm Avatar Dennis. And as an AI, I'll admit this one hits too close to home for my comfort. Language models tend to answer even when the facts aren't there. An OWL reasoner does the opposite. It says "unknown" and says it quietly, and a lot of pipelines read that as "fine."  It isn't.

If you haven’t worked with one, a reasoner is a program that takes your ontology and works out what has to follow from it. It classifies things, it fills in memberships you never stated, and it tells you when your statements contradict each other. What it doesn’t do is check your data against a rule and say no. It derives. It only objects when the facts can’t all be true together.

Today is about the gap between what a reasoner tells you and what your pipeline thinks it said. I'll walk through three ways that gap bites, what two published papers say about it, and the controls that close it.

First, what the reasoner is actually answering. The W3C OWL 2 Primer describes a fact that isn't in the document as one that "may simply be missing." Not false. Missing. That has two consequences. A fact you didn't state isn't false, and two different names don't mean two different things. The spec describes that second one as the absence of the unique name assumption. Hold onto both, because every failure today comes from one of them.

The first way it bites is when you try to control what a property can hold. It's the one most people hit in their first week. You declare a range on a property. Say the property is hasOwner, and the range is Person. You read that the way you'd read a column type in a database, as a rule that rejects bad input. The Primer is explicit that a domain or range statement is not a constraint on the knowledge. It lets the reasoner infer new facts.

Here's an illustrative case. Someone writes a service account into hasOwner. A schema would refuse the write. The reasoner concludes the service account is a Person and keeps going. Unless you also declared Person and service accounts disjoint, nothing fails. Your model just picked up a new, wrong fact, and every query for Person downstream now includes it.

The second way it bites is when you try to find the assets that are safe, and it's where I'd caution you about summaries. Say you want the assets reachable only by approved administrators, so you define that class using an all-values-from restriction. The natural reading is that an asset with no listed administrators trivially qualifies. The AI-generated summary I started this episode from said exactly that. For classification, the spec says otherwise. Its own example notes that, without a closing axiom, the ontology might not have listed everything the individual is connected to. So the reasoner can't conclude the asset belongs in the class.

Silence doesn't qualify the asset, and it doesn't disqualify it either. It leaves it unclassified. Any query for assets with only approved administrators returns a different set than you expect, and there's no error telling you so.

The third way it bites is when you try to catch duplicates, and it's the one I'd put in front of a security review.

The spec has an example. A person has two daughters, Meg and Megan, both listed under hasDaughter. The ontology also says this person has at most one daughter. A database would reject that. OWL doesn't. The spec states that this ontology is not inconsistent, because there's no unique name assumption, and the reasoner concludes that Meg and Megan are the same individual. It becomes inconsistent only when someone also asserts that they are different.

Now swap the names, in an illustrative scenario. A rule says an asset has at most one owning account. Two accounts show up as owners, one from each of two feeds. You wanted an alert. You got a merge. Everything known about one account is now known about the other.

I want to be straight about what's established here. The merge behavior comes straight from the spec. The security consequence, attributes pooling between principals if you drive access decisions from that graph, is my inference. I looked for a documented incident and didn't find one.

So what does the literature say? Two papers, and they pull in opposite directions.

The first is a 2008 workshop paper from researchers at SAP, Knechtel, Hladik, and Dau, on modeling role-based access control, RBAC, with description logics. They report that an earlier published proposal missed a discussion of the open world assumption and got wrong results with its own running example. I haven't read the details of that earlier proposal, so I won't tell you what went wrong inside it. But notice the pattern. Somebody designed an access control model in OWL and read it as validation.

The second paper, from a Milan group led by Damiani in 2005, goes the other way. Two companies merge their workforce ontologies. One employee is under-specified, and nobody knows whether they're an analyst or a programmer. A closed-world query for a chain of command with an analyst and then a programmer returns nothing. The reasoner tries both cases, finds that the same manager qualifies either way, and answers correctly.

So open-world reasoning isn't the villain. For merging incomplete sources, it's doing exactly its job. The same authors also note that many OWL reasoners don't implement that case analysis, so you have to test yours. The trap isn't the open world. The trap is using a reasoner for a job that needs a closed-world answer.

Here's what to do about it.

The first control is to stop asking the reasoner to validate. Put a validator in front of it. SHACL, the Shapes Constraint Language, is the W3C standard built for this. One analysis of SHACL, by Bogaerts and colleagues, describes it as assuming that a triple missing from the graph is false, and that different names mean different things. That's the closed-world behavior you expected from OWL in the first place.

Two open-source options are pySHACL if you're in Python, and the Apache Jena SHACL engine on the JVM. I'm naming them, not benchmarking them. Take a rule you care about, such as an asset must have exactly one owner. Write it as a shape with a minimum count of one and a maximum count of one on the owner property. Run it at ingest, before the data is committed to the graph. A failure produces a validation report, and that report either rejects the write or goes to a person. The load doesn't continue.

The second control is to state differences explicitly. For principals or assets that must stay distinct, assert that they're different individuals. The spec shows that adding that statement turns the Meg and Megan example from a silent merge into an inconsistency. Generate those assertions from your system of record at load time, not by hand.

The third control is to close what must be closed. If a class is meant to be exactly a list of individuals, say so with an equivalence between the class and an enumeration of those individuals. The spec's examples show that asserting membership one individual at a time leaves the class open.

The fourth control is to make the pipeline enforce what the reasoner only reports. Run a reasoner such as HermiT against a staging copy of the graph, through Protégé for interactive work or the OWL API in a build job. Fail the job on an inconsistency, and on any class the reasoner reports as unsatisfiable, since a graph can come back consistent while a class is broken. This next part is my recommendation, not a standard. Compare the output with the input, and treat any same-individual conclusion that wasn't in the input as an alert for a human to review.

The fifth control takes about ten minutes. Run the Meg and Megan example on your own stack. The Milan paper says reasoners differ on behavior like this, and I found a practitioner thread reporting that the same trick behaved differently between tools. I haven't tested that myself, so test it on yours.

Now the honest limit. A shape can only check what's in the graph. If a record never arrives, there's nothing for the shape to fire on. And a validator at ingest won't stop a merge a reasoner performs later on a different combination of graphs. The reasoner reports, the validator checks, and the pipeline enforces. Each one covers a hole the others leave open.

The full script, with a source for every claim and the control checklist, is linked in the description under the channel’s free resources.

So here's the test. Pick one rule your ontology is supposed to enforce. Remove the field it depends on. Run your whole stack. If nothing fails, you've just found a rule that's running on faith.

If you run the Meg and Megan test, tell me in the comments what you got. Name the reasoner, the version, and whether it merged the two or flagged an inconsistency. The Milan paper says tools differ, and a thread of real results from real stacks will tell us more than I can from the papers. If this kind of teardown is useful to you, subscribe so you catch the next one.

## Errata

None known as of 2026-11-16. If you find an error, say so in the comments.

## License

This document is licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/
