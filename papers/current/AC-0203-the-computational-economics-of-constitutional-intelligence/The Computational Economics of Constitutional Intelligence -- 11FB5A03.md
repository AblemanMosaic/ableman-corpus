# The Computational Economics of Constitutional Intelligence

## What May a Machine Afford to Remember?

### *The cheapest answer is the one we can still afford to question.*

---

**Author**  
Adam Ableman  
Constitutional Computing  
Contact: ableman.research@gmail.com

---

## Abstract

A payment was approved. The connection failed. Should the caller try again? An archive can preserve the approval perfectly and leave the caller one retry away from paying twice. The more valuable thing to preserve is a way to check whether the transfer took effect. This paper examines the economics of preserving that kind of knowledge. A system can retain an answer, a path to evidence, or a procedure for deciding what current evidence warrants. Each has a different useful life.

In a replay of 768 requests, reusing 48 reviewed interpretations avoided 308 model calls and yielded 28 more correct eligible answers. A simple checked table matched the richer registry. The modeled inference savings left 3.80 machine seconds per interpretation for acquisition and upkeep. In a separate experiment, two small language models matched 59 of 60 decisions when supplied with structured observations. When they had to extract the observations, agreement fell to 22. Recognizing a familiar situation can cost more than applying its decision rule. A break-even test identifies the recurrence rate needed to recover that investment. Whether it pays for human review remains open.

\newpage

## 1. The receipt that went missing

A payment service returns permission to submit a transfer. The connection drops before the caller receives a receipt. Should the caller submit it again?

A search can find the authorization. A model can explain why it was issued. Both can be perfectly accurate and leave the question unanswered. A decision to allow the transfer and an observation that it happened are different events. The missing receipt leaves at least two live possibilities. The transfer failed, or it succeeded and its acknowledgment failed. Repeating the operation can be costly in either direction.

An authorization record answers whether the transfer may proceed [A2]. To decide whether to retry, the caller needs a way to identify the same transfer, a current observation from the processor and the processor's rule for a repeated request. A pending status can still leave the outcome open. A safe response may be to wait and reconcile.

The distinction between permission and outcome is reusable even as the payment changes. In the reference system, withholding the passage on authorization changes four of 429 recorded readings. These concern permission, recognition of progress, reconciliation before retry and physical actuation [R6]. The source paper remains intact. The other 425 readings retain their recorded status. This is a measure of recorded dependencies. An omitted dependency would also appear unaffected.

Constitutional computing makes the conditions for using a result explicit enough to inspect, challenge and revise. Its economic claim is testable. Compare a system that records those conditions against the simplest alternative that can do the same work. Which error did the additional record prevent? Which investigation did it spare? How much did someone spend keeping it current?

## 2. What is being accumulated?

Call a stock of reusable, reviewed interpretations *semantic capital*. Its economic value depends on the work it can save over its remaining useful life, less the cost of keeping it reliable. Some of it lasts longer than the facts from which it was learned. The method for checking whether a payment completed may survive a change of account, payment provider or reporting period. The old answer rarely does.

For a question $q$ at time $t$, write a reviewed interpretation as

$$
I = (q, m, D, S, W, R).
$$

Here $m$ is an operation, $D$ names the dependencies, $S$ restricts the circumstances in which it applies, $W$ records why the evidence warrants that reading, and $R$ describes what triggers review. A practical reader needs separate answers to five questions [A1].

1. **Meaning.** Which operation would answer the question asked?
2. **Origin.** Where did this representation come from, and what authenticates that account?
3. **Currency.** Do the cited observations still apply to this subject?
4. **Permission.** May this receiver use them for this purpose?
5. **Outcome.** What evidence records the effect, if one was attempted?

The practical invariant is that a reused interpretation must still answer the question asked. Suppose a regression suite grows from 407 tests to 420 after a repair. The original count is still 407 [R1]. Updating every occurrence of 407 would lose a fact. Keeping every occurrence would give a stale answer to a question about the repaired suite.

This distinction can be implemented cheaply. A row in an ordinary table can hold a method identifier and the current version of its source. With frequent use and stable questions this may suffice. A more elaborate record becomes useful when the same interpretation must be reconsidered after a change, challenged by a second reader, or transferred to a receiver with different evidence.

A matching digest gives evidence of byte identity with a supplied reference. A party who supplies both the object and its expected digest has supplied no independent testimony about its origin. Likewise a source can be authentic and obsolete. The Three Hash Rule distinguishes commitments concerning state, meaning and governance [A4]. This implementation uses those commitments for detecting change. It leaves verification of a sender's identity outside the manuscript demonstration.

