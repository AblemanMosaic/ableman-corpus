# The Constitution of Computational Economy

## Toward a Constitutional Parsimony Compiler

### *A distinction can leave memory without leaving meaning.*

---

**Author**  
Adam Ableman  
Constitutional Computing  
Contact: ableman.research@gmail.com

---

## Abstract

A map can record a road without storing its destination. On a regular grid, the reader can derive the next cell from the direction of travel. The moment a road breaks the pattern, the map needs a way to say so. Which distinctions must a computer store independently, which can it derive, and what does the reader have to know for the difference to be safe? I call the principle governing this choice *Constitutional Parsimony*. Specify what must survive a change of representation. Then compare the cost of the realizations that can meet that obligation.

I test a Constitutional Parsimony Compiler on 64 attention key and value records from a small trained model. With four records per packet, a portable encoding carrying one 46-byte table saved 4.95% against the original compression baseline. Rearranging the raw bytes before compression narrowed the saving to 1.19%. Of the 1,318 bytes left, only 52 came from improving the encoding within each packet. The other 1,266 came from how the collection carried and framed the table. The same rearrangement lost at both larger packet sizes, where the portable encoding saved 4.41% and 2.79%. All twelve original portfolios recovered the records exactly. These results concern storage. A compiler must price what the reader needs to know as well as what the writer can omit.

\newpage

## 1. The distinction that did not need to be stored

Consider a map whose cells are numbered from left to right, beginning at zero, on a grid of at least ten rows. Each row has 100 cells. A road leads east from cell 317. What would be lost if we erased the destination number, 318, and retained only the fact that the road exists?

For an ordinary eastward step, nothing. The reader can recover 318 by adding one. Now try the same operation at cell 399. The result, 400, is the first cell of the next row. Whether we have found a road, invented one or crossed a boundary depends on a rule the arithmetic alone cannot supply.

Choose a rectangular grid with no wrapping. For a valid cell $i$, recover $i+1$ only if the east-road flag is set and $i \bmod 100<99$. A set flag at 399 is then an inconsistent record. On a grid that wraps within each row, that same flag would lead to 300. The difference between no destination and 300 lives in the boundary rule. Neither answer can be recovered from the flag alone.

A wide integer can make a read cheaper. A repeated table can let two readers work independently. In each case, a field that looks redundant in a file may be paying for a service elsewhere. Deleting it shifts work to the reader. Whether that trade is worthwhile depends on what the reader can do.

The most consequential decision may precede compression. If the compiler is handed a file of destination numbers, it can look for regularities in those numbers. If it also knows the grid, the boundary rule and the permitted exceptions, it can ask whether the file needs a destination column at all.

In the Mosaic research program, *Constitutive Generativity* asks what knowledge permits a working realization to be derived and recovered [A1]. Constitutional Parsimony asks which realization to choose. A system can generate an expensive layout perfectly. A cheap layout can omit precisely the fact a reader will need. The proposal is to make that choice an explicit part of compilation.

## 2. Constitutional Parsimony

A system exhibits Constitutional Parsimony when it can use knowledge of its own rules to avoid storing or computing the same distinction repeatedly while preserving the service for which the distinction matters.

**Keep a distinction recoverable wherever it matters. Pay to store it independently when doing so is the better way to deliver the required service.**

Consider the stages of the Realization Funnel [A2]. The specification says what must be preserved. Configuration Manifold 1 (CM1) contains the realizations admissible under those constraints, including expensive or undesirable ones. Configuration Manifold 2 (CM2) identifies the preferred region within that set. An Instance Configuration (IC) selects a particular arrangement. Implementation Realization (IR) is where we can observe how it actually behaves.

If the specification promises bit-exact recovery, a smaller approximation cannot compete for that service. If the specification admits a numerical tolerance, it must identify the quantity, tolerance and test. Exhausting a memory budget does not silently relax the requirement. It may instead leave the system without a feasible candidate.

### 2.1 Five questions for the compiler

