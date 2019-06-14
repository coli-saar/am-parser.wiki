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
java -cp am-tools-all.jar de.saar.coli.amrtagging.formalisms.sdp.dm.tools.ToSdpCorpus -c <x.amconll> -o <outdir> [-g <gold.sdp>]
```

The -g option is optional; use it if you directly want evaluation results.





# MRP file format