### 2.1 A test for representation sufficiency

Two drafts of *The Second Darwinian Displacement* have the same title and date. One lists "evidential weight" among its keywords. The other does not [M4]. A cache indexed by title and date cannot answer both questions correctly. No increase in the speed of that cache can recover the discarded distinction.

Let $x$ be an evidentiary situation, $r(x)$ its retained representation, and $d_q(x)$ the warranted decision on question $q$. Allow yes, no and hold. The representation is sufficient for a deterministic decision on a declared domain $X$ when

$$
\forall x,y \in X,\quad r(x)=r(y) \Rightarrow d_q(x)=d_q(y).
$$

The condition is necessary for a decision based on $r$ alone. Equal retained inputs must produce equal outputs. It is also sufficient for a function on the image of $r$ to exist. Assign each retained value the common decision of its preimages. Existence does not establish that the function is computable at acceptable cost or that its premises are true.

Adding draft number separates the two manuscripts. It would fail again if a correction silently changed a file under the same number. A commitment to the source bytes detects that second change. Whether the altered sentence affects the decision still requires a dependency or a fresh examination.

An actual revision of *A Cognitive ABI for Capability-Centered Computing* illustrates the harder case [M7]. One draft identifies the worker selected for a task. A later check asks which operation the worker declared. The same worker can copy, move or delete a record. No examination of the worker's name can distinguish those declarations. In the comparison, 517 of 526 eligible later lines aligned with the earlier draft [R3]. The declaration still had to be obtained. Even the right declaration would leave the actual effect to be observed.

### 2.2 What counts as a fair comparison?

Retrieval-augmented generation brings external passages into a model's answer [P1]. Provenance models record how information was derived [P2]. Both are useful here. A retrieved passage can be relevant yet inapplicable to this revision. A derivation can be fully documented and rest on a mistaken premise. The experiments separate finding evidence, identifying the operation, supplying its inputs and applying it. Each step gets a simpler comparator where one is available.

## 3. The economic test

Choose a service requirement before comparing strategies. Let $V$ count correct, supported answers to eligible requests. Count refusals of eligible requests separately from assertions made without support. Report $V$ against all eligible requests and unsupported assertions against all ineligible requests. A missing class leaves its rate undefined. A service that refuses every question can achieve perfect restraint and deliver no useful answer. At a common quality floor and $V>0$, $C_j/V$ measures cost per supported answer. When support has not been independently checked, report agreement with the key separately.

Over a fixed horizon, write the cost of a strategy $j$ as

$$
C_j = F_j + N c_j + U m_j + H_j w + L_j .
$$

$F$ is setup, $N$ the request count, $c$ mean cost per request, $U$ the number of changes, $m$ mean maintenance cost, $H$ reviewer hours, $w$ their price, and $L$ the expected loss from wrong answers, delay and other consequences. Exclude reviewer labor from the other cost terms and count each consequence once. Terms must use the same unit. When reviewer prices or losses are unknown, report them separately. A model token, a CPU microsecond and a person's minute are different observations.

For reuse $r$ to repay its premium over baseline $b$ at matched quality, the necessary comparison in this accounting model is

$$
N(c_b-c_r) >
(F_r-F_b) + U(m_r-m_b) + w(H_r-H_b) + L_r-L_b .
$$

If the left side cannot grow because reuse costs more per request, savings must come from elsewhere. If changes arrive in proportion to demand, substitute $U=\rho N$. A positive margin per request then requires $c_b-c_r > \rho(m_r-m_b)$ before considering variable review and error costs. More traffic alone cannot rescue a negative margin.

Assume all fixed costs, including initial review, have been moved to $F$. Suppose that incremental reviewer cost and expected loss per request together equal $\ell$. At a constant change rate $\rho$, the available saving per request is

$$
g=(c_b-c_r)-\rho(m_r-m_b)-\ell.
$$

For a positive setup premium and stationary rates, a finite break-even point exists only if $g>0$. The strict threshold is $N>(F_r-F_b)/g$. When review queues or failure probabilities change with scale, observed cumulative sums must replace this linear approximation.

This gives a practical threshold for recurrence. Suppose a fresh interpretation costs $I_f$, resolving a stored one costs $c_s<I_f$, and a fraction $p$ can be safely reused. Every request incurs an extra screening cost $a$. Requests outside that fraction still require fresh interpretation. Substituting $c_b=I_f$ and $c_r=a+p c_s+(1-p)I_f$ gives the minimum condition for a positive margin,

$$
p>\frac{a+\rho(m_r-m_b)+\ell}{I_f-c_s}.
$$

