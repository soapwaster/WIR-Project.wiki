
# WIR Project
This project implements a new similarity, that takes into consideration the semantics of the various terms.

# API Reference
To use these APIs you need to use the folder structure of the project.
There are two main files `similarity_utilities.py` and `load_utilities.py`; the first implements all the functions needed to compute similarities, plots and tf-idf. The second one, has the goal to load all the necessary data to from file into lists.
## load_utilities.py
<a name="wir" href="#wiki-wir">#</a> <b>load_documents</b>([<i>filename</i>])<br/>
Takes as a parameter a text file, that contains documents and return them wrapped into a ***list of strings***.<br/>The pattern is this one:
```
doc_id 
document in the form of text here 
/ 
```
<a name="wir" href="#wiki-wir">#</a> <b>load_terms</b>([<i>filename</i>])<br/>
Takes as a parameter a text file, containing term pairs with their golden similarity standard and returns a dictionary of the form `key='term1;term2', value= golden standard`.<br/>The input file has a pair for every line. The pattern is this:
```
term1;term2;std
term1;term2;std
...
term1;term2;std
```
<a name="wir" href="#wiki-wir">#</a> <b>tf_idf</b>([<i>docs, q_docs</i>])<br/>
Takes as parameters an array of documents and array of queries, gotten from the `load_documents` function.<br><br>It returns two tf-idf matrices, one for the documents, and one for the queries. <br>Each matrix is sparse and has on the rows, the ***doc_ids*** and on the columns all the ***terms***. <br>The tfs are weighted only with the idfs of the documents, without counting the ones from the queries.<br>Every row has all the terms (both the ones from the documents and the ones from the queries), in order to compute the cosine similarity

<a name="wir" href="#wiki-wir">#</a> <b>load_all_relevant_docs</b>([<i>file</i>])<br/>Returns a list of all the relevant docs, for every query.<br> The pattern is always:
The pattern is this one:
```
query_id 
doc_id_1 doc_id_2 ... doc_id_m
/ 
```
