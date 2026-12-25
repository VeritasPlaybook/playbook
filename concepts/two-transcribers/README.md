# Can two transcribers beat one?

**Read the page:** [Can two transcribers beat one? Two speech recognition models in parallel, an AI judge, and five recent videos](https://veritasplaybook.github.io/playbook/concepts/two-transcribers/)

This folder holds the source for a standalone page. GitHub shows `index.html` as code; the link above opens it as the page.

**What it covers:** I was helping a friend with [Scholion](https://github.com/raccoon-compile/Scholion), an open source app that records and transcribes, and looking at replacing Whisper at the same time. So I ran Cohere Transcribe 2 and Parakeet Unified 0.6B side by side on 12,604 words from five recent videos, and had an AI judge pick wherever they disagreed. Cohere alone made 174 mistakes. The pair with the judge made 167 at best, which is small enough to be luck, and took almost three times as long. The page covers the method, the results, why the second model added so little, how it lines up with other research, and where the test is weak.

**Sources:** 20 sources, each labelled by type (peer reviewed, preprint, vendor, primary), with my own test results, arithmetic and judgment calls marked separately. The full list is at the bottom of the page.
