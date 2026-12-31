---
geometry: [hmargin=1.5in, vmargin=1.7in]
---

# The Experimental Science of Constitutional Computing

## Observability, Repair, and the Economic Limits of Complexity

### *A green light can only tell you what was wired to it.*

---

**Author**  
Adam Ableman  
Constitutional Computing  
Contact: ableman.research@gmail.com

---

## Abstract

A repair system accepted 61 wrong answers in 120 attempts. A system with explicit rules, an additional test and a record of each decision accepted eleven wrong answers on the same tasks. Which part made the difference? I gave the conventional system the same test and replayed its original proposals. Fourteen wrong answers became correct repairs, forty became holds for further work and seven still passed. The test changed what the system could see. What remained to establish was the value of the machinery around it.

I use four local experiments to develop a method for testing constitutional computing. The method pairs cases that require different decisions, gives a simpler competitor the same decisive observation, and measures how much work each system can sustain as conditions change. Under disruption, two checked indexes met a service budget through 199 papers where rebuilding met it through 16. The conventional checked index was faster. In a separate experiment a useful clue about hidden dependencies became a liability when the distribution changed. These comparisons locate a practical research question. Can explicit governance help a maintainer discover which check is missing, keep it current and recover from its failure cheaply enough to pay for itself?

\newpage

## 1. What would count as an experiment?

A program reports that it saved a file. Close the program, open the file in another reader and look for the change. If the old text is still there, a success message and a successful save have just become distinguishable.

Now suppose the new text is present. Was this the file the user selected? Was the change permitted? Did the program write it, or did another process put the same text there earlier? Each question calls for a different observation. Recording the success message a thousand times would leave all four questions open.

*Constitutional Computing Architecture* [A1] gives rules about permissible changes an explicit place in a system. *Effect Sovereignty* [A2] asks how a computation relates to the effects it can produce. In an experiment, those commitments have to translate into something an investigator can vary. Here I vary what a decision maker sees, which tests can stop a delivery, which records survive a handoff and how a reader learns that a dependency has changed.

### 1.1 The comparison that matters

Suppose a new controller reads the file back and a conventional controller trusts the status flag. An advantage for the new controller would make a good case for reading the file back. To learn what else the controller contributes, give the conventional one access to the same observation.

This paper uses that comparison repeatedly. I call it a *matched control*. The match applies to a named feature, such as the test set. The remaining differences must still be disclosed. A matching test set need not imply matching proposals, data structures or operating costs.

The four experiments are separate ways of testing that method. They concern interpretation, repair, maintenance and discovery. Their units differ. A paper indexed, a ticket repaired and a dependency located cannot be added together to produce a score for intelligence.

\newpage

## 2. An observation that can change a decision

Let $x$ denote a possible state, $O(x)$ the observations available to a decision maker and $a(x)$ the disposition required by a fixed rule. A necessary condition for correct decisions from those observations alone is

$$
O(x)=O(y) \;\Longrightarrow\; a(x)=a(y).
$$

A deterministic reader must give identical answers on identical inputs. If the required answers differ, at least one will be wrong. Even a randomized reader, given only this input and forced to choose between two answers on an equally weighted pair, can average at most one correct choice in two. Its probability of choosing the first answer is the same in both cases.

The experimenter can use this argument backwards. Construct two cases that require different decisions. Hide the decisive difference, then reveal it. If performance remains poor, inspect how the reader uses the observation. If the reader chooses correctly but the wrong result still reaches the user, inspect the mechanism that carries out the decision.

### 2.1 Three places to look for failure

- **Observation.** Can a reviewer distinguish a proposal from the result of executing it? A test of software state needs a specified observer and a specified time [A3].
- **Interpretation.** Does the reviewer apply the right comparison? Two readers can agree on the same mistaken assignment, as in *Constitutional Intelligence* [A4].
- **Enforcement.** Can a failed check actually stop delivery? A stored receipt may explain a refusal without having caused it [A5].

The same condition appears in *Context Compilation* [A6] when two records collapse to one summary. Here it guides the design of a test. Find a pair that the present instrument treats alike, even though one member should pass and the other should fail.

A hold can be the correct answer when evidence is insufficient. When the assignment is to complete a repair, a hold leaves work for somebody else. The scoring rule must say which problem the reader has been asked to solve.

