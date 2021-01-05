An AM-CoNLL file contains a list of AM dependency trees, including supertag and relexicalization information. This page describes how to evaluate the AM dependency trees in a AM-CoNLL file to s-graphs, relexicalize and postprocess these s-graphs, and convert them into the original file formats so they can be evaluated.

## Native file formats

All scripts take an input AM-CoNLL file via the `-c` option.

### AM-CoNLL to DM and PAS
If your target format is *.sdp, run this:
```
java -cp am-tools-all.jar de.saar.coli.amrtagging.formalisms.sdp.dm.tools.ToSDPCorpus -c <path/input.amconll> -o <out file> [-g <gold.sdp>]
```
- `-o <out file>` specifies the name prefix of the output file
- `-g` is optional; use it if you directly want evaluation results.

### AM-CoNLL to PSD
If your target format is *.sdp, run this:
```
java -cp am-tools-all.jar de.saar.coli.amrtagging.formalisms.sdp.psd.tools.ToSDPCorpus -c <path/input.amconll> -o <out file> [-g <gold.sdp>]
```
- `-o <out file>` specifies the name prefix of the output file
- `-g` is optional; use it if you directly want evaluation results.

### AM-CoNLL to EDS
The following command evaluates AM dependency trees to EDS graphs and writes them in **penman notation** (output file `<out file name prefix>.amr.txt`) and in **the notation used by the EDM evaluation script** by Jan Buys (output file `<out file name prefix>.edm`; see `external_eval_tools/edm/`)
```
java -cp am-tools-all.jar de.saar.coli.amrtagging.formalisms.eds.tools.EvaluateCorpus -c <path/input.amconll> -o <out file name prefix>
```

### AM-ConLL to AMR

```
java -cp am-tools.jar de.saar.coli.amrtagging.formalisms.amr.tools.EvaluateCorpus -c <path/input.amconll> -o <outdir> --relabel --wn <wordnet>/3.0/dict --lookup <lookupfolder>
```

- `-o <outdir>` specifies the output location
- `--wn <wordnet>/3.0/dict` specifies the path to your wordnet-directory. The wordnet folder can be easily downloaded using the `scripts/setup_AMR.sh` script.
- `--lookup <lookupfolder>` specifies the directory with name lookup files (e.g. `nameLookup.txt`) that was generated for this version of the AMRBank.
 
**Internal note:** On the Saarland servers, the look up data for LDC2015 is in `/proj/irtg/sempardata/ACL2019/AMR/2015/lookup/`, the look up data for LDC2017 is in `/proj/irtg/sempardata/ACL2019/AMR/2017/lookup/`.

## MRP file format
The conversion from amconll to MRP will only work properly if the amconll file contains then right information. In particular, that means that the amconll file should be created either by the [decomposition](https://github.com/coli-saar/am-parser/wiki/Converting-individual-formalisms-to-AM-CoNLL#mrp) or by the _MRP_ dev/test data preparation (and then annotated by the parser).

Then, simply call:
```
java -cp am-tools-all.jar de.saar.coli.amrtagging.mrp.tools.EvaluateMRP --corpus <system_output> --out <where to store.mrp>
```
The appropriate graph formalism will be read from the amconll file.
### MRP to AMR
The conversion from amconll to MRP for AMR currently requires to call a separate class:
```
java -cp am-tools-all.jar de.saar.coli.amrtagging.mrp.tools.EvaluateAMR --corpus <system_output> --out <where to store.mrp> --wn /path/to/wordnet/3.0/dict/ --lookup path/to/lookup/
```
The `path/to/lookup/` should contain the files `nameLookup.txt, nameTypeLookup.txt, wikiLookup.txt, words2labelsLookup.txt` that the AMR preprocessing produces.