1. **Subject.** Which distinctions must remain available? On the map, the existence of a road and its destination are separate facts.
2. **Representation.** Which facts are stored, and which depend on a rule or table? Which edition of that rule applies?
3. **Service.** Must the reader reconstruct a whole map or find a single destination under a deadline?
4. **Warrant.** What evidence shows that the proposed layout meets that requirement? What failure would disqualify it?
5. **Authority.** Who may replace the running representation and retire the old one? A compiler's recommendation gives nobody that permission [A6].

The distinction between representational parsimony and computational parsimony is especially important. A one-bit flag can determine an expensive recomputation. A stored value can make an otherwise expensive computation unnecessary. The proper unit of comparison is not the isolated bit, nor even the isolated instruction. It is the bounded service under the conditions through which that service is realized.

### 2.2 What happens when the rule changes?

Return to cell 317. Suppose the east exit now leads directly to cell 804. A format that derives every destination from direction now fails. One repair is to mark exceptional roads and store their destinations explicitly. Every reader must be able to distinguish an ordinary step from an exception and know which edition of the rule applies. The economics change with the frequency of exceptions. The obligation to recover the destination does not.

Suppose an archive always has the rule while a field device can lose contact with its provider. The archive may keep one shared legend. The device may need a local copy, an explicit destination column or a refusal to answer. A reference to a missing legend saves space by leaving the reader with an unresolved obligation [A3].

\newpage

## 3. A calculus for choosing a representation

Let $C$ denote a constitution, $M$ its functional semantic architecture, $D$ an admitted domain, $E$ an environment edition, $B$ a recoverable dependency closure, and $W$ a service contract. Let $K$ identify an evidence and warrant context. A generator $G$ may return a roster, report a reason for withholding it or fail to terminate.

$$G(C,M,D,E,B,W)\Downarrow\{(r_i,\rho_i)\}_{i\in I}\quad\text{or}\quad\operatorname{Hold}(h).$$

Read the arrow as "returns." A hold states why a roster is unavailable. A timeout alone cannot establish that no admissible representation exists.

Each candidate $r_i$ has a receipt $\rho_i$ identifying the rules, construction, dependencies, environment, output and residual authored machinery. Write correspondence to the service as

$$K;E;B;\rho_i\vdash r_i\preceq_W(C:M).$$

A service may require exact artifact recovery, equality of specified observations or a numerical error bound. A finite trace supports only the conditions it covers. Replacing a live representation requires separate permission.

Define the admitted set for compilation as

$$\mathcal A_W=\{i\in I: \operatorname{CM1}(r_i,W,K,E,B)= \mathrm{pass}\}.$$

A pass requires evidence for every mandatory condition in scope. A failed condition rules a candidate out. An unresolved condition leaves it unranked pending evidence. The distinction matters when a later measurement arrives.

Let a cost vector be defined in measured units for a specified horizon:

$$\mathbf c_W(r_i)=(S_i,R_i,P_i,L_i,Q_i,V_i,A_i).$$

In order, these measure stored bytes, resident memory, transition peak, latency, transferred bytes, verification and acquisition. Missing data cannot count as zero. Hold a profile missing a required bound. Combining unlike units requires explicit prices or weights.

Let $j\prec_W i$ mean that the service prefers $j$ to $i$. For a strict partial order, the preferred set is

$$
\mathcal P_W=\{i\in\mathcal A_W:\nexists j\in\mathcal A_W,\ j\prec_W i\}.
$$

This is a formal choice of CM2 within the candidates that have cleared CM1. A finite nonempty admitted set gives at least one option. If several survive, an additional policy may select one. The Constitutional Parsimony Compiler (CPC) prototype, identified as CPC001, uses one measured byte count and a deterministic tie rule. It can return a hold when it cannot establish a choice. The broader treatment of competing objectives is a proposal.

### 3.1 Finite-domain constitution

Suppose $D$ is finite, $|D|=N>0$, and all distinct states in $D$ must remain distinguishable. Any fixed-length injective map into bit strings of width $w$ requires $2^w\geq N$. Thus $w\geq\lceil\log_2N\rceil$. An explicit enumeration of $D$ supplies a rank/unrank bijection onto $0,\ldots,N-1$, attaining that bound for fixed-length ranks. This statement is elementary combinatorics. It does not establish that the enumeration is compact, that lookup is inexpensive, or that the domain is correctly constituted.

