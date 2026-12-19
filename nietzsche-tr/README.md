# Nietzsche in Turkish, in one call

A German-to-Turkish translator of Nietzsche's prose, built as **one system prompt** (a `.mind.txt`
instrument, with **no memory block at all**) on **SubQ Savant 1.4**, and measured blind against the
Turkish translations published by the [Araragi Project](https://araragiproject.github.io), which were
made with **GPT-6.3 Astra Ultra**.

| mind | win rate | fidelity | turkish | register | terms |
|---|---|---|---|---|---|
| **v1.4 (final)** | **88.5%** | **4.65 / 3.38** | 3.81 / 4.69 | **4.42 / 3.85** | **4.27 / 3.54** |

26 passages, 52 blind pairwise comparisons, both orders (ours as A and as B; 88.5% either way).
Scores are 1-5, ours against the reference. The judge was Savant 1.4 in a clean context, given only
the critic prompt - no persona, no memory of the translation. In earlier rounds two independent free
models judged the same pairs and agreed in direction (87.5% over 48 pairs, 95.5% over 22).

## What it shows

One call, one answer, no pipeline, no retrieval, no editor pass - and the whole method in one file:
the translator wins the head-to-head, and it wins on **fidelity** (4.65 against 3.38), on
**philosophical terms** (4.27 against 3.54) and on **register** (4.42 against 3.85). It keeps the
German whole: the reference adds connectives, fills ellipses and smooths Nietzsche's parataxis.

It **loses on naturalness** (3.81 against 4.69): the Turkish reads less easily than the reference's.
That trade is the whole story, and it is not hidden.

## What it does not show

This is a small trial, not a law. One task, one book's worth of prose, one judge for most pairs, and
52 comparisons is a decent sample, not a large one. On another task the result could go the other
way. What it does show is the shape of the format's strength - a single file, no memory, holding a
discipline well enough to be preferred by a blind reader - and the shape of its weakness, which is
the naturalness of the surface.

The reference translation is a good one and a freer one, and it was never read while translating,
by rule. No claim of originality over its choices is made.

## Licence

Nietzsche's German is public domain. The reference Turkish translations belong to the Araragi
Project and were used for evaluation only; none of them is reproduced here. `report.txt` is the final
measurement as the harness printed it.
