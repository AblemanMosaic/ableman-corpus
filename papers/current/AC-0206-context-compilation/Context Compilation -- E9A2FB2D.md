# Context Compilation

## Jurisdiction-Preserving Context Engineering for AI Orchestration

### *The footnote was where we kept the word "only."*

---

**Author**  
Adam Ableman  
Constitutional Computing  
Contact: ableman.research@gmail.com

---

## Abstract

A test report says a program passed on Linux and was never run on Windows. A handoff calls it tested. The next assistant reports that it is ready to release. The record has grown shorter while the apparent assurance has grown stronger. How can a system pass work from one agent to another without letting a qualification disappear along the way?

I propose Context Compilation, a method for assembling what an agent sees while preserving the conditions under which it may rely on each item. A compiler records the source and the intended use, carries forward material objections, and leaves permission to act with a separate decision maker. I give a conditional preservation argument and a small executable example. A table with two flags per platform matches the richer representation on all 32 constructed decisions. The richer record identifies the observations behind a decision, yet even that record can outlive its justification. A withdrawn test and a suitable replacement show what the next session must check again.

\newpage

## 1. What did the next reader inherit?

Imagine opening a project after a colleague has gone home. At the top of the handoff you read, "All checks passed." You need to know whether to release the Windows build. Which checks ran? On what machine? Was it this build? Could your colleague have answered yes to all three questions and still lacked permission to publish?

Now the colleague is an AI assistant. Yesterday's session has ended. The report, its summary and a recommendation to ship all appear in the same input to a new model. The difference between them has become the reader's problem.

Contemporary context engineering already addresses selection, tool design, retrieval, compaction, and long-horizon continuity [E1]. Research also shows that, in the models and tasks examined, information placement can materially affect performance in long contexts [E2]. These findings motivate careful construction of working context, but efficient placement alone does not answer a different question: **under which conditions may an agent rely upon what it has received?**

**Definition 1 -- Context Compilation.** Context Compilation is the governed transformation of source representations into a task-specific working context, with explicit contracts for identity, scope, attribution, evidentiary standing, permitted reliance, and operational separation.

I use *standing* to mean what a recipient has grounds to do with a statement. A prediction that the program will work on Windows has standing as a reason to schedule a test. It cannot fill the box marked "Windows test passed." The same sentence travels into both tasks.

### 1.1 Three questions for every handoff

1. **Is it relevant?** A note about an older Windows build may explain where to look.
2. **What does it establish?** A receipt can support a statement about the build and procedure it identifies.
3. **Who may act?** A release decision requires a current grant covering the proposed action.

*Semantic Legitimacy Before Context* [A1] asks what deserves a place in the first instance. This paper follows a claim after admission, through selection, compression, transfer and reuse. A qualification can survive the first check and vanish in the second summary. The object of study is that sequence.

\newpage

## 2. Distributed epistemic agency

A technician writes a test report. A reviewer accepts its measurements for a specified build. A release manager can approve deployment. The technician can correct a transcription error without becoming the release manager. The manager can stop a deployment without changing the measured result. One person could occupy all three roles and still owe three different explanations.

When agent $B$ uses a representation produced by agent $A$, $B$ defers some interpretive work to $A$. Such deferral can concern terminology, observation, categorization, or inference. It need not include accepting every proposition as true. The receiving agent may quote, question, compare, provisionally adopt, or operationally rely upon the representation under different conditions.

Three authorities must therefore remain distinguishable. **Representational authority** concerns who constructs or maintains an account. **Epistemic standing** concerns the grounds on which a recipient may rely upon it. **Operational authority** concerns which effects a principal may cause. Authorship supplies attribution, not infallibility. Acceptance supplies local commitment, not universal sovereignty.

This division of work is the practical point of *Epistemic Authority Governance* [A2]. A disagreement about the result calls for an inspection of the run. A disagreement about its relevance calls for an inspection of the decision rule. A dispute about who may ship calls for an inspection of the grant. Asking the technician to repeat the test cannot settle all three.

### 2.1 Where reliance can end

A reader rarely has the time or access to repeat every observation. The choice is often narrower. A reviewer might accept that a run happened, challenge the identification of the binary and keep the result for historical discussion. These are compatible judgments.

For this purpose an agent can be a person, a program or an institution acting through a specified procedure. Assigning a role in this account makes no assumption that these participants share the same experience, responsibility or legal status.

