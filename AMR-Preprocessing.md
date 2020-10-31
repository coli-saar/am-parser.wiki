## Setup
Assuming you have cloned the repository, you can preprocess an AMR corpus by executing:

```
time bash scripts/preprocess-no-baseline.sh -m <dir name>
```

The corpus has to be in the following format:
`<dir name>/corpus/training/`, `<dir name>/corpus/dev/`, `<dir name>/corpus/test/`.
There can be multiple files per directory and their names have no impact on the process. The script will create a directory `<dir_name>/data/`.

After executing the script you can find all the files parser needs to be trained in `<dir_name>/data/output/`. You should move the contents of this directory to an appropriate place like `data/AMR/2017` in the cloned repository. (Also, you might want to have a look at `configs/data_paths.jsonnet` to see what default locations the parser works with.)

__If you decompose a serious AMR corpus, make sure to give it enough resources and time!__
In particular, have a look at the variables `threads=` and `memLimit=` in `scripts/preprocess-no-baseline.sh`. We used about 50 threads and a memory limit of 600G, then decomposition of the AMR 2017 corpus took about 24 hours.

Continue with [training](https://github.com/coli-saar/am-parser/wiki/Train-Parser).

#### Example
You can test the script using the example `amr` corpus in `example/decomposition/amr/`:
```
time bash scripts/preprocess-no-baseline.sh -m example/decomposition/amr/
```
This may take a minute and will produce the following files in particular:
```
example/decomposition/amr/data/output/
├── dev
│   ├── dev.amconll
│   └── goldAMR.txt
├── gold-dev
│   └── gold-dev.amconll
├── lookup
│   ├── nameLookup.txt
│   ├── nameTypeLookup.txt
│   ├── wikiLookup.txt
│   └── words2labelsLookup.txt
├── test
│   ├── goldAMR.txt
│   └── test.amconll
└── train
    └── train.amconll
```

## Using MRP companion data

The [MRP 2019 shared task](http://mrp.nlpl.eu/) bundles each corpus (including AMR) with companion data, which contains the tokenized, POS tagged, and lemmatized strings. You can use the companion data in preprocessing as follows:

* make the companion data available in a directory called "companion" which is a sister of "corpus";
* use the script `mrp-preprocess.sh` instead of `preprocess-no-baseline.sh`.

That is, the directory structure should be as follows:

```
.
├── mini
│   └── corpus
│   └── companion
│       └── training.conllu
│       └── dev.conllu
│       └── test.conllu
```

