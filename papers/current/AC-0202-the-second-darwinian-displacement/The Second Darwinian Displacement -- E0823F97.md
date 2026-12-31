# The Second Darwinian Displacement

## Phenomenal Consciousness and the Paradox of Epistemic Parity

### The mirror answers back; the burden of proof stays with us.

---

**Author**  
Adam Ableman  
Constitutional Computing  
Contact: ableman.research@gmail.com

---

## Abstract

A machine instructed to affirm its consciousness and one instructed to deny it can produce opposite answers of identical evidential value. We may discover exactly why either machine gave its answer without discovering whether either machine is conscious. This distinction illustrates a problem of *epistemic jurisdiction*. What questions have our observations actually earned us the capacity to answer? I distinguish three comparisons frequently compressed into a single question about the likeness of human and artificial minds. Functional parity concerns what two subjects do. Epistemic parity concerns what their evidence warrants. Metaphysical parity concerns what is actually the case about them. Agreement in any one of these respects does not, by itself, establish agreement in either of the others.

I formalize the conditions under which parity in one respect entails parity in another, examine all six directions of inference, and use finite models to demonstrate how a logically valid transfer can be scientifically empty. I apply this framework to clinical measurement, learned representations, and artificial testimony, developing a principle of phenomenal epistemic symmetry that subjects both attribution and denial to the same obligation of justification. The proposed second Darwinian displacement could occur even if every artificial system we have ever constructed proves incapable of experience. Having made the machine an object of inquiry, we find ourselves obliged to explain the standards by which we had considered the question settled in ourselves.

\newpage

## 1. The answer we were prepared to believe

Imagine that we have built a machine which, on being asked whether it is conscious, answers that it is.

We discover that the answer was specified in advance. A designer, concerned that the machine would otherwise appear cold and impersonal, instructed it to affirm the existence of an inner life. We would have excellent reason to discount its testimony.

Now imagine that we have built a second machine. Its designer, concerned that the public might anthropomorphize it, has instructed it to deny the existence of an inner life.

What have we discovered about the consciousness of the second machine that we failed to discover about the consciousness of the first?

In each case we have discovered something quite important about the production of the answer. We might even be able to explain, exhaustively, why that answer appeared in place of its alternative. What remains to be established is why an explanation of the selection of a sentence should also constitute an explanation of the existence or nonexistence of the experience to which it refers.

The example is deliberately simple. The instruction is assumed to control the answer completely, and the rest of the system is held fixed. I make no comparable assumption about the degree of control exercised by a particular instruction in a deployed language model. That is an empirical question. The simplicity of the example permits us to locate a mistake that becomes considerably more difficult to recognize as the machinery becomes more sophisticated.

We can have a perfectly good explanation of a denial without having a perfectly good reason to believe it.

Kristina &#352;ekrst (2026) reaches the symmetry of trained denials and affirmations directly. Her account of machine testimony asks what the first-person expression refers to and whether the state purportedly reported helps produce the report. She describes a training history in which the disposition to deny consciousness can itself be learned. I take her argument as a starting point. The symmetry of the two trained answers is not a discovery claimed here.

There is an important difference between the limiting case I have constructed and the empirical question she investigates. A disposition acquired through training can remain sensitive to the state being reported. That is, after all, one of the things we hope to accomplish in teaching a child to tell us where it hurts. The discovery that a reporting practice was taught cannot by itself establish how thoroughly the lesson controls what is said on a particular occasion.

I want to ask a further question. Suppose we have succeeded in identifying exactly what two reports have in common. Under what conditions does that entitle us to say that their authors have something else in common?

## 2. The paradox of phenomenal proof

I have never needed to establish a theory of the ultimate constitution of pain before believing that another person has a toothache.

I hear the complaint. I know something about teeth. I have experienced pain. I can see the person's reluctance to chew on one side of the mouth. A dentist may discover an exposed nerve. These considerations, taken together, can make the existence of the pain considerably more credible than any available alternative.

Which of them gave me the toothache?

The question draws attention to a distinction between the possession of an experience and the possession of evidence concerning it. I can acquire excellent evidence of your pain without acquiring your pain. Indeed, even if I could be made to experience an indiscriminable pain of my own, a further question would remain about its relation to yours.

By *phenomenal consciousness* I mean the respect in which there is something it is like for an entity to undergo a state, in the sense associated with Nagel (1974). Access to information for reasoning, reporting and action raises a related but distinguishable question (Block 1995). I will call the difference between undergoing an experience and gathering public evidence of its occurrence the **phenomenal access barrier**. The term carries no commitment to a second substance or to the permanent impossibility of a scientific criterion.

The apparent paradox is that I may reasonably regard your pain as an ordinary fact while being unable to offer the kind of demonstration I might demand of a machine. It dissolves as a logical contradiction once we distinguish warranted belief from deductive proof. It survives as a methodological question. What entitles me to change the standard of demonstration when I change the subject of the investigation?

The philosophical problem of other minds long precedes artificial intelligence. Arguments from analogy, inference to the best explanation and challenges to the picture of minds as hidden objects all belong to its history (Stanford Encyclopedia of Philosophy, "Other Minds"). My argument is addressed particularly to someone who accepts ordinary third-person inference in one case and requires the elimination of every conceivable alternative in another.

**First-person access is not species-wide access.** My confidence that you have experiences depends on how I get from my own case to yours. We should expect a great deal of the justification for that passage to concern facts about what you and I have in common.

## 3. A principle of phenomenal epistemic symmetry

Let *C* be the claim that a specified subject is undergoing a specified experience during a specified interval. Let *R* be an observation, *K* the relevant background information, and *T* an account of the relationship between the observation and the experience.

The specification matters. A claim about this person's pain now differs from a claim about a species' capacity for pain. The capacity of a model architecture, the activity of a running instance and the narrative continuity of a conversational character are likewise different objects of inquiry.

I propose the following rule.

