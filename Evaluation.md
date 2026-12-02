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

## Reading the numbers

- **A relation counts only if both ends are matched acts.** A correct `responds_to` link that points at a wrongly labelled act is a miss, so link scores trail act scores.
- **Hierarchical scores are optimistic.** Ancestors are shared, so they sit above the flat function scores. Read them next to those.
- **Kappa covers single-label cases only.** Segments with several acts in one dimension are left out of it.
- **Compare with human agreement.** If two people agree at kappa 0.75 on your data, a system at 0.75 is about as good as the task allows. Annotate a sample twice with different people and run `evaluate` between them.
- **Functions are very unevenly distributed.** Look at macro-F1 and the per-function table, not only the micro score.
- **Use a gold set of real conversations.** One conversation gives noisy numbers. Evaluate many and compare the spread, not one run.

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