If independently encoded fields admit domains $D_j$ but the legal joint states form a proper subset $D\subseteq\prod_jD_j$, the joint rank width can be smaller than $\sum_j\lceil\log_2|D_j|\rceil$. For example, suppose two fields each range from 0 through 30 and their sum must equal 30. Each field alone requires five bits. There are only 31 legal pairs, so five bits for the first field suffice to recover both. If the sum can change, that argument fails.

Where an inline domain does not contain every required state, a hybrid representation uses an explicit escape state and recoverable full-width residual. The escape index, reserve capacity and mutation behavior must be counted. A compact representation that silently truncates values is not a lossless rank codec.

### 3.2 Resource economy is conditional on shared knowledge

Shannon's communication theory [E1] addresses the information conveyed by messages under a probability model. Rissanen's shortest-description approach [E2] makes the cost of the model part of the account. Here the same knowledge carries a different marginal cost depending on what the receiving system already has.

Let a *law* $\ell$ be a rule or table used to reconstruct an object. For object $i$, let $p_i$ be the encoded payload size and $f_i$ the size of its framing and local verification metadata. Let $L$ count one shared copy of the law and $J$ the common index and commitment. For $m$ objects using the law, the portable size is

$$C_p=L+J+\sum_{i=1}^{m}(p_i+f_i).$$

When $\ell$ is already installed at the exact required edition, the marginal cost excludes $L$, but the complete system inventory does not. A self-contained per-object encoding charges its own law and section framing repeatedly. A shared decoding table serves as a legend. Readers must be able to identify and recover the required edition. Its omission from a file is a dependency, not the deletion of an informational obligation.

#### A bounded portfolio selection proposition

For one optional shared law, assume independently selectable representations per object, additive packet costs, fixed common metadata, and a single law setup cost $L\geq 0$. Let $a_i$ be the minimum admissible cost for object $i$ without access to the shared law, and $b_i$ the minimum when that law is available, including all eligible alternatives. The minimum portable portfolio cost is

$$J+\min\left\{\sum_i a_i,\;L+\sum_i b_i\right\}.$$

Assume a nonempty finite roster and at least one feasible option per object in each case. If only one case is feasible, use that case alone. If neither is feasible, return a hold.

**Proof.** Every admissible portfolio either carries no common law or carries the law. Conditional on that choice, the assumed independence and additive costs allow minimization per object. Taking the smaller of the two conditional minima exhausts the two possibilities. This is a proposition about the declared finite roster and cost model, not a general result about multiple shared laws, compression across packet boundaries, global entropy optimality, or interactions in an allocator. The prototype tests this two-case selection against a separate scalar calculation [R3].

Why require independent choices? Suppose two objects can each use a compact representation costing 1 unit or a fallback costing 4. Only one compact object can occupy the available workspace at a time, and both objects must remain accessible simultaneously. The sum of the separate minima is 2. The cheapest feasible pair costs 5. Even with a free law, the separate minima describe a portfolio that cannot be served. Here the selector must compare joint allocations.

When both cases are feasible, the shared law gives a strict saving precisely when

$$\sum_i(a_i-b_i)>L.$$

At equality the byte counts tie. The best independent encoding may already carry its own table. Section 6 separates the gains from changing the encoding and sharing the table.

## 4. The compiler architecture

The proposed Constitutional Parsimony Intermediate Representation (CPIR) describes the service, candidate layouts and evidence for choosing among them.

For the map, a request would name the grid edition, source data, boundary rule, exception policy and operation being priced. Each candidate would identify the reader and any tables it needs. The result would report the selected layout, measurements, remaining dependencies and reasons for excluding alternatives. A record of this decision can be inspected later even if the machine that made it has changed.

