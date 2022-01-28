Welcome to the am-parser wiki!

This documentation is a work in progress. If anything is unclear, please open an issue and we will get back to you as quickly as possible.

A characteristic feature of the AM parser is that it learns to parse sentences into AM dependency trees, which then evaluate to graphs in the AM algebra. We have defined our own file format, [**AM-CoNLL**](https://github.com/coli-saar/am-parser/wiki/AM-CoNLL-file-format), to store AM dependency trees; it is a mild extension of the well-known CoNLL format for storing dependency trees.

**Internal note:** There is an [UdS specific documentation](https://github.com/coli-saar/am-parser/wiki/Setup-and-file-locations-on-the-Saarland-servers) on how to set up the environment and where to find the files.

## The AM parser pipeline

The AM parser consists of four steps:
1. [Preprocessing and decomposition](https://github.com/coli-saar/am-parser/wiki/Converting-individual-formalisms-to-AM-CoNLL): convert the graphbank to AM dependency trees
2. [Training the neural network](https://github.com/coli-saar/am-parser/wiki/Training-the-Parser) to predict AM dependency trees
3. Use the model to [parse and evaluate the test data](https://github.com/coli-saar/am-parser/wiki/Prediction-and-evaluation-on-test-data).

## Applying the AM parser to new graphbanks and new graph formalisms

If you want to use the AM parser for a graphbank based on one of the graph formalisms supported [here](https://github.com/coli-saar/am-parser/wiki/Converting-individual-formalisms-to-AM-CoNLL), you can use the above pipeline.

If however you want to use the AM parser on a new graph formalism, we recommend that you use our unsupervised training regiment that learns AM dependency trees from sentence-graph pairs. This makes it easy to use our compositional, interpretable parser on novel graphbanks! You can find a guide [here](https://github.com/coli-saar/am-parser/wiki/Learning-compositional-structures).

## Other ways of running the AM parser

You can use our [pretrained models](https://github.com/coli-saar/am-parser/wiki/Pretrained-models) to directly parse sentences into graphs (this is also explained in the [main README](https://github.com/coli-saar/am-parser/blob/master/README.md)).

Alternatively, you can just let the am-parser [compute the scores](https://github.com/coli-saar/am-parser/wiki/Computing-scores), and use some other parser to produce trees in the AM-CoNLL format, e.g. [the A* parser](https://github.com/coli-saar/am-parser/wiki/A*-Parser). In this case, you will need to [evaluate the AM-CoNLL files](https://github.com/coli-saar/am-parser/wiki/Evaluation-and-converting-AM-CoNLL-to-target-formats-(DM,-PAS,-PSD,-EDS,-AMR,-MRP)) yourself.

## Utilities

* There are multiple options to [**visualize** AM dependency trees](https://github.com/coli-saar/am-parser/wiki/Error-analysis:-visualization-of-AM-dependency-trees) (by sentence or for the whole corpus) for further error analysis.
* You can [**visualize** graphbanks](https://github.com/coli-saar/am-parser/wiki/Visualizing-Graphbanks), creating a pdf file for every graph in the graph bank.
* [UCCA preprocessing](https://github.com/coli-saar/am-parser/wiki/UCCA-preprocessing)

## Third Party Packages

An overview of the third party packages we used can be found [here](https://github.com/coli-saar/am-parser/wiki/Third-Party-Packages).