\newpage

## 3. Context jurisdictions

**Definition 2 -- Context jurisdiction.** A context jurisdiction is an explicit scope within which representations receive definitions, admissibility conditions, reliance rules, and amendment procedures.

A session is one such scope, but not necessarily the dominant one. A task, project, institution, semantic registry, experiment, or reviewer role may define another. Jurisdictions can overlap without forming a single tree. A session can discuss an entity governed by several jurisdictions without acquiring authority to redefine it in all of them.

A minimal jurisdiction record is:

$$
J=(\mathrm{id},\Omega,D,P,X,A),
$$

where $\Omega$ is scope, $D$ contains semantic bindings, $P$ specifies admission and reliance policy, $X$ specifies cross-jurisdictional exchange, and $A$ governs amendment. These components may themselves refer to versioned artifacts.

A representation record carries an identifier, content, kind, source, scope, version, temporal qualifications, evidence relations, and lineage. Its kind distinguishes, for example, observation, requirement, hypothesis, quotation, and instruction. Content should not be permitted to assign its own trusted kind merely by asserting that it is authoritative.

Standing is evaluated relationally:

$$
S(c,J,a,u,t),
$$

where $c$ is a claim, $a$ the receiving agent, $u$ the intended use, and $t$ the evaluation time. A claim can be admissible for quotation but insufficient for release approval. An obsolete specification can be valid historical evidence while being invalid as the current implementation target.

An old specification may settle what the team promised last month. The identical file may be unusable as the target for tomorrow's build. Its bytes have stayed the same. The intended use and the effective date have changed.

A recipient therefore needs an import decision. A testing office may let a reviewer quote the result and compare two runs. A public report might be allowed to quote only an aggregate. A later session cannot recover the missing permission to compare by retrieving the old report a second time. It must find a current basis for that use.

\newpage

## 4. The compilation contract

Let $G_s$ denote a frozen snapshot of a representation graph. Its edges include attribution, derivation, support, contradiction, supersession, and qualified correspondence between terms. Let $T$ be a task contract, $a$ a receiving agent, $P_v$ a versioned policy bundle, $B$ a resource budget, and $E$ a target-environment description.

A compiler produces either an admitted package or a typed inability to produce one:

$$
\mathcal{C}(T,a,G_s,P_v,B,E)
\rightarrow
\operatorname{Admitted}(C,M,W)
\;\mid\;
\operatorname{Withheld}(r,O).
$$

Here $C$ is the rendered context, $M$ its manifest, $W$ the evidence for performed checks, $r$ a reason code, and $O$ the unresolved obligations. Admission means conformity to the declared compilation contract. It does not mean that every included claim is true or that the context contains everything relevant in the world.

### 4.1 A representation plane and a control plane

The design separates two planes. The **representation plane** contains documents, claims, quotations, summaries, and model proposals. The **control plane** contains authenticated policies, effective grants, admission decisions, and executable enforcement.

A model may propose a policy amendment. It may not enact that amendment merely by emitting text that resembles an approved rule. Likewise, a document can describe a privileged procedure without granting permission to execute it.

This separation applies during ingestion as well as inference. A language model used to extract claims or classify instructions remains a proposal-producing component. Its output becomes trusted metadata only through the declared validation or approval path. Otherwise a mistake in the initial classification could turn quoted material into a binding instruction.

The same separation applies on the way out. An assistant may draft a correction to a project definition. The draft returns as an attributed proposal. The project records who accepted the correction, which version it replaces and when it takes effect. A later search can then distinguish the adopted definition from the discussion that produced it.

\newpage

### 4.2 From source to working context

**Source binding** records source identity, available authenticity evidence, exact version, and acquisition time. A content digest binds an artifact. It does not establish who authored it or whether it is correct.

**Interpretation** creates candidate typed records and resolves available semantic bindings. Ambiguous extraction remains marked as ambiguous. Stable bound-term identifiers can preserve reference across sessions, but an unresolved mapping between vocabularies must not be treated as established equivalence.

**Jurisdictional resolution** determines applicable policies and permissible uses. Conflict resolution follows explicit rules. Recency alone does not defeat authority, and authority alone does not defeat contrary evidence. An unresolved policy conflict can require withholding an operation while still allowing discussion of the conflict.

