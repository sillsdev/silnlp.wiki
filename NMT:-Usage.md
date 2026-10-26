# Setting up and running an experiment

The tools described in this section are the tools that are most commonly used in setting up and running an experiment.

## experiment

The _experiment_ tool runs the _preprocess_, _train_, and _test_ tools in succession if none of the individual parts are specified.

`usage: python -m silnlp.nmt.experiment [-h] [--stats] [--force-align] [--disable-mixed-precision]`<br />
`                [--num-devices NUM_DEVICES] [--clearml-queue QUEUE] [--clearml-tag tag] [--commit ID] [--save-checkpoints]`<br />
`                [--preprocess] [--train] [--test] [--translate] [--score-by-book] [--mt-dir DIR] [--debug]`<br />
`                [--scorers [scorer [scorer ...]]] [--multiple-translations] [--save-confidences]`<br />
`                experiment`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiment subfolder where the configuration file will be generated.  The subfolder must be located in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--stats` | Compute tokenization statistics | Compute tokenization statistics. |
| `--force-align` | Force recalculation of all alignment scores | Only relevant when using the --stats option. |
| `--disable-mixed-precision` | Disable mixed precision | Only use this option if your GPU doesn't support mixed precision. It is considerably faster than full precision and has lower memory requirements allowing you to train larger models. It has a negligible effect on the final model. [More...](https://docs.nvidia.com/deeplearning/performance/mixed-precision-training/index.html) |
| `--num-devices NUM_DEVICES` | Number of devices to train on | To split a model across multiple GPUs, use this option to set how many GPUs to use. Currently, the available options are only 1 or 2 devices, and only for the NLLB model. If the GPUs are not automatically detected, you may need to ensure that the environment variable CUDA_VISIBLE_DEVICES is also set so that multiple GPUs are visible. eg. if using `--num-devices 2` then `set CUDA_VISIBLE_DEVICES=0,1` |
| `--clearml-queue QUEUE` | ClearML queue | Run remotely on ClearML queue.  Default: None - don't register with ClearML.  The queue 'local' will run it locally and register it with ClearML. |
| `--clearml-tag tag` | ClearML tag | Tag to add to the ClearML Task. Possible tags: 'research', 'dev', 'eitl', 'onboarding' |
| `--commit ID` | Commit ID | The silnlp git commit id with which to run a remote job. |
| `--save-checkpoints` | Save checkpoints to bucket | Save checkpoints to bucket. |
| `--preprocess` | Run the preprocess step | Run the preprocess step. Only used if running the train step. |
| `--train` | Run the train step | Run the train step. |
| `--test` | Run the test step | Run the test step. |
| `--translate` | Create drafts | See [here](https://github.com/sillsdev/silnlp/wiki/Configure-a-model#how-to-configure-translation-requests-for-a-model) for more details. |
| `--score-by-book` | Score individual books | In addition to providing an overall score for all the books in the test set, provide individual scores for each book in the test set. |
| `--mt-dir DIR` | The machine translation directory | Use an alternative machine translation directory for the location of the experiment. |
| `--debug` | Show debug information | Show information about the environment variables and arguments. |
| `--scorers [scorer [scorer ...]]` | Set scorers | Specifies the list of scorers to be used on the predictions. Default is ['bleu', 'sentencebleu', 'chrf3', 'chrf3++', 'wer', 'ter', 'spbleu']. Additional options are 'chrf+' and 'meteor'. |
| `--multiple-translations` | Produce multiple drafts | If the translate or test steps are being performed, produce multiple drafts of the input data or test data, respectively. When translating, the system will produce multiple output files, one for each draft. In testing, a new column has been added to the output to specify the draft number (1, 2, etc.). See [here](https://github.com/sillsdev/silnlp/wiki/Producing-multiple-drafts) for more details. |
| `--save-confidences` | Generate confidence files for test and/or translate step. | Generate confidence files for the test and/or translate step. See the --save-confidences flag for test and translate for more info. |

## preprocess

The _preprocess_ tool prepares the various data files needed to train a model.  Preprocessing steps include:
* splitting the source and target files into the training, validation, and test data sets;
* writing the train/validate/test data sets to files in the _<experiment>_ subfolder;
* adapting the tokenizer of the parent model to be used by this experiment.
* generating tokenization statistics about the data

`usage: python -m silnlp.nmt.preprocess [-h] [--stats] [--force-align] experiment`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiment subfolder where the configuration file will be generated.  The subfolder must be located in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--stats` | Compute tokenization statistics | Compute tokenization statistics. |
| `--force-align` | Force recalculation of all alignment scores | Only relevant when using the --stats option. |

## train

The _train_ tool trains a neural model for one or more specified experiments.  The experiment's configuration file (_config.yml_) and the data files created by the _preprocess_ tool are used to control the training process.