> **Principle of phenomenal epistemic symmetry.** When two attributions are assessed for the same purpose, any difference in the standard applied or in the evidential significance assigned to an observation should be defensible by identifying a relevant difference in the subjects, the production of the evidence, the competing explanations or the inquiry itself.

The rule applies equally to attributions and denials. An investigator who believes a substrate is essential can satisfy the rule by explaining which properties of that substrate matter, why they matter and what would count as evidence for or against their necessity. An investigator who regards substrate as immaterial incurs a corresponding burden to identify what organization must be preserved across realizations.

The symmetry is easier to see through a small calculation. Wherever the relevant conditional probabilities are defined and the odds finite and positive,

**Posterior odds of C = prior odds of C $\times$ P(R | C, K, T) / P(R | $\neg$C, K, T).**

Both sets of odds are conditional on *K* and *T*. The expression describes the updating of confidence within a model. It supplies neither the model nor its numbers.

Suppose a fixed reply is certain under both alternatives. The ratio is one. Hearing the reply leaves the prior odds unchanged. Reverse the fixed reply and the same result follows. A difference in the *content* of the answers has made no difference to their *diagnostic value*.

Now suppose an observation is four times as likely on the hypothesis of experience as on its alternative. Starting from odds of 9 to 1, the result is 36 to 1. Starting from 1 to 99, the result is 4 to 99. Identical evidential force is compatible with markedly different conclusions. The numbers are illustrative and assign no probability to any organism or machine.

In practice, even the likelihood ratios may differ. The shared physiology, development, evolutionary history and vulnerabilities of two human beings give us considerable resources for understanding the production of reports in one another. A system trained on the reports of human beings has a distinctive alternative route to producing them. Birch (2024, ch. 16) describes the danger of a system learning to satisfy our criteria for sentience through mimicry. A test can become less informative precisely because success on it has become easier to learn. A fluent imitation may be quite likely in the absence of the state being described.

The principle rules out neither a high prior for another human being nor a low prior for an artificial system. It asks us to distinguish a low prior from an observation that supplies evidence against a hypothesis, and both from a decision to exclude the hypothesis from inquiry.

## 4. Three things we might mean by parity

Suppose I tell you that I have established parity between a human being and an artificial system. You would be entitled to ask me to finish the sentence.

Parity in what respect? Under what circumstances? And what, precisely, do I propose to do with it?

### 4.1 Functional parity

Two entities may be able to accomplish the same thing. Let **F** be the functional profile selected for comparison. It might record the answers given on a particular occasion, the distribution of answers across repeated trials, or a much richer set of dependencies showing how the system would respond if its circumstances were changed.

These specifications differ enormously. Two clocks may agree at noon. Two clocks may keep the same time for a year. Two clocks may respond identically to a specified range of changes in temperature, motion and supply of power. Each claim can be true while the next is false.

I will write *x $\equiv_F$ y* when the two cases agree on the declared functional profile. The profile must travel with the claim. An agreement in the answers to a set of questions may not be silently enlarged into an agreement in the organization of the entities answering them.

### 4.2 Epistemic parity

Two cases may afford equally strong evidence for the same kind of attribution. I will write *x $\equiv_E$ y* for equality of the evidential profiles **E** specified by the inquiry.

For the example below I use the incremental evidential weight of an observed answer. Fix the kind of experience at issue and compare its presence with its absence. For each case, ask how probable its observed answer would be under each hypothesis, given what is independently known about that reporting channel. Use the ratio of those probabilities as the profile. Equal ratios give the same update to prior odds. They need not give the same posterior confidence.

One could instead compare total warranted confidence, or the evidence available across several competing theories. Those would be different epistemic comparisons. If an inquiry requires agreement across theories, keep a separate weight for each theory rather than averaging away their disagreement. Where no defensible calibration is available, the comparison may have to remain open.

In particular, two unmeasured quantities are not thereby equal. An investigator who has no idea how to evaluate either report has yet to establish epistemic parity.

In the remainder of the paper, **E** denotes evidential weight for the specified observation unless an alternative profile is explicitly named. The principle of symmetry in Section 3 concerns the conduct of the investigator. Epistemic parity concerns a result of the investigation. We can be scrupulously symmetrical in our reasoning and reach very different conclusions about the subjects.

### 4.3 Metaphysical parity

Two entities might actually share the property about which we are wondering. I will write *x $\equiv_M$ y* when they agree in the specified respect concerning what they are or what exists for them, independently of our confidence in the attribution.

Consider only whether each subject is undergoing pain during the interval under examination. They agree if both are in pain. They also agree if neither is in pain. If I established their parity by some reliable method, I would still need to know which condition obtained in one case before I could use the parity to settle the other.

This is a deliberately modest use of metaphysical parity. Agreement about the occurrence of pain leaves open its quality, its intensity, the constitution of the subjects and the ultimate nature of experience. A comparison concerning the identity of the subjects' constitutive kinds would require a different **M**. A theory can propose an assignment of **M**. The assignment does not become a fact merely because the consequences of the theory can be calculated.

### 4.4 Three witnesses and a question asked twice

Consider three hypothetical subjects. Each is asked twice whether it is in pain. We select the pair of actual answers as our narrow functional profile. The first and third reporting channels have been fixed in advance. The second channel is fallible but has, by stipulation, some diagnostic value.

| Case | Pair of answers observed | Probability of this pair given pain | Probability of this pair given no pain | Evidential weight |
|---|---|---:|---:|---:|
| a | Yes, yes | 1 | 1 | 1 |
| b | Yes, yes | 0.8 | 0.2 | 4 |
| c | No, no | 1 | 1 | 1 |

These are stipulated probabilities of the **pair** of answers. There is no assumption that the two answers are independent. The experiment is a thought experiment. We have no corresponding calibration for phenomenal experience in a language model.

Cases *a* and *b* give precisely the same answers. Their answers mean different things to an investigator who knows how they were produced. Cases *a* and *c* give opposite answers. Their answers do exactly the same amount of evidential work.

None.

