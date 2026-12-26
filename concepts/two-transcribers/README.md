# Can two transcribers beat one?

**Read the page:** [Can two transcribers beat one? Two speech recognition models in parallel, an AI judge, and five recent videos](https://veritasplaybook.github.io/playbook/concepts/two-transcribers/)

This folder holds the source for a standalone page. GitHub shows `index.html` as code; the link above opens it as the page.

**What it covers:** Can you get a significant improvement on a transcriber if you run two at the same time, and have a judge settle it whenever they disagree? This was part of a larger build, helping my friend Sharestha Drall with [Scholion](https://github.com/raccoon-compile/Scholion), an open source app that records and transcribes. I ran Cohere Transcribe 2 and Parakeet Unified 0.6B side by side on 12,604 words from five recent videos, with an AI judge picking between them. The results were pretty disappointing: one good model made 174 mistakes, and both with the judge made 167 at best, for almost three times the time. The page covers why, how it lines up with other research, and where the test is weak.

**Sources:** 20 sources, each labelled by type (peer reviewed, preprint, vendor, primary), with my own test results, arithmetic and judgment calls marked separately. The full list is at the bottom of the page.