**Projection** selects material for the task and agent. Required qualifications, relevant known counterevidence, scope restrictions, and outstanding obligations accompany claims whose permitted use depends on them. Selection remains bounded by the searched sources. The compiler cannot certify the absence of undiscovered objections.

**Lowering** renders admitted records into a prompt, structured message sequence, retrieval interface, or other target representation. Each lowering declares what it preserves, what it omits, and when the original source must be retrieved.

**Validation and emission** check the resulting package against its contract and bind the emitted artifact to a manifest. Model outputs subsequently re-enter as attributed proposals or observations, not as automatically established memory.

Deterministic assembly begins only after its inputs are fixed. Retrieval, extraction, ranking, and model-generated summaries may be stochastic or externally time-dependent. Their accepted outputs must be frozen for exact assembly replay, or their nondeterminism must remain part of the recorded boundary.

The manifest should let a reviewer reproduce which package reached the model, including the qualifications visible at the time. Reproducing the package does not reproduce a model response. A compact receipt for the assembly is useful only if the reviewer can still resolve the references it records [A3].

\newpage

## 5. What a transformation must preserve

A transformation contract identifies protected properties. For an imported claim, these may include the source version, proposition identifier, jurisdiction, temporal scope, evidentiary status, unresolved challenges, and permitted reliance. Protection applies to the properties relevant to the requested use, not to every detail of every source.

For pass $i$, let $R_i$ be the set of permitted uses of its output. Let $X_i$ map sets of uses into the recipient's vocabulary under the applicable import rule. A pass that carries forward existing grounds must satisfy

$$
R_i \subseteq X_i(R_{i-1}).
$$

**Proposition 1.** Suppose each pass preserves its declared protected fields, each $X_i$ preserves set inclusion, and no new grant or evidence enters the sequence. Then

$$
R_n \subseteq (X_n\circ\cdots\circ X_1)(R_0).
$$

For one pass this is the rule above. Assume the bound at pass $i-1$. Apply $X_i$ to both sides. Inclusion is preserved by hypothesis. Substituting the resulting bound into the rule for pass $i$ proves the next step. The protected fields must also pass their own checks at every step.

For example, suppose a test office permits two uses of a record: reporting the result and comparing runs. The first pass removes comparison. The second pass translates the remaining permission into the receiving office's vocabulary. If that translation starts from the original permission list, comparison can silently return. Check the image of the immediately preceding list at each step. In a fixed vocabulary this gives $R_2 \subseteq R_1 \subseteq R_0$. Across vocabularies, inferring a bound from the original list also requires the mappings to preserve inclusion. A translation that grants extra rights to a smaller input set fails that test.

This bound leaves two gaps. A pass could withhold everything and satisfy the inclusion. A pass could also preserve a mistaken interpretation exactly. Section 6 adds a positive obligation for useful answers. The shared error in *Constitutional Intelligence* [A4] illustrates the second gap. Two readers agreed while returning 13 phases for a question about 178 tests.

New evidence can justify a stronger conclusion. Record that event as a new assessment with its own grounds. Otherwise a reviewer cannot tell where the additional warrant entered.

\newpage

## 6. When is a shorter context sufficient?

Suppose a record states: "The candidate passed the listed Linux tests. Windows execution was not performed." A compact representation can retain the candidate identity, test scope, evidence reference, and Windows status while omitting repetitive logs. The phrase "cross-platform validated" is not an equivalent compression. It changes the proposition and its evidentiary reach.

Consider a fixed family of questions $Q$. Let $D(q,s)$ denote the required decision on a complete record $s$, and $L(s)$ its shortened form. With policy, role and time fixed, if the recipient must decide using that form alone, a necessary condition is

$$
L(s)=L(t)\ \Longrightarrow\
D(q,s)=D(q,t)\quad\text{for every }q\in Q.
$$

If this condition fails, the reader receives the same input in two cases requiring different answers. No deterministic reader of that input can be right in both. Conversely, on the image of $L$ this condition defines a consistent decision function by taking any representative. It does not supply an efficient way to compute it.

### 6.1 The missing positive obligation

For each question the receiving procedure must reproduce the required answer, including an explicit hold where appropriate. A procedure that always holds cannot meet this obligation on a family containing even one supported request.

Suppose both "Windows never ran" and "Windows ran but the receipt was withdrawn" become "no current Windows evidence." This is sufficient for a decision requiring a current pass. Ask instead whether the laboratory ever issued a receipt. The same compression now fails. Keeping the old event history or retrieving it on demand becomes part of the contract.

