# .mind.txt

**One file for a mind and its memory.** The architecture is written above, the memory below, and the two are read as one document in one request.

This is a *Memory-in-Mind* system prompt architecture: not a prompt with a library beside it, but a prompt that carries its library inside it. It is plain text - diffable, portable, and readable to the last line. No vector store, no chunking step, no retrieval to get wrong.

- The format, explained: <https://format.mindtxt.workers.dev>
- The template: [`mind.txt`](mind.txt) - an annotated skeleton: what each section is for, and what belongs in it, so anyone can write one for anyone.

## A working example: ALIS

[ALIS](https://alis.mindtxt.workers.dev) - *Active Latent Intelligence Simulation* - is the first product of the format: a place where you speak with the greatest minds of history. **24,444 minds**, including Einstein, Gandhi, Alexander the Great and thousands more - each one a file of this shape, each answering in its own voice, with its own memory in mind.

## A case study: The Mystery of Edwin Drood

[dickens.mindtxt.workers.dev](https://dickens.mindtxt.workers.dev) is what the format did to one hard problem. Charles Dickens died in 1870 with his last novel unfinished, six of twelve numbers printed. A mind holding the unfinished book and six of Dickens's novels in one context - 2,615,814 tokens - wrote the rest: twenty-three printed chapters and thirty-four written ones, 183,911 words in all. It published its evidence with the book: the solution card, the ledgers, the audit, the debt, and the blind tests it lost. The printed text is unaltered. It is a completion, never Dickens's text.

The book, the records and the site: <https://github.com/tacibey/the-mystery-of-edwin-drood>

## Whose file it can be

One file per mind, and the shape is not Dickens's: it is a mind's. It was made for Dickens and *The Mystery of Edwin Drood*; nothing in it is particular to him - Shakespeare, Einstein or Epictetus would sit in the same file, with their own memory and their own unit of account.

## Measured: a blind translation trial

One test, run honestly. A German-to-Turkish translator of Nietzsche's prose as a single `.mind.txt`
instrument, **with no memory block at all**, on SubQ Savant 1.4 - against the Turkish translations
published by the Araragi Project, made with **GPT-6.3 Astra Ultra**. 26 passages, 52 blind pairwise
comparisons in both orders, judged blind by SubQ Savant 1.4 in a clean context - with two
Nemotron judges (nemotron-3-ultra-550b and nemotron-3.5-super-vl) also run on part of the pairs, agreeing
in direction (87.5% over 48 pairs, 95.5% over 22):

| | win rate | fidelity | turkish | register | terms |
|---|---|---|---|---|---|
| mind.txt v1.4 | **88.5%** | **4.65** / 3.38 | 3.81 / **4.69** | **4.42** / 3.85 | **4.27** / 3.54 |

It wins the comparison and wins fidelity, register and terminology; it **loses naturalness** to the
reference. One call, one answer, no pipeline, no retrieval - and the whole method in one file.

This is a small trial, not a law: one task, one judge for most pairs, 52 comparisons. On another task
the result could go the other way. The working notes are in [`nietzsche-tr/`](nietzsche-tr/).

## Made with

SubQ Savant 1.4, for the Contextmaxxing 2026 competition.

## Licence

CC BY 4.0 for this page and the template; each mind's own source texts keep their own terms.