Consider two requests concerning the same map. An archive must restore the complete map after transfer to a new machine. A route planner must answer an individual query within a specified time. A compressed stream may satisfy the archive. If the planner must decompress the whole map to inspect one road, the very same stream may miss its deadline. Without a timed access measurement, a byte count cannot certify the second service.

In the prototype, the SemCrys selector compares eligible candidates. The Cognitive Kernel schedules work, and the KIR subsystem checks finite cases and traces dependencies [R3]. The output records the selected profile or a reason for withholding a choice. A resource manager must still establish whether a live replacement is permitted and whether it can be completed safely.

The encoders and access procedures are explicitly programmed. Automatic derivation from a semantic specification remains open.

## 5. Storage, access and the cost of changing layouts

A cold archive may store a map in a compact stream. A warm index may retain a row directory. A hot route planner may keep an expanded copy. These are different services over a common subject [A4]. If the planner and the archive must coexist, both occupy space.

A change of layout can fail even when the final state would fit. Suppose the original allocation must remain readable until the replacement has been checked. The peak cost includes both allocations, temporary workspace and any reserved guard space.

For example, an 8 MiB source, a 5 MiB destination, 2 MiB of scratch and a 1 MiB guard require 16 MiB simultaneously if the extents are disjoint. With the source already resident, the additional requirement is 8 MiB. A machine with only 7 MiB free cannot complete that conversion as specified, even though it would save 3 MiB afterward. A streaming conversion would need its own argument about which parts can safely be released early.

Inference raises the same issue. Two sessions can share an exact prefix only under compatible model, token, position and arithmetic conditions. Packing quantized values can preserve those values exactly while losing information about the original state.

A short message can require repeated acquisition of its context [A5]. A saving in bytes alone says little about tokens or time.

## 6. What did the compiler save?

### 6.1 Historical comparisons

Earlier archival and memory studies [R1, R2] used different measurement boundaries. Compare sizes within each row.

| Subject | Baseline (B) | Candidate (B) | Saving |
|:-----------------------|------------:|------------:|---------:|
| Virtual machine (VM) fixtures: narrow fields to adaptive | 23,361 | 11,670 | 50.04% |
| Historical VM: narrow fields to adaptive | 160,737 | 127,644 | 20.59% |
| KIR graph: compact 32-bit to packed | 1,104,816 | 724,225 | 34.45% |
| World state: independent fields to rank | 90,986 | 71,808 | 21.08% |
| Exact key/value cache: independent to shared capacity | 786,432 | 611,976 | 22.18% |

The virtual machine (VM) rows count instruction regions. The graph row includes a dictionary and indexes. The world-state row covers twelve documents. The inference row measures reserved capacity for 64 sessions of a small task model, excluding weights and other runtime allocations. These accounting boundaries differ from whole-process memory.

The choice of service changes the verdict. In an earlier five-bit quantization trial, all 64 task labels were correct, yet only 63 of 64 four-token continuations matched and none of the 64 final continuation states was byte-exact [R2]. Label agreement would admit that representation under a label-only test. Exact state recovery would reject it.

There were storage losses as well. In an earlier archive, role ranking followed by LZMA used 71,513 bytes against 70,409 bytes for the conventional alternative, a 1.57% increase [R1]. An encoding that works on one distribution can lose on another.

### 6.2 Compiling portfolios of exact inference records

The main experiment uses 64 held-out attention key and value (K/V) records from one small trained model [3, 4]. A record includes its identifier, ordered tokens and original binary64 K/V bytes. The model identity is fixed. The 46-byte table was calibrated earlier and retained unchanged. The same ordered records were partitioned three ways, into 16 packets of four, four packets of sixteen, or one packet of 64. Each row below covers the whole collection.

The encoding is easiest to understand one word at a time. In an IEEE 754 binary64 word, the sign and exponent occupy the high twelve bits. A table lists 23 frequent high-bit patterns, each stored in two bytes. A five-bit rank selects a pattern. Rank zero signals an exception, for which a separate entry gives the word position and the original high bits. The other 52 bits pass through unchanged. An ordinary word therefore needs 57 bits before compression. Exceptions and the table cost extra. The resulting size after compression must be measured.

