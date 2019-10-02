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

# Whenever you log into the server

`cd` to your home directory and run

```
. run_conda.sh
conda activate allennlp
```

This activates the environment at `/proj/irtg.shadow/conda/envs/allennlp`. You should now be good to run this parser. To leave the environment, use `conda deactivate allennlp`.

# File locations

This section describes the test file locations of the various corpora. You must be a member of the `irtg` group to access them. You will need to download the code from this repo, and the prediction scripts automatically download the trained models from the cloud. It is recommended to work in a /local/your_username/ directory, since the model files are rather large (1.5G).

* DM test set: TODO