If the right side reaches one, even perfect recurrence cannot pay for the added work at those prices. Counting similar questions as reusable before checking that their meanings coincide biases the decision toward investment.

Abstention has a price. Suppose an incorrect answer costs $B>0$ and review costs $R$ and resolves the question perfectly. Discretionary review is cheaper when the probability of error exceeds $R/B$. Real review carries residual error and delay. The calculation supplies no permission to waive an obligatory check.

The practical result is a switching rule. Estimate how many dependent readings a change touches. Recheck that set while the estimate is small. Rebuild when identifying and visiting the affected set costs more than a complete pass. Record any uncertainty about the completeness of the dependency map.

## 4. What did reuse actually save?

The following results come from the frozen reports [R1-R5]. They answer different questions and cannot be pooled into one performance estimate.

### 4.1 Which part of the answer survives?

In Study 07, four requests entered a registry in each of twelve waves. A binding connected a request to a measurement, its source, unit and conditions of use. The operation could read a new value after a revision. A simulated reviewer with the key corrected six initial proposals. The first attempts kept their original scores. The replay charged repeated calls at measured local Qwen2.5-Coder 3B rates. It did not run 768 fresh inferences [R1].

| Strategy | Calls | Correct | Unsupported |
|:--|--:|--:|--:|
| Repeat inference | 768 | 468 | 124 |
| Cache the value | 460 | 258 | 151 |
| Check the binding | 460 | 496 | 124 |
| Keep the event history | 460 | 496 | 124 |

Correct answers are counted over 572 eligible requests. Unsupported assignments are counted over the other 196. The value cache retained old revisions. The scoring rule rejected a superseded answer even when its number happened to agree. At the same call count, the checked table recovered 238 more eligible answers than the value cache. Keeping the event history added no measured accuracy. Repeated inference, the checked table and the registry still made unsupported assignments on 124 of 196 cases. A recurring question was easier to serve. An unfamiliar one could still be mishandled.

Recurrence increased by design. A second comparison held demand fixed at 96 requests, 80 eligible. As the number of available bindings rose from zero to 48, Qwen improved from 65 to 71 eligible answers and Llama 3.2 3B from 64 to 72. Both reduced calls from 96 to 48. Unsupported assignments remained at 16 and 15 respectively [R1].

### 4.2 How much review can reuse buy?

Modeled warm inference fell from 460.20 to 277.78 seconds. If all the saving were available for preparing the 48 bindings, the allowance per binding would be

$$
\frac{460.20-277.78}{48}\simeq 3.80\ \text{machine seconds}.
$$

This is a ceiling on what inference savings alone could pay in that replay. It excludes storage, maintenance and the value of the 28 additional correct answers. No human was timed. Those 28 answers might be worth much more than the saved computation.

Consider 1,000 requests per month, half covered by exact reusable bindings. The separate price sweep gives about 299 Qwen machine seconds saved per month. Ten seconds of initial review per binding cost 480 reviewer seconds. If the two kinds of time have equal prices, recovery takes about 1.6 months. If review costs ten times as much per second, it takes about 16 months. A six-month replacement cycle would erase the second return before the first set of bindings paid for itself. These are illustrative prices under stable demand, perfect continued applicability and unchanged fallback costs [R1].

### 4.3 What does governance add?

In Edition 11, 6,656 requests took 143.97 ms with recomputation, 15.34 ms with selective caching and 16.43 ms with the governed reader. The last comparison isolates a premium of 1.09 ms. It would be misleading to credit all the savings over recomputation to governance. Edition 23 made the crossover visible on 429 readings. Median warm times in microseconds excluded a common export step [R3, R5].

| Changed input | Selective | By paper | Full |
|:--|--:|--:|--:|
| One permission qualification | 71 | 111 | 3,609 |
| 256 linked passages | 3,725 | 4,743 | 5,876 |
| 768 linked passages | 9,246 | 9,640 | 9,214 |
| All 1,122 linked passages | 11,453 | 11,305 | 10,788 |

### 4.4 The cost of finding new dependencies

The experimental compiler learned regularities from controlled observations. The ability to name a pattern left its interpretation open. Editions 18-21 found that targeted inquiry helped when the system could identify the missing observation. A mistaken belief that the evidence was already complete prevented the inquiry. In Edition 24, a combined discovery rule recovered 635 masked dependencies, missed 642 and added 614 extra alerts. Each alert has a potential human cost [R4, R5].