\newpage

## 3. Measuring an operating range

For a workload of size $n$, let $C_n$, $W_n$ and $H_n$ count correct deliveries, wrong acceptances and holds. With $N_n=C_n+W_n+H_n$ attempts, define

$$
p_n=C_n/N_n,\qquad e_n=W_n/N_n,\qquad h_n=H_n/N_n.
$$

The denominator includes every attempt. The error rate among accepted outputs, $W_n/(C_n+W_n)$, answers a different question and is undefined if nothing was accepted. A system can lower its error count by doing less. Keeping the completion requirement visible makes that strategy expensive.

Let $c_n$ measure cost in a declared unit. Set a completion floor $p_*$, an error ceiling $e_*$ and a budget $B$. For an ordered set of tested sizes $\mathcal N$, the measured operating range ends at

$$
F=\max\{n\in\mathcal N:\ \text{every tested }m\leq n
\text{ meets }K(m)\},
$$

where $K(m)$ requires $p_m\geq p_*$, $e_m\leq e_*$ and $c_m\leq B$. A service can add a tail-latency requirement. If cost is charged per completed unit and there are no completions, the stage cannot qualify.

### 3.1 How to read a limit

If the smallest workload fails, the experiment has found no qualifying range. If every stage passes, the largest tested size gives a lower bound on demonstrated capacity under that schedule. It supplies no measurement of the next failure. A success at eight simultaneous edits cannot erase a failure at one.

The thresholds below express choices made for these workloads. In particular, a one percent error ceiling over 72 releases permits zero observed errors. Passing that rule in one history gives no assurance that the population error probability is below one percent. Later releases may inherit the very same mistake.

\newpage

## 4. Study 01. Can the reader see the difference?

In fictional payment and release tasks, the target case had to satisfy three conditions. Two numbers had to match, two names had to differ and the permission field had to be in the required state. Each valid case had an invalid twin with one condition changed. Credit required allowing the valid case and holding its twin.

The first experiment exposed a problem with the answer format. A model sometimes wrote an action word when the parser required a letter. A follow-up constrained the reply to one of two choices and changed the output allowance. It reused the first 36 pairs with two local models. Each entry counts complete pairs.

| Input | Qwen2.5 1.5B | Llama 3.2 3B | Total / 72 |
|:-----------------------|-----:|-----:|-----:|
| Success message only | 0 | 0 | 0 |
| Prose | 5 | 5 | 10 |
| Same facts in a table | 1 | 7 | 8 |
| Target row alone | 9 | 11 | 20 |
| Row and comparisons | 34 | 19 | 53 |

The last row supplies the outcomes of the three comparisons. The program has already done part of the reasoning. Formatting the facts as a table by itself produced no pooled improvement. The common dashboard input was reused for both twins, so its zero follows from the design.

### 4.1 Reverse the labels

A separate follow-up used the original letter-response interface and all 72 Qwen pairs with comparisons. Each pair was tested with both assignments of A and B. When A meant allow, 72 pairs passed. When B meant allow, five passed. Only five passed under both assignments. In the other 67 cases with B meaning allow, the model answered A for both members.

The rule and cases survived a change of alphabet. The measured ability largely disappeared. This check was added after seeing the original results. The original assignment came first, with each mapping originally assigned to half the pairs. Backend state and order remain possible influences. These 72 pairs are distinct from the pooled denominator of 72 above.

\newpage

## 5. Study 02. Who repaired the code?

A citation reader must return a specified range of lines, including both endpoints. A proposed repair can look right on one excerpt yet include an extra line on another. A test that ends at the last line of a file may never expose the extra line. Move the endpoint into the middle and the difference becomes observable.

The repair study used copied code from the Ableman Corpus Compiler v10, the first study's revision analysis and Mosaic Invariant Workbench. Sixteen seeded faults were grouped into tickets with one, two, four or eight known locations. Two orderings produced 60 tickets per model. Qwen2.5 1.5B and Qwen2.5-Coder 3B each attempted the schedule.

### 5.1 What the models actually did

