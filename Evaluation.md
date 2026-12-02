# Evaluation

`evaluate(gold, system)` scores one annotation (the *system*, for example the output of an
[annotator](Plugging-In-Annotators)) against another (the *gold*, a reference made or corrected by people).
[Validation](Validation) tells you whether an annotation is well formed. Evaluation tells you whether it is *right*.

```python
from diamlkit import evaluate, load_annotation

gold = load_annotation("gold.json")
system = load_annotation("system.json")
result = evaluate(gold, system)
print(result.format())
result.function.f1          # a single number
```

```powershell
diamlkit evaluate gold.json system.json
diamlkit evaluate gold.json system.json --align id
```

## What is a gold annotation?

The **gold** (or *gold standard*, *reference*) is the annotation you treat as correct, the answer key you score against.
It is normally made by people:

1. Two or more trained annotators annotate the same conversations independently.
2. Their differences are discussed and resolved (*adjudication*), or one expert corrects the result.
3. The agreed version is saved as the gold file.

Typical sources in diamlkit: a file you annotated by hand with `diamlkit annotate`, an annotator's proposals after you
reviewed them (`:accept` / `:reject`), or an ELAN file that annotators corrected.

Two cautions. The gold is only as good as the people who made it, and it should be made *without* looking at the
system's output, otherwise the system scores well because the gold followed it. The *system* is whatever you are
testing, such as a rule-based annotator, an LLM or a new version of your own annotator.

## Two ways to align segments

Before acts can be compared, system segments have to be matched to gold segments, one to one.

| `align=` | Matches | Use it to measure |
|---|---|---|
| `"iou"` (default) | segments with the same producers and an overlap (intersection over union) of at least `min_iou` (0.5), best overlaps first. Works for time spans and character spans. | the whole pipeline: segmentation and annotation together |
| `"id"` | segments with the same id | the annotator alone, when the system annotated the gold segments (`AnnotationBuilder.from_annotation(gold)`) |

Evaluating the annotator on gold segments first, then the whole pipeline, shows which of the two plug-ins loses points.

## What is reported

| Part of the result | Meaning |
|---|---|
| `segments` | matched segments as precision, recall and F1 |
| `boundaries` | segment start and end times that agree within `boundary_tolerance_ms` (200), per set of producers |
| `dimension` | an act is correct if its gold segments and dimension agree |
| `function` | an act is correct if its gold segments, dimension and function agree |
| `per_dimension`, `per_function`, `macro_f1` | the same, split by class. Macro-F1 averages over classes, so rare functions count as much as common ones |
| `hierarchical` | each function is expanded with its taxonomy ancestors, so `confirm` proposed as `answer` earns partial credit |
| `confusion`, `kappa` | gold-versus-system function table and Cohen's kappa, over segments where both sides have exactly one act in a dimension |
| `functional_links` | `responds_to` links between matched acts |
| `feedback_links`, `rhetorical_links` | the same for feedback and rhetorical links |
| `sender`, `addressees`, `qualifiers` | share of matched acts where these agree (certainty, conditionality, sentiment) |
| `unaligned_system_acts` | system acts on segments that matched no gold segment. They count as false positives |

Every precision/recall result is a `PRF` object with `tp`, `fp`, `fn`, `precision`, `recall`, `f1` and `support`.
When there is nothing to find and nothing was found, the scores are 1.0.

Example report (shortened):

```
acts: dimension          P 0.667  R 1.000  F1 0.800   (tp 2, fp 1, fn 0)
acts: function           P 0.333  R 0.500  F1 0.400   (tp 1, fp 2, fn 1)
acts: hierarchical       P 0.800  R 0.800  F1 0.800
acts: macro-F1           0.250   kappa 0.333   (unaligned system acts: 0)

confusions (gold -> system):
  confirm -> answer: 1

links: responds to       P 0.000  R 0.000  F1 0.000   (tp 0, fp 1, fn 1)
```

## Options

```python
evaluate(gold, system,
         align="iou", min_iou=0.5,           # segment matching
         boundary_tolerance_ms=200,          # boundary scoring
         include_rejected=False,             # see below
         taxonomy=None)                      # default: the gold annotation's edition
```

Acts with status `rejected` are ignored on both sides. Acts that are still `proposed` count. So the same call scores
an annotator's raw output (before review) and a reviewed file.

## Interpreting the report

The thresholds below are rules of thumb, not standards.

### Read it top-down

Each section answers a different question. Start at the top, because an early problem distorts everything below it.