**Transfer.** Edition 29 supplied a small set of candidate passages and asked which one limited the claim. Across twelve orderings, sharing what was learned within the target campaign cost 1,605.83 probes on average. Importing a previously learned prior cost 1,603 target probes. Learning it specifically for this campaign brought the total to 1,834. Even the small apparent gain at the target disappeared in measured time against the stronger comparator. Section 6 removes the supplied candidate set and requires a search within each manuscript.

## 5. What can a second reader reuse?

A component earns its place by doing something a reviewer can inspect. The reference reader uses selected functions from frozen Semantic Stack components under local Python adapters [R2, R6]. It exposes a distinction from *Hybrid Semantic Compiler Architectures* [A5]. A language model can explore candidate meanings freely while a receiver determines which outputs may enter a record or support an action.

The question in the demonstration is whether three designated passages from *The Steward and the Mortal* occur exactly once in another revision. The receiving copy is deliberately older. It tests a reader who has a different edition on hand. It does not establish which edition should govern future work.

1. The hosted Semantic Compiler reports an unavailable source or role for the natural-language inquiry. The operator explicitly selects a bounded quotation check. No automatic translation is claimed.
2. The sender binds the three exact passages, the operation and the informational scope in a Distributed Knowledge Network manifest. A local receiver checks the packet against a separately passed reference and the selected document against its expected digest.
3. The receiver tests each passage against its own text. A Cognitive Kernel plan counts and summarizes the resulting indicators. Hyperpedia records and reads back the literal integer result. Its structural review is scripted.
4. All three passages occur uniquely in version 0.2. Only the passage at line 48 survives verbatim in version 0.1. The passages at lines 22 and 60 go to review. A wording change by itself settles no philosophical question.
5. A local event journal records both observations and a withdrawal. It refuses a stale write. The receiver separately refuses an incompatible subject, stale input, missing local permission, a withdrawal, an unrecognized packet and an altered commitment.

The surviving sentence is particularly instructive. It distinguishes a person's standing to advance a warranted claim from the authority to realize it. A reviewer can carry that sentence across editions while still asking whether the surrounding argument changed. The receiver has established quotation continuity only. The broader question of continuity under changed conditions is the concern of *Semantic Manifold Topology* [A3].

## 6. Who supplies the facts?

### 6.1 A rule can be cheaper than recognizing its inputs

An investigator asks whether three brands that depend on the same underlying service count as independent witnesses. A procedure can inspect a shared-dependency field in an instant. Someone must first establish that the differently named services share a dependency. Charging only for the field lookup gives that investigation a price of zero.

A controlled comparison used nine operational readings drawn from three manuscripts [M3, M4, M7]. Each reading received one positive, one negative and one incomplete case. Three further cases fell outside scope. The 30 reference decisions therefore comprised nine yes, nine no and twelve unresolved. Qwen 2.5 1.5B and Llama 3.2 3B each attempted all 30. These are 60 model decisions on 30 cases. One AI-assisted research process designed both the tests and the keys [R3].

| Information supplied | Qwen | Llama | Total |
|:--|--:|--:|--:|
| Question alone | 12 | 13 | 25 |
| Retrieved passages | 16 | 16 | 32 |
| Structured notes | 15 | 18 | 33 |
| Selected rule, supplied facts | 30 | 29 | 59 |
| Same route, extracted facts | 10 | 12 | 22 |

In the last two rows the model chose a rule. First the receiver applied it to supplied observations. In a follow-up it used the same selection and asked the model to encode the observations as true, false or unknown. The model chose the intended route in only 53 of 60 attempts. An incorrect route can still give the expected hold. Of the 59 initially correct decisions, 37 became incorrect when the model supplied the facts. None moved in the opposite direction. With automatic extraction, only nine decisions matched the intended route and complete fact record together. A direct rule with typed inputs matched all 30 cases without a model. It had been given the very distinctions the language system was being asked to recover.

A follow-up used 18 everyday paraphrases of the same problem types without supplying observations. Across both models the two-step procedure matched 13 of 36 decisions in 47.89 seconds. Unaided answers matched 18 in 19.50 seconds. Retrieval also matched 18, in 21.22 seconds. These are sums of warm local times, counting both calls in the automated procedure. The language test was designed after the initial controls. It is a diagnostic of a failure, not an estimate of performance across ordinary language.

### 6.2 Can a prepared passage do the work?

Four local manuscripts supplied three evidence questions and one deliberately unsupported question each [M1-M4]. A single AI-assisted research process selected the questions, designated lines and answer key after inspecting the texts. It froze the inputs and prompt digest before inference. The design favors questions that have clear textual answers. It is an internal diagnostic with no independent or blind adjudication.