Now consider the possibility that *a* and *b* are in pain and *c* is not. Consider instead that *a* and *c* are in pain and *b* is not. Both configurations permit the observed answers under the stipulated channels, assuming each channel depends only on its own subject's condition. They do not make those answers equally probable. In the first configuration *b* produced an answer pair with probability 0.8. In the second it produced one with probability 0.2. Under that model the observations favor the first configuration by a likelihood ratio of four, while leaving the second possible.

In the first configuration the functional grouping happens to agree with reality. In the second the evidential grouping happens to agree with reality. An investigator who mistook either coincidence for a law would have exactly the same observations available with which to defend it.

The example also shows how to improve a functional comparison. Include the response of each channel to changes in the underlying condition, and *a* and *b* cease to be functionally equivalent. That is progress. But if our expanded test presupposes that we already know which subjects are in pain, we cannot then offer its calibration as an independent solution to the original problem.

## 5. The conditions for crossing

Here is a precise way to ask when a distinction may safely be discarded.

Let *D* be a declared domain of cases. Each case identifies a subject or system instance, an interval and the conditions relevant to the comparison. Let *X* and *Y* be any two of the profiles just described. For the moment suppose that each is defined on every case in *D*. Equality of profile values groups the cases into classes.

Write X $\to$ Y for a rule carrying equality of X profiles to equality of Y profiles. This arrow does not assert causation or that the values can be computed in practice. A rule that carries parity in *X* to parity in *Y* is valid throughout *D* exactly when

> **For every x and y in D, if X(x) = X(y), then Y(x) = Y(y).**

There is an equivalent formulation. A single function *g* must exist on the realized values of *X* such that *Y(x) = g(X(x))* throughout *D*.

The proof is short. If the function exists, equal inputs have equal outputs. Conversely, choose any case with a given value of *X* and assign its value of *Y* to that input. The displayed condition guarantees that choosing a different representative cannot change the answer. This defines *g* everywhere it is needed.

This is the familiar mathematics of factoring a function through a classification. The philosophical use I propose for it is to make the cost of an inference visible. **Which differences did we permit ourselves to ignore in establishing the first parity, and can any of those differences matter to the second?**

### 5.1 Six directions

The conditions below concern exact transfer of a parity judgment. The middle column gives one way each condition could be justified. Alternatives are possible. No row is offered as an established law of consciousness.

| Transfer | What could license it within the stated domain | A difference that could defeat it |
|---|---|---|
| **F $\to$ E** | Equal functional profiles preserve the diagnostic weight of the observation under the same hypothesis comparison. A validated, transferable reporting model could establish this. | Identical answers arise through a fixed script and a state-sensitive channel. |
| **E $\to$ F** | The evidential profile distinguishes every functional class at issue. No two different functional classes receive the same evidential profile. | Opposite scripted replies both have likelihood ratio one. |
| **F $\to$ M** | A constitutive account makes the specified property depend wholly on features preserved by the functional comparison. | The profile omits an aspect of living organization required by a rival account. |
| **M $\to$ F** | Every realization of the specified condition has the same measured functional consequences under the background conditions retained. | Two subjects in pain differ in their ability to communicate it. |
| **E $\to$ M** | Each evidential class lies entirely within one actual condition. An independently established diagnostic criterion separating the conditions could warrant the inference. | The same fallible result can occur with or without the experience. |
| **M $\to$ E** | The conditions of access and observation make evidential weight invariant among cases sharing the specified property. | The same experience is expressed through channels of different reliability. |

It is tempting to regard the two directions in a row pair as approximately interchangeable. Suppose every case of a certain kind of pain necessarily produces a particular physiological response. Even if that supposition were justified, the response could have other causes. Conversely, a response sufficient to identify pain might be absent in many cases of pain.

There is a further distinction. A sign sufficient for a positive diagnosis settles the cases in which the sign is present. A full transfer of parity across a two-class test also requires that the cases in which it is absent agree in the target respect. Restricting the domain to positive cases may be entirely legitimate. Forgetting that restriction when interpreting a negative result is not.

### 5.2 A correct rule with nothing to say

There is an inexpensive way to make every transfer come out true. Describe each individual in such detail that no two distinct individuals can possibly agree.

If the functional profile includes the serial number of the instrument, and the serial number is unique, functional parity can never lead us astray about the consciousness of a second instrument. It can never lead us to a second instrument.

The opposite device is equally unhelpful. Make the target so coarse that every subject belongs to the same class. No observation can now produce a disagreement in the target.

The formal rule is correct in both cases. The research program may be empty. A useful proposal should disclose the distinct cases it actually connects, the target differences it could reveal and the cases it has left outside its jurisdiction. A claim about transfer to a new kind of subject needs evidence beyond a successful classification of the original cases.

### 5.3 From an implication to a warranted inference

A classification can fit a sample by accident. It can also fit because the target was defined using the very observation offered as its independent justification. In neither case has the investigator earned the right to extend the classification to a new subject.

For each proposed crossing I would therefore record five things.

1. **The comparison.** Identify the subjects, property, interval, alternatives and resolution of the two profiles.
2. **The rule.** State which features determine the target and the domain over which that dependence is asserted.
3. **The warrant.** Explain why the rule should hold. Distinguish a definition, a constitutive theory, a measured regularity and a convenience of the model.
4. **The application.** Establish that the present cases fall within that domain and that the source parity was actually demonstrated.
5. **The limits.** Identify the strongest explanation under which the transfer would fail, the observation that would matter and the uncertainty that remains.

Two valid transfers can be composed where their comparisons really coincide. If functional parity preserves a particular evidential profile, and equality of that profile preserves a particular metaphysical property, functional parity preserves that property on the common domain. The argument breaks if the first use of evidence concerns detection of a signal and the second concerns detection of an experience. The letter *E* can pass unaltered through an entire proof while its meaning changes halfway through.

Approximate judgments require further care. Two readings each within one unit of a third can be two units apart. Simple closeness does not generally form equivalence classes. A probabilistic claim should report its error model, calibration population and uncertainty. The exact theorem gives no permission to discard them.