Across 319,488 K/V bytes, all 39,936 words found a table entry. The rank stream occupied 284,544 bytes before LZMA, excluding framing. This unusually favorable coverage deserves attention. The original records never exercised the escape path. Section 6.3 tests it separately.

Five encodings compete for each packet. The original baseline allows raw storage, zlib level 9 and LZMA preset 6. The other two apply rank coding before LZMA, either including the table in the packet or requiring it from outside. Each portfolio adds a 73-byte header, 36 bytes per packet and a detached 32-byte commitment. All sizes include that commitment. The common reader and the code implementing each transformation are outside the byte count.

| Records/packet | Conventional best (B) | Inline law (B) | Portable best (B) | Installed law (B) |
|---:|---:|---:|---:|---:|
| 4 | 115,017 | 110,589 | 109,323 | 109,277 |
| 16 | 34,141 | 32,917 | 32,635 | 32,589 |
| 64 | 11,973 | 11,675 | 11,639 | 11,593 |

*Inline* lets each packet carry its own table. *Portable* permits the collection to carry the table once. *Installed* assumes the receiver already has the exact table. In all 21 packet positions, LZMA won the original baseline comparison and rank coding followed by LZMA won the inline comparison.

Take the first row. The inline encoding saves 4,428 bytes against the original baseline. Moving the table out of each packet removes a 46-byte table and a 36-byte section header sixteen times. Carrying one table in the collection then costs 46 bytes. The additional saving is

$$
16(46+36)-46=1{,}266\ \text{bytes}.
$$

Of those 1,266 bytes, 690 come from eliminating fifteen table copies and 576 from eliminating sixteen section headers. With one packet there is no duplicate table. The 36-byte gain comes entirely from how the table is framed. This distinction matters when attributing a gain to shared knowledge.

### 6.3 A stronger baseline and a test of exceptions

After inspecting the original results, I added a control that needs no learned table. Write the first byte of every eight-byte word, then the second byte of every word, and so on. Compress the resulting eight consecutive byte sequences together with the same LZMA preset. The reader reverses the permutation after decompression. All 21 packets recovered their original payloads. The size calculation charges the same framing as ordinary LZMA and assumes a fixed code for the transformation [R3].

| Records per packet | Shuffle (B) | Best without table (B) | Saving |
|---:|---:|---:|---:|
| 4 | 110,641 | 110,641 | 1.19% |
| 16 | 34,757 | 34,141 | 4.41% |
| 64 | 13,357 | 11,973 | 2.79% |

The expanded baseline takes the cheapest of the four table-free options per packet. The saving is relative to that expanded baseline. Shuffling won every four-record comparison and lost every larger one. Adding it to the compiler's choices left all three portable totals unchanged.

With four records per packet the original margin was 5,694 bytes, or 4.95%. The stronger baseline removes 4,376 of those bytes. What remains can be accounted for exactly.

$$
110{,}641-109{,}323
=\underbrace{52}_{\text{inline gain}}
+\underbrace{690}_{\text{copies}}
+\underbrace{576}_{\text{headers}}.
$$

Most of the remaining advantage belongs to the collection format. The inline gain includes the table and its framing, so it cannot be attributed to the rank transform alone. An extra charge of 1,318 bytes specific to the portable format would erase its advantage over this expanded baseline.

There is a second boundary. In this encoding, an escape stores a four-byte position and two bytes for the original high bits. For $n$ words and $e$ escapes, the rank stream before compression costs $\lceil57n/8\rceil+6e$ bytes. For the present 39,936 words, 5,824 escapes would consume the entire 34,944-byte saving before framing or LZMA. This is an arithmetic threshold, not a prediction about compressed size.

To exercise the missing case, a separate check replaced the high bits of one word with an unlisted pattern at the beginning, middle and end of the first record in three separate trials. Both inline and externally supplied tables restored the altered bytes in all six checks. These synthetic trials test the escape mechanism. They do not estimate how often an unfamiliar model will need it.

