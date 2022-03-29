## Preprocessing.
The configuration file will be read by the preprocessing and the training part of the silnlp pipeline. During preprocessing the source and target files will be read, or an error presented if any of them can't be found. The `SIL_NLP_DATA_PATH` environment variable must be set to point to the root folder, and the source and target files must be in one of these two subfolders:
```
$SIL_NLP_DATA_PATH/MT/corpora
$SIL_NLP_DATA_PATH/MT/scripture
```
See this page for details about the required [folder structure](https://github.com/sillsdev/silnlp/wiki/NMT:-Folder-structure,-file-naming-conventions).
Once the files have been read SentencePiece will be run to tokenize the source and target data. If it is unable to create a vocabulary for either of those of the size specified it will raise a [Vocabulary size too high](https://github.com/sillsdev/silnlp/wiki/Vocabulary-size-too-high) error.
Once SentencePiece has created the vocabularies (i.e. list of tokens) to be used they will be saved in files with these names:
```
src-onmt.vocab
src-sp.model
src-sp.vocab
trg-onmt.vocab
trg-sp.model
trg-sp.vocab
```
Then files required for training and validation will be tokenized using those SentencePiece models and the files written to the experiment folder. These are named:
```
train.src.txt
train.trg.txt
val.src.txt
val.trg.txt
```
For the test set different files are written because the detokenized version of the target file is required for calculating scores.
```
test.src.txt
test.trg.detok.txt
```
It is the seed that is used to allocate the specified number of verses or lines to each of the Validation and Test set files. The remainder will be placed in the Training set. For Scripture files the verse references used for each set are stored in these files:
```
train.vref.txt
val.vref.txt
test.vref.txt
```
This facilitates the testing of the same selection of verses in different experiments producing test results that are not affected by the random selection of test verses. In that way we can be sure that differences in test results not due to the differences in the choice of verses for the test set.