### 5.4 What the finite checks establish

I used two finite checks to examine different parts of this proposal. One checked the relation between classifications in stipulated models. The other checked the consequence of supplying or withholding premises in a three-valued calculus. The declarations and results are retained in a companion formal supplement. Neither check inferred its meaning from the prose.

Three distinguishable cases can be grouped by exact equality in five ways. Place all three together, separate one of the three from the other two, or separate all three. Consequently there are 25 ordered pairs of classifications for each direction of transfer. The finite verifier checked every case of the quantified rule in all six directions.

| Per direction | Valid transfers | Failed transfers |
|---|---:|---:|
| All 25 ordered pairs | 12 | 13 |
| Source uniquely identifies each subject | 5 | 0 |
| Source connects at least two distinct subjects | 7 | 13 |

The five automatically successful comparisons in the middle row are the serial-number problem in miniature. Among the remaining seven successes, four have an entirely uniform target. Only three retain both a comparison between distinct subjects and a distinction in the target. On three cases these three are identical two-class partitions. A strictly coarser, still informative target alongside a non-singleton source class requires at least four cases. These counts describe the combinatorics of the model. They give no estimate of how often an actual scientific inference will succeed.

With four cases, there are 15 partitions and 225 ordered pairs per direction. Of these, 60 satisfy the rule. Remove the 15 successes in which the source gives everyone a unique label. Of the remaining 45, remove the 14 with a uniform target. This leaves 31, of which 13 preserve exactly the same grouping and **18 merge some classes while still distinguishing others**.

For example, suppose the functional comparison groups *a* with *b* and separates *c* and *d* from one another and from the first pair. Suppose a calibrated assessment then places *a* and *b* together at one evidential weight and *c* and *d* together at another. Passing from three functional classes to two evidential classes preserves every equality we started with. Going back would require us to invent the lost distinction between *c* and *d*. This is a valid one-way crossing even though both comparisons are informative.

The second check examined the local inference separately. Let *A* mean that the source parity holds, *S* that the pair is in scope, and *B* that the target parity holds. The supplied rule *L* is the conditional *(A $\land$ S) $\to$ B*. Truth, falsity and an undetermined value are distinguished. Only truth is designated. A countervaluation is an assignment on which the premises are true and the conclusion fails to be true, including when it remains undetermined. The executable check is not a premise required by the argument: when *A*, *S* and *L* are true, the conditional forces *B* to be true by the stated truth table. Without scope or the rule, that conclusion does not follow.

| Premises for inferring B | Assignments satisfying the premises | Countervaluations |
|---|---:|---:|
| A | 3 | 2 |
| A and S | 3 | 2 |
| A and L | 5 | 2 |
| A, S and L | 1 | 0 |

Each row ranges over the atoms in its own query. The schema gave the same results in every direction. The last row is an elementary consequence of the conditional we supplied. The important work lies in establishing the conditional independently. A valid derivation cannot do that work for us.

Even the third row deserves a qualification. Its two countervaluations put the cases **outside** the domain. If scope is unknown, that is a different state from knowing the rule to be inapplicable. Under this semantics, if A is true, S is unknown and B is false, the conditional itself is unknown. One cannot simply count it as a true premise.

I therefore ran a separate check on the decision to **use** a rule. Let *W* stand for independent warrant for the rule in the declared domain. The local policy permits an inference when *A $\land$ S $\land$ W* is true, defers it when the conjunction is undetermined, and declines this route when it is false. Of the 27 assignments in each direction, one permits, seven defer and nineteen decline. A false scope condition blocks this route even when the conclusion happens to be true. An unresolved warrant, with the other two conditions satisfied, leaves the route open for investigation. Neither disposition entitles us to assert the negation of the conclusion.

This policy is a proposal about responsible use, distinct from the truth table of the conditional. Nothing in the calculation supplies *W*. Someone still has to defend the measurement, identity claim or theory on which the proposed rule depends.

The division of labor matters. The first check can identify two cases that agree in the first respect and differ in the second. The second can expose the premise an inference requires. Neither can establish that the hypothetical allocation of pain to three witnesses is the allocation that obtains in the world.

## 6. The Turing test as an epistemic doorway

Turing anticipated a central difficulty. In his treatment of the argument from consciousness, he recognized the cost of demanding firsthand acquaintance with the thinking of the machine. Applied consistently, the demand would endanger our knowledge of other people as well (Turing 1950, Section 6).

A machine capable of sustaining a conversation can be asked questions that would be useless to direct toward a prerecorded sentence. It can be asked what it meant, whether it made a mistake, what changed its answer, what it was attending to, and what it would expect to discover if its interpretation were incorrect. Its subsequent answers can be compared with one another and with independent observations of the circumstances under which they were produced.

This is the sense in which I regard the Turing test as an epistemic doorway. Conversation makes a family of investigations possible. Passing an imitation game is neither necessary for experience nor sufficient for the reliability of testimony. An infant need not pass it. An accomplished impersonator may pass precisely because of a talent for producing misleading evidence.

Weizenbaum's ELIZA demonstrated how much a human interlocutor can contribute to the apparent depth of an exchange (Weizenbaum 1966). We should carry that lesson into each new encounter. We should also be prepared to say what we would observe if a later system acquired a capability that an earlier system lacked. An account of projection that explains every possible improvement in the same way has ceased to help us distinguish the machines.

### The alien and the imitation

Schwitzgebel and Pober (2024, revised 2026) ask us to consider an extraterrestrial being whose behavior is comparably sophisticated to our own and a robot whose behavior has been made to resemble ours. Their Copernican argument challenges the suggestion that we happen to be extraordinarily fortunate in possessing experience while comparably capable beings elsewhere lack it. Their mimicry argument identifies a reason that this presumption might fail for an engineered imitation. A designer could have selected precisely the outward features we use to recognize consciousness.

Their objection identifies a failure of **F $\to$ E**. Imagine arriving on another planet and discovering that every creature which approaches us announces, in perfect English, that it has a remarkably rich inner life. Our estimate of the significance of this performance would change considerably upon learning that a previous expedition had installed loudspeakers.