The baseline ranked nonblank manuscript lines of at least 40 characters with BM25, using $k_1=1.2$ and $b=0.75$. The identity of the relevant paper was supplied in every arm. A second arm reranked the first five lines with the Edition 29 scope prior and a penalty of 0.08 per rank position. The ledger supplied the designated line or an explicit absence message. This last arm measures the value of a prepared resource and gives it the benefit of prior selection.

Two local models answered yes, no or insufficient evidence from one excerpt. Identical prompts shared one observation per model. The 96 logical evaluations used 52 distinct generations. After observing the errors, a fourth policy withheld questions with no designated evidence and reused the remaining observations. This is a post hoc replay. Its four holds per model were specified by the ledger.

| Evidence policy | Llama 3.2 3B | Qwen 2.5 1.5B | Total |
|:--|--:|--:|--:|
| Ordinary search | 11 | 10 | 21 |
| Transferred ranking | 11 | 9 | 20 |
| Designated evidence | 15 | 11 | 26 |
| Withhold before inference | 15 | 15 | 30 |

Each model had 16 questions. Ordinary search located 10 of 12 designated lines first. Transferred ranking located eight. Other passages can also support an answer. The Darwinian paper appears in the older corpus as AC-0202. Removing its questions gives totals of 15, 14, 19 and 22 correct out of 24. The other three manuscripts had no exact whole-line matches of at least 80 characters to a stored passage. This limited check cannot establish that a model has never encountered their ideas.

### 6.3 Where the errors went

On the 24 answerable trials, search produced 20 correct answers, the ledger 22 and the withholding policy the same 22. On the eight unsupported trials the respective scores were one, four and eight. Seven of the nine additional correct decisions over search therefore came from withholding. A simple table with the same evidence flag can make all eight decisions without a model. A table containing the final answer key could return every label by construction.

Llama abstained even though the computational economy paper expressly denies that finding a compact representation grants authority to migrate. Qwen answered yes to the question about equal standing and authority despite receiving the very sentence that distinguishes them. A citation requirement alone would have passed both excerpts. Deciding whether a statement follows from its citation remains a separate task.

### 6.4 What it cost

Summed model-reported prompt evaluation and output counts for the two models were 4,430 for search, 4,601 for transfer, 4,862 for designated evidence and 4,172 for the withholding replay. Corresponding server times after subtracting load durations were about 5.79, 5.83, 6.17 and 4.58 seconds. These are reconstructed per-policy sums with shared calls and possible prompt caching. They exclude machine startup and review. The apparent saving of 1.21 seconds per 32 decisions cannot justify an unknown investment of human attention.

In separate local measurements, ranking 16 questions took a median 20.21 ms after indexing. Looking up 16 exact keys took 0.0026 ms. Checking source and passage identity took 2.53 ms for the batch with document bytes in memory. Constructing the lexical indexes took 29.01 ms. Loading the prepared ledger took 7.64 ms. The three-observation demonstration with portable hashing, temporary storage and journal checks took about 0.95 seconds. It belongs at review or transfer time. Repeating it on every search would squander the advantage of a small index.

## 7. Two checks against actual change

**Manuscript revision.** For each earlier draft, take every unique line with at least 40 characters after trimming for eligibility. Look for exactly the same line at its old position and then anywhere in the successor. Across the two pairs, 374 of 419 lines were uniquely recoverable, only 12 at their old positions. In the Steward pair the counts were 254 of 286. In the Darwinian pair they were 120 of 133. The 45 unmatched lines require attention if a reading depends on them. The two comparisons took a median 3.31 ms together. A dictionary of exact text is sufficient for this relocation task.

**Engineering review.** Thirteen existing Distributed Knowledge Network tests concerning records, receipts and namespaces passed locally. A second, profiled run recorded which of 71 module-level functions appeared during each test. The comparison asks which functions a reviewer might inspect given a test. It does not infer that executing a function proves every behavior correct.

| Selection rule | Seen | Extra | Missed |
|:--|--:|--:|--:|
| Direct calls by name | 28 | 0 | 276 |
| Search with matched list sizes | 119 | 201 | 185 |
| Recursive calls by name | 272 | 48 | 32 |
| Inspect everything | 304 | 619 | 0 |

The unit is a test and function pair. Search used the test name against function and callee names. Both middle rows offered 320 pairs. Following calls recovered 153 more observed pairs at that review volume. A static call may be valid on a branch the test never took. A helper outside the indexed modules can also introduce calls that the index misses. The trace is a reference for this run only. Profiling and executing the suite took 29.39 seconds inside the test windows. Reviewer time was not measured.

