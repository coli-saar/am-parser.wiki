On this page, we describe how to evaluate your parser if it only generates [AM-CoNLL files](https://github.com/coli-saar/am-parser/wiki/AM-CoNLL-file-format) (e.g. the A* parser) and doesn't directly generate the graphs.

## DM, PAS, PSD

For DM and PAS, you can directly obtain F scores using the following command:

```
java -cp <am-tools.jar> de.saar.coli.amrtagging.formalisms.sdp.dm.tools.ToSDPCorpus -c <yourparses.amconll> -o <out> -g <gold.sdp>
```

Here `<yourparses.amconll>` is the AM-CoNLL file produced by your parser. The graphs are written to `<out>.sdp` in SDP format. Optionally, you can specify `-g <gold.sdp>`, where `<gold.sdp>` are the gold SDP graphs, to compute the F-score between your parser outputs and the gold graph.

For PSD, the command is essentially the same, but you need to use a different class:

```
java -cp <am-tools.jar> de.saar.coli.amrtagging.formalisms.sdp.psd.tools.ToSDPCorpus -c <yourparses.amconll> -o <out> -g <gold.sdp>
```



## AMR

For AMR and EDS, you will first need to convert your AM dependency trees to graphs, as described [here](https://github.com/coli-saar/am-parser/wiki/Converting-AM-CoNLL-to-target-formats-(Evaluation-to-graphs)).

One-time setup:
```
bash scripts/setup_AMR.sh
```

Then you can run a Smatch evaluation as follows, where `<outdir>` is a directory which contains both `goldAMR.txt` (the AMR gold-standard file) and the `parserOut.txt` (predicted AM-CoNLL trees, decoded into AMR graphs) produced by `EvaluateCorpus` above.

```
bash scripts/smatch_AMR.sh <outdir>
```

For instance, if you used the following command to evaluate your AM-CoNLL file to AMR graphs:

```
java -cp am-tools.jar de.saar.coli.amrtagging.formalisms.amr.tools.EvaluateCorpus -c system.amconll -o outdir/ --relabel --wn <wordnet>/3.0/dict --lookup <lookupfolder>
```

Then you can copy `goldAMR.txt` to `outdir/` and then call `bash scripts/smatch_AMR.sh outdir`.

## EDS

For AMR and EDS, you will first need to convert your AM dependency trees to graphs, as described [here](https://github.com/coli-saar/am-parser/wiki/Converting-AM-CoNLL-to-target-formats-(Evaluation-to-graphs)).

EDS can be evaluated with Smatch, but the standard implementation takes rather long. It's recommended to work with [fast_smatch](https://github.com/Oneplus/tamr/tree/master/amr_aligner/smatch), which needs to built once:

```
pushd external_eval_tools/fast_smatch
echo "Building fast_smatch (for evaluation of EDS)"
bash build.sh
popd
```

After [evaluating your AM-CoNLL file to EDS graphs](https://github.com/coli-saar/am-parser/wiki/Converting-AM-CoNLL-to-target-formats-(Evaluation-to-graphs)), you have to output files, say `system.amr.txt` and `system.edm`. You also have the two gold files `dev-gold.amr.txt` and `dev-gold.edm`. Then execute:

```
python2 external_eval_tools/edm/eval_edm.py system.edm dev-gold.edm
python2 external_eval_tools/fast_smatch/fast_smatch.py -f system.amr.txt dev-gold.amr.txt --pr
```

Note that fast_smatch only works with Python 2.x, which we assume you have installed and can call with `python2`.