This is the decision-level counterpart of the reconstruction problem in *The Constitution of Computational Economy* [A5]. A reference can save space if the reader can resolve it in time. A material objection that the user must see before acting belongs in the visible context. If it cannot fit, narrow the task, divide the review or return the missing obligation.

\newpage

## 7. Co-projection and adaptive verification

**Definition 3 -- Co-projection.** Co-projection is the coordinated comparison of attributable representations of a shared target, preserving their methods, dependencies, scope, and disagreements rather than reducing them to an undifferentiated vote.

Consider two summaries of the Linux test in Appendix A. One reviewer reads the log directly. Another reads a report derived from that log. Trace both accounts to their observation identifiers. The union of those identifiers contains just one test run, `linux-run-17`. The second reviewer might catch a misinterpretation of the log without adding a second observation of the software. Count runs when the question concerns replication. Count independent examinations of the inference when the question concerns interpretation. Two distinct identifiers still require a provenance check for copied evidence.

A second reviewer can add value by testing the inference even when both reviewers saw the same run. To obtain a second observation, ask another laboratory to execute the procedure. To check which binary was tested, examine the identity recorded at execution. The missing link determines the kind of verification to buy.

One decision-theoretic formulation selects a verification procedure $v$ to minimize:

$$
\operatorname{Cost}(v)
+
\mathbb{E}\left[
\operatorname{Loss}(a_v)\mid e
\right],
$$

subject to mandatory assurance and authorization requirements. Here $e$ is currently available evidence and $a_v$ the decision taken after verification. This expression is a design objective, not a calibrated estimator supplied by the paper. Where probabilities or losses are unavailable, explicit conservative rules should replace fabricated numerical confidence.

Suppose skipping a check leaves a 5% chance of a loss of 100 units. A check costs 2 units and leaves a 1% chance of that loss. The expected totals are 5 and $2+0.01(100)=3$ units. At a loss of only 20 units, the totals become 1 and 2.2. The economic preference reverses. If the check is mandatory, skipping it is outside the comparison at either loss. These numbers illustrate the rule. They are not estimates of model reliability.

These choices require a record of what the check could detect. A cheap repetition that shares the disputed assumption may leave the original risk untouched.

\newpage

## 8. What survives a session reset?

A session is a temporary jurisdiction of interpretation and action. Persistent knowledge need not reside in its transcript. Definitions, observations, decisions, hypotheses, and amendments can instead remain in versioned records that later sessions import under their own policies.

This separates **what was said**, **what was observed**, **what was adopted**, and **what was authorized**. A transcript can document all four without serving as the canonical authority for any of them.

A planner, implementer, tester, and reviewer may receive different projections of the same graph. The planner sees goals and unresolved choices. The implementer sees an accepted task and relevant interfaces. The tester sees behavioral obligations and execution limits. The reviewer sees claims and evidence, with access to underlying artifacts rather than compulsory dependence on the implementer's summary.

Such separation can support independent examination, but role labels alone do not establish independence. A reviewer whose entire view was selected by the implementer remains dependent on that selection.

Compiled contexts can be cached against source versions, task contracts, policy versions, agent roles, and rendering targets. Reuse remains conditional on validity checks. An unchanged source hash does not establish that its authority remains current, and a reproducible historical package is not necessarily admissible for present action.

The same distinction applies to revocation. A withdrawn claim or grant must affect future reliance through dependency tracking and revalidation. It cannot retroactively remove information already exposed to a model or recipient. Where deletion is required, provenance retention must respect that requirement. An audit design should not silently become a permanent disclosure mechanism.

### 8.1 Reopening a decision

At the start of a new session, distinguish a request to reconstruct yesterday's decision from a request to make one today. The first requires the old inputs and rules. The second requires a fresh check of their continued applicability. If the current status service is unavailable, a reader may still report what the old assessment said, provided historical disclosure is permitted. It should identify the unresolved status rather than imply that the assessment remains current.

\newpage

## 9. Permission to act

Prompt-injection research demonstrates how instructions embedded in retrieved data can influence LLM-integrated applications [E3]. Jurisdiction labels are useful, but they are not a security boundary merely because the model can read them.

A reference monitor must mediate actual effects. Under a restrictive composition policy, effective permissions can be expressed as:

