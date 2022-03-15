The settings used to set the parameters of a model are stored in the experiment folder in a file named 'config.yml'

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

The effective config file is created as soon as the training begins. A good way to learn about all the default parameters is to compare a simple config file like this one to the effective config that it creates. Although there may be more than 100 parameters in the effective config file they all have default values. Typically we've found very few areas where we can get better results by changing a default value. They have been the subject of many experiments and are chosen by the OpenNMT project according to the results of the latest research. 

Information about the [Vocabulary size too high](https://github.com/sillsdev/silnlp/wiki/Vocabulary-size-too-high) error. 