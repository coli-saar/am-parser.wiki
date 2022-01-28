This page documents how to run the system presented in Groschwitz et al. 2021, [Learning compositional structures for semantic graph parsing](https://arxiv.org/abs/2106.04398), and how to make it work for new graphbanks.

# System requirements and installation.

This project is in the branches `unsupervised2020` of https://github.com/coli-saar/am-parser and `new_decomposition` of https://github.com/coli-saar/am-tools .

In addition to the requirements described in the main [README](https://github.com/coli-saar/am-parser#readme), this project also requires PyJnius, which you can install using `pip install pyjnius==1.2.1` (this is the version the code is tested with). Make sure you have the JAVA_HOME environment variable set correctly. Some versions of PyJnius seem to have incompatibilities with some versions of java, see e.g. [here](https://github.com/castorini/anserini/issues/832), where PyJnius looks for some files in the wrong location. For me(@jgroschwitz) the following worked:
```
sudo mkdir -p /usr/lib/jvm/java-11-openjdk-amd64/jre/lib/amd64/
sudo ln -s /usr/lib/jvm/java-11-openjdk-amd64/lib/server /usr/lib/jvm/java-11-openjdk-amd64/jre/lib/amd64/server
```


# Extending the code to new graphbanks

(Coming in February 2022)

# Running the code (on supported graphbanks)

(Coming in February 2022)