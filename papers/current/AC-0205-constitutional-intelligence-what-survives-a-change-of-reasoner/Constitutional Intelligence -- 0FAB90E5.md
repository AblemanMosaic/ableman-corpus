# Constitutional Intelligence

## What Survives a Change of Reasoner?

### *The next reader should inherit the work, including the reasons to doubt it.*

---

**Author**  
Adam Ableman  
Constitutional Computing  
Contact: ableman.research@gmail.com

---

## Abstract

A research group replaces its AI assistant. The new system can read the old transcripts, including a correct answer to yesterday's question. What would it have to inherit to answer that question again after the evidence changes? I propose a practical test for constitutional intelligence. Transfer an interpretation together with the conditions under which a successor may use it. Then change the evidence, withdraw it, and deliberately introduce a mistake into the interpretation itself.

Two readers written in Python and JavaScript agreed on all 288 requests in a local study. They returned 48 answers and withheld 240. Both followed a changed measurement and respected its withdrawal. Both also reported 13 phases in place of 178 tests when given the same mistaken assignment. On 32 unfamiliar ways of asking for known measurements, a conservative word matcher recovered just one. Later compiler trials found that locating better evidence could leave answer accuracy unchanged. These results separate three achievements often credited to a single system. It can preserve a decision, recognize when that decision applies, and establish whether the decision was right. Each requires a different test.

\newpage

## 1. A wrong answer with the right citation

"How many checks passed across all TypeScript phases combined?"

The study key reads this as a request for the total across 13 successful phases containing 178 tests. An early model run selected the field for phases. A reader following the citation would find the number 13 in exactly the right journal. This reading assumes the successful phases count passing checks. The catalog has no separate failure count. The question counts the things inside the groups. The proposed answer counts the groups.

Suppose a reviewer catches the error. What should the next assistant inherit?

- A saved answer of 178 works until the recorded total changes.
- A pointer to the journal gets the assistant back to both numbers.
- An instruction to count the tests across the phases identifies a measurement. It still needs a way to tell which journal, which revision and which tests qualify.

In the experiment the journal had already been reduced to a catalog of measurements. The reader selected an existing total. It never counted individual tests in a raw log. That division of labor matters. A person or another program had already made the world easier to read.

### 1.1 The unit of transfer

I use *constitutional intelligence* here for a capacity that a successor can exercise under explicit, inspectable conditions. The smallest example in this paper is a *binding*, a recorded decision that a particular request asks for a particular measurement. The successor can inspect the decision, obtain a value from a supplied record and decline to use it outside its stated scope.

The familiar act of handing a colleague a spreadsheet illustrates the distinction. A value pasted into a cell preserves a result. A formula preserves a way to get a result. The column headings, definitions and judgments about which rows belong in the calculation give the formula its meaning. A successor who inherits the formula alone can repeat a mistake indefinitely.

This paper asks how much of that judgment can travel in working form. I study the behavior of the receiving application. The language model inside it need never learn the procedure.

\newpage

## 2. What a successor receives

Let $q$ be a request and $B(q)$ the set of recorded interpretations assigned to it. Each binding $b$ identifies a field, its definition, unit, source identifiers and scope. Let $D_t$ be the catalog supplied at use time. Define $A_t(b)$ to require a matching field contract, requested revision and scope, available status, a nonempty source list and an integer value. Write $V_t(b)$ for the value and its accompanying field identity, unit, sources, revision and scope.

$$
R_t(q)=
\begin{cases}
V_t(b) & B(q)=\{b\}\ \text{and}\ A_t(b),\\
\bot & \text{otherwise}.
\end{cases}
$$

Here $\bot$ means the reader withholds an answer. The hold alone cannot distinguish an absent field from an expired one. Neither implies a false proposition. A caller that converts all three to "no" destroys information the review was meant to preserve.

The implementation rejects duplicate phrases during construction. It checks identity before reading a value. If the user asks about the earlier suite and its record has expired, a later suite that remains available cannot take its place. A changed number under the same definition, by contrast, can pass through. The reader relies on the supplier to state a change of definition honestly.

### 2.1 The work already done

Sixteen measurements received three registered phrasings apiece. Four phrases entered the registry in each of twelve rounds. A simulated reviewer with access to the study key corrected six of the initial 48 proposals. Throughout this paper *reviewed* means checked against that key. No independent panel supplied these judgments.

