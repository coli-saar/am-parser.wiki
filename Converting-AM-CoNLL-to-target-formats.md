An AM-CoNLL file contains a list of AM dependency trees, including supertag and relexicalization information. This page describes how to evaluate the AM dependency trees in a AM-CoNLL file to s-graphs, relexicalize and postprocess these s-graphs, and convert them into the original file formats so they can be evaluated.

# Native file formats

## AM-ConLL to AMR

```
java -cp am-tools-all.jar de.saar.coli.amrtagging.formalisms.amr.tools.EvaluateCorpus -c <x.amconll> -o <outdir>
java -cp am-tools-all.jar de.saar.coli.amrtagging.formalisms.amr.tools.Relabel <outdir> <lookupfolder> <wordnet>/3.0/dict
```

Here `<lookupfolder>` is the directory with name lookup files (e.g. `nameLookup.txt`) that was generated for this version of the AMRBank. The version for LDC2015 is here: https://bitbucket.org/tclup/cleanamrdata2019/src/default/2019rerun/metadata/

The Relabel script actually looks for "metadata" in the `<outdir>`, so maybe use the same path for `lookupfolder` and `outdir`?

## AM-CoNLL to DM

```
java -cp am-tools-all.jar de.saar.coli.amrtagging.formalisms.sdp.dm.tools.ToSDPCorpus -c <x.amconll> -o <outdir> [-g <gold.sdp>]
```

The -g option is optional; use it if you directly want evaluation results.

# MRP file format
The conversion from amconll to MRP will only work properly if the amconll file contains then right information. In particular, that means that the amconll file should be created either by the [decomposition](https://github.com/coli-saar/am-parser/wiki/Converting-individual-formalisms-to-AM-CoNLL#mrp) or by the _MRP_ dev/test data preparation (and then annotated by the parser).

Then, simply call:
```
java -cp am-tools-all.jar de.saar.coli.amrtagging.mrp.tools.EvaluateMRP --corpus <system_output> --out <where to store.mrp>
```
The appropriate graph formalism will be read from the amconll file.
## AMR
The conversion from amconll to MRP for AMR currently requires to call a separate class:
```
java -cp am-tools-all.jar de.saar.coli.amrtagging.mrp.tools.EvaluateAMR --corpus <system_output> --out <where to store.mrp> --wn /path/to/wordnet/3.0/dict/ --lookup path/to/lookup/
```
The `path/to/lookup/` should contain the files `nameLookup.txt, nameTypeLookup.txt, wikiLookup.txt, words2labelsLookup.txt` that the AMR preprocessing produces.