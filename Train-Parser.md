# Preparation
This page describes how to train the AM parser and assumes that we have the necessary corpora in place.
For this, see 
* [Converting formalisms to AM-CoNLL](https://github.com/coli-saar/am-parser/wiki/Converting-individual-formalisms-to-AM-CoNLL)
* (This will become obsolete) [Preparing dev and test data](https://github.com/coli-saar/am-parser/wiki/Preparing-dev-and-test-data)

In order to make sure that the parser finds all your files, check the contents of `configs/data_paths.libsonnet` and `configs/test_evaluators.libsonnet` and `validation_evaluators.libsonnet`.

Further, you need a copy of am-tools.jar in the main directory. You can download it [here](http://www.coli.uni-saarland.de/projects/amparser/am-tools.jar).

# Actual Training

Pick your graphbank and config file (e.g. `jsonnets/single/bert/PSD.jsonnet`) make sure that it does what you want (for instance, evaluate on test set after training, yes or no?)

```
python -u train.py jsonnets/single/bert/PSD.jsonnet -s <where to save the model>  -f --file-friendly-logging  -o ' {"trainer" : {"cuda_device" :  <your cuda device>  } }' &> <where to log output>
```
If you want to use comet, also add these options (before the `&>`):

```
--comet <'your API key here'> --project <name of project in comet>
```