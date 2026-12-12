# Assembly Code Summarization

[![commit-style-image]][conventional]
[![code-style-image]][black]
[![documentation-image]][pages]
[![license-image]][mitll]


## Andrew Alini's Contribution

**Andrew Alini was responsible for summarization training and the associated
code.**

The summarization implementation and its supporting entry points and
documentation are linked below.

| File | Role in summarization |
| --- | --- |
| [Training pipeline](pipelines/models/finetune-summarization.py) | Loads the pretrained assembly encoder and GPT-2 weights, prepares data, and runs fine-tuning with checkpointing and logging. |
| [Summarization model](undertale/models/summarization.py) | Implements summary tokenization, batch collation, the encoder-to-language connector, training loss, generation, and evaluation helpers. |
| [SLURM training script](pipelines/models/finetune-summarization.slurm) | Launches distributed summarization fine-tuning on a SLURM cluster. |
| [Summary tokenization pipeline](pipelines/models/tokenize-summaries.py) | Prepares natural-language target summaries for training with the GPT-2 tokenizer. |
| [Inference script](pipelines/models/infer-summarization.py) | Generates a natural-language summary from disassembly using a trained checkpoint. |
| [Evaluation pipeline](pipelines/models/evaluate-summarization.py) | Generates summaries and aggregates ROUGE-L and BERTScore evaluation results. |
| [Dataset loading](undertale/models/dataset.py) | Provides shared dataset loading and the data module used by summarization training. |
| [Summarization usage guide](docs/usage/modeling/summarization.rst) | Documents data preparation, training, inference, and evaluation. |

[upstream]: https://github.com/undertale-re/undertale

## Description

This is all of the code for managing the various datasets, models, and
evaluations involved in the Undertale program.

## Installation

We use [Conda][conda] for managing dependencies. To set up Undertale with all
of its dependencies in a Conda environment, run:

```bash
conda env create -f environment.yml
conda activate undertale
```

[conda]: https://docs.conda.io/

## Usage

For more details on available scripts and usage information, see the ``Usage``
section of the documentation.

## Contributing

Pull requests and issues are more than welcome. Please review the
``Development`` section of the documentation prior to contributing.

### Disclaimer

DISTRIBUTION STATEMENT A. Approved for public release: distribution unlimited.

© 2023 Massachusetts Institute of Technology

This material is based upon work supported by the Under Secretary of
Defense for Research and Engineering under Air Force Contract
No. FA8702-15-D-0001. Any opinions, findings, conclusions or
recommendations expressed in this material are those of the author(s)
and do not necessarily reflect the views of the Under Secretary of
Defense for Research and Engineering.  © 2023 Massachusetts Institute
of Technology.  The software/firmware is provided to you on an As-Is
basis Delivered to the U.S. Government with Unlimited Rights, as
defined in DFARS Part 252.227-7013 or 7014 (Feb 2014). Notwithstanding
any copyright notice, U.S. Government rights in this work are defined
by DFARS 252.227-7013 or DFARS 252.227-7014 as detailed above. Use of
this work other than as specifically authorized by the U.S. Government
may violate any copyrights that exist in this work.

[commit-style-image]: https://img.shields.io/badge/commits-conventional-fe5196.svg
[conventional]: https://www.conventionalcommits.org/en/v1.0.0/
[code-style-image]: https://img.shields.io/badge/code%20style-black-000000.svg
[black]: https://github.com/psf/black
[documentation-image]: https://img.shields.io/badge/docs-latest-green.svg
[pages]: https://undertale-re.github.io/undertale/
[license-image]: https://img.shields.io/badge/license-MIT-green.svg
[mitll]: ./LICENSE.txt