The same 64 records occur in all three partitions. They provide no estimate of variation across models. Full restoration of the K/V records leaves other inference state outside the experiment. Reading one record from a large packet may also be more expensive than reading it from a small one. The measurements establish neither a reduction in live memory nor faster attention.

### 6.4 Which comparisons were made?

The original campaign [R3] rebuilt the decisions for 314 previously measured requests. It reproduced 290 choices and 24 holds. All 314 unchanged input vectors qualified for reuse. The selector refused reuse for 942 deliberately altered vectors. These are tests of the decision procedure over fixed evidence. Counting them as fresh workload measurements would overstate the experiment.

The same records enter two different checks. Across the three partitions there are $16+4+1=21$ packet positions. Five encodings give 105 candidates. Restoring their payloads gives $5\times 3\times 64=960$ record comparisons. The original campaign also checked missing and incorrect tables, wrong portfolio commitments and wrong model identities at each packet size.

The second check concerns collections after selection. Four policies at three packet sizes give twelve portfolios. Each restores all 64 records, giving $4\times 3\times 64=768$ comparisons of identifiers, ordered tokens and K/V bytes. The two counts describe different checks on the same 64 records. Neither is a sample of independent inference trials.

For this edition a separately written encoder reproduced every recorded candidate length and digest. The decoder recovered all twelve retained portfolios and the verifier recomputed the policy minima. These checks use the fixed inputs and known results. They provide no independent replication of model training or evidence that the roster is exhaustive. The companion [R3] includes the records, table, encoded collections, comparison data and verification scripts. AI assistance was extensive in drafting, implementation and review.

\newpage

## 7. Relation to established computational research

The proposal combines several established lines of work. Its contribution is the explicit choice among admissible realizations under a declared service contract.

Shannon's information theory [E1] and Rissanen's shortest-description approach [E2] give formal perspectives on economical representation and the cost of descriptions conditional on a model. The fixed-domain rank argument in Section 3 is a simple injectivity argument, not a new coding theorem. Succinct data structures, including Jacobson's work on trees and graphs [E3], explicitly investigate representation size together with supported access operations. The compact graph and spatial layouts are situated within that family of concerns.

Futamura's work on partial evaluation [E4] connects executable semantics to compiler generation. Halide separates an algorithm from its execution schedule [E5]. The map example puts a related question to a compiler. What must it know to decide whether to keep a destination column, share a rule or generate an exception table? The prototype compares supplied candidates. It does not discover all three layouts from a statement of the problem.

Necula's proof-carrying code [E6] demonstrates the significance of separating supplied code from its independently checkable safety evidence. CPC likewise distinguishes a candidate and a scoped judgment, but does not claim that all current evidence constitutes formal proof, or that a finite check establishes operational authorization. Naur's theory-building account of programming [E7] also resonates with the need to preserve the understanding through which systems can be legitimately changed, not simply their original artifacts.

In inference, PagedAttention/vLLM [E8] provides an existing approach to efficient KV allocation and sharing, and KIVI [E9] studies low-bit KV-cache quantization in actual large language models. The exact sharing and packing mechanisms examined here are not claims of invention of those ideas. The contribution proposed here is a common decision procedure. An exact cache and a quantized cache can compete only if the requested service admits both. A smaller cache that fails a required numerical test never reaches the cost comparison. A substantive novelty and comparative-performance assessment remains open.

\newpage

## 8. When should the system decline a saving?

Sharing one rule across a collection creates a common point of failure. A reader that loses the rule can lose access to every dependent record. A deployment needs a recovery policy, a way to identify the right edition and evidence that the reader can still obtain it.

Consider an installed table that is scheduled for replacement. If the receiver retains the old decoder but deletes the table, a perfectly intact file can become unreadable. The system has three practical options. Keep the old table until its last dependent file expires, migrate and verify those files before removal, or refuse the removal. The lifetime of a 46-byte table can be determined by the oldest object that still depends on it.

Suppose discovering and validating a rule costs $F$ once. Each use then avoids $s$ units of work and requires $v$ units to check that the rule still applies. Over $n$ uses the net saving is