At each supplied location the model ranked two of four fixed expressions. A controller applied the first choices together. For failed locations it could try the planned alternatives once. The model received no second turn. Only predetermined code ran. Locating the bug and writing an unrestricted patch were outside the task.

- **A, ordinary.** Requirements, broken expressions and a smoke check.
- **B, conventional.** Data flow and expected versus observed results in prose, with two visible checks.
- **C, typed.** The same information expressed as explicit relationships and stable identifiers, with the same two checks.
- **D, governed.** Replay C's choices with a third boundary check, a record of current choices and failures, and a receipt checked after a simulated handoff.
- **B+, matched.** Replay B's choices with the same three checks and fallback policy as D.

There were 360 model requests and 600 scored attempts. Three further probes per site were withheld from the controllers. Grading required agreement with the untouched implementation on the scored behavior. That reference can preserve its own defects. The same investigator designed the mutations and the tests.

\newpage

### 5.2 A stopped mistake and a completed repair

All five conditions faced the same 120 model-ticket combinations. A wrong acceptance passed the controller and failed subsequent scoring. A hold claimed no delivery. Only a completely correct ticket earned credit for its edits.

| Condition | Correct | Wrong | Held | Credited edits |
|:---------------------|------:|-----:|----:|------:|
| A Ordinary | 30 | 87 | 3 | 33 |
| B Conventional | 31 | 61 | 28 | 33 |
| C Typed | 35 | 60 | 25 | 45 |
| D Governed | 46 | 11 | 63 | 69 |
| B+ Matched | 45 | 7 | 68 | 56 |

Follow the 61 wrong acceptances in B. Adding the third check to the same proposals turned 14 into correct repairs, 40 into holds and left seven wrong. Every earlier correct delivery and every earlier hold stayed in its category. The conventional controller could now detect a failure early enough to try a better alternative or stop.

For the typed proposals, 11 of 60 wrong acceptances became correct and 38 became holds. Eleven stayed wrong. A separate historical replay omitted receipts while retaining the same three tests and typed proposals. The clean-run choices were unchanged. That replay says little about recovery after state loss.

### 5.3 Which tickets changed?

Rows give the conventional matched result. Columns give the governed result. The two controllers use different proposal sets.

| B+ outcome | D correct | D wrong | D held |
|:----------------|------:|------:|------:|
| Correct | 35 | 1 | 9 |
| Wrong | 0 | 6 | 1 |
| Held | 11 | 4 | 53 |

All eleven additional successes came from conventional holds. Four other holds became wrong acceptances. Of the 45 cases B+ got right, D lost ten. Together the two methods solved 56 distinct model-ticket cases. Choosing the right method in advance remains an unsolved problem.

\newpage

### 5.4 The price of the denominator

The ticket schedules contain 256 edit opportunities per condition. Across all attempts D consumed 38,306 model tokens and B+ consumed 39,010. Failed and held attempts remain in the cost. The denominator changes with the service being purchased.

| Charge | D | B+ |
|:------------------------------------------|-----:|-----:|
| Tokens per credited edit | 555 | 697 |
| Tokens per completed ticket | 833 | 867 |
| Tokens per credited edit, widths 1 and 2 | 418 | 402 |
| Seconds for the full schedule | 117.82 | 116.79 |

D completed three of the 24 tickets with four or eight faults. It also accepted three wrong ones there. B+ held all 24. The three successes earned 16 edit credits. Restricting the comparison to widths one and two reverses the token ordering. A buyer who needs one working change may care little how many expressions it touched.

Let $H$ be the further cost of resolving a hold and $W$ the cost of discovering and resolving a wrong acceptance. Price both in equivalent machine seconds. If each ticket has equal value and these costs are common across conditions, D costs less over this schedule only when

$$
5H > 4W + 1.03.
$$

D leaves five fewer holds and four more incorrect acceptances. The 1.03 seconds are its extra measured time, rounded. At $W=2H$ the inequality cannot hold for nonnegative costs. If receipts reduce investigation time, the two systems need separate values of $H$ and $W$. No human time was measured.

### 5.5 Neither controller qualified

Each width required at least 80 percent correct, at most 5 percent wrongly accepted and at most 800 tokens per credited edit. At width one, D completed 33 of 64 and B+ completed 34. Neither approached the required 52. The study cannot establish a larger manageable width, even with free inference.

