# Local LLM fine-tuning

A `model_type: local_llm` experiment fine-tunes an open-weight decoder-only model on the experiment's parallel corpus, then translates with it. See [LLM experiments](LLM-experiments) for what all LLM experiments share, including prompt configuration and example selection.

```
model_type: local_llm
model: google/gemma-2-2b-it
data:
  corpus_pairs:
  - type: train,val,test
    src: src-text
    trg: trg-text
  lang_codes:
    eng: English
    xyz: Xyzish
params:
  finetune_method: qlora
train:
  max_steps: 3000
```

The default `model` is `google/gemma-2-2b-it`. Models that need custom code require `params.trust_remote_code: true`.

## Fine-tuning method

`params.finetune_method` selects how the model is trained:

| Value | Meaning |
| --- | --- |
| `full` | Update all weights. |
| `lora` | Low-rank adapters (LoRA) through `peft`. |
| `qlora` (default) | LoRA on a model loaded in 4-bit (NF4) with `bitsandbytes`. |
| `dora` | Weight-decomposed low-rank adapters (DoRA). |
| `qdora` | DoRA on a 4-bit model. |

An unknown value raises an error. The adapter settings are under `params.adapter` (this replaces `train.lora_config` and `train.use_lora`, which are for NLLB/MADLAD); their defaults are listed under [Local LLMs](Configure-a-model#local-llms) on the configuration page.

`params.lora` is the old name for `params.adapter`; it still works but logs a deprecation warning.

An adapter checkpoint is merged back into the base model whenever it is loaded for translation, so inference needs no `peft` setup.

## Defaults

The defaults for every setting are listed under [Local LLMs](Configure-a-model#local-llms) on the configuration page. They differ a good deal from NLLB's: for example a QLoRA fine-tune of 5000 steps, a learning rate of 0.0002, and `eval_loss` as the metric for choosing the best checkpoint.

Two keys were renamed for transformers 5.0 and the old names log a warning: `train.group_by_length` is now `train.train_sampling_strategy`, and `params.warmup_ratio` is now `params.warmup_steps`.

The model is trained on the translation only: the prompt is masked out of the loss, and an end-of-sequence token is appended to each translation. Training and validation rows longer than `params.max_seq_length` tokens are dropped, with a warning for each one. If every row of a set is dropped, training stops with an error.

## Prompts for training

`train.prompt` configures the prompt each training row is turned into. It takes the same settings as `infer.prompt` (see [LLM experiments](LLM-experiments)), so a few-shot fine-tune is possible with `train.prompt.num_examples`.

**Keep `train.prompt` and `infer.prompt` consistent.** They are independent sections. A model fine-tuned on one prompt and translated with another will usually do worse. When neither is set, both use the same defaults.

The default prompt is:

```
Translate the following text from {src_lang} to {trg_lang}.

{source}
```

The default few-shot prompt, used when `num_examples` is greater than 0, adds "Here are example translations to follow for style, terminology, and spelling:" followed by the examples. The default system message is empty.

The messages are rendered through the model's own chat template. If the template rejects a separate system role (Gemma's does), the system message is folded into the user turn. If the model has no chat template at all (a base model), a plain-text prompt is used and a warning is logged.

### Rotating prompts

To train on a mix of phrasings, use `type: rotating` and a template file:

```
train:
  prompt:
    type: rotating
    template_file: prompts/bible_prompts.jsonl
    num_examples: 0
```

The default is `type: fixed`. The template file has one JSON object per line, each with exactly the fields `system_message`, `instruction_template` and `example_format`:

```
{"system_message": "", "instruction_template": "Translate from {src_lang} to {trg_lang}: {source}", "example_format": "text"}
{"system_message": "You translate scripture.", "instruction_template": "{source}\n\nRender this {src_lang} text in {trg_lang}.", "example_format": "text"}
```

- A line with unknown or missing fields, or that is not valid JSON, is skipped with a warning. If no line is valid, an error is raised.
- The file is looked for in the experiment folder first, then in the MT folder, so several experiments can share one file.
- Row *n* uses template *n* modulo the number of templates. Validation rows rotate too.
- `template_file` is only allowed with `type: rotating`, and `system_message`, `instruction_template` and `example_format` are only allowed with `type: fixed`.

## TranslateGemma

TranslateGemma models (`google/translate-gemma*` and `google/translategemma*`) have a fixed prompt format built into their chat template, so `system_message`, `instruction_template` and `example_format` are ignored for them, and `num_examples` must be 0 (a larger value is an error). The prompt uses the ISO codes of your languages. TranslateGemma's chat template only knows about 55 or so languages; for any other code, SILNLP builds the same prompt itself, using the ISO code and the language name from `data.lang_codes`.

## Mixing in instruction data

Fine-tuning only on translation can make a model forget how to follow general instructions. To keep that ability, mix general instruction-following data into training:

```
train:
  instruction_data:
    datasets: [dolly, no_robots]
    size: 100000
    mix_ratio: 0.1
```

| Setting | Default | Description |
| --- | --- | --- |
| `datasets` | none | Names of datasets. Each needs a file `<name>.jsonl` in `MT/instructions` under the data folder. |
| `size` | 100000 | Total number of instruction examples to write, split evenly across the datasets. |
| `mix_ratio` | 0.1 | Instruction examples per translation example in training, from 0 to 1. 0 turns the mixing off. |

Create the files with `scripts/prepare_instruction_data.py`, which downloads the datasets and writes `dolly`, `no_robots`, `aya_dataset` and `towerblocks` as JSON Lines:

`usage: python -m scripts.prepare_instruction_data [--datasets DATASET [DATASET ...]] [--exclude-multi-turn]`

By default it prepares all four. `--exclude-multi-turn` keeps only single-turn examples (it affects `no_robots` and `towerblocks`).

Preprocessing samples `size` examples into `instruction.jsonl` in the experiment folder. If a dataset has fewer examples than its share, all of it is used and a warning says the mix will be uneven. A missing dataset file is an error. Instruction data is mixed into training only, never validation. The instruction examples are rendered through the chat template as the multi-turn conversations they are, and rows longer than `max_seq_length` are dropped.

## Translating

`translate` and `test` load the last (or best) checkpoint. If the experiment has no checkpoints, the **base model** is used and a warning is logged.

- `num_beams` and `do_sample` choose the decoding method. `temperature` is only used when `do_sample` is true.
- **Multiple drafts:** with `--multiple-translations`, `num_drafts` drafts are produced. With beam search (`do_sample: false`), `num_beams` must be at least `num_drafts`, or an error is raised. With `do_sample: true` the drafts are independent samples.
- **Confidence scores:** `--save-confidences` writes the mean log probability of each translation's tokens.

## Chatting with a model

`scripts/chat_with_model.py` opens an interactive chat with a fine-tuned checkpoint, or with an un-fine-tuned model for comparison. It is useful for checking whether general instruction-following survived fine-tuning, which the translation metrics cannot tell you.

`usage: python -m scripts.chat_with_model [--checkpoint CHECKPOINT] [--system-message MESSAGE] [--max-new-tokens N] [--temperature T] model_or_checkpoint`

`model_or_checkpoint` is either an experiment name or a Hugging Face model id or path. If an experiment of that name exists, its fine-tuned checkpoint is used (`--checkpoint` defaults to `last`, and can be `best` or a step number). Otherwise the argument is treated as the name of a model and its base weights are used. Type `/reset` or `/new` to start a new conversation and `/exit` or `/quit` to leave.
