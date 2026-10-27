# Remote LLM in-context learning

A `model_type: remote_llm` experiment translates with a hosted LLM through [LiteLLM](https://docs.litellm.ai/), so it can use Claude, GPT, Gemini, OpenRouter and other providers. Nothing is fine-tuned. Instead, each request shows the model examples of your team's own translations, taken from the experiment's training data, and asks it to translate in the same style. See [LLM experiments](LLM-experiments) for what all LLM experiments share, including prompt configuration and example selection.

```
model_type: remote_llm
model: anthropic/claude-sonnet-4-5
data:
  corpus_pairs:
  - type: train,test
    src: src-text
    trg: trg-text
  lang_codes:
    eng: English
    spa: Spanish
infer:
  prompt:
    num_examples: 200
```

With no `infer.prompt` settings at all, each request carries the 100 training verses that best cover the verse being translated (`coverage` selection).

## Setting up

**Run remote LLM experiments on your own machine, not on a ClearML queue.** The model runs on the provider's servers, so a GPU worker adds nothing, and the API key (below) has to be available where the experiment runs. Do not pass `--clearml-queue`.


- `model` is required and is a LiteLLM model name, for example `anthropic/claude-sonnet-4-5`, `gpt-4o`, `gemini/gemini-2.5-pro` or `openrouter/<model>`. An empty `model` is an error.
- **An API key is required.** LiteLLM reads it from an environment variable named for the provider, so set the variable before you run the experiment, in the same environment (shell, dev container or job) that runs it. The usual names are `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY` and `OPENROUTER_API_KEY`. The prefix of `model` picks the provider, for example `anthropic/...` or `openrouter/...`, and a bare name such as `gpt-4o` is an OpenAI model. LiteLLM's [provider list](https://docs.litellm.ai/docs/providers) gives the variable for every other provider. Never put a key in `config.yml`, which is stored with the experiment. Nothing in SILNLP checks for the key before starting, so a missing or wrong one shows up as failed requests when `test` or `translate` runs.
- To pass other options through to LiteLLM, such as `api_base` or `extra_headers`, put them under `params.litellm`:
  ```
  params:
    litellm:
      api_base: https://example.org/v1
  ```
- Every `infer` setting that must be a count (`infer_batch_size`, `num_drafts`, `concurrency`) must be an integer of at least 1.

## Running

Run `--preprocess`, `--train` and `--test`/`--translate` as for any experiment. Nothing is fine-tuned, but do not leave out `--train`, because that step is where the example pool is built. The `train` step checks that the training corpus exists, then either builds the retrieval index or, for a [whole-corpus prompt](#whole-corpus-prompts), measures the corpus. It writes `run/checkpoint-1/remote_llm_model.json` recording the model and number of examples, and the corpus size where relevant. The index is only a cache: the `run` folder is deleted after the experiment unless you pass `--save-checkpoints`, and `test` and `translate` rebuild the index when it is missing or out of date. Only an `embedding` index is slow enough to matter. If `--train` is skipped, `test` and `translate` build the index themselves when they first need it, so the same work is done later, and a saved index is only reused within one run or when you pass `--save-checkpoints`.

Hosted models cost money. Every `test` or `translate` run logs a summary when it finishes, for example:

```
Translated 1,234 segments using 1,234 requests, 2,500,000 prompt + 90,000 completion tokens, $12.3456
```

If LiteLLM has no pricing for the model, the cost is reported as unavailable rather than as zero. The summary also counts replies reused from an earlier run and translations copied from the training corpus (both below).

## Settings

The settings and their defaults are listed under [Remote LLMs](Configure-a-model#remote-llms) on the configuration page. `eval` settings are fixed to "no evaluation during training", since nothing is trained.

### Default prompts

The default prompts were benchmarked as a set, so change them with care. The system message asks the model to translate the final verse into the target language, following the conventions that the project's own examples demonstrate: use them as evidence for vocabulary, grammar, inflection, names, spelling and punctuation, keep shared words and established borrowings, and keep the full meaning of the source. It asks for only the translation, on one line, with no label, verse number or explanation. The instruction wraps the examples in `<translation_examples>` tags and the verse in `<source_to_translate>` tags, and ends with the target language name and a colon (for example `Spanish:`) for the model to continue.

With `num_examples` above 0, the default example format is:

```
{src_lang}: {source}
{trg_lang}: {target}
```

with a blank line between examples, and with `&`, `<` and `>` XML-escaped in the examples and in the verse so that the tags stay unambiguous. A request for several segments (`infer_batch_size` greater than 1) uses its own system message and instruction asking for one numbered line per passage. If you set `system_message` but not `batch_system_message`, your system message is used for batches too.

You can replace any of these. For the exact wording, see `RemoteLLMConfig` in `silnlp/nmt/remote_llm_config.py`.

### Back-translation

Set `infer.prompt.back_translation: true` when the draft is a back-translation, meaning a rendering of the project's text into a language that reviewers read so that they can check what the project text says. It adds this guidance to the system message:

> A back-translation shows what the {src_lang} text ACTUALLY says, so a reviewer who does not read {src_lang} can check it. Render the {src_lang} wording faithfully, including anything unexpected, unusual, added, missing or apparently mistaken, and do NOT smooth it toward a familiar or expected wording, and do not supply content that is not in the {src_lang}.

(`{src_lang}` is filled in as usual from `data.lang_codes`.) Details:

- The guidance goes on a new line at the end of the system message, and also at the end of the batch system message, so it applies whatever `infer_batch_size` is.
- It is added to your own `system_message` and `batch_system_message` too, so it works with prompts you have written yourself. If the system message is empty, the guidance alone becomes the system message. The instruction template is not changed.
- The default is `false`.
- Saved replies are matched on the exact messages, so turning the option on or off sends new requests rather than reusing earlier replies (see [Resuming a run](#resuming-a-run)).
- The saved `effective-config-<revision>.yml` has the guidance already included in the system messages, and using that file as a config again does not add it a second time.

## Whole-corpus prompts

If `num_examples` is at least the number of training verses, SILNLP does not select examples. Instead the **entire** training corpus is placed, inside `<translation_examples>` tags, in the system message of every request, and no retrieval index is built. Putting it at the start of the prompt lets providers that cache prompt prefixes reuse it across requests. This suits small corpora and models with large context windows. Because the default `num_examples` is 100, an experiment with fewer than 100 training verses works this way without any setting.

During the `train` step the corpus is measured, and a warning is logged if it is larger than `infer.max_context_tokens`. This is only a warning. The requests are still sent, and the provider may reject them. If you see that warning, lower `num_examples` so that only the most relevant examples are sent.

## Translating several segments per request

With `infer_batch_size` of 1 (the default) each verse is a separate request. With a larger value, several consecutive verses are sent together as a numbered list so the model can keep names and pronouns consistent, and the reply must be one numbered line per verse (`1. ...`, `2. ...`). If the reply cannot be matched to the verses, including when any verse comes back blank, SILNLP recovers in steps: first it replies to the model asking it to correct the format; then it splits the batch in half and tries each half; and finally it falls back to one verse per request.

## Replies from the model

SILNLP cleans each reply before using it:

- A reply wrapped in a code fence is unwrapped.
- A label before the answer, such as `Spanish:`, `Translation:`, `Target:`, `Output:` or `Answer:`, is removed.
- If the reply to a single-segment request has more than one line (the model added an aside), SILNLP keeps the line that looks most like the target language, judged by how many of its three-character sequences occur in the training target text. When no line stands out, the last one is kept, since asides tend to come first.
- An empty reply is treated as a failure and asked for again.

Blank source verses (verses missing from the source) are not sent to the model and are written as empty lines.

### Retries

A failed request is tried again up to `infer.num_retries` times (default 8), waiting 5 seconds before the first retry, 10 before the second, and so on up to 40 seconds. SILNLP does this itself and turns off LiteLLM's own retries, so that each failure is logged with its cause. A request is retried after timeouts, connection and server errors, and HTTP status 408, 409 and 429. It is not retried after other 4xx errors (such as a bad key or an invalid request), nor when the error message mentions exhausted credit (`credit`, `insufficient_quota`, `spend` or `key limit`), because waiting does not fix those.

### Resuming a run

Every usable reply is saved as it arrives, in `remote_llm_replies.jsonl` in the experiment folder. If a run stops partway, for example because of an outage or an exhausted budget, run it again: requests identical to ones already answered are served from the file instead of being sent, and the log says how many were reused. The error that ended the failed run includes the usage up to that point and a reminder that rerunning resumes.

A saved reply is reused only for the same messages and the same `model`, `temperature`, `max_new_tokens` and `params.litellm`, so changing the prompt or those settings sends new requests. Several drafts of one segment each keep their own reply. To turn this off, set `infer.reuse_saved_replies: false`. To start again from scratch, pass `--force-infer` to `test` or `experiment`, which deletes the saved replies and infers again even if predictions exist.

When `test` finds existing predictions, it normally scores them without calling the model again. For a remote LLM it first checks them for blank translations of non-blank verses (failed requests). If there are any, it translates again, and with saved replies only those verses cost anything.

## Exact matches in the training corpus

With `infer.copy_exact_matches: true` (the default), a verse whose source text is identical to a training verse's source gets that verse's training translation instead of a request. If the same source occurs more than once in the training data, one of its translations is chosen at random, more often the more common one, using `data.seed` so that reruns choose the same one. Set it to `false` to send every verse to the model.

## Multiple drafts

`--multiple-translations` makes `num_drafts` independent requests for each segment. With `infer.temperature: 0` the drafts would be nearly identical, so a warning is logged; raise the temperature.

## Confidence scores

`--save-confidences` is supported only when the provider returns token log probabilities and every request translates one segment. Otherwise the test or translate step stops with an error before any requests are made. Anthropic models never return log probabilities; OpenAI, Azure and Gemini models do. The confidence of a translation is the mean log probability of its tokens. A reply that had to be cleaned (for example by removing an aside) has no confidence, because the scores no longer match the text.
