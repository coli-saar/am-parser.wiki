# Data preparation
This page describes how to train the AM parser and assumes that we have the necessary corpora in place.
For this, see 
* [Converting formalisms ot AM-CoNLL](https://github.com/coli-saar/am-parser/wiki/Converting-individual-formalisms-to-AM-CoNLL)
* [Preparing dev and test data](https://github.com/coli-saar/am-parser/wiki/Preparing-dev-and-test-data)

In order to make sure that they are, check the `configs/data_paths.libsonnet` and `configs/test_evaluators.libsonnet` and `validation_evaluators.libsonnet` or you can check if your `data/` directory looks somewhat like this (you might have fewer corpora there, that's OK if you don't want to train on them):

```
.
├── AMR
│   ├── 2015
│   │   ├── dev
│   │   │   └── dev.amconll
│   │   ├── gold-dev
│   │   │   └── gold-dev.amconll
│   │   ├── test
│   │   │   └── test.amconll
│   │   └── train
│   │       └── train.amconll
│   └── 2017
│       ├── dev
│       │   └── dev.amconll
│       ├── gold-dev
│       │   └── gold-dev.amconll
│       ├── test
│       │   └── test.amconll
│       └── train
│           └── train.amconll
├── EDS
│   ├── dev
│   │   ├── dev.amconll
│   │   ├── dev-gold.amr.txt
│   │   └── dev-gold.edm
│   ├── gold-dev
│   │   └── gold-dev.amconll
│   ├── test
│   │   ├── test.amconll
│   │   ├── test-gold.amr.txt
│   │   └── test-gold.edm
│   └── train
│       ├── train.amconll
│       ├── train-gold.amr.txt
│       └── train-gold.edm
├── MRP
│   ├── DM
│   │   ├── dev
│   │   │   ├── dev.amconll
│   │   │   └── dev.mrp
│   │   ├── gold-dev
│   │   │   └── gold-dev.amconll
│   │   └── train
│   │       ├── log.txt
│   │       └── train.amconll
│   └── PSD
│       ├── dev
│       │   ├── dev.amconll
│       │   └── dev.mrp
│       ├── gold-dev
│       │   ├── dev_log.txt
│       │   └── gold-dev.amconll
│       └── train
│           ├── log.txt
│           └── train.amconll
├── SemEval
│   └── 2015
│       ├── DM
│       │   ├── dev
│       │   │   ├── dev.amconll
│       │   │   └── dev.sdp
│       │   ├── gold-dev
│       │   │   └── gold-dev.amconll
│       │   ├── test.id
│       │   │   ├── en.id.dm.sdp
│       │   │   └── test.id.amconll
│       │   ├── test.ood
│       │   │   ├── en.ood.dm.sdp
│       │   │   └── test.ood.amconll
│       │   └── train
│       │       └── train.amconll
│       ├── PAS
│       │   ├── dev
│       │   │   ├── dev.amconll
│       │   │   └── dev.sdp
│       │   ├── gold-dev
│       │   │   └── gold-dev.amconll
│       │   ├── test.id
│       │   │   ├── en.id.pas.sdp
│       │   │   └── test.id.amconll
│       │   ├── test.ood
│       │   │   ├── en.ood.pas.sdp
│       │   │   └── test.ood.amconll
│       │   └── train
│       │       └── train.amconll
│       └── PSD
│           ├── dev
│           │   ├── dev.amconll
│           │   └── dev.sdp
│           ├── gold-dev
│           │   └── gold-dev.amconll
│           ├── test.id
│           │   ├── en.id.psd.sdp
│           │   └── test.id.amconll
│           ├── test.ood
│           │   ├── en.ood.psd.sdp
│           │   └── test.ood.amconll
│           └── train
│               └── train.amconll
└── UD
    └── corenlp
        ├── EWT
        │   ├── dev
        │   │   └── dev.amconll
        │   ├── test
        │   │   └── test.amconll
        │   └── train
        │       └── train.amconll
        ├── GUM
        │   ├── dev
        │   │   └── dev.amconll
        │   ├── test
        │   │   └── test.amconll
        │   └── train
        │       └── train.amconll
        ├── LinES
        │   ├── dev
        │   │   └── dev.amconll
        │   ├── test
        │   │   └── test.amconll
        │   └── train
        │       └── train.amconll
        └── ParTUT
            ├── dev
            │   └── dev.amconll
            ├── test
            │   └── test.amconll
            └── train
                └── train.amconll

```

# Actual Training

Pick your graphbank and config file (e.g. `jsonnets/single/bert/PSD.jsonnet`) make sure that it does what you want (for instance, evaluate on test set after training, yes or no?)

```
python -u train.py jsonnets/single/bert/PSD.jsonnet -s <where to save the model>  -f --file-friendly-logging  -o ' {"trainer" : {"cuda_device" :  <your cuda device>  } }' &> <where to log output>
```
If you want to use comet, also add these options (before the `&>`):

```
--comet <'your API key here'> --project <name of project in comet>
```