Alignments are a crucial ingredient in training the AM parser. While we can [learn most of the structure of the latent AM trees](https://github.com/coli-saar/am-parser/wiki/Learning-compositional-structures), currently the parser still relies on alignments at training time. The alignments must be provided, in form of associating nodes in the semantic graph with the sentence. 

## Alignment objects

Internally, alignments are handled with the [`Alignment`](https://github.com/coli-saar/am-tools/blob/master/src/main/java/de/saar/coli/amrtagging/Alignment.java) class in am-tools. Such an alignment has three parts:

1. a set of `nodes`,
2. a `span` in the sentence that the nodes are aligned to, and
3. a subset of the nodes named lexical nodes (`lexnodes`), which are the nodes whose labels directly correspond to words in the span. This relates to the copy-function of the am-parser (i.e. copying words or their lemmas directly into the graphs as node labels).

The `Alignment` class also has two optional properties; `color` and `weight`; these are only used for visualization and our AMR aligner (see below) and not during parsing.

There are several constructors for the alignment class, in practice we recommend:


## String format

## Alignment requirements for the parser

## AMR aligner