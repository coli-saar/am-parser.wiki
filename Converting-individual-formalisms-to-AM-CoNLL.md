The am-parser is trained to predict AM dependency trees for sentences. This means that the original training data for a graphbank needs to be converted into a corpus of AM dependency trees (see [AM CoNLL file format](https://github.com/coli-saar/am-parser/wiki/AM-CoNLL-file-format)). This document describes how to do the conversion for each formalism.

We assume that you have already compiled am-tools (see the [am-tools README](https://github.com/coli-saar/am-tools) for details).

The examples on this page use small example corpora, located in `example/decomposition`. They can be used to test the pipeline.

**Internal note:** If you are working on the Saarland servers you can also skip preprocessing and get the preprocessed train and dev sets from [these locations](https://github.com/coli-saar/am-parser/wiki/Setup-and-file-locations-on-the-Saarland-servers#preprocessed-corpora).

## Native file formats

**Internal note:** For information on where to find the corpora on the Saarland servers, look [here](https://github.com/coli-saar/am-parser/wiki/Setup-and-file-locations-on-the-Saarland-servers#raw-corpora).

### DM/PAS/PSD
* Obtain the data from the 2015 shared task (DM can be downloaded directly from [here](https://lindat.mff.cuni.cz/repository/xmlui/handle/11234/1-1956)).
* Create a folder `dm`, `psd` or `pas` with the following contents (replace `dm` with `psd` or `pas`, accordingly):
```
.
├── en.dm.sdp
└── test
    ├── en.id.dm.sdp
    ├── en.id.dm.tt
    ├── en.ood.dm.sdp
    └── en.ood.dm.tt
```
* Split `en.dm.sdp` into training (`train.dm.sdp`) and dev set (`dev.dm.sdp`) using the [Splitter](https://github.com/semantic-dependency-parsing/toolkit/blob/master/src/main/java/se/liu/ida/nlp/sdp/toolkit/tools/Splitter.java) from the [semantic-dependency-parsing toolkit](https://github.com/semantic-dependency-parsing/toolkit).
* Call 
```bash scripts/preprocess_dm.sh -d <dir> -m <ram> -o <output_directory>```
 where `<dir>` points to the folder you created. If no `<output_directory>` is given, the script will create a directory `output` in `<dir>`.
Make sure to set the `-m` variable right to make use of as much RAM as you can afford (`700G` should do). If `-m` is not given it's default value is 3G.
* Move the contents of the `<output_directory>` to e.g. `data/SemEval/2015/DM/`. This is the data, the AM parser needs.
* Continue with [training](https://github.com/coli-saar/am-parser/wiki/Training-the-Parser).

#### Example
In `example/decomposition` you can find several example corpora. For instance, you can decompose the DM example corpus as follows:
```
bash scripts/preprocess_dm.sh -d example/decomposition/dm/
```
This will create an `output` directory in `example/decomposition/dm/` with the following contents:
```
example/decomposition/dm/output/
├── dev
│   ├── dev.amconll
│   └── dev.sdp
├── gold-dev
│   └── gold-dev.amconll
├── preprocessLog.txt
├── test.id
│   ├── en.id.dm.sdp
│   └── test.id.amconll
├── test.ood
│   ├── en.ood.dm.sdp
│   └── test.ood.amconll
└── train
    ├── train.amconll
    └── train-supertags.txt
```

### EDS
* Download corpus from [here](https://lindat.mff.cuni.cz/repository/xmlui/handle/11234/1-1956). 
* We only need `train.amr.gz` and `test.amr.gz` from the `eds` directory. Unpack them. 
* Run `data-preparation/EDS_split_train_dev.py` to split the provided data into training and dev in the usual PTB splitting style.
* Convert the EDS training corpus to AM-CoNLL as follows:

```
mkdir eds
java -cp build/libs/am-tools.jar de.saar.coli.amrtagging.formalisms.eds.tools.CreateCorpus -c <eds_train.amr.txt> -o ./eds/
```

`<eds_train.amr.txt>` is the EDS training corpus in AMR format. The converter will write the AM-CoNLL corpus into `eds/bla.amconll`; you can change the `bla` into something else with the `-p` option. The converter will print error messages to the console for graphs which can't be decomposed.
* Move `bla.amconll` to the right directory.
* Continue with [training](https://github.com/coli-saar/am-parser/wiki/Training-the-Parser).

### AMR
* Obtain the corpus. For this pipeline, it has to be in the following format:
`<dir name>/corpus/training/`, `<dir name>/corpus/dev/`, `<dir name>/corpus/test/`.
There can be multiple files per directory and their names have no impact on the process. The script will create a directory `<dir_name>/data/`.

* Preprocess an AMR corpus by executing:

```
time bash scripts/preprocess_amr.sh -d <dir name> -m <ram> -t <threads> -o <output_directory>
```
If no output directory is given, you can find all the files parser needs to be trained in `<dir_name>/data/output/`.

__If you decompose a serious AMR corpus, make sure to give it enough resources and time!__
These can be set through the `-m` and `-t` options. We used about 50 threads and a memory limit of 600G, then decomposition of the AMR 2017 corpus took about 24 hours. Default values for `-m` and `-t` are 6G and 1.
 
* Move the contents of the output directory to an appropriate place like `data/AMR/2017` in the cloned repository.
* Continue with [training](https://github.com/coli-saar/am-parser/wiki/Train-Parser).

#### AMR test set

In case you only want to preprocess the AMR test set, you can use the script `scripts/preprocess_AMR_test.sh`. You can follow the same steps as above, but call
```
time bash scripts/preprocess_AMR_test.sh -d <dir name> -m <ram> -t <threads> -o <output_directory>
```
instead.

#### Example
You can test the script using the example `amr` corpus in `example/decomposition/amr/`:
```
time bash scripts/preprocess_amr.sh -d example/decomposition/amr/
```
This may take a minute and will produce the following files in particular:
```
example/decomposition/amr/data/output/
├── dev
│   ├── dev.amconll
│   └── goldAMR.txt
├── gold-dev
│   └── gold-dev.amconll
├── lookup
│   ├── nameLookup.txt
│   ├── nameTypeLookup.txt
│   ├── wikiLookup.txt
│   └── words2labelsLookup.txt
├── test
│   ├── goldAMR.txt
│   └── test.amconll
└── train
    └── train.amconll
```

## Debugging

The `CreateCorpus` scripts (except for AMR) have a `--debug` option. If activated, when a CreateCorpus program can't decompose a graph, it will print information about the alignments of that sentence. Further, it will print that graph out in [graphviz](https://www.graphviz.org/) format. You can copy & paste the graph description in a new file (e.g. `x.dot`) and then create a PDF as follows:

```
dot -Tpdf x.dot -o x.pdf
```

## MRP
### DM and PSD
First, you might need to bundle the companion data:
```
cd companion/dm
cat *.conllu > ../wsj.conllu
```
Then we need to split into training and development set:
```
java -cp build/libs/am-tools.jar de.saar.coli.amrtagging.mrp.tools.SeparateTrainDev --mrp <path_to_data.mrp>
```
Now we can decompose the graphs. This will take a few hours and will produce the file train.amconll and train-supertags.txt:
```
java -Xmx600g -cp build/libs/am-tools.jar de.saar.coli.amrtagging.mrp.tools.CreateCorpusParallel --mrp <training_data.mrp> --companion <path_to_companion_data.conllu> -tc <path_to_companion_data.conllu>  --prefix train --outPath <path_where_to_write> --threadTimeout 1800 --threads 50 &> <LOG_FILE.log>
```
The `-tc` option supplies the training portion the companion data, which is needed for EDS to train an extremely simple POS tagger (which is needed because it messes with tokenization and splits words).
If you want to have a decomposition of the dev data (recommended), run this:
```
java -Xmx600g -cp build/libs/am-tools.jar de.saar.coli.amrtagging.mrp.tools.CreateCorpusParallel --mrp <dev_data.mrp> --companion <path_to_companion_data.conllu> -tc <path_to_companion_data.conllu> --prefix dev --outPath <path_where_to_write> --threadTimeout 1800 --threads 50 --vocab <path_to_supertags.txt> &> <LOG_FILE.log>
```
The vocab parameter tells the decomposition what the exact string representation of the supertags should be.
This data will be referred to as gold-dev.

### EDS
The process is the same as for DM and PSD, just supply the correct EDS files instead of the DM/PSD file and use the following command for decomposition:
```
java -Xmx600g -cp build/libs/am-tools.jar de.saar.coli.amrtagging.mrp.tools.CreateCorpusAlternativeParallel --mrp <training_data.mrp> --companion <path_to_companion_data.conllu> -tc <path_to_companion_data.conllu>  --prefix train --outPath <path_where_to_write> --timeout 1800 --sort &> <LOG_FILE.log>
```

### AMR
_(Warning: this pipeline still uses CoreNLP as of 10th of July)_
After the preprocessing is done, we need to create the amconll file. Currently, this is done as follows:
```
java -cp build/libs/am-tools.jar de.saar.coli.amrtagging.formalisms.amr.tools.ToAMConll --corpusPath <nnData> -o <output path>
```
This will create the file `corpus.amconll` in `<output path>`.`<nnData>` is one of the sub-directories of the `nnData` produced by the AMR preprocessing. It should at least contain these files: `sentences.txt, literal.txt, pos.txt, ops.txt, tags.txt, labels.txt`

If you don't need NE tags and it's too slow, you can comment out 3 or 4 lines in ToAMConll.java that are responsible for that (starting with `List<String> nerTags = stanfSent.nerTags();`)

### MRP companion data for AMR

The [MRP 2019 shared task](http://mrp.nlpl.eu/) bundles each corpus (including AMR) with companion data, which contains the tokenized, POS tagged, and lemmatized strings. You can use the companion data in preprocessing as follows:

* make the companion data available in a directory called "companion" which is a sister of "corpus";
* use the script `mrp-preprocess.sh` instead of `preprocess-no-baseline.sh`.

That is, the directory structure should be as follows:

```
.
├── mini
│   └── corpus
│   └── companion
│       └── training.conllu
│       └── dev.conllu
│       └── test.conllu
```