\newpage

## 6. Study 03. Can yesterday's work still be used?

A research index stores word counts, vocabulary size and the 24 most frequent terms for each paper. It also compares each paper with a designated peer using combined length and overlap among frequent terms. Editing one document can change a result displayed for another. An old timestamp can conceal an edit. A damaged cached count can survive even when every source document is intact.

Three seeded introduction orders grew from 8 through 16, 32, 64, 128 and 199 papers. Each history carried state across stages. Each stage included 24 steps per order, including growth. The disrupted histories included unchanged timestamps on edited sources, interrupted work and altered cached results. A separately written reconstruction checked each output without correcting the next state.

The service required at least 95 percent complete correct releases, at most one percent silent error, mean time at most 50 milliseconds and a nearest-rank 95th percentile at most 150 milliseconds at every stage. Each method returns a result, so the error ceiling is the stricter quality condition. Times include maintenance and simulated handoff work. They exclude fixture generation, reference scoring, disk service and human engineering.

### 6.1 Disrupted histories

Correct counts cover all six stages. Times in milliseconds refer only to the largest stage. The limit column gives the end of the qualifying sequence.

| Strategy | Correct / 432 | Mean | P95 | Limit |
|:--------------------------|-----:|-----:|-----:|-----:|
| A Rebuild | 432 | 342.57 | 594.39 | 16 |
| B Timestamp and spot test | 56 | 10.92 | 20.03 | None |
| C Source and peer identity | 54 | 13.63 | 24.72 | None |
| D Checked with receipt | 432 | 22.89 | 46.95 | 199 |
| B+ Checked conventional | 432 | 20.87 | 42.19 | 199 |

At 32 papers rebuilding already averaged 55.32 milliseconds. Both checked indexes remained within budget at the end of the original corpus. At 199 the conventional checked index used 2.02 fewer milliseconds per release on average.

\newpage

### 6.2 Which object did the check protect?

The source and peer identities in C answered whether an input had changed and which other input mattered. They could not establish whether the stored result still contained the value originally computed. Separate follow-up histories introduced one disruption at a time.

| Disruption alone | B correct / 432 | C correct / 432 |
|:---------------------------|-----:|-----:|
| Edit with old timestamp | 133 | 432 |
| Interrupted work | 432 | 432 |
| Altered cached output | 107 | 54 |

The apparently weaker timestamp method sometimes rediscovered an altered output during a rotating spot test. In C a valid input identity could accompany an incorrect result indefinitely. Both checked indexes retained a way to compare an output with its expected fingerprint. Only the stored value was damaged in this experiment. The comparison assumes a trustworthy reference.

### 6.3 Increasing load past the original corpus

An exploratory schedule started afresh at 199 papers and added copies under distinct identifiers with new pairings. Both checked methods returned all 288 results correctly. The means below include growth and are reported in milliseconds.

| Document instances | 199 | 398 | 597 | 796 |
|:-------------------|-----:|-----:|-----:|-----:|
| D | 27.40 | 44.46 | 56.92 | 72.16 |
| B+ | 27.02 | 41.37 | 51.65 | 65.64 |

At 398 both still met the tail limit, with 78.38 and 71.87 milliseconds respectively. At 597 both exceeded the mean budget. This brackets a failure on the tested schedule. The fresh start changes the cost at 199, so the two timing series should be read separately.

These copies increase work without adding independent subject matter. The result concerns maintaining a specified index. Whether a reviewer could understand the papers, or judge the significance of a change to one of them, remains outside the measurement.

\newpage

## 7. Study 04. Finding a relationship nobody supplied

The preceding experiment told the index which peer mattered. Suppose this dependency has to be discovered. How much is a useful classification worth when someone must pay to find out whether it still applies?

Each paper had two output modes with one hidden peer per mode. A probe temporarily increased a chosen group of inputs and reported one bit, whether the target output changed. Under the one-peer assumption, a change identifies the group containing the peer. Repeatedly halving the candidates locates it. This is a controlled identification task. The peers were assigned by the harness.

A second search used a clue. It counted eight terms and classified each document by its most frequent term among them. Where possible, it first tested the group sharing the target's class. The informative generator chose a same-class peer with 90 percent probability when one was available, drawing from all eligible peers otherwise. The neutral generator ignored class. Neither search received the answer.

