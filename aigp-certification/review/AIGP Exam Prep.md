---
tags:
  - flashcards/aigp-certification
TARGET DECK: aigp-certification
---

AI-generated exam-prep flashcards for the AIGP (AI Governance Professional) certification, drawn from the `aigp-certification` Lesson Academy course (12 lessons, grounded in IAPP AIGP Body of Knowledge v2.1, effective 2 Feb 2026).

## Lesson 1 — Orientation: How the AIGP Exam Works

The AIGP exam scores 85 of its 100 questions and weights Domains III and IV heaviest — why should a self-studier resist spending the majority of study time on Domain I definitions? :: Because Domains III and IV together account for 42–50 of 100 questions (~half the exam) vs. Domain I's 16–20; Domain I is foundational but low-yield per study minute, and the BoK expects Apply/Analyze skill on III/IV scenarios, not just Domain I definition recall.

According to Bloom's Taxonomy, the AIGP exam concentrates on which two levels, and what does that mean for how you should study? :: Apply and Analyze — you need to recognize governance concepts operating inside realistic scenarios, not just define them, and not invent novel frameworks at the Evaluate/Create level. ~30% of questions are scenario-based specifically to test this.

You're budgeting your 165 exam minutes and wondering whether to skip questions that "feel like" one of the 15 unscored pilot items. Why is that a bad pacing strategy? :: You cannot identify which 15 of the 100 questions are unscored pilots during the exam — they're indistinguishable from the 85 scored ones — so budget time assuming every question counts.

Domain III and Domain IV each span roughly how many questions, and what does that number tell you about study-time allocation across this 12-lesson course? :: 21–25 questions each (42–50 combined, nearly half the 100-question exam) — study time should weight toward lessons 7–11 (Domains III/IV) rather than spreading evenly or over-indexing on Domain I's comfortable definitions.

## Lesson 2 — I.A + I.B: What AI Is & Why It Needs Governance; Roles & Org Expectations

A vendor pitches its product as having "general intelligence" because it performs impressively across writing, coding, and analysis tasks. Why is this a common exam distractor, and what's the correct classification? :: It's narrow (weak) AI regardless of how impressive its output is — AGI is hypothetical, cross-domain, human-level intelligence that doesn't exist today. A system being "very capable" at bounded tasks does not make it general AI.

A rejected job applicant is told an AI system was used to screen applications, but the company still can't explain which specific factors caused the rejection. Which responsible-AI principle is unmet, and why is it distinct from the one that's satisfied? :: Explainability is unmet — being able to say why a specific output occurred — distinct from transparency (merely disclosing that AI is in use at all). A company can satisfy transparency while still failing explainability.

A recommendation engine optimized purely for "time on platform" starts surfacing increasingly extreme content because that keeps people watching longer, even though nobody intended that outcome. Which AI risk category is this, and how does it differ from complexity/scalability risk? :: Misalignment with objectives — the system faithfully optimizes the metric it was given, which diverged from the actual intended goal. This differs from complexity/scalability risk, which is about a flaw replicating at machine scale, not about the wrong metric being chosen.

A firm builds a fraud model in-house for its own team's use, and separately fine-tunes a third-party foundation model into a chatbot it sells to other businesses. What roles does the firm hold, and why is "pick one role company-wide" the wrong framing? :: For the fraud model, it's developer and deployer; for the chatbot, it's a deployer of the underlying foundation model but a provider of the customized product it sells onward. Developer/provider/deployer/user are task labels attached to a specific system, not a fixed company-wide identity — the same org can hold different roles for different systems simultaneously.

## Lesson 3 — I.C: Building a Governance Program: Policies Across the AI Lifecycle

%%card%%
Q: What are the 9 stages of the BoK's AI lifecycle policy framework, in order?
A:
- Use Case Assessment
- Risk Management
- Ethics by Design
- Data Acquisition & Use
- Model & System Development
- Training & Testing
- Deployment & Monitoring
- Documentation & Reporting
- Incident Management
%%card%%

A mid-size company adopting AI already has a mature data privacy policy. What's the correct governance move under I.C's "Job 2," and why is "write a brand-new AI privacy policy" usually the wrong exam answer? :: Evaluate and update the existing privacy policy for AI-specific gaps (e.g., consent language for training/fine-tuning, automated-decision disclosure) rather than starting from scratch. New policies are the exception (e.g., genuinely new territory like incident management), not the default — the exam's common distractor implies you need an entirely separate "AI policy."