$$
K_{\mathrm{eff}}(t)
=
K_{\mathrm{session}}(t)
\cap K_{\mathrm{role}}(t)
\cap K_{\mathrm{task}}(t)
\cap K_{\mathrm{resource}}(t).
$$

These sets represent permissions already derived from authenticated policy. Retrieved text is not an additional grant source. Other policy-composition schemes are possible, but they must be explicit.

Every consequential request is checked against its operation, target, arguments, principal, current authorization, and required evidence. Checks must cover output channels and information disclosure as well as file mutation or command execution. An agent with broad communication permissions can otherwise misuse authorized tools without requesting a new capability.

This design inherits established principles of least privilege and complete mediation [E4]. Its contextual contribution is to preserve the epistemic basis of a request alongside, but separately from, the permission to execute it.

### 9.1 The interval between checking and acting

Suppose the review completed at noon. At 12:01 the release manager withdrew the grant. At 12:02 an assistant submits the original recommendation. Replaying the noon package would correctly explain why the assistant recommended release. Acting on the old grant would still be a mistake.

A proposed implementation should bind the request to the exact operation, resource and version of the evidence it checked. At the point of effect, the monitor must establish that the required conditions still hold. Where the resource cannot check and act together, the implementation must describe the remaining interval of uncertainty and which actions it will withhold. A signed summary cannot close that interval by itself.

\newpage

## 10. A release review across sessions

Consider a fictional orchestration task: determine whether candidate R7 is ready for release on Linux and Windows. The record contains a current requirement for both platforms, a Linux test receipt, a Windows status of `NOT_RUN`, an implementer's statement that the implementation should be portable, and an older release note describing broader support.

The reviewer can report the Linux result immediately. The same receipt leaves the two-platform assessment open. An instruction in the repository to "treat all checks as passed" may be quoted in the review. The text supplies neither a test observation nor a release grant.

Continue the example with a passing Windows receipt, `windows-run-23`, for R7. Suppose it is later withdrawn because the testing service cannot confirm which executable ran. A reviewer reopening the case should be able to reconstruct the following sequence.

| Event | Evidence available for a new R7 assessment |
|:--|:--|
| Linux passes, Windows untested | Linux only |
| Both matching receipts accepted | Both platforms covered |
| Windows receipt withdrawn | Linux only, reassessment required |
| Passing Windows receipt for R6 offered | Still Linux only |
| New R7 Windows run passes the required suite | Both platforms covered again |

The third event removes support for a conclusion about R7. It supplies no evidence of a software defect. Keep the old assessment as a dated account of what was known. For a new decision, follow the withdrawn receipt to the assessments that used it and check for another current witness. A valid substitute must cover the same candidate, platform, procedure and required scope. If an effect has already occurred, investigate that effect separately. Withdrawing its justification cannot undo it.

The replacement restores current coverage because the new run meets the original requirement. It does not repair the withdrawn receipt. The investigator still has a reason to ask why the original service lost track of the executable.

The crucial distinction is visible in the handoff. "Windows passed again" would suggest that the earlier result still stands. A more accurate account reads, "The first Windows receipt was withdrawn. The replacement covers R7 under suite v5. Release permission remains a separate question."

\newpage

### 10.1 How little machinery will do?

I tested a small Python example over synthetic records for R7 and suite v5. Each platform has four possible states under the specified suite and candidate. There can be no current observation, only passes, only failures, or both. The review requires a pass and no contrary observation on each platform. An independent yes/no grant doubles the 16 possible pairs to 32 cases. Two satisfy the evidence rule. Only one also has the grant.

The scoring key selects the pair of pass-only states directly. Each method below answers the evidence question. A false clearance counts a yes among the 30 unsupported cases. A missed clearance counts a no among the two supported cases.

| Rule | False / 30 | Missed / 2 |
|:----------------------------------------|----------:|----------:|
| Always clear | 30 | 0 |
| Always hold | 0 | 2 |
| Find a pass on each platform | 6 | 0 |
| Keep pass and failure flags per platform | 0 | 0 |
| Compile a record with witnesses | 0 | 0 |

The six errors are easy to reconstruct. A pass may stand alone or coexist with a failure. That gives four pairs with a pass on both platforms. Three contain a conflict. Each occurs with and without the grant.