`usage: python -m silnlp.nmt.train [-h] [--disable-mixed-precision]`<br />
`                [--num-devices NUM_DEVICES]`<br />
`                [--clearml-queue QUEUE] [--clearml-tag tag]`<br />
`                experiments [experiments ...]`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiments` | Experiment names | The names of the experiments to train.  Each experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--disable-mixed-precision` | Disable mixed precision | Only use this option if your GPU doesn't support mixed precision. It is considerably faster than full precision and has lower memory requirements allowing you to train larger models. It has a negligible effect on the final model. [More...](https://docs.nvidia.com/deeplearning/performance/mixed-precision-training/index.html) |
| `--num-devices NUM_DEVICES` | Number of devices to train on | To train a single model on multiple GPUs use this option to set how many GPUs to use. Ensure that the environment variable CUDA_VISIBLE_DEVICES is also set so that multiple GPUs are visible. eg. if using `--num-devices 2` then `set CUDA_VISIBLE_DEVICES=0,1` |
| `--clearml-queue QUEUE` | ClearML queue | Run remotely on ClearML queue.  Default: None - don't register with ClearML.  The queue 'local' will run it locally and register it with ClearML. |
| `--clearml-tag tag` | ClearML tag | Tag to add to the ClearML Task. Possible tags: 'research', 'dev', 'eitl', 'onboarding' |

## test

The _test_ tool tests the neural model for an experiment. If no trained model exists in the experiment folder, the base model will be used.

