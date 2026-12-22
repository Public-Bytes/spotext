<p align="center">
  <img src="assets/spotext-icon.svg" alt="Spotext logo" width="96" height="96">
</p>

<h1 align="center">Spotext</h1>

<p align="center">
  <strong>Spot AI text. Pay nothing.</strong><br>
  A free, open-source AI text detector for teachers that runs in your browser, on your own computer.
</p>

<p align="center">
  <a href="https://spotext.com"><strong>spotext.com</strong></a> ·
  <a href="https://huggingface.co/gitcommit90/spotext"><strong>Model on Hugging Face</strong></a> ·
  <a href="https://huggingface.co/datasets/gitcommit90/spotext">Dataset</a> ·
  <a href="https://huggingface.co/spaces/gitcommit90/spotext">Research Space</a> ·
  <a href="https://huggingface.co/spaces/gitcommit90/spotext/blob/main/Spotext_4B_Technical_Report.pdf">Technical report (PDF)</a> ·
  <a href="https://spotext.com/use-cases/teachers">Guide for teachers</a>
</p>

<p align="center">
  <img src="assets/spotext-example.gif" alt="The example from the spotext.com homepage. Sentences in a sample student essay are highlighted as AI-written or AI-assisted and the result reads Mixed. A sample cover letter also reads Mixed, and a sample lab report reads Human-written." width="600"><br>
  <sub>The example essays on <a href="https://spotext.com">spotext.com</a>.</sub>
</p>

---

Spotext highlights the sentences in a text that look AI-written and gives a verdict for the whole document. The model runs in your browser, so a student's essay is not sent to a server to be checked.

This repository is a starting point. The model, the training data and the technical report are on [Hugging Face](https://huggingface.co/gitcommit90/spotext), and the detector is at [spotext.com](https://spotext.com).

## Highlights

- **Sentence highlights.** You can see which sentences led to the result.
- **A verdict for the document.** Human, AI, AI-assisted (a person wrote it and an AI substantially rewrote it) or Mixed, with the share of the text under each label.
- **Checked on your computer.** The model downloads once, about 2.8 GB, and then runs on your computer's graphics chip.
- **Free and open.** There are no word limits, and the model weights and training data are public.

## Check a text

1. Open [spotext.com](https://spotext.com) in a recent version of Chrome or Edge on a Mac or PC. The [requirements page](https://spotext.com/requirements) can test your computer first.
2. Sign in with your email and let the model download.
3. Paste the writing and select **Check text**. 100 words or more works best.

## Use a result

Read the highlighted sentences in context, compare them with the student's earlier writing, and talk with the student about how the piece was written. The [guide for teachers](https://spotext.com/use-cases/teachers) walks through it.

Spotext reads English and runs in desktop Chrome or Edge on a Mac or PC.

## Results

Spotext is built to avoid false accusations, and it runs free on your own computer. Here it is next to Pangram 4, a paid detector.

| Test | What is measured | Spotext | Pangram 4 |
| --- | --- | ---: | ---: |
| MELD, 220,136 AI texts | Missed at a 1% false positive rate (lower is better) | **11** | 21 |
| UChicago, 7,968 human texts | Wrongly flagged (lower is better) | **0** | **0** |
| Saha, human peer reviews polished with AI (hard set) | Wrongly flagged (lower is better) | **0.48%** | 2.5% |
| Epoch AI, 594 AI texts | Missed, counting only an AI verdict as a catch (lower is better) | **2.36%** | 2.86% |
| Perkins et al., manipulated AI texts | Mean accuracy (higher is better) | **96.9%** | 94.1% |

On PERSUADE 2.0, a set of 25,996 real student essays, Spotext clears 99.9% of them as human. It flags 0 of 1,289 essays by English learners at 300 words or more.

Measured on the full-precision model. Full results: [every benchmark](https://spotext.com/research/benchmarks), the [model card](https://huggingface.co/gitcommit90/spotext) and the [technical report](https://huggingface.co/spaces/gitcommit90/spotext/blob/main/Spotext_4B_Technical_Report.pdf).

## Use it in Python

The [model card](https://huggingface.co/gitcommit90/spotext#quick-start-python-usage) has a short example that loads the model with Transformers and prints an average AI probability for a text. [spotext.com](https://spotext.com) adds a document classifier and a sentence step to give the full verdict.

## License

Apache License 2.0, the same as the [model](https://huggingface.co/gitcommit90/spotext). See [LICENSE](LICENSE).

---

A program of [Public Bytes](https://github.com/Public-Bytes).
