# Setting up and running an experiment

The tools described in this section are the tools that are most commonly used in setting up and running an experiment.

## config

The _config_ tool can be used to set up a simple configuration file (_config.yml_) for an experiment.  The configuration settings are specified on the command line, and the tool generates a valid _config.yml_ file with those settings in the specified experiment subfolder (`SIL_NLP_DATA_PATH > MT > experiments > <experiment>`)

`usage: config.py [-h] [--src-langs [lang [lang ...]]]`<br />
`                 [--trg-langs [lang [lang ...]]] [--vocab-size VOCAB_SIZE]`<br />
`                  [--src-vocab-size SRC_VOCAB_SIZE]`<br />
`                  [--trg-vocab-size TRG_VOCAB_SIZE] [--parent PARENT]`<br />
`                  [--mirror] [--force] [--seed SEED] [--model MODEL]`<br />
`                  experiment`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiment subfolder where the configuration file will be generated.  The subfolder must be located in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--src-langs [lang [lang ...]]` | Source language files | The name of one (or more) files in the source language(s).  Each file must be located in the `SIL_NLP_DATA_PATH > MT > corpora` folder or the `SIL_NLP_DATA_PATH > MT > scripture` folder.  Only the base of the file name is specified; e.g., to use the file `abp-ABP.txt', specify `abp-ABP`. |
| `--trg-langs [lang [lang ...]]` | Target language files | The name of one (or more) files in the target language(s).  Each file must be located in the `SIL_NLP_DATA_PATH > MT > corpora` folder or the `SIL_NLP_DATA_PATH > MT > scripture` folder.  Only the base of the file name is specified; e.g., to use the file `en-ABPBTE.txt', specify `en-ABPBTE`. |
| `--vocab-size VOCAB_SIZE` | Shared vocabulary size | Specifies the size (e.g, '32000') of the shared SentencePiece vocabulary that will be constructed from the text in the source and target files. |
| `--src-vocab-size SRC_VOCAB_SIZE` | Source vocabulary size | Specifies the size (e.g., '32000') of a SentencePiece vocabulary that will be constructed from the text in the source files (only).  This option should be used in combination with the `--trg-vocab-size` argument. |
| `--trg-vocab-size SRC_VOCAB_SIZE` | Target vocabulary size | Specifies the size (e.g., '32000') of a SentencePiece vocabulary that will be constructed from the text in the target files (only).  This option should be used in combination with the `--src-vocab-size` argument. |
| `--parent PARENT` | Parent experiment name | The name of an experiment subfolder with a trained parent model.  The subfolder must be located in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--mirror` | Mirror train and validation data sets (default: False) | Specifies that the training and validation data sets constructed from the source and target files should be mirrored.  With mirroring, each source/target sentence pair is added to the training (or validation) data set as both a source/target pair **and** as a target/source pair.  Without mirroring, each sentence pair is only added as a source/target pair.
| `--force` | Overwrite existing config file | If a configuration file already exists in the specified experiment subfolder, the tool will report an error.  If this argument is provided, the tool will overwrite the existing configuration file. |
| `--seed SEED` | Randomization seed |  Specifies the randomization seed that will be used during preprocessing and training.
| `--model MODEL` | Neural network model | Specifies the neural network model that will be trained.  Options: TransformerBase (default), TransformerBig, SILTransformerBaseNoResidual, or SILTransformerBaseAlignmentEnhanced).

## preprocess

The _preprocess_ tool prepares the various data files needed to train a model.  Preprocessing steps include:
* creating SentencePiece vocabulary models from the experiment's source and target files;
* splitting the source and target files into the training, validation, and test data sets;
* writing the train/validate/test data sets to files in the _<experiment>_ subfolder;
* adapting the parent model (if one is specified) to be used by this experiment.