| Section | Question | If it is low ... |
|---|---|---|
| `segments`, `boundaries` | Did the system find the right units? | Everything below is penalised too. Rerun with `--align id` to separate segmentation errors from labelling errors. |
| `dimension` | Does it understand what the act is about (task, feedback, turn management ...)? | The annotator misreads the situation, not just the wording. |
| `function` | Does it pick the right function within the dimension? | If dimension is high and function is low, it knows the area but confuses neighbouring functions. |
| `hierarchical` | How near are the wrong answers? | If it is much higher than `function`, the mistakes are mostly close ones (`confirm` vs `answer`). |
| `confusion`, `kappa` | Which functions get mixed up, beyond chance? | The confusion list shows what to fix. |
| `functional_links` and other links | Does it connect responses to the right acts? | Often the weakest part, see below. |
| `sender`, `addressees`, `qualifiers` | For acts it got right, are the details right? | Qualifier errors are usually minor. |

### What the numbers mean

- **Precision** is the share of the system's acts that are right. Low precision means over-annotation: too many acts, or invented ones.
- **Recall** is the share of gold acts the system found. Low recall means it misses acts or whole segments.
- **F1** combines both. Always look at precision and recall separately. An F1 of 0.6 can be P 0.9 / R 0.45 (cautious) or the reverse (trigger-happy), and the fixes differ.
- **Micro vs macro.** The `function` line (micro) is dominated by common functions such as `inform`. `macro_f1` averages over functions, so one function that is always wrong drags it down. A large gap means the rare functions fail.
- **Kappa** corrects for chance agreement. 0 means no better than guessing from the label frequencies, 1 means perfect. It covers only segments with exactly one act in a dimension.
- **Hierarchical F1** is partial credit. It is optimistic by design, so never report it instead of the flat score.

### What counts as good?

Compare with human agreement, not with 1.0. If two trained annotators reach a function kappa of 0.75 on your data, a
system at 0.75 is about as good as the task allows. To get that baseline, have two people annotate the same sample and
run `evaluate` between their two files.

Without a baseline, kappa is often read as: below 0.4 weak, 0.6 to 0.8 substantial, above 0.8 strong. Treat that as a
convention only. In dialogue act work, agreement on the dimension is usually clearly higher than on the fine-grained function.

### Common patterns

| What you see | Likely cause |
|---|---|
| Segments low and acts low, but `--align id` is fine | the segmenter is the problem, not the annotator |
| Dimension high, function low | confusable sibling functions (for example `inform`, `agreement`, `correction`). Check the confusions list. |
| Precision much lower than recall | over-annotation. Raise a confidence threshold, or review `proposed` acts. |
| Recall much lower than precision | the system stays silent when unsure |
| Links much lower than acts | expected: a link counts only if both ends are matched acts, so one wrong label also loses its links. Judge links only where act scores are high. |
| High micro, low macro | it handles the frequent functions and fails the rest. Check the per-function table. |
| Boundary F1 jumps when you raise `--tolerance` | the segmentation is roughly right but imprecise in time. Decide whether 200 ms matters for your use. |
| `unaligned_system_acts` is high | the system's segments do not overlap the gold ones: look at segmentation or `min_iou`, not at labelling |

### Pitfalls

- **Small samples.** On one or two conversations a single act moves F1 by several points. Do not rank two annotators on a difference of 0.02. Evaluate many conversations and compare how much the results vary between them.
- **One gold annotator is not the truth.** A disagreement may be the gold's mistake or a genuinely ambiguous case. Check the confusions by hand.
- **Rare functions.** A function that occurs twice in gold has an almost meaningless F1. Check `support` in the per-function table.
- **Proposed vs reviewed.** Scoring raw proposals measures the annotator. Scoring after human review measures the whole workflow. Do not compare the two as if they were the same thing.
- **Do not tune on your test set.** If you change the annotator after reading the report, keep some gold conversations aside that you never looked at.
- **Relations.** A correct `responds_to` link that points at a wrongly labelled act counts as a miss. Hierarchical scores are optimistic, because ancestors are shared.

## Not yet included

- Chance-corrected agreement for more than two annotators (Krippendorff's alpha)
- The gamma measure for scoring segmentation and labels together (Mathet et al., 2015)
- WindowDiff, as another segmentation score
- Confidence intervals by resampling conversations
- Averaging over many conversations in one call
- Calibration of the stored `confidence` values

## Background

The design follows the literature on dialogue act annotation: chance-corrected agreement
(Carletta 1996; Artstein & Poesio 2008), joint segmentation and labelling (Mathet et al. 2015), boundary
tolerance for segmentation, and hierarchical precision and recall for taxonomies (Kiritchenko et al.).