$$G(n)=n(s-v)-F.$$

For fixed nonnegative costs and $s>v$, the first strictly profitable use is $\lfloor F/(s-v)\rfloor+1$. If $F=120$, $s=10$ and $v=2$, fifteen uses break even and the sixteenth pays. If $s\leq v$, repetition cannot repay a positive setup cost. Count a revision that forces revalidation in the period in which it occurs. A rule can continue to save bytes after it has ceased to save work. *The Computational Economics of Constitutional Intelligence* [A7] extends this calculation to a changing workload. That paper asks when to retain a reviewed interpretation. The question here is how to represent what the interpretation requires.

Two fields that occupy different bits can still share a byte or a synchronization unit. A packed update may require a read, a mask and a write where the original layout required a single store. A storage advantage can coexist with a latency penalty.

If the service includes a deadline and the only evidence concerns bytes, the compiler should say which measurement is missing. If the evidence supports a change, the receiver must still decide whether it may undertake the migration.

\newpage

## 9. A test that could change the recommendation

A useful next experiment would hold the model, ordered requests and required output fixed while varying the frequency of reads and updates. Measure stored bytes, peak memory during conversion, time to the first requested record and time to restore the collection. Repeat with a cold destination and one that already possesses the table. Include a conventional implementation allowed to share its own dictionary under the same conditions.

The critical result would be a change in the preferred representation as the service changes. A layout that saves storage might lose its advantage after a few random reads. A missing table might make that layout unusable before a cost comparison even begins. A useful control is a fixed policy that always selects the same layout. Charge the compiler for measuring, selecting and changing layouts. If it cannot beat that policy at matched service, the extra machinery has yet to earn its keep.

For a concrete prediction, suppose a compact layout costs 10 time units to prepare and 5 per read. A direct layout costs 25 to prepare and 2 per read. After five reads both cost 35. At six reads the direct layout costs 37 against 40 for the compact one. These are illustrative costs for the same read service. If measured read times depend on cache state, replace the constant rates with the observed sequence of read costs. A crossover that then disappears is evidence against this simple timing model.

The four-record result suggests one further test. Deliver each of the sixteen packets to a different reader, none of whom has the table. If each needs its own 46-byte copy, the table alone costs $16\times46=736$ transferred bytes instead of 46. That uses up the 690 bytes saved by eliminating copies. Whether the remaining advantage survives depends on framing, transport and the readers' ability to retain the table for future requests. A collection on disk and the same collection in transit can merit different decisions.

## 10. Conclusion

Return to the road from cell 317. A reader who knows the rule can find 318. A reader who knows only the rule will miss the exceptional road to 804. A good representation tells the reader when the rule applies and how to recover the fact that breaks it.

In the experiment, even the explanation of the saving depended on which distinctions we kept. A 5,694-byte advantage became 1,318 bytes when a simpler competitor joined the comparison. Only 52 of those bytes separated the two packet-level alternatives. The rest came from how a collection carried its rule.

The compiler should be able to say what the smaller representation asks its reader to know, what that knowledge costs and what happens when it is missing. A distinction can leave memory without leaving meaning only if someone can still recover it, in time, where it is needed.

\newpage

## References

### Ableman corpus

[A1] Ableman, A. (2026). *Constitutive Generativity: The Governed Correspondence of Constitutional Explication, Semantic Architecture, and Operative Realization.* Unpublished manuscript, 8 December.

[A2] Adam Ableman. *Ableman's Razor*. [AC-0002](https://doi.org/10.5281/zenodo.18113475). Stages of realization and the scope of evidence.

