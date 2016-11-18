[API](#api)  
[Scraping](#scraping)

## API
Full API description is provided on [Apiary](http://docs.startupfairy.apiary.io/)

## Model overview
The website contains 4 models: Company, Financial Organization, Person, and City. 
All of them link to each other:
* Company contains links to Financial Orgs that funded them, People who worked there and city where they are located 
* Financial Orgs link to Companies they funded and City where they are located
* Person links to Companies they work for and City where they are located
* City links to Companies, Financial Orgs, and People who are located in the city


## Challenge of API design
We were faced with a challenge to design the API that met the following constrains.
### Simplicity of use
The API has to be simple to use. Anyone has to be able to figure out how to get the information from it. The less user has to look at the documentation, the more time they can spend on actually building stuff. 
### Simplicity of implementation
The API has to be simple to implement. It should not require us to go out of the way to do it
### Reuse of information
User should be able to use result of one API request as a parameter to another to get more information

## How we met those constraints
### Simplicity of use
Our API is simple to use.
We have 4 models:
* cities
* people
* companies
* financialorgs

For any of those models the way you request information is identical.
* If you call GET /api/{modelname}, you will get a list of all instances of the model in the form of a json array.
* If you call GET /api/{modelname} with a string id, you will get an instance of a model whose id is that id.

### Simplicity of Implementation
For us it is easy to implement because it's a simple request to our database. 
Our Database contains 4 tables, so we query the appropriate one. 
* If there is no parameters, we get all rows and convert them to JSON. 
* If there is a parameter we only select the ones whose id matches the id field of the table

### Reuse of information
The returned fields link to each other using their names. 
For instance, if you have a JSON response for a financial org "Youniversity Ventures", you always have access to their id. That way you can look through the list of companies it invested in, and query each single one with their id.

## Scraping

We used the data from [Crunchbase](http://crunchbase.com/) in our project. 
Why Crunchbase? We managed to get data from them unlike certain other website
like [Angellist](https://angel.co/). 
First we got the data as input ([more info](#input)), then transformed it ([more info](#processing))
into JSON files ([read more](#output)).

After that, we wrote a [script](../blob/dev/startupfairy/populate_db.py) that parsed our JSON files and inputted them into our database. 

### Input

As input we had 4 different kinds of data:
* Objects. Data included here was companies, people, and financial orgs. 
* Relationships. From here we were only interested in employee-employer relationships. 
* Investments. Data that contains information about financial orgs and people investing in companies
* People. Contains people's ids, names, and birthplaces. 

### Output

Our output consisted of 4 JSON files, which matches our api pretty nicely. 
Each file also had a companion file, with just one data of the model (for reference and testing)

| File          | Companion     | Instances  |
| ------------- | ------------- | ---------- |
| [cities.json](../blob/dev/startupfairy/static/data/db_dump/cities.json) | [cities_sample.json](../blob/dev/startupfairy/static/data/db_dump/cities_sample.json) | 32 |
| [companies.json](../blob/dev/startupfairy/static/data/db_dump/companies.json) | [companies_sample.json](../blob/dev/startupfairy/static/data/db_dump/companies_sample.json) | 1000 |
| [finorgs.json](../blob/dev/startupfairy/static/data/db_dump/finorgs.json) | [finorg_sample.json](../blob/dev/startupfairy/static/data/db_dump/finorg_sample.json) | 1000 |
| [people.json](../blob/dev/startupfairy/static/data/db_dump/people.json) | [people_sample.json](../blob/dev/startupfairy/static/data/db_dump/people_sample.json) | 1000 |

You can look at the contents of the files on Github or on [Apiary](http://docs.startupfairy.apiary.io/).

### Processing

Processing of files required quite a bit of work. 
We would combine the data into a python dictionary as follows and then use `json.dumps` to output them as JSON. 
 
#### Cities

To get the cities, we would look through Objects and collect some cities, then we would try to find objects
with that city. We had to put some a limitation on cities:
they had to have a state code (meaning they had to be in the US).
Then we would look in Objects for the following:
* Companies in the city
* Financial Orgs in the city
* People in the city

#### Companies

We got the companies from the Objects but it did not have all the information we need.
We made two more requests:
* Fetch funders from Investments
* Fetch employees from Relationships

#### Financial Organizations

We would get financial organization from Objects, and then we would look for investments they made in investments. 

#### People

We would get people from Objects. However, often city property would be empty, so we would go through People
and look at their birthplace. 
We would also try to find their employers and roles in Relationships. 

## DB Models (inserting data into DB after scraping)

After we scraped the appropriate information from the Crunchbase API, we were left with a series of JSON files that contained all of the necessary data we needed to store the information in the database. Once we had these files ready, we wrote a [script](../blob/dev/startupfairy/populate_db.py) to take these JSON files, deserialize them into objects represented in [script](../blob/dev/startupfairy/models.py) using `json.loads` and go through each object one-by-one and perform the following functionality:
* `db.session.add(db_object) # do this for all database records that we want to store`
* `db.session.commit() # this commits our additions to the postgres database`

After this script was run, the data was in the database and ready to go.

## DB Models (querying the DB for information)

Once the data was populated into the database, all that was left was to figure out how to query the data so that we can serve it through our API. We had two special cases for querying data that we needed to cover:
* Query ALL instances of a particular model
* Query ONE instance of a particular model

To do this, we used the following functions respectively:
* `db.session.query(ModelName).all()`
* `db.session.query(ModelName).filter_by(id = <id of model>).one()`

Once these were done, our routes were ready to go and our data was ready to be served.


## Search Capability (back-end)

### Inverted Index Concept

In order to integrate search capability into the website, we first needed to figure out what our inputs and outputs for the search functionality would be. As expected, our inputs can be considered queries which contain 1 or more tokens. 

For example, take the following query: `Elon Musk space`. Our input tokens consist of `Elon`, `Musk` and `space`. Our job is to return the results which have all three tokens, and the results that have _at least one_ token.

What does it mean for a result to contain a token? Well, it means that at least _one_ of the fields (i.e. a word in a string variable) must contain the token. 

A naive implementation would be to search through all entries in the database, check for each token and if there's a match, grab the ID of that database entry; however, the runtime complexity of this is `O(n^2)` which becomes really slow as the number of entries in the database increases - something that we should expect when implementing a website similar to IMDB.

Instead of doing all of our processing during the time of the query, we chose to adopt the **inverted index** model and do some pre-processing. An inverted index is simple: you simply map all tokens in the database to a list of document IDs which they appear in. In laymen's terms, we take every possible word that exists in our database and we map it to a list of database entry IDs (the ID of the model).

Why do this? Well, if you think about it, the runtime to fetch each token in the database now becomes `O(n)` in total. Because we map each token to a list of model IDs, we don't have to do anything but retrieve those model IDs and return them in `O(1)` time. Here is a good representation of `inverted index` idea:

![Inverted Index](http://apple.co/2g1SFA1)

### Building the index

In order to go through with this pre-processing, we first needed to create a model in our database called `Index` - which stored both a token and a list of model IDs. This model would be represented as an entirely separate table in our database. Next, we wrote a script located [here](../blob/dev/startupfairy/populate_index.py). 

This script goes through every field in every model in our database. For each string field, we first strip the string of its punctuation and case sensitivity - this will help make the search functionality more fluid. Next, we go through each word in each field and treat them as our "tokens". We first check to see if this token is already mapped to the current model ID to avoid duplicate results. If not, we append the current model ID to this token's list of model IDs which it appears in.

Once this is done, we then iterate through all of the tokens in our map and create a new `Index` object out of them. Then, we use `db.session.add(<Index object>)` to add each `Index` object and `db.session.commit()` to commit our changes to the database.

### Using the index to fetch search results

Now that we have built the index and initialized everything in the database, how will we get the results? First we created a route in [views.py](../blob/dev/startupfairy/views.py) called `/search/<query_string>`, where `<query_string>` is the string in which the user entered to get search results. Each query string is formatted such that the spaces are translated to `+`s. For example, `Elon Musk` translates to `Elon+Musk`. 

Once the route is hit, we take the query string and do some formatting in order to break the tokens up. This formatting includes:
* Removing punctuation
* Removing case-sensitivity
* Replacing `+`s with spaces

After formatting, we use `query_string.split()` to split the string up into its respective tokens. Next, for each word/token, we query the database using the command `db.session.query(Index).filter_by(token=word).one()` to fetch the `Index` object which maps to that token. 

After this, we do some processing on the results in order to format it into a map that maps the model ID to a list of tokens and a model type. The reason we map the model ID to the list of tokens, and not the other way around, is to make it easier on the front-end logic to display results, considering we have to highlight keywords in the model that were found. We also map to a model type so that it is also easier on the front-end logic to fetch the appropriate route for the given model, instead of a bunch of conditionals to check what type of ID it is.

Once this is done, we combine the results into a list of two dictionaries. The first dictionary contains the `AND` results, results in which EVERY token appears in. The second dictionary contains the `OR` results, results in which at least ONE of the tokens appears in. After combining the results, we return the JSON representation for the user of the route.