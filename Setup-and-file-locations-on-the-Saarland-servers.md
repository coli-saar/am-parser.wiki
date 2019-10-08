# One-time setup

`cd` to your home directory. Create a file `.condarc` with content

```
envs_dirs:
  - /proj/irtg.shadow/conda/envs
```

Further create a file `run_conda.sh` with content

```
. /proj/contrib/anaconda3/etc/profile.d/conda.sh

#for comet_ml
export https_proxy="http://www-proxy.uni-saarland.de:3128"
```

Note that the prediction scripts mentioned in the quick guide of the [main readme](https://github.com/coli-saar/am-parser/blob/master/README.md) download large model files (1.5G) as well as the large am-tools jar (.5G). Thus, it is recommended to clone this repository in a /local/your_username/ directory and work there.

# Whenever you log into the server

`cd` to your home directory and run

```
. run_conda.sh
conda activate allennlp
```

This activates the environment at `/proj/irtg.shadow/conda/envs/allennlp`. You should now be good to run this parser. To leave the environment, use `conda deactivate allennlp`.

# File locations

The quick guide of the [main readme](https://github.com/coli-saar/am-parser/blob/master/README.md) has a documentation on how to reproduce our parsing results. The script requires as input the respective test set you want to parse (the `-i` option); these files exist on the saarland servers, you may need to be a member of the `irtg` group to access them. The file locations are:

* DM in-domain test set: `/proj/irtg/sempardata/ACL2019/SemEval/2015/DM/test.id/en.id.dm.sdp`
* DM out-of-domain test set: `/proj/irtg/sempardata/ACL2019/SemEval/2015/DM/test.ood/en.ood.dm.sdp`
* PAS in-domain test set: `/proj/irtg/sempardata/ACL2019/SemEval/2015/PAS/test.id/en.id.pas.sdp`
* PAS out-of-domain test set: `/proj/irtg/sempardata/ACL2019/SemEval/2015/PAS/test.ood/en.ood.pas.sdp`
* PSD in-domain test set: `/proj/irtg/sempardata/ACL2019/SemEval/2015/PSD/test.id/en.id.psd.sdp`
* PSD out-of-domain test set: `/proj/irtg/sempardata/ACL2019/SemEval/2015/PSD/test.ood/en.ood.psd.sdp`
* EDS test set: `/proj/irtg/sempardata/ACL2019/EDS/original_data/test.amr`
* AMR 2017 test set: `/proj/irtg/amrtagging/corpora/abstract_meaning_representation_amr_2.0/data/amrs/split/test/`
* AMR 2015 test set (note that the current setup uses a model trained on AMR 2017 as well as lookup data from that corpus for postprocessing, so the results on this set are not comparable): `/proj/irtg/amrtagging/cleanAMRData_02-2019/AMRBank/LDC2015E86/test/`

You can find training and dev sets in similar locations, except apparantly a dev set for EDS (there may not be one?).