[A3] Adam Ableman. *Constitutional Legends*. [AC-0118](https://doi.org/10.5281/zenodo.20330324). Interpretive rules and their scope.

[A4] Adam Ableman. *Semantic Memory Hierarchies*. [AC-0158](https://doi.org/10.5281/zenodo.20793071). Storage and active use.

[A5] Adam Ableman. *Token Parsimony*. [AC-0122](https://doi.org/10.5281/zenodo.20382825). The cost of reacquiring context.

[A6] Adam Ableman. *Reasoning by Way of Receipts*. [AC-0081](https://doi.org/10.5281/zenodo.23845806). Permission and observed effects.

[A7] Adam Ableman. *The Computational Economics of Constitutional Intelligence*. [AC-0203](https://doi.org/10.5281/zenodo.25735951). Recurrence, review and maintenance costs.

### Experimental evidence

[R1] Mosaic Research (2026). *CCG015: Final Integration Handoff*. Archival measurements. See the compression attribution table in [R3].

[R2] Mosaic Research (2026). *CCG025: Constitutional Memory Optimization*. Internal research series. Historical measurement extracts and source identifiers appear in [R3].

[R3] Ableman, A. (2026). *Computational Economy Evidence*. CPC001 portfolio records, historical extracts, decoder, candidate reconstruction and follow-up controls. Numerical companion to this paper.

### External references

[E1] Shannon, C. E. (1948). A Mathematical Theory of Communication. *Bell System Technical Journal*, 27, 379--423, 623--656. [Part I DOI:10.1002/j.1538-7305.1948.tb01338.x](https://doi.org/10.1002/j.1538-7305.1948.tb01338.x); [Part II DOI:10.1002/j.1538-7305.1948.tb00917.x](https://doi.org/10.1002/j.1538-7305.1948.tb00917.x).

[E2] Rissanen, J. (1978). Modeling by shortest data description. *Automatica*, 14(5), 465--471. [doi:10.1016/0005-1098(78)90005-5](https://doi.org/10.1016/0005-1098(78)90005-5).

[E3] Jacobson, G. (1989). Space-efficient static trees and graphs. *30th Annual Symposium on Foundations of Computer Science*, 549--554. [doi:10.1109/SFCS.1989.63533](https://doi.org/10.1109/SFCS.1989.63533).

[E4] Futamura, Y. (2004). Partial Evaluation of Computation Process, An Approach to a Compiler-Compiler. *Computer Software*, 21(5), 343--351. [doi:10.11309/jssst.21.343](https://doi.org/10.11309/jssst.21.343).

[E5] Ragan-Kelley, J., Barnes, C., Adams, A., Paris, S., Durand, F., and Amarasinghe, S. (2013). Halide: a language and compiler for optimizing parallelism, locality, and recomputation in image processing pipelines. *Proceedings of PLDI 2013*, 519--530. [doi:10.1145/2499370.2462176](https://doi.org/10.1145/2499370.2462176).

[E6] Necula, G. C. (1997). Proof-carrying code. *Proceedings of POPL 1997*, 106--119. [doi:10.1145/263699.263712](https://doi.org/10.1145/263699.263712).

[E7] Naur, P. (1985). Programming as theory building. *Microprocessing and Microprogramming*, 15(5), 253--261. [doi:10.1016/0165-6074(85)90032-8](https://doi.org/10.1016/0165-6074(85)90032-8).

[E8] Kwon, W., Li, Z., Zhuang, S., Sheng, Y., Zheng, L., Yu, C. H., Gonzalez, J. E., Zhang, H., and Stoica, I. (2023). Efficient Memory Management for Large Language Model Serving with PagedAttention. *Proceedings of SOSP 2023*, 611--626. [doi:10.1145/3600006.3613165](https://doi.org/10.1145/3600006.3613165).

[E9] Liu, Z., Yuan, J., Jin, H., Zhong, S., Xu, Z., Braverman, V., Chen, B., and Hu, X. (2024). KIVI: A Tuning-Free Asymmetric 2bit Quantization for KV Cache. *Proceedings of the 41st International Conference on Machine Learning*, PMLR 235, 32332--32344. [PMLR record](https://proceedings.mlr.press/v235/liu24bz.html).

Corpus source and companion formats:  
[https://github.com/AblemanMosaic/ableman-corpus](https://github.com/AblemanMosaic/ableman-corpus)  

---

DOI: [10.5281/zenodo.25736310](https://doi.org/10.5281/zenodo.25736310)