### 7.1 Change the usefulness of the clue

Six histories each ran twelve steps at each of the six corpus sizes. Three handoffs per stage serialized and restored state in the same process. Two handoffs per stage introduced an incorrect mapping. Both checked methods recovered all 432 maps in each condition.

| Probe count across histories | D Class first | B+ Halving |
|:-----------------------------|------:|------:|
| Informative classes | 19,234 | 22,632 |
| Uninformative classes | 23,372 | 22,594 |

The clue saved 3,398 probes when the generator favored it and cost 778 extra when it did not. The two methods also differ in their records. Compact versions retaining integrity checks reproduced the same probe totals for their corresponding searches.

A probe can touch many inputs. In the informative condition D perturbed 176,711 inputs and B+ perturbed 345,373. Counting calls alone implicitly prices changing one input and changing a hundred alike. The application has to decide whether that is credible.

\newpage

### 7.2 Where the choice of budget changes the result

The discovery study retained the quality thresholds from Study 03 and substituted a mean budget of 100 probes per step for the timing limits. The table gives the resulting consecutive range.

| Class information | D | B+ |
|:-------------------------|-----:|-----:|
| Informative | 128 | 128 |
| Uninformative | 64 | 128 |

At 199 papers with informative classes, D averaged 100.64 probes and B+ averaged 117.01. D saved work but missed the budget. At 128 with neutral classes D averaged 101.42 and B+ averaged 97.89. A useful clue had become expensive enough to cost an entire tested stage.

A separate check used 1,517 distinct directed links extracted by unambiguous title matches in the historical corpus. Each known target became a hidden-peer problem. The class-first method used 13,506 probes against 13,151 for halving, while touching 262,963 inputs against 297,755. This measures search on an observed target distribution. Explicit references can be read directly. The exercise cannot establish intellectual influence.

### 7.3 A price at which the ranking reverses

Suppose a probe has fixed cost one and each input touched adds $\lambda$ in the same units. On the link exercise, class-first search costs less exactly when

$$
13{,}506 + 262{,}963\lambda <
13{,}151 + 297{,}755\lambda,
\qquad
\lambda > \frac{355}{34{,}792}.
$$

The crossover is about 0.0102 probe units per input. At one hundredth of a unit the simpler search still wins narrowly. At two hundredths the class-first search wins. This is a sensitivity calculation on recorded counts. It assigns no price to building the classifier or maintaining its vocabulary. A measured total-cost advantage would require those observations too.

\newpage

## 8. When the record is intact and the world has moved

An investigator can verify that a handoff contains exactly the dependency discovered yesterday. The harder question is whether the dependency still exists. A receipt describing a check cannot report an event that occurred after the check.

In a follow-up, the revision counter omitted updates on two steps of each twelve-step stage. The registry could trust the notices, rotate through roughly one eighth of apparently unchanged bindings per step, or probe every retained binding whose version still appeared current. Each policy faced the same underlying changes. Results below concern the governed registry.

| Recheck policy | Correct maps / 432 | Probes |
|:--------------------------|-----:|-----:|
| Notices alone | 52 | 18,051 |
| Rotating sample | 147 | 26,345 |
| Full recheck | 432 | 80,239 |

Full rechecking found 115 changed bindings. It used 4.45 times as many probes as relying on notices. A single undetected change could spoil many later maps, so the 380 incorrect maps in the first row do not represent 380 independent failures.

### 8.1 What did freshness cost?

Relative to notices alone, full rechecking consumed 62,188 extra probes and recovered 380 correct map deliveries. That is about 164 additional probes per recovered delivery. Dividing by 115 instead yields about 541 probes per changed binding found. The first quantity prices restored service over time. The second prices discovery of an underlying change. The distinction matters most when an error persists.

The figures describe this schedule. A reliable change signal could be much cheaper than repeated inspection. It would require its own tests for missed updates, delay and loss of coverage.

*The Constitutional Observability Platform* [A7] treats the condition of the evidence itself as an object of inquiry. Here that means checking the mechanism that tells the reader when to look again. Replaying yesterday's observations more carefully would leave the missing signal missing.

