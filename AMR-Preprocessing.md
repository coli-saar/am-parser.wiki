# Setup
To preprocess the AMR corpus, currently the quickest way is:

1. Make sure your corpus directory is in the following format: `<dir name>/corpus/training, <dir name>/corpus/dev, <dir name>/corpus/test`.

2. Get `preprocess-no-baseline.sh` from this repository (in `scripts`) and put it next to it.

3. Get the `resources` directory. The contents of it can be found on our servers in: `/proj/irtg/amrtagging/amr-dependency-july2019/amr-dependency/data/`

Your setup should now look like this:
```
.
├── mini
│   └── corpus
│       ├── dev
│       │   └── 3.amr
│       ├── test
│       └── training
│           └── 5.amr
├── preprocess-no-baseline.sh
└── resources
    ├── english-bidirectional-distsim.tagger
    ├── english.conll.4class.distsim.crf.ser.gz
    ├── englishPCFG.txt
    ├── README.txt
    └── wordnet
        └── dict
            ├── adj.exc
            ├── adv.exc
            ├── cntlist
            ├── cntlist.rev
            ├── data.adj
            ├── data.adv
            ├── data.noun
            ├── data.verb
            ├── frames.vrb
            ├── index.adj
            ├── index.adv
            ├── index.noun
            ├── index.sense
            ├── index.verb
            ├── lexnames
            ├── log.grind.3.0
            ├── noun.exc
            ├── rename_sentences.rb~
            ├── sentidx.vrb
            ├── sents.vrb
            ├── verb.exc
            └── verb.Framestext

```
where `mini` is the corpus that we want to process, it could also have files in the `test` directory. All files that live in one directory are read in and are expected to be valid AMR files. The AMR files must contain graph ids. For instance:

```
# ::id bc.cctv_0000.167
# ::snt It 's extremely troublesome to get there via land .
# dummy
(t / trouble-05
      :ARG2 (g / get-05
            :destination (t1 / there)
            :path (l / land))
      :degree (e / extreme))
```
# Running the preprocessing
Make sure that `preprocess-no-baseline.sh` points to your place where `am-tools-all.jar` is stored and that you give it enough memory and threads. Then call:
```
bash preprocess-no-baseline.sh -m <dir name>
```

In the case above, that would be `bash preprocess-no-baseline.sh -m mini`
This will create a `data` directory in `<dir name>`. `<dir name>` should then look like this:

```
.
├── corpus
│   ├── dev
│   │   └── 3.amr
│   ├── test
│   └── training
│       └── 5.amr
└── data
    ├── alto
    │   ├── dev
    │   │   ├── corefSplit.align
    │   │   ├── corefSplit.corpus
    │   │   ├── corefSplit.palign
    │   │   ├── ENSQ.corpus
    │   │   ├── finalAlto.corpus
    │   │   ├── finalAMRstrings.corpus
    │   │   ├── graphIDs.txt
    │   │   ├── nameLookup.txt
    │   │   ├── namesDatesNumbers_AlsFixed.corpus
    │   │   ├── namesDatesNumbers_AlsFixed_sorted.corpus
    │   │   ├── namesDatesNumbers.corpus
    │   │   ├── namesDatesNumbers.fixedAlign
    │   │   ├── nameStats.txt
    │   │   ├── nameTypeLookup.txt
    │   │   ├── NSQ.corpus
    │   │   ├── raw.amr
    │   │   ├── raw.corpus
    │   │   ├── raw.en
    │   │   ├── RefOrderFixed.corpus
    │   │   ├── tokenizedTrees.corpus
    │   │   ├── wikiLookup.txt
    │   │   └── wikiStats.txt
    │   ├── evalDev
    │   │   ├── ENSQ.corpus
    │   │   ├── finalAlto.corpus
    │   │   ├── finalAMRstrings.corpus
    │   │   ├── graphIDs.txt
    │   │   ├── NSQ.corpus
    │   │   ├── raw.amr
    │   │   ├── raw.corpus
    │   │   ├── raw.en
    │   │   ├── RefOrderFixed.corpus
    │   │   └── tokenizedTrees.corpus
    │   ├── test
    │   │   ├── ENSQ.corpus
    │   │   ├── finalAlto.corpus
    │   │   ├── finalAMRstrings.corpus
    │   │   ├── graphIDs.txt
    │   │   ├── NSQ.corpus
    │   │   ├── raw.amr
    │   │   ├── raw.corpus
    │   │   ├── raw.en
    │   │   ├── RefOrderFixed.corpus
    │   │   └── tokenizedTrees.corpus
    │   └── train
    │       ├── corefSplit.align
    │       ├── corefSplit.corpus
    │       ├── corefSplit.palign
    │       ├── ENSQ.corpus
    │       ├── finalAlto.corpus
    │       ├── finalAMRstrings.corpus
    │       ├── graphIDs.txt
    │       ├── nameLookup.txt
    │       ├── namesDatesNumbers_AlsFixed.corpus
    │       ├── namesDatesNumbers_AlsFixed_sorted.corpus
    │       ├── namesDatesNumbers.corpus
    │       ├── namesDatesNumbers.fixedAlign
    │       ├── nameStats.txt
    │       ├── nameTypeLookup.txt
    │       ├── NSQ.corpus
    │       ├── raw.amr
    │       ├── raw.corpus
    │       ├── raw.en
    │       ├── RefOrderFixed.corpus
    │       ├── tokenizedTrees.corpus
    │       ├── wikiLookup.txt
    │       ├── wikiStats.txt
    │       └── words2labelsLookup.txt
    ├── nnData
    │   ├── dev
    │   │   ├── graphIDs.txt
    │   │   ├── labels.txt
    │   │   ├── literal.txt
    │   │   ├── ops.txt
    │   │   ├── pos.txt
    │   │   ├── sentences.txt
    │   │   ├── tags.txt
    │   │   ├── vocabLabels.txt
    │   │   ├── vocabOps.txt
    │   │   ├── vocabPos.txt
    │   │   ├── vocabSentences.txt
    │   │   └── vocabTags.txt
    │   ├── evalDev
    │   │   ├── evalInput.corpus
    │   │   ├── goldAMR.txt
    │   │   ├── literal.txt
    │   │   ├── pos.txt
    │   │   └── sentences.txt
    │   ├── test
    │   │   ├── evalInput.corpus
    │   │   ├── goldAMR.txt
    │   │   ├── literal.txt
    │   │   ├── pos.txt
    │   │   └── sentences.txt
    │   ├── train
    │   │   ├── graphIDs.txt
    │   │   ├── labels2words.txt
    │   │   ├── labels.txt
    │   │   ├── literal.txt
    │   │   ├── ops.txt
    │   │   ├── pos.txt
    │   │   ├── sentences.txt
    │   │   ├── tagStats.txt
    │   │   ├── tags.txt
    │   │   ├── typeStats.txt
    │   │   ├── words2labelsLookup.txt
    │   │   └── words2labels.txt
    │   └── vocab
    │       ├── vocabLabels.txt
    │       ├── vocabOps.txt
    │       ├── vocabPos.txt
    │       ├── vocabSentences.txt
    │       └── vocabTags.txt
    └── preprocessLog
```
The subdirectories of `nnData` are needed to follow the procedure here: https://github.com/coli-saar/am-parser/wiki/Converting-individual-formalisms-to-AM-CoNLL#amr

The files `nameLookup.txt, nameTypeLookup.txt, wikiLookup.txt, words2labelsLookup.txt` from `data/alto/train` will be needed for relabeling (described here: https://github.com/coli-saar/am-parser/wiki/Converting-AM-CoNLL-to-target-formats#amr)

NOTE: Sometimes it seems Bash won't let you do this, but a quick way to get a timestamp is to call 
```
time ./preprocess-no-baseline.sh -m <corpus>
```
instead of 
```
bash preprocess-no-baseline.sh -m <corpus>
```
This will print the time elapsed to the terminal, though not to the logfile.


# Using MRP companion data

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