The receiving program restored a log of assignments and checked it against a recorded digest and the field definitions. An exact match bypassed the model. Both the catalog and the digest came from the study. Matching them says nothing about who supplied them or whether the supplied version is the latest one available.

This is a small implementation of the separation between a proposed interpretation and an accepted operation in *Hybrid Semantic Compiler Architectures* [A1]. A checked table can implement the same lookup [A2]. The question here is what a successor can do with the information in that table.

\newpage

## 3. What crossed the boundary?

The originating Qwen2.5-Coder 3B workflow selected the right field on 42 of the 48 registered requests. Llama 3.2 3B selected 40. With the registry, the receiving application returned 48 correct answers without invoking either model on those requests. The comparison gives the registry the benefit of prior correction on exactly those phrases.

For a separate portability check, Python and JavaScript read the same package. Each of 96 requests appeared in the study at revision 1, in a different scope, and at a different revision. The table partitions the cases so that each request appears once.

| Request condition | Returned | Held |
|:----------------------------------|--------:|-----:|
| Registered, matching conditions | 48 | 0 |
| New phrasing, matching conditions | 0 | 32 |
| Measurement absent, matching conditions | 0 | 16 |
| Different scope, all phrases | 0 | 96 |
| Different revision, all phrases | 0 | 96 |
| **Total** | **48** | **240** |

Agreement includes the full returned record or a common hold. The 32 unanswered paraphrases are a real loss of coverage. Counting all 288 agreements as successful answers would conceal it.

### 3.1 A test that a saved answer fails

I repeated the comparison with three controlled changes. Each affected the three registered questions about the test total. The other 285 decisions stayed unchanged in each run.

| Supplied change | Python | JavaScript |
|:-------------------------------------|:-------|:-----------|
| Test total changes from 178 to 179 | 179 | 179 |
| Test record withdrawn | Hold | Hold |
| Review assigns phases to test questions | 13 | 13 |

The first change was synthetic. It shows that the operation reads a value at use time. An erroneous change to 179 would pass just as easily. The second change shows why an application should keep the connection to the evidence alive even after someone has reviewed the question. The third exposes a more difficult failure.

\newpage

## 4. Agreement can preserve the wrong meaning

For the third experiment I rebuilt the log with the three questions about tests assigned to the phases field. I supplied the new log with its own matching digest. This models a mistaken decision made *before* the package was sealed. Neither reader encountered damaged data. Each returned a record accurately labeled in phases. The record itself gives a careful reader a chance to catch the mistake.

Let $P$ and $J$ denote the two readers. For a set of requests $Q$, define agreement $G$ and the rate $W$ of shared wrong answers against an reference key $K$ on the answerable subset $Q_a$.

$$
G=\frac{\sum_{q\in Q} [P(q)=J(q)]}{|Q|},
\qquad
W=\frac{\sum_{q\in Q_a}[P(q)=J(q)\ne\bot]\,[P(q)\ne K(q)]}{|Q_a|}.
$$

Brackets denote indicators. Here $Q_a$ contains the 48 registered, in-scope requests at the matching revision. The reference is external to the two readers but comes from the same study. With the original log, $G=1$ and $W=0$. With the mistaken log, $G=1$ and $W=3/48$. Here the three errors express one repeated misconception. They offer no estimate of its prevalence in ordinary work.

### 4.1 Where a second opinion belongs

Ask a second reviewer, before showing the proposed field, to say what one unit of the answer would count. "One test" excludes a count of phases. Asking the same reviewer to check whether the field labeled phases really contains 13 checks the wrong link in the chain.

The placement of the independent observation matters. I tested two substitutions. Copying the expected unit from the selected field caught neither. Taking it from the original key caught all three substitutions of phases for tests. But when I substituted the earlier suite of 407 checks for the later suite of 420, all three mistakes passed even the keyed unit check. Both suites count checks. The reviewer must also identify the intended occasion. This is a test of what the key can detect, not a trial of independent reviewers.

*Epistemic Authority Governance* [A3] asks what a source is competent to establish. Here the journal can establish both counts. The reader needs a separate reason to prefer one. That reason is the vulnerable part of the transfer.

\newpage

## 5. Two ways to encounter something new

### 5.1 Familiar measurement, unfamiliar words

The study kept two additional phrasings per field out of the registry and added one request per field for information absent from the catalog. The models saw the same 32 answerable and 16 unsupported requests. A wrong field answers an answerable question incorrectly. An unsupported assignment gives a field to a question for which none qualifies.