Support staff start pasting customer claim numbers into a free, IT-unapproved public AI chatbot to draft faster responses. Which I.C performance indicator most directly covers preventing this, and which specific policy artifact addresses it? :: Third-party risk management (Job 3) — specifically an acceptable-use policy that draws the line on what staff may put into approved vs. unapproved AI tools ("shadow AI").

In the BoK's 9-stage lifecycle, what's the difference between "risk management" (stage 2) and "incident management" (stage 9), and why does the lesson warn against treating risk management as "done" once you're past stage 2? :: Risk management is continuous identification/assessment/mitigation running alongside every other stage, not a one-time gate; incident management is the final stage specifically for detecting, responding to, remediating, and reporting failures after deployment. Treating risk management as complete after stage 2 misses that it's drawn as one box but functions as an ongoing thread.

## Lesson 4 — II.A + II.B: How Existing Law Applies to AI

What is the "core reframe" this lesson teaches about the relationship between existing law and AI, and why does it matter practically for a governance professional evaluating a new AI feature? :: Most of AI's legal exposure comes from existing law (privacy, IP, nondiscrimination, consumer protection, product liability) applied to a new technology — AI didn't create these obligations, it just made them easier to violate at scale. Practically, the fastest useful question for a new feature is "which existing bodies of law does this touch," not "is there an AI-specific law for this."

An AI resume screener consistently ranks female applicants lower for warehouse-management roles, learned from ten years of male-skewed historical hiring data, with no one intending discrimination. Which body of existing law is implicated, and does intent matter? :: Nondiscrimination law — disparate outcomes for a protected class in an employment context trigger liability the same way a biased human process would, regardless of whether anyone intended to discriminate.