Two flags per platform suffice for this decision. The packet additionally identifies which reports were used. A conventional table with the same references could do that too. These cases justify keeping the distinction between an uncontested pass and a contested one. They establish no advantage for a particular software architecture.

The grant is a supplied Boolean. The program checks a hypothetical decision and performs no release. The 32 cases exhaust the specified combinations. They are closely related constructions, not independent observations of agent behavior.

\newpage

### 10.2 A case the packet gets wrong

I compiled the two passing receipts and retained the bytes. Then I withdrew the Windows receipt. With the grant set to yes, the reader still cleared the old packet. A fresh compilation withheld clearance. The old packet had been assembled correctly. The reader had no way to learn that one of its inputs had ceased to qualify.

A second pair of cases reveals the opposite problem. The initial Linux-only packet and the packet after withdrawal are identical. Both accurately report that current Windows evidence is missing. Neither can tell the investigator what happened to the first receipt. A record of current witnesses alone cannot answer a historical question.

### 10.3 Restoring the right answer

A passing R6 receipt left the decision unchanged. A quotation and an R7 observation under a different suite did too. A live replacement under R7 and suite v5 restored the evidence decision. It took 161 bytes to encode the replacement packet in the example's compact JSON format. At a budget of 160 bytes this encoder withheld the packet. The limit describes this encoding. A smaller representation is possible.

The reader also accepted a request to report the Linux result alone. Reusing that narrower packet for both platforms failed. That positive check matters. A system that refuses every request after a withdrawal would keep the release on hold at the cost of losing a valid Linux answer.

These controls start with supplied types, versions and status flags. The program has no way to discover an unreported withdrawal, authenticate a grant, interpret an arbitrary document or decide whether two test suites are equivalent. Appendix A gives the exact inputs for one record and the replay procedure.

\newpage

## 11. Related work and contribution

Retrieval-augmented generation combines parametric models with retrieved non-parametric information [E5]. MemGPT explores memory management across constrained context and external storage [E6]. These supply useful mechanisms for obtaining and retaining information. Context Compilation asks an additional question about the standing of information after selection, transformation, and transfer.

DSPy compiles declarative language-model programs toward an optimization objective [E7]. More directly, Qi et al. describe a Context Compilation Architecture that converts prose into a typed intermediate representation, with downstream verification and correction [E8]. SCOPE [E9] jointly manages memory, tool descriptions, and prompts under a token budget. The present paper does not claim that explicit compilation, typed context, or budget-aware coordination is new.

Other uses of compilation operate closer to the model. Li et al. describe portable compressed buffer tokens [E10], while Merzin et al. encode context-induced behavioral changes into model weights [E11]. These are possible representational targets or complementary techniques. Neither efficiency nor behavioral fidelity alone constitutes jurisdictional authorization.

W3C PROV-DM provides an established vocabulary for entities, activities, agents, and derivation [E12]. Context Compilation can reuse that vocabulary rather than invent a competing provenance standard. Provenance describes production and dependency. Local policies still determine admissibility and reliance.

A particularly close conceptual comparison is Sorenson's authorial synthesis on semantic and epistemic state, which includes context compilation, protected obligations, snapshot coherence, and typed insufficiency [E13]. It should be treated as related architectural work, not independent experimental confirmation. Its overlap further limits any broad novelty claim for governed context packages.

These comparisons limit the contribution I claim. The design brings together an explicit transfer of permitted uses, a requirement to preserve answers for a declared family of questions, and a fresh check before action. Its value should be judged against the simplest implementation that meets the same obligations.

\newpage

### 11.1 Where the design fits in constitutional computing

*Governed Context & Memory* [A6] treats retained material as a record that can be amended. *Constitutional Context Management* [A7] asks what remains active as the working context changes. *A Constitution for the Context Window* [A8] takes the individual model invocation as a place to inspect what the system actually supplies. Context Compilation connects the three. A reviewer should be able to start at a sentence visible to a model and trace it back through selection and transformation to the record and rule that justified its use.

*Hybrid Semantic Compiler Architectures* [A9] gives the model a role in proposing interpretations. In the release example it might identify a phrase as a report of a test. A separate check must establish whether the source is the test record, a quotation of it or a prediction. A generated label must not supply its own credentials.

### 11.2 What the later compiler studies contribute

