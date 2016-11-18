# Search Implementation

The search bar was implemented to allow users to search every attribute of every model. The results displayed show the 'and' results followed by the 'or' results of the user's search request.

## Route
1. User types in the search bar form (located in base.html)
2. Form's action sends the data to /search/ (views.py) as a GET request.
	*  /search/ checks to see if query is found in db
	*  if it's not found in db, it returns noresults.html
	*  if it's found, it passes the query to results.html
3. results.html has an html header using the saved query, and the rest is rendered in react.


## React Logic (results.babel)
4. ReactDOM.render renders a ResultsList object in a div tag labeled resultsSection on results.html.
5. A ResultsList object consists of ten SearchResults objects and two pagination objects.
6. The ResultsList object sends the query as an AJAX request to /search/query (views.py) in pullData and stores the JSON dump as a value in this.state (part of the constructor for ResultsList).
7. We parse the JSON dump into an array of the keys (e.g. c:198, p:56, etc).
8. Using a startValue (manipulated by the pagination buttons), the ResultsList object will pass values from the JSON dump (e.g. c:178, p:49) to each SearchResult object.
9. The SearchResult object will use our API to populate each SearchResult object with the proper page title/link and short summary.