A lending chatbot introduces itself as "Alex, a senior loan specialist," never discloses it's software even when asked directly, and a customer relies on its reassurance before being denied. What makes this a consumer-protection issue specifically, as opposed to a lending-decision issue? :: The misrepresentation of the chatbot's nature (posing as human, refusing to disclose it's AI) — not the lending decision itself — is what makes this an unfair-or-deceptive-practice claim under existing consumer protection law.

Data minimization and privacy-by-design sit in direct tension with a common ML instinct. What is that instinct, and what should governance do about it? :: "More data makes a better model." Governance has to push back on unlimited data hoarding even when it would improve model performance — data minimization requires collecting/retaining only what's necessary for the stated purpose, and privacy by design requires building that safeguard in from the start, not bolting it on after a complaint.

## Lesson 5 — II.C: AI-Specific Laws: Risk Tiers & Core Requirements

A company deploys an AI hiring-screening tool that ranks candidates for interviews. Why is "high-risk" the correct EU AI Act tier rather than "prohibited," and what does that classification actually require? :: Employment is one of Annex III's eight high-risk domains — high-risk means deployable-but-compliance-heavy (risk management, data governance, technical documentation, human oversight, conformity assessment), not banned. Confusing high-risk with prohibited is a common exam trap; only Article 5 practices are prohibited outright with no compliance pathway.

A company imports a non-EU vendor's GPAI model and fine-tunes it using compute equal to 40% of the original model's training compute before offering it as a customer chatbot. What legal role change does this trigger, and why? :: The company becomes a provider of the modified GPAI model (inheriting Article 53 obligations for it), because fine-tuning compute exceeding one-third of the original training compute is presumed a "substantial modification" under the Commission's GPAI Guidelines — plus it carries Article 50 transparency duties for the resulting chatbot.

Under the EU AI Act, how do provider, deployer, importer, and distributor obligations differ, and what single act can reclassify a deployer, importer, or distributor as a provider? :: Provider carries the heavy compliance lift (risk management, documentation, conformity assessment); deployer follows instructions and exercises human oversight; importer verifies a non-EU provider's conformity docs before market entry; distributor verifies CE marking before reselling. Putting your own name/trademark on a high-risk system, or substantially modifying one, automatically reclassifies you as its provider with the full provider obligation set.

What are the four EU AI Act risk tiers from highest to lowest, and what determines which tier a system lands in — the underlying technology or something else? :: Prohibited (Art. 5) → High-risk (Annex III/I) → Limited risk (Art. 50, disclosure only) → Minimal risk (no mandatory obligations). Tiers are about use context, not underlying technology — the same LLM can be minimal-risk in an FAQ bot, limited-risk in a disclosed chatbot, and high-risk in a resume-screening tool, depending entirely on what it's used for.

%%card%%
Q: What are the six core requirements (Articles 9–17) every high-risk EU AI Act system must meet, and which two get tested hardest for being confused with the Article 50 disclosure duty?
A:
- Art. 9 — Risk management system
- Art. 10 — Data & data governance
- Art. 11 — Technical documentation
- Art. 12 — Record-keeping
- Art. 13 — Transparency to deployers
- Art. 14 — Human oversight
- (plus Art. 15 accuracy/robustness/cybersecurity and Art. 17 quality management system)

- Art. 13 (provider-to-deployer transparency) and Art. 14 (human oversight) are most often confused with Article 50's provider/deployer-to-end-user disclosure duty — Art. 13/14 apply only to high-risk systems, while Art. 50 applies more broadly, including to limited-risk chatbots.
%%card%%

A deployer takes a high-risk hiring-screening system bought from a provider and substantially modifies its scoring logic before rollout. What happens to its obligations, and why doesn't "we just use the tool, we didn't build it" work as a shield? :: The deployer is reclassified as a provider and inherits the full provider obligation set — risk management, technical documentation, conformity assessment, and the rest. Substantial modification shifts provider-level obligations onto whoever made the change, regardless of who built the original system.

## Lesson 6 — II.D: Global Standards: OECD, NIST AI RMF & ISO 42001/22989/42005

An organization wants third-party audit and formal certification that its AI governance program meets a recognized standard. Why is ISO/IEC 42001 the right answer and not 22989 or 42005? :: Only 42001 is a certifiable management-system standard you can be audited against (like ISO/IEC 27001 for information security). 22989 is vocabulary (not certifiable — it's a dictionary), and 42005 is impact-assessment guidance (not a certifiable system) — neither is something an auditor certifies you "passed."

Within the NIST AI RMF, why is "Govern" described as cross-cutting rather than sequential relative to Map, Measure, and Manage? :: Map, Measure, and Manage form an iterative cycle applied to a specific AI system or use case, while Govern is the organizational culture, policy, and accountability structure that has to be in place underneath all three — it isn't a step you finish before moving to the next one, it informs and infuses the others continuously.

Law versus standard — what's the one-line distinction, and why does ISO/IEC 42001 certification matter in practice even though it's technically voluntary? :: A law is enforced by a government with penalties for non-compliance (EU AI Act, GDPR); a standard (OECD, NIST, ISO) is voluntary unless a contract, procurement requirement, or certification scheme makes adopting it a de facto condition of doing business. Nobody is legally required to certify against 42001, but customers and regulators increasingly treat certification as evidence of "reasonable" governance.

A team is scoping an assessment of how a new hiring-screening AI system might affect applicants, including foreseeable misuse. Which document guides that process, and how is it different from what 42001 covers? :: ISO/IEC 42005 — guidance for scoping and conducting an AI system impact assessment (intended purpose, operational context, affected stakeholders, foreseeable misuse). 42005 is guidance, not a certifiable management system like 42001; 42001 asks "does a governance program exist and function," while 42005 asks "who does this specific system affect, and how."

## Lesson 7 — III.A: Governing AI Design & Build

During design, a team identifies that their hiring-screening model would likely produce a severe, discriminatory outcome against older candidates, assessed as both likely and severe. Where does this land on the probability/severity matrix, and what's the required first move? :: Red zone (severe severity × likely) — this demands applying the risk mitigation hierarchy starting with avoid or reduce, not releasing as-is with a documentation note or an amber-zone "monitor with a warning label" response.

A team sets an acceptable false-negative rate for a fraud-detection model before training begins, rather than deciding afterward whether the resulting numbers look "good enough." Which of III.A's eight design/build sub-elements does this illustrate, and how does it differ from requirements gathering? :: Metric and threshold evaluation — defining what "good enough" means numerically before build starts. Requirements gathering captures broader regulatory/fairness/functional needs; metric and threshold evaluation is specifically about setting a numeric pass/fail bar in advance rather than rationalizing whatever results come out.

%%card%%
Q: What are the four responses in the risk mitigation hierarchy, in preferred order, and which is the "deliberate last resort"?
A:
- AVOID — eliminate the risk source entirely (drop the feature/use case/data source)
- REDUCE — lower likelihood or severity through design controls (better data, added human review, tighter thresholds)
- TRANSFER — shift the consequence to another party (insurance, contractual indemnity); ownership of the risk stays with you
- ACCEPT — consciously accept the residual risk, with documented sign-off and ongoing monitoring — the deliberate last resort

- Prefer the leftmost option that's genuinely feasible; don't default to acceptance just because it's easiest.
%%card%%

An internal meeting-notes summarizer occasionally drops a minor, non-critical detail, assessed as low severity and low likelihood. What's the appropriate risk-mitigation response, and why would halting the project be disproportionate? :: Accept the residual risk with documented sign-off and ongoing monitoring — the green-zone combination (negligible severity, unlikely) is a reasonable candidate for conscious acceptance. Halting the project or arranging a transfer would be disproportionate to a low-severity, low-likelihood risk.

What's the first of III.A's "five moves," and what exam-tested symptom indicates a team skipped it? :: Define the business context and use case — precisely what problem the AI solves, for whom, and why it needs to be AI at all. The tell that a team skipped this step is a system whose purpose keeps shifting after build has started, not a later step-3 or step-4 problem.

## Lesson 8 — III.B: Governing Data, Training & Testing

A model shows 96% aggregate accuracy but performs far worse for one demographic subgroup. Why is "validation testing" the tempting-but-wrong answer for which testing type would have caught this, and what's the right answer? :: Bias testing is correct — it explicitly disaggregates results by subgroup. Validation testing evaluates overall generalization on held-out data and can pass while a subgroup-specific failure hides inside the aggregate number; it's tempting because it "sounds like" the general does-it-work check, but it isn't designed to disaggregate.

A dataset is accurate, correctly labeled, and never tampered with, but was collected entirely from one region while the system will make decisions nationwide. Which data-governance dimension does this fail, and why isn't "quality" the right answer? :: Fit-for-purpose — quality asks "is this data correct?" while fit-for-purpose asks "is this data correct for this job?" Perfectly clean, accurate, untampered data can still be the wrong data if it doesn't represent the population and context the system will actually operate in.

What's the difference between data provenance and data lineage, and why does governance treat tracking them as infrastructure rather than paperwork? :: Provenance answers "where did this record come from, who collected it, under what terms" (the origin story); lineage answers "what happened to it on the way here" (every transformation, merge, and movement). Without this trail, you can't verify rights to use the data or trace how far a compromised/poisoned source has spread — rights verification and incident response both depend on it.

A red team crafts adversarial inputs to force a model into misclassification and separately checks whether training data can be extracted from it. Which of the seven testing types is this, and how does it differ from interpretability testing? :: Security testing — probing for adversarial inputs, data poisoning, prompt injection, or model extraction. Interpretability testing checks whether outputs can be explained in human-understandable terms, which is a completely different failure mode from being attacked or manipulated.

%%card%%
Q: Data governance in III.B evaluates four distinct dimensions of a dataset before it touches a model — what are they, and what question does each answer?
A:
- Quality — is the data accurate, complete, free of errors or corruption?
- Quantity — is there enough data, including enough rare/edge cases, to learn a reliable pattern rather than memorize noise?
- Integrity — has the data been protected from unauthorized alteration or tampering (chain-of-custody)?
- Fit-for-purpose — even if accurate, sufficient, and untampered, does the data actually represent the population/context the system will operate in?
%%card%%

## Lesson 9 — III.C: Governing Release, Monitoring & Maintenance

A hospital upgrades to higher-resolution cameras with different color calibration, and a diagnostic model trained on the old camera's images starts performing worse — even though the true relationship between an image and the correct diagnosis hasn't changed. Is this data drift or model drift, and why? :: Data drift — the input distribution shifted (image characteristics changed) while the underlying rule the model applies stayed the same. The fix typically involves re-calibrating or re-sampling the data, not rebuilding the model's assumptions.

A recommendation model still reflects pre-pandemic purchasing patterns, and consumer behavior has permanently shifted so the actual relationship between customer features and preferences has changed — not just the raw inputs. Is this data drift or model drift, and why does the fix differ from the other type? :: Model drift (concept drift) — the real-world relationship between input and correct answer has moved, not just the inputs themselves. Unlike data drift's re-sampling fix, model drift requires retraining on data that reflects the new reality, or rebuilding the model's underlying assumptions.

A governance team maps out likely attackers, valuable assets, attack surfaces, and plausible attack vectors entirely on paper before the system is even built. Which of the four assessment activities is this, and how does it differ from red teaming? :: Threat modeling — proactive, analytical, done at design time (or revisited), producing a prioritized map of risks to test against. Red teaming is different: a team actively attacks the live system trying to make it misbehave, producing demonstrated exploits rather than a map.

A team runs automated vulnerability scanners and manual penetration tests against a model's live API, probing for prompt injection and data exfiltration paths. Which assessment activity is this, and how does it differ from an audit? :: Security testing — hands-on, technical, tool-driven probing producing a vulnerability report with severity ratings. An audit isn't adversarial at all; it's a structured comparison against a defined standard or regulation (e.g., ISO/IEC 42001), producing a compliance/gap report.

What is a model card, most precisely, and what's the difference between it and the deep technical documentation file an EU AI Act conformity assessment might require? :: A model card is a standardized documentation artifact describing a model's purpose, performance, limitations, and intended use, written for someone who didn't build the model. It's the concise, human-readable layer sitting on top of the deeper technical documentation — not itself the full regulator-facing technical file, and not marketing material or a contract.

%%card%%
Q: What are the five root causes of AI incidents named in III.C, and which one is "the system was fine at release and has degraded since"?
A:
- Brittleness — works only within a narrow band of conditions, fails ungracefully outside it
- Lack of robustness — unstable under noisy, adversarial, or slightly out-of-distribution input
- Lack of quality data — training/evaluation data was incomplete, unrepresentative, mislabeled, or biased
- Insufficient testing — gaps in the seven testing types meant a failure mode wasn't caught before release
- Model or data drift — the system was fine at release, and has degraded since
%%card%%

## Lesson 10 — IV.A + IV.B: Deployment Decisions & Vendor/Impact Assessment

A team wants to ground a generative model's answers in current internal documentation without retraining the model's weights. Which deployment-adaptation technique is this, and how does it differ from fine-tuning? :: Retrieval-augmented generation (RAG) — retrieves relevant documents at query time and feeds them into the model's context, leaving weights untouched. Fine-tuning instead changes the model's weights directly by further training on org-specific data, which is harder to audit or "un-teach" later.

A vendor's standard AI-tool contract is silent on whether it can use your prompts to train its own models, and fully disclaims liability for AI-generated errors onto your organization. What should a governance professional do, and why is "proceed, it's standard" the wrong answer? :: Flag the missing data-usage terms and one-sided liability allocation, and negotiate before signing. Silence on data usage rights and fully-disclaimed liability are exactly the vendor-contract red flags governance is supposed to catch before signature — proceeding treats a real gap as acceptable boilerplate.

Why does deploying your own proprietary model generally carry higher potential liability than licensing a comparable vendor model, and why is "full control means lower liability" the wrong framing? :: Building in-house means there's no vendor contract to share or allocate responsibility to — the deploying organization owns the full lifecycle and the full exposure if something goes wrong. Full control affects your ability to prevent problems, but it doesn't automatically reduce liability once something does go wrong; a weak vendor contract can leave a licensor nearly as exposed anyway.

What's the core distinction between Domain III and Domain IV governance, using the "fit" and "proof" framing from IV.A/IV.B? :: Domain III proves the system is technically sound (was it designed, built, trained, and tested responsibly). Domain IV asks whether deploying it — here, now, under these terms — is the right call: IV.A is the "fit" question (does the model type, deployment option, and adaptation technique match the use case and its risk profile) and IV.B is the "proof" question (has impact been assessed and contract terms checked before sign-off).

An AI system doesn't just generate text — it plans a multi-step sequence and autonomously calls external tools/APIs to accomplish a goal with minimal human oversight at each step. What is this architecture called, and why does the lesson flag broad tool access with minimal oversight as almost always the "wrong" exam pattern? :: Agentic architecture. Because an error in an agentic system doesn't just produce a wrong answer — it can trigger a wrong real-world action — each rung of the adaptation ladder (as-is → fine-tuning → RAG → agentic) adds governance complexity, and agentic systems multiply risk furthest since they act rather than just output text.

## Lesson 11 — IV.C: Governing Deployment & Use

A regulator orders an organization to stop offering a biometric-categorization feature to residents of one jurisdiction; the feature and the rest of the system keep running normally everywhere else. Is this deactivation or localization, and what's the tell? :: Localization — a scoped restriction (one region, one feature) while the system as a whole keeps running. Deactivation means the system goes offline entirely everywhere; the tell is whether the system continues operating anywhere else, not whether an action was taken at all.

A team runs a penetration test against a live, in-production AI feature eighteen months after launch, probing whether a newly discovered jailbreak technique compromises it. Which sub-domain governs this — III.C or IV.C — and what's the deciding signal? :: IV.C — the deciding signal is lifecycle stage, not the tool used. Security testing, red-teaming, audits, and threat modeling are the same four tools in both III.C and IV.C; words like "in production," "live," "post-launch," "deployed" point to IV.C, while "before release," "during testing," "prior to launch" point to III.C.

A deployed hiring-support chatbot ends up being used by managers to auto-draft performance-improvement warnings — a use case the original design documentation never anticipated. Whose governance responsibility is it to catch this, and why can't the builder's pre-release threat modeling have covered it? :: The deployer's, under IV.C's secondary/unintended-use forecasting. Pre-launch threat modeling (III.A) is necessarily hypothetical, educated guessing about how people might use a system; only the deployer sees actual real-world usage patterns — real logs, tickets, complaint patterns — which is why forecasting secondary uses is fundamentally a deployment-side, not builder-side, job.

What are IV.C's four pillars for applying governance to a live deployment, and which one covers teaching humans when to override or escalate rather than trust the output? :: Data governance, risk management, issue management, and user training. User training covers teaching operators/users the system's limits, appropriate use cases, and when to override or escalate rather than trust the output.

What is the purpose of an external communication plan under IV.C, and why does it need to be set up in advance rather than improvised? :: To define in advance how the organization communicates with users, regulators, and the public — who has authority to speak, what channels, what disclosure obligations apply, how quickly a response must go out. Set up in advance, it produces a controlled, credible response; improvised after a story breaks, it doesn't — and it depends on the incident-documentation trail already existing, since you can't communicate externally about something you never tracked internally.

Why does IV.C list "audits, red teaming, threat modeling, and security testing" as a distinct sub-domain from III.C rather than folding them in as already-covered, given they're literally the same four tools? :: The lifecycle stage changes what the activity means in practice — in IV.C these tools are frequently applied to a live, deployed system (often a vendor's, whose internals you don't control), so the assessment has to work at the boundary (probing inputs/outputs, verifying vendor claims against actual behavior) rather than inspecting code or training data directly, as III.C can before release.

## Lesson 12 — Capstone: Scenario Practice & Full Domain Recap

Meridian Consumer Finance integrates a third-party general-purpose LLM into its loan portal; the model reviews applicant data and returns an automated approve/deny decision with no human review, and the product team internally calls it "just a chatbot feature." What's the correct EU AI Act classification, and why doesn't the GPAI label or the "chatbot" framing change it? :: High-risk under Annex III (credit scoring/creditworthiness) — the classification follows what the system decides (an automated, unreviewed credit decision), not what interface delivers it or whether the underlying model is general-purpose. A GPAI model plugged into a high-risk use case doesn't inherit "minimal risk" from being general-purpose, and calling it a "chatbot feature" internally doesn't change the underlying use case.

Anchorpoint Bank's fraud model's false-negative rate has crept up over two quarters with no retraining or code changes, traced to a shift in customer transaction patterns after a new payment feature launched. What phenomenon is this, and which lifecycle stage does the response belong to? :: Data drift — the input distribution shifted while the model itself stayed fixed. The response (investigate, remediate, report) belongs to lifecycle stage 9 (incident management), fed by the ongoing stage-7 monitoring that caught the accuracy decline.

Volt Analytics licenses a resume-screening model to Harborline Retail, which fine-tunes it on its own data and changes its intended purpose from "keyword matching" to "final hiring recommendation" without further input from Volt. What happens to Harborline's obligations under the EU AI Act's role framework? :: Harborline's substantial modification (fine-tuning plus a changed, higher-stakes intended purpose) triggers role reclassification — it now carries provider obligations for the modified system, in addition to whatever deployer obligations it already had, even though Volt built the original model.

Fernbridge Analytics completes ISO/IEC 42001 certification and tells customers its AI products are "fully governed and compliant," but hasn't updated post-launch monitoring, incident-reporting, or downstream-harm review since the audit six months ago. What's the accurate read on this claim? :: 42001 certification is valuable evidence a management system exists, but it's a voluntary standard — it doesn't replace binding legal compliance or the deployment-side obligations (ongoing monitoring, incident documentation, downstream-harm forecasting under IV.C) that apply continuously after go-live. "Fully governed and compliant" overstates what a point-in-time certification audit actually covers.