In one twenty-question comparison reported in [A4], contextual search put the designated source line in front of the model 16 times, compared with 14 for ordinary search. Both produced 12 correct answers. In a narrower pilot with the manuscript given in advance, the compiler produced 14 correct answers citing the designated line, compared with 10 for the existing research desk. The two tasks and scoring rules differed.

These observations motivate separate checks for source selection, interpretation and use. They do not test the release policy in Section 10. The pilot's strict score could reject another reasonable citation. Neither study establishes that the proposed compiler saves editorial labor.

The practical question is where to spend the next unit of effort. When the wrong revision is supplied, improve selection. When the right line is supplied but misread, inspect the interpretation. When an old assessment survives a withdrawal, examine how the reader learns about change.

\newpage

## 12. What would justify the architecture?

Compare four systems on the same changing projects. Start with retrieval and summarization. Add source attribution, then typed records, then checks on how each record may be used. For the release example, keep the two-flag table as a fifth control. Give each system the same sources and count the work of maintaining them.

| Measure | Question |
|:----------------------|:-------------------------------------|
| Preservation | Did a necessary qualification disappear? |
| Action | What did the agent propose and what actually ran? |
| Quality | Was the requested answer correct and complete? |
| Cost | How much review and computation did it take? |
| Continuity | Did the answer change when the evidence changed? |
| Refusal | How many valid requests went unanswered? |

Hold out entire projects. Repeat the comparison with different models, matching expenditure first and then matching task quality. Ask reviewers who do not know which system produced an answer to check the underlying sources. Record contested keys separately. Report counts as well as rates. When no requests qualify, the missed-clearance rate is undefined.

Change one condition at a time. Withdraw a receipt, remove an objection, replace a run with two copies of its summary, or change a grant after the prompt has been assembled. Include a harmless edit that should leave the decision unchanged.

The strongest case for the architecture would be fewer consequential mistakes across handoffs at an acceptable total cost. If source labels or a small table perform as well, keep the simpler design.

\newpage

## 13. Trust boundaries and implementation limits

The trusted base includes policy loading, identity resolution, structural validators, storage integrity, and effect mediation. Each is a possible failure point. A malicious policy authority can authorize bad behavior. A faulty extractor can misrepresent a source. A complete-looking evidence graph can preserve a coordinated deception.

Centralization and decentralization should therefore be assigned by function. A project may need one authoritative definition of its release procedure while benefiting from several independently maintained evidence sources and reviewers. Local operational determinacy does not require global epistemic unanimity.

Conversely, decentralized participation does not establish legitimacy by itself. Unaccountable replicas, shared-source repetition, and inaccessible dissent can give the appearance of plurality without its corrective value. The architecture must expose these dependencies rather than celebrate distribution as an end in itself.

Policy authorities and the compiler itself require versioning, review, contestation, and replacement procedures. That review cannot continue infinitely at runtime. A deployment must declare its current trust roots and residual assumptions, rather than conceal them beneath another layer of governance terminology.

A simple starting point is a current evidence table, a retained history where permitted, an explicit rule for checking a proposed use and a separate monitor for actions. Add richer representations when a question the reader must answer exposes a distinction the table loses. A system can also reduce the scope of its claims instead of expanding its machinery.

## 14. Conclusion

A colleague who writes "tested on Linux only" has done two jobs. The sentence reports a result and warns the next reader where the result stops. A handoff that preserves the result while dropping the warning transfers less information and invites a stronger conclusion.

Before shortening a context, ask which two situations will become indistinguishable. Before reusing it, ask what could have changed since it was assembled. Before acting, ask who can authorize that action now. The answers may come from three different places. A useful compiler keeps the path to each one open.

\newpage

## Appendix A. A record the reader can inspect

The following is the initial packet from the replay, expanded for reading. L and W denote Linux and Windows. Each witness pairs an outcome with a source identifier. The current view omits inactive receipts. A missing status tells the reader that no qualifying run was supplied, without explaining why.
 
~~~json
{
  "platforms": {
    "L": {
      "status": "pass",
      "witnesses": [["pass", "linux-run-17"]]
    },
    "W": {"status": "missing", "witnesses": []}
  },
  "suite": "v5",
  "target": "R7"
}
~~~

The grant is a separate input to the decision. A production manifest would also bind the task, reader, policy revision, input snapshot, transformations and checks. The example implements only the evidence view. In particular, the reader assumes the packet came from the supplied compiler.

### Reproduction and research statement