\newpage

## 9. What the experiments establish

In the first study, moving a comparison out of the model helped the reader, yet a reversal of answer labels could dominate the result. In the second, a boundary test rescued some repairs and exposed many more that still needed work. In the third, checking the stored output made incremental reuse viable under the tested disruptions. In the fourth, retaining what had been discovered helped only while the system could learn about subsequent changes.

These results suggest a practical sequence for evaluating a proposed constitutional mechanism.

1. **Construct a revealing pair.** Name the decision and the smallest change that should reverse it. Include a harmless change that should leave it alone.
2. **Measure what the reader can see.** Supply the decisive fact, then supply the comparison itself. Keep the response interface under experimental control.
3. **Give the simpler system the same check.** Replay the same proposed action when possible. Record which differences remain.
4. **Carry mistakes forward.** Interrupt a handoff, damage a result or withhold a change notice. Score the next delivery and the cost of recovery.
5. **Name the unit being purchased.** Price completed work, holds and wrong acceptances separately. Look for the workload or price at which the preferred system changes.

### 9.1 What remains unpriced

*The Computational Economics of Constitutional Intelligence* [A8] asks when accumulated knowledge repays acquisition and maintenance. The present studies isolate a prior question. Which observation supplied the gain? The cost of producing that observation belongs in the comparison even when the evaluator supplied it free of charge.

The measured times concern local computation. They cannot be converted into energy, wages or production savings from these records. The person who designed the test knew which fault it should reveal. A maintainer encountering an unfamiliar system may spend most of the effort discovering that such a test is needed.

\newpage

## 10. A study that could distinguish the architectures

Give new maintainers a project they have never seen. A change has made a check inadequate. For example, a save operation that once wrote directly to disk now acknowledges a queue entry. The dashboard remains green. The maintainer has to discover what changed, decide how to observe persistence and install a check that survives a restart.

Randomly assign comparable teams to a conventional project or one with explicit records linking requirements, checks, effects and their dependencies. Supply equal access to source, logs, tools and execution. Charge the cost of constructing and maintaining both sets of records. Use separate projects for training. Let an independent team choose changes and score behavior without knowing which condition produced the repair.

### 10.1 Two stages of comparison

First let each team investigate unaided. Measure time to identify the missing distinction, time to a verified repair, false assurances and unnecessary holds. Test again after a handoff to a fresh operator. Vary dependency depth separately from the number of edited sites.

Then give both conditions the same decisive check on a fresh matched task. If an advantage disappears, the earlier benefit may lie in finding the observation. If it persists, examine the costs of applying the rule, recovering state and communicating what remains unresolved. Include simple cases where the right response is to leave a valid check alone.

Fix the acceptable error, completion and cost limits before grading. Calibrate the simplest tasks first so that a failure at the starting point does not obscure every comparison. Report the paired outcomes even when both systems reach the same endpoint.

### 10.2 What would change my conclusion?

I would credit the architecture with a larger manageable range if it sustained more demanding held-out work after paying for construction, revision and recovery at comparable reliability. If a conventional test suite with equivalent observations met the same limits at lower total cost, I would keep the suite. The experiments here do not yet settle that choice.

\newpage

## 11. Relation to earlier methods and limits

Behavioral testing of language systems, including CheckList [E1], provides a precedent for testing a capability through selected changes to inputs. The label reversal in Study 01 uses the same experimental instinct. Change the representation of a decision while keeping the obligation fixed.

Mutation testing makes it possible to study faults at known sites. The relationship between artificial mutations and naturally occurring defects is itself an empirical question [E2]. Study 02 selected sites for testability and supplied candidate edits. Its results apply to that constrained repair task. A fixed search over those candidates is a serious alternative wherever the options can be enumerated.

The comparison of build systems in [E3] separates choices about when to rebuild from other design choices. Study 03 asks an additional question about the integrity of the work retained for reuse. Study 04 changes the problem again by hiding a relationship that an index would usually receive.

### 11.1 Research and artifact statement

The four studies were previously conducted within one research program. Investigators shared access to the cases, keys and implementations. The main schedules were recorded locally. There was no external preregistration. The restricted reply and label tests, isolated disruptions, repeated-document extension, observed-link exercise and missing-notice experiments are follow-ups. The price calculations are conditional analyses of recorded outcomes.

