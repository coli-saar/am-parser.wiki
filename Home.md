Welcome to the am-parser wiki!

This documentation is a work in progress. If anything is unclear, please open an issue and we will get back to you as quickly as possible.

A characteristic feature of the AM parser is that it learns to parse sentences into AM dependency trees, which then evaluate to graphs in the AM algebra. We have defined our own file format, [AM-CoNLL](https://github.com/coli-saar/am-parser/wiki/AM-CoNLL-file-format), to store AM dependency trees; it is a mild extension of the well-known CoNLL format for storing dependency trees.

## Training the AM parser

Training the AM parser consists of two steps:
1. [Preprocessing and decomposition](https://github.com/coli-saar/am-parser/wiki/Converting-individual-formalisms-to-AM-CoNLL): convert the graphbank to AM dependency trees
2. [Training the neural network](https://github.com/coli-saar/am-parser/wiki/Training-the-Parser) to predict AM dependency trees

## Running the AM parser

You can use our [pretrained models](https://github.com/coli-saar/am-parser/wiki/Pretrained-models) to directly parse sentences into graphs (this is also explained in the [main README](https://github.com/coli-saar/am-parser/blob/master/README.md)).

Alternatively, you can use some other parser to produce trees in the AM-CoNLL format, e.g. [the A* parser](https://github.com/coli-saar/am-parser/wiki/A*-Parser), and just let the am-parser [compute the scores](https://github.com/coli-saar/am-parser/wiki/Computing-scores). In this case, you will need to [convert the AM-CoNLL trees to graphs](https://github.com/coli-saar/am-parser/wiki/Converting-AM-CoNLL-to-target-formats-(Evaluation-to-graphs)) yourself.

Evaluation on graphs or AM dependency trees is described [here](https://github.com/coli-saar/am-parser/wiki/Evaluation-of-AM-CoNLL-files-(DM,-PAS,-PSD,-EDS,-AMR)).


## Utilities

* [Visualizing AM dependency trees](https://github.com/coli-saar/am-parser/wiki/Error-analysis:-visualization-of-AM-dependency-trees)
* [Visualizing graphbanks](https://github.com/coli-saar/am-parser/wiki/Visualizing-Graphbanks)
* [UdS specific documentation](https://github.com/coli-saar/am-parser/wiki/Setup-and-file-locations-on-the-Saarland-servers)