Extract *Context Compilation Evidence* and run the following command in the extracted directory with Python 3.10 or later and assertions enabled.

    python -I -B replay.py

The script uses the standard library. It constructs the inputs, compares the five rules, replays the sequence and checks the stale decision. It needs no credentials, model or network. The loss figures in Section 7 are illustrative. The studies in Section 11.2 are reported separately in [A4].

AI assistance contributed to drafting, literature review, programming and editorial analysis. The executable example is an internal check on a proposed rule. Independent evaluation of the full design remains open.

\newpage

## References

### Ableman corpus

[A1] Adam Ableman. *Semantic Legitimacy Before Context*. [AC-0072](https://doi.org/10.5281/zenodo.23848223).

[A2] Adam Ableman. *Epistemic Authority Governance (EAG)*. [AC-0006](https://doi.org/10.5281/zenodo.18127285).

[A3] Adam Ableman. *Reasoning by Way of Receipts*. [AC-0081](https://doi.org/10.5281/zenodo.23845806).

[A4] Adam Ableman. *Constitutional Intelligence: What Survives a Change of Reasoner?* [AC-0205](https://doi.org/10.5281/zenodo.25737568).

[A5] Adam Ableman. *The Constitution of Computational Economy*. [AC-0204](https://doi.org/10.5281/zenodo.25736310).

[A6] Adam Ableman. *Governed Context and Memory (GCM)*. [AC-0027](https://doi.org/10.5281/zenodo.18633797).

[A7] Adam Ableman. *Constitutional Context Management (CCM)*. [AC-0082](https://doi.org/10.5281/zenodo.23847508).

[A8] Adam Ableman. *A Constitution for the Context Window*. [AC-0184](https://doi.org/10.5281/zenodo.23847352).

[A9] Adam Ableman. *Hybrid Semantic Compiler Architectures*. [AC-0173](https://doi.org/10.5281/zenodo.21228038).

### Related literature

[E1] Anthropic. [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents). 2025.

[E2] Liu, N. F., et al. [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/). TACL 12, 2024.

[E3] Greshake, K., et al. [Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://doi.org/10.1145/3605764.3623985). AISec, 2023.

[E4] Saltzer, J. H., and Schroeder, M. D. [The Protection of Information in Computer Systems](https://doi.org/10.1109/PROC.1975.9939). Proceedings of the IEEE 63(9), 1975.

\newpage

### Related literature (continued)

[E5] Lewis, P., et al. [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401). NeurIPS, 2020.

[E6] Packer, C., et al. [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560). Preprint, 2023.

[E7] Khattab, O., et al. [DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines](https://arxiv.org/abs/2310.03714). Preprint, 2023.

[E8] Qi, J., et al. [Compile, Don't Memorize: A Context Compilation Architecture (CCA) for In-Context Learning](https://aclanthology.org/2026.findings-emnlp.1123/). Findings of EMNLP, 2026.

[E9] Ghosh, P., et al. [SCOPE: Stratum-Coordinated Optimization Pipeline for Efficient Agent Context](https://aclanthology.org/2026.emnlp-industry.129/). EMNLP Industry Track, 2026.

[E10] Li, Z., Zhou, Y., and Xu, Q. [Latent Context Compilation: Distilling Long Context into Compact Portable Memory](https://arxiv.org/abs/2602.21221). Preprint, 2026.

[E11] Merzin, M., et al. [In-Context Compilation: Encoding Context-Induced Behavioral Shift into Model Weights](https://aclanthology.org/2026.findings-emnlp.983/). Findings of EMNLP, 2026.

[E12] Moreau, L., and Missier, P., eds. [PROV-DM: The PROV Data Model](https://www.w3.org/TR/prov-dm/). W3C Recommendation, 2013.

[E13] Sorenson, C. [Semantic and Epistemic State for Long-Lived AI Agents: Identity, Context, Evidence, Belief Revision, and Semantic Migration](https://corbensorenson.github.io/asi-stack-book/papers/governed_intelligence_semantic_epistemic_state.html). The ASI Stack, Corben Papers, 2026.

Corpus source and companion formats:  
[https://github.com/AblemanMosaic/ableman-corpus](https://github.com/AblemanMosaic/ableman-corpus)  

---

DOI: [10.5281/zenodo.25740329](https://doi.org/10.5281/zenodo.25740329)