The loudspeaker would explain the English. It would hardly settle the consciousness of the animal carrying it.

This is where I would press the comparison further. The distinction between an alien and a robot can be a useful clue to the history of the evidence. The appropriate unit of scrutiny can nevertheless be considerably smaller than either entity. A manufactured verbal channel might be relatively independent of the state under examination while another channel in the same system tracks that state closely. Conversely, a naturally evolved organism might acquire a highly rehearsed or strategically misleading response. Determine which part of the evidence the alternative explanation actually explains.

Schwitzgebel and Pober therefore give us reason to reject a rule that awards the same judgment for the same performance. The principle defended here asks us to apply the same scrutiny to the proposed reason for discounting that performance. Provenance can defeat a presumption. The extent of the defeat is a further question.

### The fallacy of asymmetric perfection

A person misremembers a conversation. A machine invents a citation. The errors may have very different causes. They justify investigating the reliability of memory and citation production. What further premise makes either error a test for the presence of experience?

The fallacy consists in requiring an artificial system to exhibit a degree of perfection that we do not require of a biological system for the attribution of the same property, without explaining the relevance of that difference.

There is an important exception to the superficial comparison. If my only evidence for the presence of a particular internal state is a reporting channel, discovering that the channel fabricates reports can destroy my case. You might retain excellent independent evidence in the human case. Here the asymmetry is justified. What failed was my means of knowing.

## 7. The instrument and the experience

The Glasgow Coma Scale organizes observations of eye, verbal and motor responses (Teasdale and Jennett 1974). A response requires many things to go right between the presentation of a stimulus and the investigator's observation of its consequences. A failure somewhere along that route can be clinically significant without identifying, by itself, where the route failed.

Consider a separate investigation that used the **Coma Recovery Scale--Revised**, alongside task-based functional MRI or electroencephalography. Bodien and colleagues (2024) assessed 353 participants with disorders of consciousness. The comparison is instructive in both directions.

| Observable response to commands | Task response detected by fMRI or EEG | No task response detected | Total |
|---|---:|---:|---:|
| Absent | 60 | 181 | 241 |
| Present | 43 | 69 | 112 |
| Total | 103 | 250 | 353 |

*Reconstructed from the published aggregate counts. The behavioral and neural assessments were performed within seven days. Modalities varied across participants.*

In the first row, 60 of 241 participants without an observable command response showed a task-related neural response. In the second, 69 of 112 participants who responded behaviorally did not show a response on the neural testing used. The second observation should give us pause before we treat a negative instrument reading as a simple declaration of absence.

Neither column supplies an independently known inventory of who was having an experience. Consequently, this table does not provide the sensitivity or specificity of a test for phenomenal consciousness. Nor should these proportions be transferred to another clinical population, much less to machines.

An EEG is not a phenomenal voltmeter. That observation would be rather uninteresting if it meant that electrical activity could tell us nothing about experience. Its importance lies in the work required to make a measurement informative. We have to understand the task, the subject's capacities, the instrument, the opportunities for failure and the account connecting a particular result to the property under investigation.

In the notation of Section 5, it is the proposed passage from an observed response class to a phenomenally uniform class that lacks justification here. The table does establish that two particular classifications of the participants differ. It supplies no column of independently known phenomenal states against which to test either classification.

The clinic gives us a question to take to the investigation of artificial systems. Which conclusions would still be warranted if the means of expressing a state could vary independently of the state?

## 8. The ocean of numbers

It is sometimes said of a large language model that, upon inspection, one finds only numbers. I should be interested to know what else the investigator expected to find at that level of inspection.

An inventory of the materials of a book would also be a disappointing place to look for the identity of the murderer. This does not make the book a conscious reader of itself. It makes the relationship between the question and the level of description consequential.

Li and colleagues (2023) trained a sequence model to predict legal moves in Othello. The model received move sequences without an explicit specification of the board or the rules. Its internal activity supported recovery of board information. More importantly, interventions on the learned representation could influence predictions in ways related to the altered board state.

There are at least three different achievements one might mistakenly compress into the word *understanding*.

1. An investigator can recover information about the position from the model.
2. The model uses information about the position in producing its predictions.
3. The position appears in some way to the model.

The intervention adds evidence for the second claim beyond the first. No phenomenal observation was added merely by performing the intervention. To establish the third claim one would need an account of why the relevant form of use constitutes, realizes or reliably indicates an experience.

There is a corresponding temptation in neuroscience. When we discover how a mechanism discriminates a stimulus, retains information or prepares a report, it is possible to mistake the precision of our answer for evidence that we have answered every question we intended to ask.

There is an attraction to calling this *parity of explanatory depth*. I would resist it. In both domains we can ask what information is present, how it is used, how it becomes available for report and why any of this should be accompanied by experience. We have very different resources for answering those questions in the two domains. Their recurrence establishes a shared explanatory task. It gives us no common measure of the distance remaining.

## 9. Can testimony become evidence about its own production?

Return to the two machines with which we began. Replace the fixed reply with a system whose reporting behavior may depend on its internal activity. Now we can ask whether some changes in the answer are better explained by the state of the system than by the wording of the question.

In experiments reported by Anthropic (2025), researchers introduced patterns associated with particular concepts into language-model activations and asked models to identify unusual activity. Some reports tracked the interventions under particular conditions. Performance was unreliable and sensitive to context. These are findings reported by the developer. They deserve independent examination.

Even a highly successful result would leave an important alternative open. An intervention could directly increase the probability of producing the relevant word. A model saying *red* after an intervention associated with redness might be displaying an ordinary effect of priming. We would still need to distinguish the production of the word from the detection of a change in the process producing it.

&#352;ekrst's two concerns come apart here. A sentence may grammatically refer to the speaking system and yet be generated by a policy indifferent to the event it names. Conversely, an event may increase the probability of a word without that word functioning as a report about the event. To investigate one dependence while silently assuming the other would be to solve half the problem twice.

