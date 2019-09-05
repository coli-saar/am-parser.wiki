# Reproducing our experiment results

From the main directory, run `bash scripts/predict.sh` with the following arguments (or with -h for help):
* `-i` the input file, e.g. for the SDP corpora (DM, PAS, PSD) a `.sdp` file such as the `en.id.dm.sdp` in-domain test file of the DM corpus. You must provide this file.
* `-T` the type of graph bank you want to parse for, e.g. DM, PAS or PSD (EDS and AMR are not yet supported by this script, coming soon).
* `-o` the desired output folder

For example, say you want to do DM parsing and `INPUT` is the path to your sdp file, then
```
bash scripts/predict.sh -i INPUT -T DM -o example/
``` 
will create a file `DM.sdp` in the `example` folder with graphs for the sentences in `INPUT`, as well as print evaluation scores compared to the gold graphs in `INPUT`.

# Getting graphs from raw text
From the main directory, run `bash scripts/predict_from_raw_text.sh` with the following arguments (or with -h for help):
* `-i` the input file with one sentence per line. These must already be tokenized. An example is in `example/input.txt`.
* `-T` the type of graph bank you want to parse for, e.g. DM, PAS or PSD (EDS and AMR are not yet supported by this script, coming soon).
* `-o` the desired output folder

For example, say you want to do DM parsing and `INPUT` is the path to your sdp file, then
```
bash scripts/predict_from_raw_text.sh -i example/input.txt -T DM -o example/
``` 
will create a file `DM.sdp` in the `example` folder with graphs for the sentences in `example/input.txt`.

# Notes

* When you run either of the above commands for the first time, they will download large files: our trained model file, a compiled `jar` file to support output graph formats, as well as BERT embeddings.
* EDS, AMR and UCCA need more complex pre- and postprocessing, we will provide scripts for these formalisms later this fall (2019).