# API
Full API description is provided on [Apiary](http://docs.startupfairy.apiary.io/)

# Model overview
The website contains 4 models: Company, Financial Organization, Person, and City. 
All of them link to each other:
* Company contains links to Financial Orgs that funded them, People who worked there and city where they are located 
* Financial Orgs link to Companies they funded and City where they are located
* Person links to Companies they work for and City where they are located
* City links to Companies, Financial Orgs, and People who are located in the city


# Challenge of API design
We were faced with a challenge to design the API that met the following constrains.
## Simplicity of use
The API has to be simple to use. Anyone has to be able to figure out how to get the information from it. The less user has to look at the documentation, the more time they can spend on actually building stuff. 
## Simplicity of implementation
The API has to be simple to implement. It should not require us to go out of the way to do it
## Reuse of information
User should be able to use result of one API request as a parameter to another to get more information

# How we met those constraints
## Simplicity of use
Our API is simple to use.
We have 4 models:
* cities
* people
* companies
* financialorgs

For any of those models the way you request information is identical.
* If you call GET /{modelname}, you will get a list of all instances of the model in the fiorm of a json array.
* If you call GET /{modelname} with a string parameter, you will get an instance of a model whose name is equal to the name of the string

## Simplicity of Implementation
For us it is easy to implement because it's a simple request to our database. 
Our Database contains 4 tables, so we query the appropriate one. 
* If there is no parameters, we get all rows and convert them to json. 
* If there is a parameter we only select the ones whose name matches the name field of the table

## Reuse of information
The returned fields link to each other using their names. 
For instance, if you have a json response for a financial org "Youniversity Ventures", you can look through the list of companies it invested in, and query each single one with their name.
