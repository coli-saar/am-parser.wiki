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