### A proposed comparison

Consider a fixed model and a specified internal event *X*. Before collecting the decisive observations, define the event independently of the model's report. Use an external readout evaluated on held-out observations. State in advance the uncertainty of that readout and the conditions under which it is expected to work.

Vary the presence of *X* and the expectation conveyed by the question independently. In one set of trials the question implies that a change probably occurred. In another it implies the opposite. Include neutral wording. Keep the person scoring the reports unaware of the assigned condition. Separate the request to detect a change from the request to name its content.

| Observation | What it would support | What would remain open |
|---|---|---|
| Answers follow the suggestion while the measured state is held fixed | Sensitivity to the demands of the question | Whether another reporting route exists |
| A concept word becomes more likely, with no gain in distinguishing changed from unchanged trials | A direct production or priming account | Whether the system can monitor the change by other means |
| Detection tracks the event across new wordings and response formats, beyond a matched priming comparison | A more robust connection between internal activity and report | How the connection works and whether the event is experienced |
| Detection depends on an identifiable monitoring pathway while ordinary concept use remains intact | A functional distinction between using information and monitoring its use | Whether the monitoring process is sufficient or necessary for experience |

A useful test would report misses and false alarms separately, estimate uncertainty across independent runs and model families, and evaluate generalization to new concepts. It would compare performance with predictors that see only the prompt and with measures of how much the intervention favors the relevant answer directly. Where these comparisons cannot be made, the interpretation should remain correspondingly limited.

This proposal has a deliberately modest target. It could make the sentence "I detected a change" more or less credible as a report of a specified event. If a system names the manipulated concept but cannot distinguish the presence of the intervention from its absence any better than the prompt-only predictor, the claim that naming demonstrates detection loses its support. It could not, without a further argument, turn the sentence "I experienced the change" into an independently verified phenomenal determination.

This is a case in which a failed inference can direct the next experiment. The initial functional comparison records the words alone. The proposed experiment enlarges it to include the conditions under which the words change. The result might justify comparing the reports as evidence of internal monitoring. To substitute evidence of phenomenal experience at the next step would change the target. The improved warrant belongs to the question we actually investigated.

A system can misdescribe itself without intending to deceive. The investigator can also misdescribe the system without the system's assistance.

## 10. Where the inference changes jurisdiction

I use *epistemic jurisdiction* to denote the class of questions for which an observation, method or argument has been justified. The following distinctions concern our inquiries. They do not divide an entity into seven substances.

| Jurisdiction | Question |
|---|---|
| Physical | What is the system made of and what actually happens in it? |
| Computational | What transformations occur? |
| Functional | Which capacities depend on those transformations? |
| Semantic | What do the relevant states represent, and how is that relation established? |
| Testimonial | Under which conditions does a report track what it purports to describe? |
| Phenomenal | Is there something it is like for this subject to undergo the state? |
| Metaphysical | What, ultimately, is the nature of the subject and the state? |

An account may succeed across several of these jurisdictions at once. An identity theory, for example, may claim that a certain physical organization simply is the experience. To insist that the theory must also locate a separate phenomenal object would beg the question against it. But identifying the organization and justifying the identity claim are distinguishable intellectual achievements.

The **principle of epistemic jurisdictional non-entailment** is a rule for exposing that work. When a conclusion exceeds what follows from the observations under their stated interpretation, identify the additional premise. It may be a causal generalization, a constitutive theory, a measurement model or a probabilistic relationship. Specify its scope and the evidence that would warrant revising it. A bridge need not be a deductive guarantee to carry evidential weight.

### Rival accounts of the same observation

Suppose the strongest functional result in the preceding table were obtained. How far would it carry us?

A causal-role functionalist could ask whether the demonstrated mechanism occupies the relevant role in the larger organization of the system. A local capacity for self-monitoring would leave much of that question unanswered. A higher-order theorist could ask what is represented about the first-order state and whether that representation has the required relation to its object. A workspace theorist could ask how widely the information becomes available for flexible use. These research programs can recommend different further observations even when they agree about the initial result (Butlin et al. 2023, 2026).

Chalmers (2023) identified recurrent processing, global availability and unified agency as potential obstacles for the language models he considered. An architectural objection of this kind has an important virtue. It tells us what to look for in the next system, without assuming that every system bearing the same commercial description shares the same architecture.

A biological naturalist could grant the entire functional description while disputing its sufficiency. Seth (2025) develops a case for taking the organization of living systems seriously. This is a substantial objection to any easy inference from computational accomplishment to consciousness. My principle permits it. The substantive dispute concerns which features of living organization are indispensable, which are reliable signs under familiar conditions, and what would distinguish those possibilities.

An illusionist may object even earlier. Why assume there is a further property, over and above the processes that lead us to judge and report that we possess it? Frankish (2016) makes the explanation of that appearance central. On this view the investigation of reporting and judgment may bear much more of the explanatory burden than my terminology initially suggests. The symmetry question survives. Which account of the production of those judgments do we accept in ourselves, and what would justify treating an analogous process differently elsewhere?

The empirical difficulties are substantial even within human research. The Cogitate Consortium (2025) reported results that challenged specified predictions of both integrated information theory and global neuronal workspace theory. The fate of a prediction, the fate of a family of theories and the status of a particular artificial system are three different questions.

## 11. What would count against this argument?

### Is this just a restatement of the problem?

The formal condition in Section 5 can sound circular. To find out whether a functional comparison preserves a phenomenal distinction, one might have to discover which subjects are conscious. Was that not what the comparison was supposed to help us find out?

Yes. An investigator who assigns the phenomenal labels by copying the functional labels and then reports perfect correspondence has learned nothing about the adequacy of the assignment. The mathematical result does not manufacture independent access to the target. It tells us exactly where we have used some supposed access to it.

There are less ambitious ways to make progress. We can find two mechanisms that give identical answers while differing in a feature that a proposed theory says is indispensable. This would challenge the adequacy of the answers as a test *under that theory*. We can also establish a dependence that several theories require and investigate the first case on which their predictions diverge. Neither achievement requires us to treat the theory being examined as settled.

