To preprocess the AMR corpus, currently the quickest way is:

1. Make sure your corpus directory is in the following format: `<dir name>/corpus/training, <dir name>/corpus/dev, <dir name>/corpus/test`

2. Download the Quickstart zip file [quickstart zip file](https://bitbucket.org/tclup/amr-dependency-test/downloads/amr-dependency-quickstart.zip) from Bitbucket

3. Unzip it and place your `<dir name>` directory directly in the folder. It should be sister to the included example corpus called "example"

4. In a terminal:

`cd scripts`

`bash preprocess-no-baseline.sh -m <dir name>`

