On this page, we describe how to evaluate your parser if it only generates [AM-CoNLL files](https://github.com/coli-saar/am-parser/wiki/AM-CoNLL-file-format) (e.g. the A* parser) and doesn't directly generate the graphs. 

An AM-CoNLL file contains a list of AM dependency trees, including supertag and relexicalization information. The following scripts use this information to evaluate the AM dependency trees in a AM-CoNLL file to s-graphs, relexicalize and postprocess these s-graphs, and convert them into the original file formats so they can be evaluated.

## DM, PAS, PSD

For **DM** and **PAS**, you can directly obtain F scores using the following command:

```
java -cp <am-tools.jar> de.saar.coli.amrtagging.formalisms.sdp.dm.tools.ToSDPCorpus -c <yourparses.amconll> -o <out> -g <gold.sdp>
```

Here `<yourparses.amconll>` is the AM-CoNLL file produced by your parser. The graphs are written to `<out>.sdp` in SDP format. Optionally, you can specify `-g <gold.sdp>`, where `<gold.sdp>` are the gold SDP graphs, to compute the F-score between your parser outputs and the gold graph.

For **PSD**, the command is essentially the same, but you need to use a different class:

```
java -cp <am-tools.jar> de.saar.coli.amrtagging.formalisms.sdp.psd.tools.ToSDPCorpus -c <yourparses.amconll> -o <out> -g <gold.sdp>
```

## EDS

**1.** For AMR and EDS, you will first need to **convert your AM dependency trees to graphs**:

```
java -cp am-tools-all.jar de.saar.coli.amrtagging.formalisms.eds.tools.EvaluateCorpus -c <yourparses.amconll> -o <out>
```
This command creates two files: one in _penman notation_ (called `<out>.amr.txt`) and in the _notation used by the EDM evaluation script by Jan Buys_ (called `<out>.edm`; see `external_eval_tools/edm/`)

**2.** EDS can be evaluated with **Smatch**, but the standard implementation takes rather long. It's recommended to work with [fast_smatch](https://github.com/Oneplus/tamr/tree/master/amr_aligner/smatch), which needs to be **built** once:

```
pushd external_eval_tools/fast_smatch
echo "Building fast_smatch (for evaluation of EDS)"
bash build.sh
popd
```

**3.** After converting your AM-CoNLL file to EDS graphs, you have to output files, say `system.amr.txt` and `system.edm`. You also have the two gold files `dev-gold.amr.txt` and `dev-gold.edm`. For **evaluation**, then execute:

```
python2 external_eval_tools/edm/eval_edm.py system.edm dev-gold.edm
python2 external_eval_tools/fast_smatch/fast_smatch.py -f system.amr.txt dev-gold.amr.txt --pr
```

**Note** that fast_smatch only works with Python 2.x, which we assume you have installed and can call with `python2`.

## AMR

**1. One-time setup:**
```
bash scripts/setup_AMR.sh
```

**2.** Before evaluating AMR, you will first need to **convert your AM dependency trees** to graphs:

```
java -cp am-tools.jar de.saar.coli.amrtagging.formalisms.amr.tools.EvaluateCorpus -c system.amconll -o outdir/ --relabel --wn <wordnet>/3.0/dict --lookup <lookupfolder>
```
In this command `-o <outdir>` specifies the output location, `--wn <wordnet>/3.0/dict` specifies the path to your wordnet-directory. The wordnet folder is downloaded when using the `scripts/setup_AMR.sh` script. `--lookup <lookupfolder>` specifies the directory with name lookup files (e.g. `nameLookup.txt`) that was generated for this version of the AMRBank. 

**Internal note:** On the Saarland servers, the look up data for LDC2015 is in `/proj/irtg/sempardata/ACL2019/AMR/2015/lookup/`, the look up data for LDC2017 is in `/proj/irtg/sempardata/ACL2019/AMR/2017/lookup/`.

**3.** Then you can **run a Smatch evaluation** as follows, where `<outdir>` is a directory which contains both `goldAMR.txt` (the AMR gold-standard file) and the `parserOut.txt` (predicted AM-CoNLL trees, decoded into AMR graphs) produced by `EvaluateCorpus` above.

```
bash scripts/smatch_AMR.sh <outdir>
```

For instance, if you used the command in 1. to evaluate your AM-CoNLL file to AMR graphs, you can copy `goldAMR.txt` to `outdir/` and then call `bash scripts/smatch_AMR.sh outdir`.


# MRP file format
The conversion from amconll to MRP will only work properly if the amconll file contains then right information. In particular, that means that the amconll file should be created either by the [decomposition](https://github.com/coli-saar/am-parser/wiki/Converting-individual-formalisms-to-AM-CoNLL#mrp) or by the _MRP_ dev/test data preparation (and then annotated by the parser).

Then, simply call:
```
java -cp am-tools-all.jar de.saar.coli.amrtagging.mrp.tools.EvaluateMRP --corpus <system_output> --out <where to store.mrp>
```
The appropriate graph formalism will be read from the amconll file.
## MRP to AMR
The conversion from amconll to MRP for AMR currently requires to call a separate class:
```
java -cp am-tools-all.jar de.saar.coli.amrtagging.mrp.tools.EvaluateAMR --corpus <system_output> --out <where to store.mrp> --wn /path/to/wordnet/3.0/dict/ --lookup path/to/lookup/
```
The `path/to/lookup/` should contain the files `nameLookup.txt, nameTypeLookup.txt, wikiLookup.txt, words2labelsLookup.txt` that the AMR preprocessing produces.