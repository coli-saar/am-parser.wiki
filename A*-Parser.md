Instead of directly parsing sentences into graphs using the am-parser, you can use the am-parser to only compute supertag and edge scores and then compute AM dependency trees using an A* parser.

First, you need to compute a scores file. Follow [the instructions](https://github.com/coli-saar/am-parser/wiki/Computing-scores) to generate a file `scores.zip` for your test set.

## Running the A* parser

The A* parser will compute, for each sentence, the well-typed projective AM dependency tree with the highest total score according to the scores file.

[Follow the instructions on am-tools](https://github.com/coli-saar/am-tools) to build `am-tools.jar`. You can now run the A* parser on your scores file as follows:

```
java -cp <am-tools.jar> de.saar.coli.irtg.experimental.astar.Astar -s <scores.zip> -o <outdir> 
```

This will write an [amconll](https://github.com/coli-saar/am-parser/wiki/AM-CoNLL-file-format) file and a logfile into the directory `<outdir>`.

You can configure the outside heuristic used by the A* parser with the command-line argument `--outside-estimator <heuristic_name>`. The heuristic names are mapped to [classes in the heuristics package](https://github.com/coli-saar/am-tools/tree/master/src/main/java/de/saar/coli/irtg/experimental/astar/heuristics) in the `OUTSIDE_ESTIMATORS` field of the [main A* class](https://github.com/coli-saar/am-tools/blob/master/src/main/java/de/saar/coli/irtg/experimental/astar/Astar.java). So, for instance, you could use `--outside-estimator ignore_aware`.

Further useful command-line options are `--threads <N>`, which parallelizes parsing over `N` threads, and `--statistics <statistics.csv>`, which writes some runtime statistics to the CSV file `<statistics.csv>`.

## Speeding up the computation

If you are going to parse with the same scores file multiple times, you can drastically reduce startup time of the parser in the following two ways.

First, you can cache certain preprocessing work on the types by passing the command-line option `--typecache <typecache.dat>`. If the file `<typecache.dat>` does not exist, this will perform the type preprocessing and store the results in this file. If the file exists, the results of the preprocessing will be loaded from `<typecache.dat>`, which can be much faster than performing the preprocessing itself.

Second, you can pickle the scores file into a serialized scores file using the following command:

```
java -cp <am-tools.jar> de.saar.coli.irtg.experimental.astar.io.SerializedScoreReader <scores.zip> <serialized-scores.zip>
```

This will read the scores file `<scores.zip>` and write it into a file `<serialized-scores.zip>` in a binary form, which is much faster to read for the A* parser than the scores file itself. In order to use the serialized scores file, pass the command-line option `-S <serialized-scores.zip>` instead of `-s <scores.zip>`.