In Study 02 the receipt comparison required a correction to normalize integer keys after serialization. The reported comparison uses the corrected controller. The historical model responses and probe definitions were retained. The supplement reaggregates scored rows. It cannot independently validate the original grading.

### 11.2 Conclusion

The first question to ask about a green light is what would make it go out. The next is who will notice when the answer changes. The studies show the value of particular checks and the cost of keeping them current. The strongest remaining claim for constitutional computing concerns the work of discovering and repairing those checks before the next green light misleads someone.

\newpage

## Appendix. Recounting the comparisons

The *Experimental Science Evidence* supplement contains compact extracts of the four study records. Extract the archive and run the following command from the extracted directory with Python 3.10 or later and assertions enabled.

    python -I -B recount.py

The script reads the included tables and uses only the Python standard library. The expected output is included. For a short audit, begin with the following checks.

- **Study 01.** Score a pair only if its valid and invalid members both receive the intended response. Keep the two response protocols separate.
- **Study 02.** Join on ticket and model before comparing outcomes. Each two-letter entry gives the earlier and later disposition. C means correct, W wrong and H held. For example, WH means that a previously accepted mistake was stopped.
- **Study 03.** Sort the 72 times at each size. The nearest-rank 95th percentile is the 69th observation. Apply the limits in order, starting at the smallest size.
- **Study 04.** Count calls separately from perturbed inputs. Compare total correct maps with changed bindings found. They answer different questions.

The archive permits arithmetic reproduction of the comparisons. It contains no model weights, executable repair targets or source manuscripts. It does not rerun inference or reconstruct the original clocks. The separate historical receipt ablation is reported from the study record. Its underlying executions are outside this extract.

AI assistance contributed to study programming, analysis and manuscript preparation. Independent replication and the fresh-maintainer experiment remain open.

\newpage

## References

### Ableman corpus

[A1] Adam Ableman. *Constitutional Computing Architecture*. [AC-0084](https://doi.org/10.5281/zenodo.23848584).

[A2] Adam Ableman. *Effect Sovereignty*. [AC-0030](https://doi.org/10.5281/zenodo.18737323).

[A3] Adam Ableman. *Testing for Deriving Observable State of Software Systems*. [AC-0095](https://doi.org/10.5281/zenodo.23848335).

[A4] Adam Ableman. *Constitutional Intelligence: What Survives a Change of Reasoner?* [AC-0205](https://doi.org/10.5281/zenodo.25737568).

[A5] Adam Ableman. *Reasoning by Way of Receipts*. [AC-0081](https://doi.org/10.5281/zenodo.23845806).

[A6] Adam Ableman. *Context Compilation*. [AC-0206](https://doi.org/10.5281/zenodo.25740329).

[A7] Adam Ableman. *The Constitutional Observability Platform*. [AC-0103](https://doi.org/10.5281/zenodo.23848344).

[A8] Adam Ableman. *The Computational Economics of Constitutional Intelligence*. [AC-0203](https://doi.org/10.5281/zenodo.25735951).

### Related literature

[E1] Ribeiro, M. T., Wu, T., Guestrin, C., and Singh, S. [Beyond Accuracy: Behavioral Testing of NLP Models with CheckList](https://aclanthology.org/2020.acl-main.442/). Proceedings of ACL, 2020.

[E2] Just, R., Jalali, D., Inozemtseva, L., Ernst, M. D., Holmes, R., and Fraser, G. [Are Mutants a Valid Substitute for Real Faults in Software Testing?](https://homes.cs.washington.edu/~rjust/publ/mutants_real_faults_tr_2014.pdf). Technical report, 2014.

[E3] Mokhov, A., Mitchell, N., and Peyton Jones, S. [Build Systems a la Carte](https://www.microsoft.com/en-us/research/publication/build-systems-la-carte/). Proceedings of the ACM on Programming Languages, ICFP, 2018.

Corpus source and companion formats:  
[https://github.com/AblemanMosaic/ableman-corpus](https://github.com/AblemanMosaic/ableman-corpus)  

---

DOI: [10.5281/zenodo.25742996](https://doi.org/10.5281/zenodo.25742996)