`usage: python -m silnlp.nmt.test [-h] [--checkpoint CHECKPOINT]`<br />
`               [--last] [--best] [--avg] [--ref-projects [project [project ...]]]`<br />
`               [--force-infer] [--scorers [scorer [scorer ...]]]`<br />
`               [--books BOOKS] [--by-book] [--save-confidences]`<br />
`               [--clearml-queue QUEUE] [--clearml-tag tag]`<br />
`               experiment`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiment to test.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--checkpoint CHECKPOINT` | Test specified checkpoint | Use the specified checkpoint (e.g., '--checkpoint 6000') to generate target language predictions from the test set.  The specified checkpoint must be available in the `run` subfolder of the specified experiment. |
| `--last` | Test the last checkpoint | Use the last training checkpoint to generate target language predictions. |
| `--best` | Test the best checkpoint | Use the best training checkpoint to generate target language predictions.  The best checkpoint must be available in the `run > export` subfolder of the specified experiment. |
| `--avg` | Test the averaged checkpoint | Use the averaged training checkpoint to generate target language predictions.  The averaged checkpoint must be available in the 'run > avg' subfolder of the specified experiment. An averaged checkpoint can be automatically generated during training using the `train: average_last_checkpoints: _<n>_` option, or it can be manually generated after training by using the _average_checkpoints_ tool. |
| `--ref-projects [project [project ...]]` | Reference projects | The generated target language predictions are typically scored using the target language test set as the reference.  If multiple reference projects were configured, this option can be used to specify which of these reference projects should be considered when scoring the predictions. |
| `--force-infer` | Force inferencing | If the _test_ tool has already been used to generate and score predictions for an experiment's checkpoint, it will only score the predictions when it is run again on that same checkpoint.  This option can be used to force the tool to re-generate the target language predictions. |
| `--scorers [scorer [scorer ...]]` | Set scorers | Specifies the list of scorers to be used on the predictions.  Options are 'bleu' (default), 'sentencebleu', 'chrf3', 'chrf3+', 'chrf3++', 'meteor', 'ter', 'wer', and 'spbleu'. |
| `--books BOOKS` | Books to score | Specifies one or more books/chapters to be scored.  When this option is used, the _test_ tool will generate predictions for the entire target language test set, but provide a score only for the specified book(s)/chapter(s).  Book must be specified using the 3 character abbreviations from the [USFM 3.0 standard](https://ubsicap.github.io/usfm/identification/books.html) (e.g., "GEN" for Genesis) and follow the syntax found [here](https://github.com/sillsdev/silnlp/wiki/Configure-a-model#alternative-syntax-for-corpus_books-and-test_books-to-use-chapter-specification-book-ranges-and-subtraction).|
| `--by-book` | Score individual books | In addition to providing an overall score for all the books in the test set, provide individual scores for each book in the test set.  If this option is used in combination with the `--books` option, individual scores are provided for each of the specified books. |
| `--save-confidences` | Generate file with verse confidences. | Creates a file with pairs of rows. The first row contains the sequence number followed by each token in the sequence. The second row contains the sequence confidence score followed by each token's confidence score. |
| `--clearml-queue QUEUE` | ClearML queue | Run remotely on ClearML queue.  Default: None - don't register with ClearML.  The queue 'local' will run it locally and register it with ClearML. |
| `--clearml-tag tag` | ClearML tag | Tag to add to the ClearML Task. Possible tags: 'research', 'dev', 'eitl', 'onboarding' |

## translate

The _translate_ tool uses a trained neural model to translate text to a new language.  Three translation scenarios are supported, with differing command line arguments for each scenario.  The supported scenarios are:

1. Using a trained model to translate the text in a file from the source language to a target language.
2. Using a trained model to translate the text in a sequence of files into a target language.
3. Using a trained model to translate a USFM-formatted book in a Paratext project into a target language.

The command line arguments for each of these scenarios are described below.

`usage: python -m silnlp.nmt.translate [-h] [--checkpoint CHECKPOINT]`<br />
`                    [--src SRC] [--trg TRG]`<br />
`                    [--src-prefix SRC_PREFIX] [--trg-prefix TRG_PREFIX] [--start-seq START_SEQ] [--end-seq END_SEQ]`<br />
`                    [--src-project SRC_PROJECT] [--trg-project TRG_PROJECT]`<br />
`                    [--books BOOKS] [--src-iso LANG] [--trg-iso LANG]`<br />
`                    [--multiple-translations] [--save-confidences]`<br />
`                    [--quality-estimation] [--linregress-file FILE]`<br />
`                    [--paragraph-behavior BEHAVIOR] [--include-style-markers] [--include-embeds]`<br />
`                    [--denormalize-quotation-marks] [--source-quote-convention NAME] [--target-quote-convention NAME]`<br />
`                    [--vref] [--clearml-queue QUEUE] [--clearml-tag tag] [--commit ID] [--debug]`<br />
`                    experiment`<br />


### Text file

Using the combination of command line arguments described in this section, the _translate_ command will translate the sentences in a text file from the source language to the target language, using the requested checkpoint from a trained model.

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiment folder with the model to be used for translating the source text.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder.  The model must be one that supports a single target language (i.e., there is no target language argument for this scenario). |
| `--checkpoint CHECKPOINT` | Test specified checkpoint | Use the specified checkpoint to generate target language predictions from the test set.  A particular checkpoint number can specified (e.g., '--checkpoint 6000'), or logical checkpoint can be specified ('best', 'last', or 'avg').  The requested checkpoint must be available in the `run` subfolder of the specified experiment. |
| `--src SRC` | Source file | Name of a text file with the source language sentences to be translated (one sentence per line).  The _translate_ tool looks for the file in the current working directory or, if a full/relative path is specified, it looks for the file in the specified folder.   Each line in the specified source file is translated and written to the specified target file. |
| `--trg TRG` | Target file | Name of the text file where the translated sentences will be written (one per line). |
| `--src-iso LANG` | Source language ISO code | The ISO code for the source language. |
| `--trg-iso LANG` | Target language ISO code | The ISO code for the target language. |
| `--multiple-translations` | Produce multiple drafts | Produce a number of drafts equal to `num_drafts` in `config.yml`. The way that source and target files are specified does not need to be changed when using this. Instead, a suffix will be added to the output file, corresponding to the draft number. For example, if you specified `--trg output.txt`, files named `output.1.txt`, `output.2.txt`, etc. will be created. See [here](https://github.com/sillsdev/silnlp/wiki/Producing-multiple-drafts) for more details. |
| `--save-confidences` | Generates confidence files. | Generate two confidence files, one for sequence/verse and one for trg file confidences. The sequence confidence file consists of pairs of rows. The first row contains the sequence number followed by each token in the sequence. The second row contains the sequence confidence score followed by each token's confidence score. The file for the trg file confidences has two columns. The first column is the name of the trg file and the second column is the confidence score for the entire corpus in the trg file. |
| `--quality-estimation` | Run quality estimation after translation completes. | This will run the quality_estimation function from quality_estimation.py after translation completes. Requires --translate and --save-confidences. |
| `--vref` | Output a vref file. | In addition to USFM, the translate command will output a vref text file (aligns with vref.txt, original versification). |
| `--linregress-file` | Linear regression json file | Path relative to MT/experiments to a linregress file containing the confidence-to-chrF3 line of best fit produced by the test step, e.g., project_folder/exp_folder/{LINREGRESS_PREFIX}.5000.json (or {LINREGRESS_PREFIX}.eng.fra.5000.json for an experiment with multiple language pairs). If a directory is provided instead, the first {LINREGRESS_PREFIX}.*.json match is used. |
| `--clearml-queue QUEUE` | ClearML queue | Run remotely on ClearML queue.  Default: None - don't register with ClearML.  The queue 'local' will run it locally and register it with ClearML. |
| `--clearml-tag tag` | ClearML tag | Tag to add to the ClearML Task. Possible tags: 'research', 'dev', 'eitl', 'onboarding' |
| `--commit ID` | Commit ID | The silnlp git commit id with which to run a remote job. |
| `--debug` | Show debug information | Show information about the environment variables and arguments. |

### Sequence of Text Files

Using the combination of command line arguments described in this section, the _translate_ command will translate sentences from a sequence of source language text files.  The sentences in these source language text files are translated to the target language using the requested checkpoint from a trained model, and written to a corresponding sequence of target language text files.

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiment folder with the model to be used for translating the source text.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder.  The model must be one that supports a single target language (i.e., there is no target language argument for this scenario). |
| `--checkpoint CHECKPOINT` | Test specified checkpoint | Use the specified checkpoint to generate target language predictions from the test set.  A particular checkpoint number can specified (e.g., '--checkpoint 6000'), or logical checkpoint can be specified ('best', 'last', or 'avg').  The requested checkpoint must be available in the `run` subfolder of the specified experiment. |
| `--src-prefix SRC_PREFIX` | Source file prefix (e.g., de-news2019-) | The file name prefix for the source files.  The _translate_ tool looks for the sequence of source files in the current working directory. |
| `--trg-prefix TRG_PREFIX` | Target file prefix (e.g., en-news2019-) | The file name prefix for the target files.  The _translate_ tool will write the translated text to a series of files with this specified file name prefix; the translated files will be written to the current working directory. |
| `--start-seq START_SEQ` | Starting file sequence number | The first source language file to translate (e.g., '--start-seq 0').  The source files must use a 4 digit, zero-padded numbering sequence ('en-news2019-0000.txt', 'en-news2019-0001.txt', etc). |
| `--end-seq START_SEQ` | Ending file sequence number | The final source language file sequence number to translate. |
| `--src-iso LANG` | Source language ISO code | The ISO code for the source language. |
| `--trg-iso LANG` | Target language ISO code | The ISO code for the target language. |
| `--multiple-translations` | Produce multiple drafts | Produce a number of drafts equal to `num_drafts` in `config.yml`. The way that source and target files are specified does not need to be changed when using this. Instead, a suffix will be added to the output file, corresponding to the draft number. For example, if you specified `--trg-prefix output_` and `--end-seq 2`, files named `output_0000.1.txt`, `output_0000.2.txt`, `output_0001.1.txt`, etc. will be created. See [here](https://github.com/sillsdev/silnlp/wiki/Producing-multiple-drafts) for more details. |
| `--save-confidences` | Generates confidence files. | Generate two confidence files, one for sequence/verse and one for trg file confidences. The sequence confidence file consists of pairs of rows. The first row contains the sequence number followed by each token in the sequence. The second row contains the sequence confidence score followed by each token's confidence score. The file for the trg file confidences has two columns. The first column is the name of the trg file and the second column is the confidence score for the entire corpus in the trg file. |
| `--quality-estimation` | Run quality estimation after translation completes. | This will run the quality_estimation function from quality_estimation.py after translation completes. Requires --translate and --save-confidences. |
| `--linregress-file` | Linear regression json file | Path relative to MT/experiments to a linregress file containing the confidence-to-chrF3 line of best fit produced by the test step, e.g., project_folder/exp_folder/{LINREGRESS_PREFIX}.5000.json (or {LINREGRESS_PREFIX}.eng.fra.5000.json for an experiment with multiple language pairs). If a directory is provided instead, the first {LINREGRESS_PREFIX}.*.json match is used. |
| `--clearml-queue QUEUE` | ClearML queue | Run remotely on ClearML queue.  Default: None - don't register with ClearML.  The queue 'local' will run it locally and register it with ClearML. |
| `--clearml-tag tag` | ClearML tag | Tag to add to the ClearML Task. Possible tags: 'research', 'dev', 'eitl', 'onboarding' |
| `--commit ID` | Commit ID | The silnlp git commit id with which to run a remote job. |
| `--debug` | Show debug information | Show information about the environment variables and arguments. |

### Paratext book (USFM file)

Using the combination of command line arguments described in this section, the _translate_ command will translate a book from a Paratext project into the requested target language.  The translated text is written into a USFM-formatted file with markup that closely follows the markup in the source book.

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiments to test.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--checkpoint CHECKPOINT` | Test specified checkpoint | Use the specified checkpoint to generate target language predictions from the test set.  A particular checkpoint number can specified (e.g., '--checkpoint 6000'), or logical checkpoint can be specified ('best', 'last', or 'avg').  The requested checkpoint must be available in the `run` subfolder of the specified experiment. |
| `--src-project SRC_PROJECT` | The source project to translate | The name of the source Paratext project.  The project name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > Paratext > projects` folder. |
| `--trg-project TRG_PROJECT` | Target project | The name of the target Paratext project that will fill in missing text for books that are not entirely translated.  The project name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > Paratext > projects` folder. |
| `--books BOOKS` | The books to translate | A list of the books/chapters in the source Paratext project to be translated. Book identifiers should follow the [USFM 3.0 standard](https://ubsicap.github.io/usfm/identification/books.html) and the selections should follow the syntax found [here](https://github.com/sillsdev/silnlp/wiki/Configure-a-model#alternative-syntax-for-corpus_books-and-test_books-to-use-chapter-specification-book-ranges-and-subtraction). If multiple selections are being made, put the selections in quotes so that the semicolons are not misinterpreted. |
| `--trg-iso LANG` | Target language ISO code | The ISO code for the target language. |
| `--multiple-translations` | Produce multiple drafts | Produce a number of drafts equal to `num_drafts` in `config.yml`. The way that source and target files are specified does not need to be changed when using this. Instead, a suffix will be added to the output file, corresponding to the draft number. For example, if you specified `--books JOL`, then in the target project's `run` directory, files named `29JOL.1.SFM`, `29JOL.2.SFM`, etc. will be created. See [here](https://github.com/sillsdev/silnlp/wiki/Producing-multiple-drafts) for more details. |
| `--save-confidences` | Generates confidence files. | Generate three confidence files, one for verses, one for chapters, and one for books. The verse confidence file consists of pairs of rows. The first row contains the sequence number followed by each token in the sequence. The second row contains the sequence confidence score followed by each token's confidence score. The chapter confidence file has two columns. The first column is the chapter number and the second column is the chapter confidence score. The book confidence file also has two columns, with the first column being the book id and the second column being the book confidence score. |
| `--quality-estimation` | Run quality estimation after translation completes. | This will run the quality_estimation function from quality_estimation.py after translation completes. Requires --translate and --save-confidences. |
| `--linregress-file` | Linear regression json file | Path relative to MT/experiments to a linregress file containing the confidence-to-chrF3 line of best fit produced by the test step, e.g., project_folder/exp_folder/{LINREGRESS_PREFIX}.5000.json (or {LINREGRESS_PREFIX}.eng.fra.5000.json for an experiment with multiple language pairs). If a directory is provided instead, the first {LINREGRESS_PREFIX}.*.json match is used. |
| `--paragraph-behavior BEHAVIOR` | Behavior of mid-verse paragraph markers | Possible values are \['end'\], 'place', and 'strip'. If 'place', uses statistical alignment to do a best-guess placement of the paragraph markers from the source USFM in the translated text. 'end' moves paragraph markers to the ends of verses and 'strip' removes them entirely. |
| `--include-style-markers` | Place style markers in verses | Uses statistical alignment to do a best-guess placement of the style markers from the source USFM in the translated text. |
| `--include-embeds` | Transfer embeds | Places the embeds from the source USFM at the ends of the respective verses in the output. Embeds are defined as the sections of text that we do not want to translate but are still potentially useful to have in the output. Examples of this are footnotes, cross references, and remarks. |
| `--denormalize-quotation-marks` | Denormalizes quotation marks. | Transforms quotation marks to match the target project's quote convention. |
| `--source-quote-convention NAME` | Source project quote convention name. | The name of the quote convention used in the source project. If this parameter is not included or has the value of `detect`, the source project's quote convention will be automatically detected. The list of named quote conventions can be found [here](https://github.com/sillsdev/silnlp/wiki/Quote-Conventions) |
| `--target-quote-convention NAME` | Target project quote convention name. | The name of the quote convention used in the target project. If this parameter is not included or has the value of `detect`, the target project's quote convention will be automatically detected. The list of named quote conventions can be found [here](https://github.com/sillsdev/silnlp/wiki/Quote-Conventions) |
| `--clearml-queue QUEUE` | ClearML queue | Run remotely on ClearML queue.  Default: None - don't register with ClearML.  The queue 'local' will run it locally and register it with ClearML. |
| `--clearml-tag tag` | ClearML tag | Tag to add to the ClearML Task. Possible tags: 'research', 'dev', 'eitl', 'onboarding' |
| `--commit ID` | Commit ID | The silnlp git commit id with which to run a remote job. |
| `--debug` | Show debug information | Show information about the environment variables and arguments. |

# Working with LLM experiments

The tools above also run LLM experiments (`model_type: local_llm` or `remote_llm` in `config.yml`). A few things behave differently; see [LLM experiments](LLM-experiments) for details.

* **A `remote_llm` experiment needs an API key for the model's provider, set in an environment variable, before the _test_ or _translate_ step can send requests.** See [Setting up a remote LLM experiment](Remote-LLM-in-context-learning#setting-up).
* **Run `remote_llm` experiments locally, not on ClearML:** do not pass `--clearml-queue` to _experiment_, _test_ or _translate_.
* For a `remote_llm` experiment, the _train_ step does not train anything. It builds the retrieval index for the prompt examples. The _test_ and _translate_ steps send requests to the hosted model and log the number of requests, tokens and cost when they finish.
* For a `remote_llm` experiment, each reply is saved as it arrives, so rerunning after a failure resumes without paying again. `--force-infer` discards the saved replies and infers again. See [Remote LLM in-context learning](Remote-LLM-in-context-learning#resuming-a-run).
* `--save-confidences` for a `remote_llm` experiment needs `infer.infer_batch_size: 1` and a provider that returns token log probabilities. For a `local_llm` experiment it works with any decoding settings.

# Assessing Data Suitability for Training a Model

## analyze

Gets verse counts and computes alignment scores for pairs of biblical texts. Outputs the raw counts/scores and optionally summarizes the information in Excel files

Configuration information: The script functions the same way as an experiment in that it operates within an experiment folder and uses a reduced version of an experiment's config.yml file. It only expects the "data" section of the config file to exist*. Within the data section, it only looks at the "aligner" and "corpus_pairs" fields. Within each corpus pair, it uses the "src", "trg", "mapping", "corpus_books", and "score_threshold" fields. See [here](https://github.com/sillsdev/silnlp/wiki/Configure-a-model#parameter-definitions) for definitions and default values for each field.

\*It will also optionally look at the "model" field to check if the model was trained on any data with the same script as the given data.

`usage: python -m silnlp.common.analyze [-h] [--create-summaries] [--recalculate] `<br />
`               [--deutero] [--clearml-queue QUEUE] [--clearml-tag tag] experiment`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment folder | The name of the subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder containing the config.yml file and where outputs will be written to. |
| `--create-summaries` | Create summary Excel files | Creates two files, one more general file containing verse counts and high level alignment stats, and another with a more in-depth breakdown of the alignment scores. |
| `--recalculate` | Force recalculation of all verse counts and alignment scores | Verse counts are cached globally but alignments will always be created from scratch the first time a given experiment is run and will be stored in the experiment folder. |
| `--deutero` | Include books from the Deuterocanon | A warning message will be printed for each text that has books from the Deuterocanon when this option is not used. |
| `--clearml-queue QUEUE` | ClearML queue | Run remotely on ClearML queue.  Default: None - don't register with ClearML.  The queue 'local' will run it locally and register it with ClearML. `analyze` is a CPU-intensive script that will not benefit from (and in fact will probably be slowed down by) a GPU-only queue. |
| `--clearml-tag tag` | ClearML tag | Tag to add to the ClearML Task. Possible tags: 'research', 'dev', 'eitl', 'onboarding' |

# Analyzing experiment metadata

## alphabet_similarity

Calculates alphabet similarity between text corpora in a multilingual data set.

`usage: python -m silnlp.nmt.alphabet_similarity [-h] experiment`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiment subfolder where the configuration file will be generated.  The subfolder must be located in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |

## segment_length

Display a histogram of segment lengths in tokens.

`usage: python -m silnlp.nmt.segment_length [-h] experiment filename`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiment subfolder where the configuration file will be generated.  The subfolder must be located in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `filename` | Tokenized file in experiment folder | Tokenized file in experiment folder. |

## vocab_overlap

Calculate the vocab overlap between two experiments.

`usage: python -m silnlp.nmt.vocab_overlap [-h] exp1 exp2`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `exp1` | Experiment 1 name | The name of the first experiment to compare.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `exp2` | Experiment 2 name | The name of the second experiment to compare.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |

# Analyzing the results of an experiment

## check_train_val_test_split

After a model has been trained and used to generate predictions for the test set, the _check_train_val_test_split_ tool can be used to analyze the word distributions across the train, validate, and test sets for the source and target corpora.  By default, the tool will generate high-level statistics regarding the occurrence of "unknown" words (i.e., words that occur in the validation set or in the test set, but not in the training set).  The tool can also be used to generate detailed listings of these unknown words and their occurrence counts.  It is also possible to have the tool compare these unknown words to the valid words found in the training set to identify possible misspellings.  Output is saved in the _word_count.xlsx_ file in the specified experiment folder.

`usage: python -m silnlp.nmt.check_train_val_test_split [-h]`<br />
`                    [--details] [--similar-words]`<br />
`                    [--distance DIST] [--detok-val]`<br />
`                    experiment`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiments to check.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--details` | Show detailed word lists | Generate detailed lists of validation set and test set words that are not found in the training set.  Separate lists are generated for the source and target corpora.  Occurrence counts are provided for each identified word. |
| `--similar-words` | Find similar words | Compare each unknown words to the valid words found in the training set and identify possible misspellings in the validation and test set.  Levenshtein distance is used to identify the possible misspellings. |
| `--distance DIST` | Maximum Levenshtein distance for word similarity | By default, a Levenshtein distance of 1 is used to identify similar words in the training set.  This parameter can be used to specify a different distance. |
| `--detok-val` | Detokenize the target validation set | Detokenize the target validation set. |

## diff_predictions

The _diff_predictions_ tool can be used to compare the test set predictions to the reference sentences for an experiment.  The tool generates a spreadsheet (_diff_predictions.xlsx_) with multiple comparison tabs.  The comparison includes the test set source text, the target language reference text, the predictions, and the sentence-level BLEU scores for the predictions.  Optionally, the tool can mark-up each prediction to identify the differences between the reference text and the prediction.  The source text can also be marked up to highlight test set words that are not found in the training set.  Optionally, the training set source / target sentence pairs can be included in the output spreadsheet on a separate tab.

`usage: python -m silnlp.nmt.diff_predictions [-h] [--last]`<br />
`                    [--show-diffs] [--show-unknown] [--show-dict]`<br />
`                    [--include-train] [--include-dict] [--analyze-digits]`<br />
`                    [--preserve-case] [--tokenize TOK] [--confidence]`<br />
`                    [--chapter-score] [--scorers [scorer [scorer ...]]]`<br />
`                    exp1`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `exp1` | Experiment name | The name of the experiment to compare.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--last` | Use last result | Use last result instead of best one. |
| `--show-diffs` | Show differences (predictions vs reference) | Mark up the predictions to indicate where they differ from the reference text. |
| `--show-unknown` | Show unknown words in source verse | Mark up the test set source sentences to indicate words that do not occur in the training set. |
| `--show-dict` | Show dictionary words in source verse | Show dictionary words in source verse. |
| `--include-train` | Include the src/trg training corpora in the spreadsheet | Include the parallel source/target training sentence pairs in another tab in the spreadsheet. |
| `--include-dict` | Include the src/trg dictionary in the spreadsheet | Include the src/trg dictionary in the spreadsheet. |
| `--analyze-digits` | Perform digits analysis | Perform digits analysis. |
| `--preserve-case` | Score predictions with case preserved | Preserve case when calculating the sentence-level BLEU score for the source/target sentence pairs.  By default, the tool will lower case the source and target.  Note that this behavior is secondary to the source / target case settings specified in the _config.yml_ file; if those settings specified lower casing, then this argument has no effect. |
| `--tokenize TOKENIZE` | Sacrebleu tokenizer (none,13a,intl,zh,ja-mecab,char) | Specifies the Sacrebleu tokenizer that will be used to calculate the sentence-level BLEU score for each source/target sentence pair.  (Default: 13a) |
| `--confidence` | Show confidence scores | Show confidence scores. |
| `--chapter-score` | Show scores in chapters rather than in verses | Show scores in chapters rather than in verses. |
| `--scorers [scorer [scorer ...]]` | List of scorers | Specifies the list of scorers to be used on the predictions.  Options are 'bleu' (default), 'sentencebleu', 'chrf3', 'chrf3+', 'chrf3++', 'meteor', 'ter', 'wer', and 'spbleu'. |

## exp_summary

The _exp_summary_ tool can be used to extract the experiment chapter-level results for a single test book from _diff_predictions_ tool results into a single spreadsheet for further comparison and analysis. Potential experiments may include multiple experiment groups that are trained with partial chapters of one book and tested on the remaining. It can also be used to pull results from a single experiment where no chapter of the test book is included in the train set. This scenario is called the baseline. 

An experiment that can be extracted by this tool should have a path in the following format: 

`baseline/lang_pair/exp_group/diff_predictions.xlsx` or `baseline/lang_pair/diff_predictions.xlsx` for a single experiment.         
`exp/lang_pair/exp_groups/diff_predictions.xlsx` for multiple experiment groups.


The tool generates a spreadsheet in a new folder (_/a_result_folder/_) in the assigned experiment directory. The first column is for language pairs, and the experiment results will be pulled for different language pairs. The second column is for chapters in the test book. Starting from the third column, the results will be displayed from baseline (if assigned) to the last experiment group, along with the indicated metrics, a rank, and differences in the metrics between experiment groups for each chapter and language pair.

There should be a directory containing the experiment groups or one containing a single experiment. At least one of these two directories should be specified in `--exp` or `--baseline`, respectively.


`usage: python -m silnlp.nmt.exp_summary [-h] [--exp]`<br />
`                    --trained-books [trained_book [trained_book...]] --target-book`<br />
`                    [--metrics [metric [metric ...]]] [--key-word] [--baseline]`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `--exp` | Name of the experiment with experiment groups | The name of the experiment that contains experiment groups in it to be extracted.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--trained-books [trained_book [trained_book ...]]` | List of books in the train set | Books that are used to train the model in the experiment. |
| `--target-book` | Any one book in the test set | Book that is used to test the model in the experiment. |
| `--metrics [metric [metric ...]]` | List of metrics | Specifies the metrics that will be analyzed with.  Options are 'bleu', 'sentencebleu', 'chrf3' (default), 'chrf3+', 'chrf3++', 'meteor', 'ter', 'wer', 'spbleu', and 'confidence' (default). |
| `--key-word` | Key word in the name of the experiment groups | Use the key word to specify which experiment group should be included. |
| `--baseline` | Name of a single experiment | The name of a single experiment to be extracted.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |

# Translation Post-processing

## postprocess

Apply some set of post-processing options to a translation of a USFM file. While post-processing is automatically applied at the end of the translate step based on the experiment's `translate_config.yml`, this script can be used to apply those steps after-the-fact, if for example the post-processing steps are defined after the intial translation run. See [here](https://github.com/sillsdev/silnlp/wiki/Configure-a-model#how-to-configure-translation-requests-for-a-model) for more details on the translate config.

`usage: python -m silnlp.nmt.postprocess [-h] `<br />
`               [experiment] [--clearml-queue QUEUE] [--clearml-tag tag] `<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment EXPERIMENT` | Experiment name | The name of the experiment to post-process. |
| `--clearml-queue QUEUE` | ClearML queue | Run remotely on ClearML queue. Default: None - don't register with ClearML.  The queue 'local' will run it locally and register it with ClearML. |
| `--clearml-tag tag` | ClearML tag | Tag to add to the ClearML Task. Possible tags: 'research', 'dev', 'eitl', 'onboarding' |


## postprocess_draft

Apply some set of post-processing options to a translation of a USFM file. The main purpose of this script is to apply a single set of post-processing options to a single translation, but if used with the `--experiment` option and no post-processing options, all post-processing requests from the experiment's `translate_config.yml` will be applied to each draft generated by the experiment (equivalent to `silnlp.nmt.postprocess`, described above).

`usage: python -m silnlp.common.postprocess_draft [-h] `<br />
`               [--experiment EXPERIMENT] [--source SOURCE] [--draft DRAFT] `<br />
`               [--output-folder OUTPUT_FOLDER] [--book BOOK] `<br />
`               [--paragraph-behavior BEHAVIOR] [--include-style-markers] [--include-embeds] `<br />
`               [--denormalize-quotation-marks] [--source-quote-convention NAME] [--target-quote-convention NAME]`<br />
`               [--source-project PROJ] [--clearml-queue QUEUE] [--clearml-tag tag] `<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `--experiment EXPERIMENT` | Experiment name | Will use the experiment's translate config to find source and draft files. |
| `--source SOURCE` | Source USFM file | If in a Paratext project, the project settings will be used when reading the files. This option will be ignored if '--experiment' is used. |
| `--draft DRAFT` | Translated USFM file | Path of the draft USFM file that post-processing will be applied to. Must have the exact same USFM structure as '--source', which it will if it is a draft from that source. This option will be ignored if '--experiment' is used. |
| `--output-folder OUTPUT_FOLDER` | Location of output | Defaults to the folder of the original draft. |
| `--book BOOK` | Book ID | 3-letter book id of the book being evaluated, e.g. MAT. Only necessary if '--source' is used and is not a file in a Paratext project directory. |
| `--paragraph-behavior BEHAVIOR` | Behavior of mid-verse paragraph markers | Possible values are \['end'\], 'place', and 'strip'. If 'place', uses statistical alignment to do a best-guess placement of the paragraph markers from the source USFM in the translated text. 'end' moves paragraph markers to the ends of verses and 'strip' removes them entirely. |
| `--include-style-markers` | Place style markers in verses | Uses statistical alignment to do a best-guess placement of the style markers from the source USFM in the translated text. |
| `--include-embeds` | Transfer embeds | Places the embeds from the source USFM at the ends of the respective verses in the tranlsated text. Embeds are defined as the sections of text that we do not want to translate but are still potentially useful to have in the output. Examples of this are footnotes, cross references, and remarks. |
| `--denormalize-quotation-marks` | Denormalizes quotation marks. | Transforms quotation marks to match the target project's quote convention. |
| `--source-quote-convention NAME` | Source project quote convention name. | The name of the quote convention used in the source project. If this parameter is not included or has the value of `detect`, the source project's quote convention will be automatically detected. |
| `--target-quote-convention NAME` | Target project quote convention name. | The name of the quote convention used in the target project. If this parameter is not included or has the value of `detect`, the target project's quote convention will be automatically detected. |
| `--source-project PROJ` | Training source project. | The name of the source project used in training. When the source quote convention is set to 'detect' or not specified, this project will be used to detect the source quote convention. |
| `--clearml-queue QUEUE` | ClearML queue | Run remotely on ClearML queue. If using this option, '--experiment' must also be used. Default: None - don't register with ClearML.  The queue 'local' will run it locally and register it with ClearML. `postprocess_draft` is a CPU-intensive script that will not benefit from (and in fact will probably be slowed down by) a GPU-only queue. |
| `--clearml-tag tag` | ClearML tag | Tag to add to the ClearML Task. Possible tags: 'research', 'dev', 'eitl', 'onboarding' |

# Quality Estimation
Estimate draft “usability”. As a prerequisite for running this script, one must first run the test step (either through test.py or experiment.py) with chrF3 and confidence as scorers, which will generate a linear mapping from confidence → chrF3 that is saved to a linregress.*.json file. Then the quality estimation script can be run, which uses the linear regression to convert from confidence to projected chrF3, and then converts projected chrF3 to a probability of being usable. Chapter and book level usability are calculated as an average of the verse usability, while chapter and book projected chrf3 are projected directly from chapter and book confidence scores.

This script supports both:
* USFM files (verse/chapter/book aggregation)
* TXT files (sequence/file aggregation)
It writes several usability_*.tsv reports into the same folder as the confidence files.

Key Inputs:
* linregress_file: must point to a linregress.*.json produced during testing
* confidence files

Confidence files can be supplied in one of three modes:
* Explicit paths via the confidence_files positional argument
* Book selection via --books (optionally with --draft-index)
* Auto-detect: if neither confidence_files nor --books is provided, the script will run quality estimation for any confidence file in --confidence-dir

Optional parameters file:
If usability_parameters.tsv is present in the confidence file directory, it overrides default parameters used for chrf3 → usability calculation. The file is created from a usability survey. It should contain two rows and four columns. The first row starts with "usable", followed by three parameters for all verses found to be usable in the survey: total count, chrf3 mean, chrf3 variance. The second row is identical except it starts with "unusable" and the parameters reflect the unusable results.

`usage: python -m silnlp.nmt.quality_estimation [-h] linregress_file [confidence_files ...] `<br />
`               [--confidence-dir CONFIDENCE_DIR][--books BOOK_IDS][--draft-index DRAFT_INDEX] `<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `linregress_file` | Linear regression json file | Path relative to MT/experiments to a linregress file containing the confidence-to-chrF3 line of best fit produced by the test step, e.g., project_folder/exp_folder/{LINREGRESS_PREFIX}.5000.json (or {LINREGRESS_PREFIX}.eng.fra.5000.json for an experiment with multiple language pairs). If a directory is provided instead, the first {LINREGRESS_PREFIX}.*.json match is used. |
| `confidence_files` | Confidence file paths | Zero or more confidence file paths (.confidences.tsv suffix, e.g., `project_folder/exp_folder/infer/5000/source/631JN.SFM.confidences.tsv'). Paths are relative to MT/experiments by default or to MT/experiments/--confidence-dir if --confidence-dir is specified. Ignored when --books is used. If zero paths are provided and --books is not specified, confidence files are auto detected in the --confidence-dir. |
| `--confidence-dir CONFIDENCE_DIR` | Directory containing confidence files | Directory relative to MT/experiments containing confidence files. Required when using --books or when auto-detecting confidence files. |
| `--books BOOK_IDS` | book ids | Provide book ids (e.g. 1JN LUK) to select confidence files rather than providing file paths with the confidence_files positional argument. |
| `--draft-index DRAFT_INDEX` | draft index | If using --books with multiple drafts, optionally specify the draft index. |