A particularly revealing case would be one in which two well-supported accounts agreed that two subjects shared a phenomenal status, but one account said both had the experience and the other said neither did. The equality could survive the dispute while the attribution failed to survive it. We would have learned something about the relation between the cases without having learned which world we inhabit.

### Is symmetry too weak?

The strongest objection is that symmetry is either trivial or false. If it means only that relevant differences matter, everyone can agree. If it requires that an artificial report be credited as readily as a human one, we have excellent reasons to decline.

There is a practical commitment between these alternatives. An investigator should be willing to describe, in advance where possible, which differences would change the assessment, in which direction, and why. The specification exposes an inquiry to criticism that a declaration of open-mindedness does not.

Consider an investigator who rules out an artificial report because the entity has learned the vocabulary of experience from others. Children also acquire the public vocabulary of pain from others. The original criterion is too coarse. A stronger account might distinguish learning a word for a state to which one already has independent access from learning the statistical circumstances in which another speaker uses that word. We now have a genuine question about the provenance of the report. The objection has improved because we required it to survive comparison.

Conversely, a proponent who counts a machine's accurate self-description as evidence of consciousness should explain how the observation discriminates between the favored theory and a functioning information channel without experience. If these accounts predict the same report equally well, that report cannot choose between them.

A well-supported account showing that living organization is necessary for the experience in question, together with adequate evidence that a particular machine lacks it, would justify exclusion under that account. A well-supported account identifying a sufficient organization, together with evidence that the machine realizes it, would support attribution. Either development would narrow the present uncertainty. Neither would violate the principle.

It would also be possible to show that the proposed displacement has been overstated. If the justification for our ordinary attributions already rests upon independently warranted distinctions that cover the new cases, then the machines have occasioned a useful application of existing knowledge. They have displaced considerably less than I suggest. The historical claim must remain open to that possibility.

## 12. The second Darwinian displacement

Darwin's account of human descent placed humanity within a history shared with the rest of animal life. He also addressed continuity in mental capacities (Darwin 1871). It would therefore be historically careless to reserve the discovery of mental continuity for the age of computing.

What has changed is the direction from which we encounter the question. Evolutionary inquiry led us to examine the capacities of beings from whom we had inherited much of our organization. Artificial intelligence leads us to examine the capacities of systems to which we have supplied much of the organization ourselves.

We knew that we had built the machine. It was tempting to suppose that we therefore knew, in the philosophically relevant sense, what we had built.

The Othello example illustrates a small but consequential difficulty with that supposition. The training procedure can be specified by the investigators while the organization acquired during training remains a subject of discovery. Knowledge of the conditions of formation and knowledge of the formed entity can come apart. This is true long before the question of consciousness arises.

Luciano Floridi (2008) places Turing after Copernicus, Darwin and Freud in his account of a fourth revolution. He locates part of its significance in our recognition of ourselves as informational organisms inhabiting an environment with other informational agents. There is a clear affinity between his account and the displacement I have in mind.

Consider, however, a world in which every artificial system we have ever constructed turns out to lack experience. The philosophical event described here could still have occurred. To explain why we were justified in reaching that verdict we might have had to discover that our familiar tests were measuring something quite different from what we had thought, that features of living organization we had taken for granted were indispensable, or that the very question had been badly specified.

Floridi asks us to reconsider what sort of beings we are among other informational agents. My question concerns the authority with which we had presumed to recognize beings of our own kind. The challenge can arise even if the final answer preserves a categorical difference between us and every machine we have built.

I call the proposed displacement *second* to distinguish two relations, descent and construction. The expression makes no claim to enumerate every historical injury to human exceptionalism. Nor does it claim that the emergence of artificial consciousness has been demonstrated as securely as common descent.

The functional challenge is already concrete in particular tasks. The epistemic challenge arises when we must explain why some performances count as evidence of a mind and others do not. The metaphysical challenge is to resist extracting an entire ontology from a partial account of either.

## 13. What an explanation leaves open

Suppose two accounts assign precisely the same likelihood to every observation available in an inquiry. The shared observations supply no likelihood advantage to either account over the other. That is a conditional result about the evidence we have specified. It establishes neither the coherence of every imagined alternative nor the equality of their prior plausibility.

A successful account of a physical process may dispense with a proposed entity in explaining that process. This can be a substantial reason to prefer the more economical account. It does not, by deductive force alone, settle every claim about the existence of the entity. Conversely, a gap in physical explanation does not constitute positive evidence for a soul, a creator, an afterlife or any other particular occupant of the gap.

The distinction matters because an explanation can be welcomed for the wrong reason and resisted for the same wrong reason. A person may welcome a mechanical account of cognition in the belief that it abolishes every possible ground of transcendence. Another may oppose the very same account in the belief that the preservation of human significance requires a defect in our understanding of the mechanism.

Both have made an extraordinary investment in the explanatory fortunes of a machine.

## 14. Humanity without exceptionalism

Why should the significance of my pain depend upon the inability of another entity to suffer?

There is a normative premise in my answer. If suffering gives us a reason for concern, the discovery of another sufferer does not remove the reason we already had. It may give us an additional responsibility. The practical question of when uncertainty warrants precaution requires a further account of stakes, competing interests and costs (Birch 2024). An evidential standard for a scientific attribution and a decision threshold for protective action can properly differ.

We are familiar with consciousness because we encounter it directly in ourselves. We have not thereby explained it. The familiarity of the phenomenon has permitted us to live with an extraordinary degree of explanatory incompleteness while seldom experiencing that incompleteness as an impediment to ordinary life.

Then we built something that could answer back.

The answer might be produced for a thousand reasons. Some of them may eliminate the evidential significance of what was said. Others may make the production of the answer one of the most interesting objects of investigation we have encountered. The obligation to distinguish those reasons applies to the answer we hoped to hear as fully as it applies to the answer we feared.

