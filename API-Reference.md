# API Reference
To use these APIs you need to use the folder structure of the project.
There are three main files `similarity_utilities.py`, `load_utilities.py` and `test_functions.py`; the first implements all the functions needed to compute similarities, plots and tf-idf. The second one, has the goal to load all the necessary data to from file into lists.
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
<a id="wiki-tfidf" href="#wiki-tfidf">#</a> <b>tf_idf</b>([<i>docs, q_docs</i>])<br/>
Takes as parameters an array of documents and array of queries, gotten from the `load_documents` function.<br><br>It two tf-idf matrices, one for the documents, and one for the queries. <br>Each matrix is sparse and has on the rows, the ***doc_ids*** and on the columns all the ***terms***. <br>The tfs are weighted only with the idfs of the documents, without counting the ones from the queries.<br>Every row has all the terms (both the ones from the documents and the ones from the queries), in order to compute the cosine similarity

<a name="wir" href="#wiki-wir">#</a> <b>load_all_relevant_docs</b>([<i>file</i>])<br/>Returns a list of all the relevant docs, for every query.<br> The pattern is always:
The pattern is this one:
```
query_id 
doc_id_1 doc_id_2 ... doc_id_m
/ 
```
<a name="wir" href="#wiki-wir">#</a> <b>save_sparse</b>([<i>sp_m,name</i>])<br>
Takes as input a sparse matrix and saves it into a `name.npz` file called 

<a name="wir" href="#wiki-wir">#</a> <b>load_sparse</b>([<i>name</i>])<br>
Takes as input a  `name.npz` file containing a sparse matrix, and loads it into one.

<a name="wir" href="#wiki-wir">#</a> <b>save_terms</b>([<i>file_name, term_array</i>])<br>
Saves all the terms in the `term_array` returned by the <a name="wir" href="#wiki-tfidf">tfidf</a> function into a `file_name.txt`

<a name="wir" href="#wiki-wir">#</a> <b>load_terms</b>([<i>file_name</i>])<br>
Loads from `file_name.txt` the term array

## similarity_utilities.py

<a name="wir" href="#wiki-wir">#</a> <b>gvsm_similarity_complete_slow</b>([<i>doc, query, term, similarity</i>])<br>Computes the <document,query> similarity function described in the paper this project takes inspiration by. It is not reccomended to use, since it has complexity O(terms^2) in any case.<br>
Takes a `tf-idf vector` for the document and for the query, a `term vector` like the one returned by the `load_terms` function, and a similarity function that works with **wordnet synsets**

<a name="wir" href="#wiki-wir">#</a> <b>gvsm_approx_similarity</b>([<i>doc, query, term, similarity</i>])<br>
Computes a new <document,query> similarity function, that is more efficient than the one presented by the paper, but that approximates the real similarity value...however it works consistently and doesn't change the value too much.

<a name="wir" href="#wiki-wir">#</a> <b>compute_cosine_similarity</b>([<i>tfidfdocs, tfidfqueries</i>])<br>Computes the cosine similarity matrix given two `tf-idf matrices`. <br> On the rows the documents, on the columns the queries.

<a name="wir" href="#wiki-wir">#</a> <b> lowest_common_hypernym </b>([<i>term1, term2</i>])<br> Computes the lowest common hypernym, for each pair of ***synsets*** of the terms.<br>Returns the `lch synset`,  its depth in the wordnet tree, `term1` and `term2` synsets. It's the pair of synsets that return the lowest common hypernym.

<a name="wir" href="#wiki-wir">#</a> <b>custom_similarity</b>([<i>term1, term2</i>])<br>Implements our custom similarity.<br>Takes two string representing the terms, and returns their similarity

<a name="wir" href="#wiki-wir">#</a> <b>nounify</b>([<i>term</i>])<br>
Returns the *noun version* for a given term.

<a name="wir" href="#wiki-wir">#</a> <b>top_relevant_docs_for_query_from_cosine</b>([<i>tf,qtf,filename</i>])
Saves into a `filename.csv` file the top 100 documents returned by the cosine similarity for each query<br>Takes the `tf-idf matrices` for both the documents and the queries; a filename.

<a name="wir" href="#wiki-wir">#</a> <b>all_term_sim</b>([<i>sim,sim_name</i>])
Given a similarity function pointer and its name, creates a file containing the `pearson coefficient` for each `term-term` dataset containing the golden standard

<a name="wir" href="#wiki-wir">#</a> <b>query_relevant_top_100</b>([<i>q,docs,terms,sim,list</i>])<br>
Takes a tfidf matrix `docs`, a tfidf vector `q`, a list of terms, a similarity function and a `list` of documents to be compared with.
Returns the top 100 document of `list` that `sim` finds relevant ordered wrt to similarity score.

<a name="wir" href="#wiki-wir">#</a> <b>query_intersection</b>([<i>query_top_100_from_sim, query_real_rel</i>])<br>
Takes two list of docids and computes the intersection.<br>
`query_top_100_from_sim` has the docids of the document relevant for the similarity function. `query_real_rel` are the real relevant docids for a query.<br>
The returned intersection is `1` if the document from the top 100 is relevant, `-1` otherwise.

## test_functions.py

<a name="wir" href="#wiki-wir">#</a> <b>precision_recall</b>([<i>vals</i>])<br>
Takes a list of `1 and -1` and return the ranked precision-recall.

<a name="wir" href="#wiki-wir">#</a> <b>interpolated_precision_recall</b>([<i>list_of_qid</i>])<br>
Given a list of query_ids, computes the precision recall for each of them, and returns a vector that is an average of those.
