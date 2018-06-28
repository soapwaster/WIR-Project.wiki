# WIR Project
This project implements a new similarity, that takes into consideration the semantics of the various terms.

# API Reference
To use these APIs you need to use the folder structure of the project.
There are two main files `similarity_utilities.py` and `load_utilities.py`; the first implements all the functions needed to compute similarities, plots and tf-idf. The second one, has the goal to load all the necessary data to from file into lists.
## load_utilities.py
<a name="wir" href="#wiki-wir">#</a> <b>load_documents</b>([<i>filename</i>])<br/>
Takes as a parameter a text file, that contains documents and return them wrapped into an array of strings.<br/>The pattern is this one:
```doc_id 
document in the form of text here 
/ ```