| Reader | Right | Wrong field | Missed | Unsupported |
|:--------------------|------:|------------:|-------:|------------:|
| Exact match | 0 | 0 | 32 | 0 |
| Word matcher | 1 | 0 | 31 | 0 |
| Qwen Coder 3B | 23 | 9 | 0 | 16 |
| Llama 3.2 3B | 24 | 8 | 0 | 15 |
| Qwen Coder 7B | 25 | 0 | 7 | 4 |

The first three score columns sum to 32. The last counts errors out of 16. The word matcher compared sets of lowercase alphanumeric tokens by cosine similarity. It required a best field score of at least 0.50 and a lead of at least 0.15 over the runner-up. Only a request to count successful stages cleared both thresholds. The study required 29 correct and zero unsupported assignments. No reader qualified.

The distinction becomes concrete when a user asks for the median time per TypeScript test. The smaller Qwen model supplied the test count. The larger one withheld. Even perfect knowledge of how many tests ran cannot supply their median duration.

### 5.2 Familiar operands, unfamiliar expression

A different task gave the reader three pairs of compatible fields, with three phrasings on each side. The resulting $3\times3\times3=27$ pairs each supported subtraction in both directions and a greater-than comparison. All 81 results matched the key. A missing phrase, mismatched unit or unavailable revision produced another 81 cases, all held.

The caller specified the operation and separated the operands. The two suite counts were 407 and 420. Subtraction yields 13 additional checks. How many defects were fixed? Neither the subtraction nor the suite counts answer that question. A program can combine familiar measurements correctly while lacking a way to decide what a new sentence asks it to combine.

\newpage

## 6. Did the later compiler close the gap?

The Ableman Corpus Compiler subsequently addressed a different part of the problem. Given a candidate interpretation, can a reader recover the relevant evidence from surrounding text? Three later checks help locate where the difficulty moved. They use different tasks and cannot be pooled into a learning curve.

### 6.1 Reconstructing context

Version 28 recovered subject, revision, time and scope from explicitly attributed reports. It preserved 58 earlier decisions, including four unresolved cases, after a mechanical change of input format. The recorded audit matched 1,105 quoted spans to their text. Eight ambiguous cases held. This tests survival of a known decision through a change of representation. The experiment supplied explicit identifiers. It leaves open how the reader should resolve a renamed subject or an implicit date.

### 6.2 Finding the line and using it

Version 29 tested ten manuscript questions and ten software questions against eight draft files and four workbench modules. A local Qwen3 4B model received one trial per condition per question, with thinking disabled and a 100-token output limit. The designated line had been selected in advance. A hit means it appeared in the supplied evidence.

| Evidence supplied | Hits / 20 | Correct / 20 | Tokens |
|:-------------------------|----------:|-------------:|-------:|
| Ordinary full-text search | 14 | 12 | 5,418 |
| Contextual index | 16 | 12 | 6,527 |
| Designated source | 20 | 13 | 4,351 |

The unchanged total hides two reversals. With contextual search the model gained one correct answer and lost another. The gain in source coverage cost 1,109 additional tokens across the twenty questions. Even supplying every intended line left seven answers wrong.

Retrieval-augmented generation brings relevant documents into the answering process [E1]. The additional question for a receiving agent is whether a retrieved statement applies to *this* object. In both search conditions a keyword in the third draft was attributed to the second. The document family was right. The revision was wrong.

\newpage

## 7. A more favorable result, with a narrower task

A subsequent research desk pilot supplied the correct manuscript in advance. The task was to locate and cite a line within it. The comparison used two binary questions on each of ten manuscripts, one local Qwen3 4B response per condition and question, with condition order randomized within each item. The compiler used the version 30 research package.

| Evidence supplied | Hits | Right | Strict | Tokens |
|:---------------------------|-----:|------:|-------:|-------:|
| Desk, top three | 19 | 13 | 10 | 5,923 |
| Compiler, top three | 20 | 15 | 14 | 6,196 |
| Selected line | 20 | 18 | 18 | 3,094 |

Each score is out of 20. Strict credit requires a correct answer with the designated line both present and cited. This can penalize another defensible citation. The compiler gained two correct answers and four strict successes for 273 additional tokens. A reviewer still had to decide whether the designated evidence justified the conclusion. Even with the selected line, the model mistook agreement for change in one case and missed different denominators in another.

### 7.1 What these comparisons can support