`usage: preprocess.py [-h] [--stats] experiment`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiment subfolder where the configuration file will be generated.  The subfolder must be located in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--stats` | Output corpus statistics | Using a statistical model, calculate an alignment score for the source and target texts.  Use of this option requires the _SIL.Machine_ library to be available. |

## train

The _train_ tool trains a neural model for one or more specified experiments.  The experiment's configuration file (_config.yml_) and the data files created by the _preprocess_ tool are used to control the training process.

`usage: train.py [-h] [--mixed-precision] [--memory-growth]`<br />
`                [--num-devices NUM_DEVICES] [--eager-execution]`<br />
`                experiments [experiments ...]`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiments` | Experiment names | The names of the experiments to train.  Each experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--mixed-precision` | Enable mixed precision | |
| `--memory-growth` | Enable memory growth | |
| `--num-devices NUM_DEVICES` | Number of devices to train on | |
| `--eager-execution` | Enable Tensorflow eager execution | |

## test

The _test_ tool trains a neural model for one or more specified experiments.  The experiment's configuration file (_config.yml_) and the data files created by the _preprocess_ tool are used to control the training process.

`usage: test.py [-h] [--memory-growth] [--checkpoint CHECKPOINT] [--last]`<br />
`               [--best] [--avg] [--ref-projects [project [project ...]]]`<br />
`               [--force-infer] [--scorers [scorer [scorer ...]]]`<br />
`               [--books [book [book ...]]] [--by-book]`<br />
`               experiment`<br />

Arguments:

| Argument | Purpose | Description |
| --- | --- | --- |
| `experiment` | Experiment name | The name of the experiments to test.  The experiment name must correspond to a subfolder in the `SIL_NLP_DATA_PATH > MT > experiments` folder. |
| `--memory growth` | Enable memory growth | |
| `--checkpoint CHECKPOINT` | Test specified checkpoint | Use the specified checkpoint (e.g., '--checkpoint 6000') to generate target language predictions from the test set.  The specified checkpoint must be available in the `run` subfolder of the specified experiment. |
| `--last` | Test the last checkpoint | Use the last training checkpoint to generate target language predictions. |
| `--best` | Test the best checkpoint | Use the best training checkpoint to generate target language predictions.  The best checkpoint must be available in the `run > export` subfolder of the specified experiment. |
| `--avg` | Test the averaged checkpoint | Use the averaged training checkpoint to generate target language predictions.  The averaged checkpoint must be available in the 'run > avg' subfolder of the specified experiment. An averaged checkpoint can be automatically generated during training using the `train: average_last_checkpoints: _<n>_` option, or it can be manually generated after training by using the _average_checkpoints_ tool. |
| `--ref-projects [project [project ...]]` | Reference projects | The generated target language predictions are typically scored using the target language test set as the reference.  If multiple reference projects were configured, this option can be used to specify which of these reference projects should be considered when scoring the predictions. |
| `--force-infer` | Force inferencing | If the _test_ tool has already been used to generate and score predictions for an experiment's checkpoint, it will only score the predictions when it is run again on that same checkpoint.  This option can be used to force the tool to re-generate the target language predictions. |
| `--scorers [scorer [scorer ...]]` | List of scorers | Specifies the list of scorers to be used on the predictions.  Options are 'bleu' (default), 'chrf3', 'meteor', 'ter', and 'wer'. |
| `--books [book [book ...]]` | Books to score | Specifies one or more books to be scored.  When this option is used, the _test_ tool will generate predictions for the entire target language test set, but provide a score only for the specified book(s).  Book must be specified using the 3 character abbreviations from the [USFM 3.0 standard](https://ubsicap.github.io/usfm/identification/books.html) (e.g., "GEN" for Genesis) |
| `--by-book` | Score individual books | In addition to providing an overall score for all the books in the test set, provide individual scores for each book in the test set.  If this option is used in combination with the `--books` option, individual scores are provided for each of the specified books. |

## translate

# Analyzing the results of an experiment

## analyze

## check_train_val_test_split

## diff_predictions

# Miscellaneous commands

## average_checkpoints

## export_embeddings