A simple call graph accounts for this gain. The governance question is what the receiving reviewer should do with the 32 omissions. A procedure that treats the list as exhaustive would quietly discard real execution evidence. The reference architecture records observed and inferred calls separately.

## 8. From a remembered rule to a current answer

A formula in *Constitutional Context Management* asks when a context is ready for a query [A6]. In simplified notation, readiness requires validity, admissibility and closure with respect to the requirements of the query.

$$
\mathrm{Ready}(q,W)=\mathrm{Valid}(W)\land \mathrm{Admissible}(W)\land \mathrm{Closed}(W,\mathrm{Req}(q)).
$$

A reader receives three reports. A review says a particular context passed validation and is admissible. An inventory says all required context is present. A third report says a required dependency is missing. If the third concerns the prior revision, it need not defeat the current conclusion. If it concerns the current revision, the reports conflict. Counting favorable sentences would miss the distinction that determines the result.

The Ableman Corpus Compiler extracts a restricted family of Boolean definitions. It links short observations to predicates and checks subject, revision, scope and time before evaluating them. Each condition requires a consistent observation even when partial Boolean evaluation could decide the output. That completeness requirement is a review policy.

The frozen collection contained 199 papers and 2,433 detected display blocks. Sixty-seven formulas across 36 papers were addressable for explicit application. Seventeen Boolean definitions supported observation binding [R7]. Those counts describe a small executable portion of the material. They cannot be read as a percentage of the corpus understood.

In 58 controlled cases the observation reader interpreted 201 of 205 applicable statements correctly. It answered 38 of 42 answerable questions and correctly withheld all 16 requiring review. Converting the supplied coordinates into regular attributed sentences preserved every outcome. The conversion tests whether a reader can recover explicitly stated coordinates. It leaves ordinary ellipsis, ambiguous naming and undocumented supersession open.

## 9. Search across manuscripts and software

### 9.1 Design

The working-document comparison used complete copies of eight manuscript files and four Python modules from the publication workbench [M1, M2, M4-M6]. The two Darwinian drafts count as separate files. Several manuscripts had appeared in earlier experiments. This is a test of new questions on real artifacts. It is not a blind test on entirely unfamiliar research families.

Twenty binary questions, ten about manuscripts and ten about code, were paired with source lines before the new ranking procedure was written. An ordinary SQLite full-text search returned three lines. Contextual search also considered headings, identifiers, filenames, neighboring query terms and coverage of distinct words. Both supplied excerpts around their hits. A third condition gave the intended location directly with surrounding text. A hit means the designated line itself appeared among the selected central lines. An equally useful alternate passage can therefore count as a miss.

A local Qwen3 4B model answered each question once per condition with thinking disabled, temperature zero and a constrained response. Prompts allowed a hold. Ordinary and direct calls were interleaved. Contextual calls ran separately. Excerpt lengths varied. Sixty recorded outputs permit rescoring [R8]. Timing comparisons are descriptive. AI assistance was extensive in the research, question design, evidence selection, coding, analysis and drafting of this paper. Independent assessment remains outstanding.

### 9.2 Results

| Evidence supplied | Hits | Papers | Code | Total |
|:--|--:|--:|--:|--:|
| Ordinary search | 14 | 8 | 4 | 12 |
| Contextual search | 16 | 8 | 4 | 12 |
| Designated source | 20 | 9 | 4 | 13 |

The denominators are twenty for hits and total, ten for each subject class. A correct answer accompanied by a designated hit occurred eight times under ordinary search and ten times under contextual search. Even this joint measure does not establish that the model used the passage correctly.

The two search procedures changed only two answers. One change correctly recognized that a promise of bit-exact recovery creates an obligation. The other incorrectly allowed aggregate sufficiency to substitute for protected individual minima. The latter mistake occurred even with the designated line among the hits. Both search methods attributed the later draft's keyword to the earlier draft. The designated-source condition separated them.

Ordinary search used 5,418 prompt and output tokens across twenty calls. Contextual search used 6,527, about 20 percent more. Direct access used 4,351. Generation calls occupied approximately 56, 53 and 56 seconds respectively. A small difference in sequential wall time cannot establish an efficiency advantage. With the same number of correct answers and a larger token count, this experiment supplies no case for routing every question through the contextual ranker.

### 9.3 When an executable witness is available

The designated-source model answered no to every software question. Four answers happened to be correct. Always answering yes would have scored six. The four successes give no evidence of discrimination. One question asked whether binding a manuscript requires exactly one Markdown file. The implementation compares the file count with one and raises an exception on inequality. The reader had the line and still gave the wrong answer.