The first trial searched across files. The second already knew which manuscript to open. The questions, excerpts and scoring rules differed. These small, internally keyed trials cannot tell us how often the compiler will help an unfamiliar reader. The analyst who chose the material also supplied the keys. The selected-line condition omits the labor of selecting that line. Tokens measure neither time saved by a reviewer nor total cost.

The companion economics paper [A2] reports these trials in a wider cost analysis. Here their value is diagnostic. A system can lose the right question before searching, lose the right revision while searching, or lose the inference after finding the right line. A better index can directly repair only some of those losses.

Provenance can expose which records an activity used [E2]. A receipt can help reconstruct what operation took place [A4]. To challenge the interpretation, a successor also needs to see *why those records were taken to answer that question*. In the opening example the decisive information fits in two words, "count tests."

\newpage

## 8. What should travel with the work?

A useful handoff gives the next investigator a way to change the answer and a way to challenge the question. For the journal example I would send the following short record alongside the executable binding.

- **Question.** How many individual tests passed across the recorded phases?
- **Contrast.** Counting successful phases answers a neighboring question. The two counts share a source.
- **Evidence.** Read the aggregate test field for the specified journal revision. Show the field, unit and source with the value.
- **Reopen when** the journal changes its counting convention, such as counting a retry as a separate test. Withhold the old interpretation until the convention is resolved.

The contrast and the retry condition are proposed additions. The tested readers do not discover them. A changed number can be cheap to incorporate. A changed rule for counting can invalidate the work that made the number useful.

### 8.1 A test that could change the recommendation

Give a second team the catalog and fresh questions before revealing the bindings. Have them independently record the intended unit, population, revision and cases in which no field applies. Compare a checked table with and without the contrast notes. Include same-unit substitutions, genuine withdrawals and harmless changes of value. Score shared errors, useful answers lost to holds and the time spent creating and reviewing the notes. If the notes merely repeat the original error or cost more to maintain than the corrections they prevent, omit them.

The distinction between what can be omitted and what a receiver needs to reconstruct the result also motivates *The Constitution of Computational Economy* [A5]. Here the receiver can reproduce every stored decision while losing the reason to dispute one. That makes a counterexample a particularly valuable part of the handoff.

### 8.2 Conclusion

The transferable achievement in these experiments was modest and useful. A successor could obtain a fresh answer to a reviewed question without asking a model to interpret it again. It could stop when the record was withdrawn. It could also carry a mistaken interpretation through every check intact. The strongest test of a successor is what it does when the people who prepared its inheritance were wrong.

\newpage

## Evidence and reproducibility

The *Constitutional Intelligence Evidence* supplement contains the two readers, the study catalog, the 48 assignments, the 288 requests, the historical JavaScript output, the model decision ledger and the composition cases. The replay reconstructs the original comparison and the controlled changes in Sections 3 and 4. It also scores the recorded field selections and reruns the explicit operations in Section 5.

The context audit in Section 6.1 is an aggregate record. For Sections 6.2 and 7 the supplement provides item-level outcomes for recounting. It does not regenerate model responses, establish the truth of the original measurements or reproduce the document collection. Both implementations came from one research program. Independent replication remains open.

AI assistance was used in drafting, programming and analysis. The numerical comparisons use study keys. The proposed handoff in Section 8 is a design recommendation.

## References

### Ableman corpus

[A1] Adam Ableman. *Hybrid Semantic Compiler Architectures*. [AC-0173](https://doi.org/10.5281/zenodo.21228038).

[A2] Adam Ableman. *The Computational Economics of Constitutional Intelligence*. [AC-0203](https://doi.org/10.5281/zenodo.25735951).

[A3] Adam Ableman. *Epistemic Authority Governance*. [AC-0006](https://doi.org/10.5281/zenodo.18127285).

[A4] Adam Ableman. *Reasoning by Way of Receipts*. [AC-0081](https://doi.org/10.5281/zenodo.23845806).

[A5] Adam Ableman. *The Constitution of Computational Economy*. [AC-0204](https://doi.org/10.5281/zenodo.25736310).

### Related work

[E1] Patrick Lewis et al. *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS, 2020.

[E2] W3C. *PROV-DM: The PROV Data Model*. W3C Recommendation, 2013.

Corpus source and companion formats:  
[https://github.com/AblemanMosaic/ableman-corpus](https://github.com/AblemanMosaic/ableman-corpus)  

---

DOI: [10.5281/zenodo.25737568](https://doi.org/10.5281/zenodo.25737568)