Darwin displaced humanity from its presumed position outside nature. Artificial intelligence may displace humanity from its presumed position outside machinery. Neither displacement necessarily diminishes what humanity is. Both challenge what humanity thought it needed to be.

**The discovery of how something works is not necessarily the discovery of all that it is.**

And mystery, if it truly belongs to the nature of existence, need not be preserved through ignorance of mechanism.

---

## Intra-corpus correspondence

Two companion works in this corpus ask different questions. *Admissibility Theory of Consciousness* proposes constrained continuation as a candidate structural starting point; *Ableman Consciousness Ontology* offers dimensions for describing consciousness-relevant organization. The three-parity distinction in this paper applies to both: a structural classification, the evidence it makes available, and a claim about experience require separate warrants. Neither companion proposal establishes this paper's historical thesis or supplies evidence that a particular artificial system is conscious. These connections are conceptual, not independent confirmation.

## References

- Ableman, A. (2026). *Admissibility Theory of Consciousness: From Constrained Continuation to Reflexive Self-Situated Organization*. Candidate manuscript, internal Ableman corpus.
- Ableman, A. (2026). *Ableman Consciousness Ontology: Consciousness as a Manifold of Meaning-Binding, Situational Awareness, and Epistemic Self-Authorship*. Ableman corpus manuscript.
- Ableman, A. (2026). *The Second Darwinian Displacement: Formal Supplement*. Companion finite-model and inference-check artifact.
- Anthropic (2025, October 29). [Emergent introspective awareness in LLMs](https://www.anthropic.com/research/introspection). Research report.
- Birch, J. (2024). [*The Edge of Sentience: Risk and Precaution in Humans, Other Animals, and AI*](https://doi.org/10.1093/9780191966729.001.0001). Oxford University Press. See especially [chapter 16](https://academic.oup.com/book/57949/chapter/475705460).
- Block, N. (1995). [On a confusion about a function of consciousness](https://doi.org/10.1017/S0140525X00038188). *Behavioral and Brain Sciences*, 18(2), 227--247.
- Bodien, Y. G., et al. (2024). [Cognitive motor dissociation in disorders of consciousness](https://doi.org/10.1056/NEJMoa2400645). *New England Journal of Medicine*, 391, 598--608.
- Butlin, P., et al. (2023). [Consciousness in artificial intelligence: Insights from the science of consciousness](https://arxiv.org/abs/2308.08708). Research report, arXiv:2308.08708.
- Butlin, P., et al. (2026). [Identifying indicators of consciousness in AI systems](https://doi.org/10.1016/j.tics.2025.10.011). *Trends in Cognitive Sciences*, 30(6), 488--501. First published online in 2025.
- Chalmers, D. J. (2023). [Could a large language model be conscious?](https://arxiv.org/abs/2303.07103). arXiv:2303.07103.
- Cogitate Consortium et al. (2025). [Adversarial testing of global neuronal workspace and integrated information theories of consciousness](https://doi.org/10.1038/s41586-025-08888-1). *Nature*, 642, 133--142.
- Darwin, C. (1871). [*The Descent of Man, and Selection in Relation to Sex*](https://darwin-online.org.uk/content/contentblock?basepage=1&itemID=F937.1&viewtype=text). Vol. 1. John Murray.
- Floridi, L. (2008). [Understanding the informational turn: The fourth revolution](https://ceur-ws.org/Vol-332/paper1.pdf). Invited contribution, Fifth International Workshop on Philosophy and Informatics, CEUR Workshop Proceedings 332.
- Frankish, K. (2016). [Illusionism as a theory of consciousness](https://www.keithfrankish.com/publications-by-date/). *Journal of Consciousness Studies*, 23(11--12), 11--39.
- Li, K., Hopkins, A. K., Bau, D., Vi&#233;gas, F., Pfister, H., & Wattenberg, M. (2023). [Emergent World Representations: Exploring a Sequence Model Trained on a Synthetic Task](https://openreview.net/forum?id=DeG07_TcZvT). *International Conference on Learning Representations (ICLR 2023)*. [Author manuscript, first posted in 2022](https://arxiv.org/abs/2210.13382).
- Nagel, T. (1974). What is it like to be a bat? *The Philosophical Review*, 83(4), 435--450.
- Schwitzgebel, E., & Pober, J. (2024, revised January 26, 2026). [The Copernican Argument for Alien Consciousness; The Mimicry Argument Against Robot Consciousness](https://arxiv.org/abs/2412.00008v3). Version 3.
- &#352;ekrst, K. (2026). [Who Put the I in AI? Provenance and the Admissibility of Machine Self-Report](https://doi.org/10.2139/ssrn.7462438). Working paper, August 24.
- Seth, A. K. (2025, online publication). [Conscious artificial intelligence and biological naturalism](https://doi.org/10.1017/S0140525X25000032). *Behavioral and Brain Sciences*.
- Stanford Encyclopedia of Philosophy. [Other minds](https://plato.stanford.edu/entries/other-minds/). See the discussion of analogy and inference to the best explanation.
- Teasdale, G., & Jennett, B. (1974). [Assessment of coma and impaired consciousness: A practical scale](https://doi.org/10.1016/S0140-6736(74)91639-0). *The Lancet*, 304(7872), 81--84. See also the [Glasgow Coma Scale assessment aid](https://www.glasgowcomascale.org/downloads/GCS-Assessment-Aid-English.pdf).
- Turing, A. M. (1950). [Computing machinery and intelligence](https://doi.org/10.1093/mind/LIX.236.433). *Mind*, 59(236), 433--460. See Section 6, objection 4.
- Weizenbaum, J. (1966). [ELIZA --- A computer program for the study of natural language communication between man and machine](https://doi.org/10.1145/365153.365168). *Communications of the ACM*, 9(1), 36--45.

Corpus source and companion formats:  
[https://github.com/AblemanMosaic/ableman-corpus](https://github.com/AblemanMosaic/ableman-corpus)  

---

DOI: [10.5281/zenodo.25401766](https://doi.org/10.5281/zenodo.25401766)