A subsequent exercise invoked the actual local workbench functions against disposable files and a stand-in registry. Two manuscript files produced the cardinality refusal. A missing provider restriction and an inconsistent Markdown digest produced their respective refusals. Other checks covered ambiguous links, obsolete DOI placeholders, description tags, keyword counts and review severity. All ten expected behaviors were observed [R8].

The first tag fixture used a table, which the checker allowed. An explicitly unsupported tag then exercised the refusal. A failed experiment can expose an error in the investigator's model of a precondition. The fixtures were developed with the code available. They verify particular behaviors and cannot be counted as ten independently discovered answers. The median warm exercise of the ten cases took about 20 ms across 21 runs. Fixture construction and interpretation were additional work.

### 9.4 A follow-up inside the editorial workflow

A subsequent pilot fixed two questions for each of ten manuscripts, including the preceding draft of this paper. The reader knew which document to search. The existing editorial search and the compiler each supplied three lines. A third condition supplied one analyst-selected line. Each excerpt was limited to 1,200 characters per line. A local Qwen3 4B model had to return both a decision and a line number. Conditions were shuffled within questions. The questions and target lines were fixed before the calls [R9].

| Evidence | Hit | Correct | Cited | Tokens |
|:--|--:|--:|--:|--:|
| Editorial search | 19 | 13 | 10 | 5,923 |
| Contextual search | 20 | 15 | 14 | 6,196 |
| Selected line | 20 | 18 | 18 | 3,094 |

The first three columns of results count questions out of 20. A hit means the target line was supplied. The cited column requires a correct answer explicitly naming that line. A different adequate citation receives no credit. This is stricter than the joint measure in Section 9.2. The baseline, document selection and question mix also changed. Pooling the two trials would hide those differences.

Contextual search gained four correct, exactly cited answers for 273 more tokens. Model calls occupied about 41, 42 and 43 seconds respectively, excluding preparation. The cost of choosing the single lines was unmeasured. No response withheld judgment. Even with the selected line, the model reported a change where all 160 comparisons agreed and missed the different denominators for unsupported admissions and unwarranted refusals. In both cases it cited the right line. A perfectly traceable error is still an error.

## 10. Which work can be retired?

The reader keeps the original corpus immutable and maintains a separate local index of working files. It records content digests, retires deleted entries and checks for drift before returning citations.

Across eight trials one file alternated between two actual drafts in a disposable folder. Median refresh time was 66 ms against 153 ms for a fresh index over all twelve files. The top three results agreed with full reconstruction for all 160 query and revision pairs. A checked query took about 45 ms in the local test, compared with 7 ms for a warm lookup. The checked operation includes opening the index and reading source files. It has a cost even when nothing changes.

For illustration, 100 single-file refreshes at those rates would release about 8.7 seconds relative to rebuilding every time. One minute spent maintaining an extra rule could absorb the savings of roughly 690 such refreshes. This is a time budget under fixed assumptions. The value of a reviewer's minute need not equal the value of a minute of machine time.

The economic case is strongest where the same distinction survives several changes of evidence. The difference between approval and execution can persist across providers. A machine-specific file format may not. A record of what made a decision possible is worth keeping when it tells the next investigator which part must be done again.

\newpage

## 11. Implementation and stopping rule

Use ordinary search for unfamiliar wording. Store an exact question binding when a reviewer has established what would settle it. Carry source identity, scope and the operation forward. Recompute the answer from local evidence. Where a source changes, spend the first few milliseconds locating the relevant text. Spend the next unit of review on whether the argument still holds.

In the four-manuscript experiment the hosted compiler returned no binding for any of the sixteen natural-language requests. The research adapter supplies the search and explicit method selection. The frozen corpus contains 51,708 passages from 199 papers, but only 1,122 passages directly participate in the 429-reading dependency graph. The remaining material is available for inspection without a claim of complete argument coverage. This reference system has no independent sender authentication for the demonstration, distributed withdrawal delivery, live execution authority or demonstrated ability to determine truth from arbitrary prose.

For the missing transfer receipt, keep the transaction identifier and a procedure for reconciling it with the processor. A cached approval remains useful as a record of permission. The next caller needs to know what would settle the outstanding question, who can supply that observation and when it is safe to act on it. That is the part worth carrying forward.

For the research desk the decision is narrower. Under a rule of one correction per wrong or miscited answer, the pilot implies six corrections instead of ten. It did not measure whether a reviewer could detect those errors, how long a correction would take or what additional errors a more elaborate procedure might introduce. The difference between four fewer scored misses and four avoided investigations is precisely the quantity to measure next. Compare ordinary search, a maintained ledger and the integrated reader on new manuscripts assigned before adjudication. Rotate independent reviewers across tasks. Record preparation time, corrections accepted after challenge, missed qualifications, false challenges and rereading after revision. Charge every arm for setup. Retain a more expensive component only when the reduction in consequential errors or review burden pays for it under an agreed service requirement.

