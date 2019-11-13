When you want to perform error analysis on AM dependency trees, this can be achieved with the following steps:

`cd` to `analyzers/` and call:
```
python prepare_visualize.py system_output.amconll gold_file.amconll some/directory/
```
Where `system_output.amconll` are the parser outputs, `gold_file.amconll` contains gold AM dependency trees and `some/directory/` directory will serve as storage of intermediate files (conll-like files that MaltEval can read). This command intersects the two amconll files and sorts them by sentence length so you can look at short examples first.

Now, we can call [MaltEval.jar](http://www.maltparser.org/malteval.html) to visuzalize the trees and explore in the errors:

```
java -jar analyzers/MaltEval.jar -g some/directory/gold_file.amconll -s some/directory/system_output.amconll -v 1
``` 
If you point your cursor on a word, a little label will pop up, telling you its graph fragment and type.

MaltEval is quite powerful, see [here](https://cl.lingfil.uu.se/~nivre/docs/MaltEvalUserGuide.pdf) for a documentation. There's also a paper with some usage examples from [Nilsson and Nivre 2008](http://www.lrec-conf.org/proceedings/lrec2008/pdf/52_paper.pdf).

# Full default comparison + visualization

`cd` to `analyzers/` and call:

```
bash am_comparison_full.sh file1 file2 folder/
```

where `file1` and `file2` are the original `amconll` files you want to compare (this script calls the preparation python script for you) and `folder` is an empty, existing folder where the results will be put.

The bash script is documented/self-explanatory. It prints f-score and LAS/UAS, and will open the visualization tool. More detailed f-scores per dependency labels are printed to a file in the `folder`.

# Where to find the AM-CoNLL files

On the Coli servers, amconll files that are appropriate for the comparative visualization are in `/proj/irtg/sempardata/mrp/amconll/PSD` (replace `PSD` by `DM` or `EDS` for the other graphbanks). Note that not all frameworks have the same corpus as train and dev set.

# Non-comparative visualization
If you don't want to compare with a gold standard but just want to have a look at AM dependency trees, nearly the same procedure can be used but condensed into a bash script (again, `cd` to `analyzers/`):

```
bash visualize_am_trees.sh your_file.amconll
```

# Get PDF with graph for specific sentence
I've found an interesting sentence with MaltEval, how do I get the corresponding graph?
1. prerequisite: you have to have [python](https://www.python.org/downloads/), [graphviz](https://graphviz.org/download/) and [mtool](https://github.com/cfmrp/mtool) installed. Moreover you need to have access to the MRP file containing this sentence (internal note: on coli server `/proj/irtg/sempardata/mrp/LDC2019E45/2019/training`).
2. get the ID of that sentence (not the one MaltEval shows in the bottom table, as the sentences there are sorted by length and numbered accordingly):  
    2.1 You could get the ID from the amconll file: search for the sentence (or some rare token that occurred in the sentence), the line below the sentence should start with `#id:` followed by the ID. (e.g. the line is `#id:22000001`)  
    2.2 You could also get the ID by searching for the sentence in the original mrp file. Each graph is a json-object with an `id` as top level key, as well as an `input` key whose value is the raw sentence. Make sure to choose the id-value on the topmost level of the json object: this id has quotation marks around it, unlike the ids of the individual nodes which happen to be integers.   
    2.3 
    *Note 1*: hopefully all sentences occur only once in the corpus or duplicates have the same graph.
    *Note 2*: In the future, there might be some searchable tsv file or a script for this.
    **TODO** make this step easier.
3. then ask mtool to read the mrp file and output the graph with the given ID as dot:  
    ```
    python /PATH/TO/main.py --strings --id ID_OF_SENTENCE --read mrp --write dot /PATH/TO/MRP/INPUT/mrpfile.mrp /PATH/TO/DOT/OUTPUT/dotfile.dot
    ```
    You could also use the same command without the `--strings` option if you prefer character-offsets instead of the string itself.
4. next, call dot with the newly created dot-file as input and specify the output file name:  
    ```bash
    dot -Tpdf /PATH/TO/dotfile.dot -o /PATH/TO/outfile.pdf
    ```
5. example:
    ```bash
    python ~/Schreibtisch/HiwiAK/mtool/main.py --id 20001001 --read mrp --write dot ./amr/ex_wsj.mrp ./20001001.dot
    dot -Tpdf ./20001001.dot -o ./20001001.pdf
    ```