Welcome to the multimodalsearch wiki!

This is a prototype to create an intelligent search engine, ”Yaaay”, formultiple modalities that scores the probability which leads to a relevant page. It proposes a multi-modalsearch engine based on the Okapi BM25 model for the retrieval and ranking for the cricket dataset. This system is designed, developed and is available through a web application
The application allows the user to query the search engine from a predefined set of queries.

The corpus undertaken is referencing the cricket-based data set encompassing Text, Images, Audios and
Videos. 
The application is driven by the BM25 model as an end-to-end app hosted locally using Flask
API Where the text pre-processing, BM25 Object Creation, and Pickling take place. A calculation for the
relevance score is done for populating the ranking and fetching the results on that basis.

A multilayered React-Redux based architecture is developed for the User Interface. This is where the request
is fired, while the user enters the required information through the Yaaay interface. The wording of this
query is the algorithm, where the formulation of the query takes place. Next, will be crawling, which is
the process of taking data from a group of content. Once we apply BM25 based ranking, the information
displayed after going through the synchronization process. The response so retrieved from the user query is
mapped and displayed on the screen with multiple modalities.

