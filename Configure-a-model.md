# How to configure the training of a model

The parameters for training a model are stored in the experiment folder in a file named 'config.yml'.

## Sections of a config file.
These are the sections of a config file.
```
data:
eval:
infer:
model:
params:
score:
train:
```

It is not necessary to specify options for all of these sections for every training. Only those with parameters which differ from the default values need to be specified.

A minimal config.yml file looks like this:

```
data:
  corpus_pairs:
  - type: train,val,test
    src: src-text
    trg: trg-text
  share_vocab: false
  src_vocab_size: 24000
  trg_vocab_size: 32000
```
How to read this very minimal config file:
Train a model to translate between src and trg languages. Split the texts into three parts one for training, one for validation and one for test. Use the default sizes for the validation and test sets and all the remaining data for the training. Create a separate vocab file for the source and target languages. Instruct sentencepiece to create a source vocab of 24000 tokens and to create a target vocab of 32000 tokens.
Use the defaults for all the other settings including the default model architecture and default early stopping conditions.

More information about how to configure training can be found in the [OpenNMT-tf documentation](https://opennmt.net/OpenNMT-tf/configuration.html)
Another way to learn how to configure training is by examining an effective config file. 

## Selection of books or selections for training on Scripture data.
The parallel text available for low resource languages are translations of Scripture that are aligned by verse reference. 

When the aligned Scripture files are used as a corpus pair it is possible to select parts of the data for training and testing without having to split the text files prior to training.
We have added a `corpus_books` config option for this function. There is also a similar option to specify which books to include in the test set `test_books`.

For example, to use only the New Testament part from an aligned Bible pair these config file settings would be used.

```
  corpus_pairs:
  - type: train,test,val
    corpus_books: NT 
    src: src-bible
    trg: trg-bible
    val_size: 250
    test_size: 250
```

Here is an example for specifying the corpus pairs when using the New Testament plus Genesis and Psalms for both the training and validation sets. The test set is chosen only with data from the book of Exodus.

```
  corpus_pairs:
  - type: train,val,test
    corpus_books: NT,GEN,PSA
    src: src-bible
    trg: trg-bible
    val_size: 250
    test_books: EXO
    test_size: 250
  seed: 111
```

The seed parameter is used as a seed for a random number generator. The benefit of setting this explicitly is that the same random selection of Validation and Test set verses are chosen from the available data. Setting the seed means that other training runs using the makes it possible to compare the effect of changing other parameters against an identical test set. If this is not set explicitly then the training, validation and test sets contents' will vary between one training run and the next.

## What happens now.
The configuration file will be read by the preprocessing and the training part of the silnlp pipeline. During preprocessing the source and target files will be read, or an error presented if any of them can't be found. The `SIL_NLP_DATA_PATH` environment variable must be set to point to the root folder, and the source and target files must be in one of these two subfolders:
```
$SIL_NLP_DATA_PATH/MT/corpora
$SIL_NLP_DATA_PATH/MT/scripture
```
See this page for details about the required [folder structure](https://github.com/sillsdev/silnlp/wiki/NMT:-Folder-structure,-file-naming-conventions).

## The Effective Config file.
The effective config file is created as soon as the training begins. A good way to learn about all the default parameters is to compare a simple config file like this one to the effective config that it creates. Although there may be more than 100 parameters in the effective config file they all have default values. Typically we've found very few areas where we can get better results by changing a default value. They have been the subject of many experiments and are chosen by the OpenNMT project according to the results of the latest research. 

Information about the [Vocabulary size too high](https://github.com/sillsdev/silnlp/wiki/Vocabulary-size-too-high) error. 