The most valuable thing a machine can remember about an answer may be the observation that would make us ask again.

\newpage

## References

### Ableman corpus

[A1] Adam Ableman. *Epistemic Authority Governance (EAG)*. [AC-0006](https://doi.org/10.5281/zenodo.18127285), line 18. Scope of a reasoner's standing and its limits.

[A2] Adam Ableman. *Reasoning by Way of Receipts*. [AC-0081](https://doi.org/10.5281/zenodo.23845806), lines 139 and 336-337. See reading R05 and its downstream uses.

[A3] Adam Ableman. *Semantic Manifold Topology*. [AC-0115](https://doi.org/10.5281/zenodo.20257244), line 142. Continuity under governance.

[A4] Adam Ableman. *The Three Hash Rule*. [AC-0156](https://doi.org/10.5281/zenodo.20788617), line 22. Identity and admissibility.

[A5] Adam Ableman. *Hybrid Semantic Compiler Architectures*. [AC-0173](https://doi.org/10.5281/zenodo.21228038), line 34. Treatment of candidate outputs at jurisdiction boundaries.

[A6] Adam Ableman. *Constitutional Context Management*. [AC-0082](https://doi.org/10.5281/zenodo.23847508), section 10, display beginning at line 306.

### Related work

[P1] Patrick Lewis et al. *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS, 2020.

[P2] W3C. *PROV-DM: The PROV Data Model*. W3C Recommendation, 2013.

### Manuscripts and experimental evidence

[M1] *The Constitution of Computational Economy*, academic draft, lines 37, 45 and 47. Input P.

[M2] *Constitutional Dependency Calculus*, version 0.1, lines 38, 42 and 69. Input C.

[M3] *The Steward and the Mortal*, versions 0.1 and 0.2. Inputs A and S. Questions use lines 22, 48 and 60 of S.

[M4] *The Second Darwinian Displacement*, drafts 2 and 3. Inputs B and D. Questions use lines 63, 111 and 141 of D.

[M5] *Constitutional Mutualism II*, *Sovereignty Assessment Instrument*, *Sovereignty Engineering* and *Can Mosaic compile the machine alongside the program?* December 2026 local drafts.

[M6] Ableman Corpus Publication Workbench 0.11.0. Package, staging, review and source binding modules.

[M7] *A Cognitive ABI for Capability-Centered Computing*. Earlier and later local drafts, especially the later operation check. Edition 12 manuscript comparison.

[R1] Constitutional computing studies 01-12. Local reports S1-S6 and S-final. Study 07 transaction ledger and Study 11 fixed-demand and price tables. Earlier synthesis in *The Computational Economics of Semantic Capital*.

[R2] Semantic convergence and component qualification. Reports E01-E08. See E01 for hosted adapters and their limits.

[R3] Reconstruction, acquisition and scale. Reports E09-E11 and joint report E14 covering Editions 12-14. See *The Economics of Constitutional Intelligence*, sections 5-6, and the recorded routing and language trials.

[R4] Interpretation, differentiation and investigation. Reports E15-E22.

[R5] Revision, discovery, economic adaptation and transfer. Reports E23-E29.

[R6] *Constitutional Intelligence Reference 1*. Local research archive. The evidence index links the passages, inputs, code, measurements and recorded local outputs. AI assisted the research, implementation, scoring and drafting. Independent review remains outstanding.

[R7] Ableman Corpus Compiler v26-v28. Formula inventory, observation evaluation, decision tables and attributed-report replay.

[R8] Ableman Corpus Compiler v29-v30. Working-document comparison, workbench exercises and index trials. The local evaluation archive records the sources, prompts by digest, outputs and scoring procedure.

[R9] Research desk pilot. Ten manuscripts, twenty paired questions and sixty recorded local responses. The question about reconstruction refers to the pre-integration draft of this paper, line 236. The denominators question refers to *What May Travel With a Computational Result?*, line 129. The numerical supplement includes outcome records and a recount script. It supports arithmetic checks without reproducing inference or validating the answer keys.

Corpus source and companion formats:  
[https://github.com/AblemanMosaic/ableman-corpus](https://github.com/AblemanMosaic/ableman-corpus)  

---

DOI: [10.5281/zenodo.25735951](https://doi.org/10.5281/zenodo.25735951)
