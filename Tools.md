## Front-end
Our front-end stack consists of the following tools and frameworks:
- **NPM** - A package manager. We use it only to download NPM.
- **Bower** - to manage our front end dependencies such as Bootstrap and React.
- **[React](https://facebook.github.io/)** - one of the hottest front-end JavaScript library open-source library by Facebook.
- **ReactDOM** - React's virtual DOM
- **[Bootstrap](getbootstrap.com)** - Twitter's front end framework that makes it easy to make a responsive website.
- **[Browserify](http://browserify.org/)** - Lets you require('modules') in the browser by bundling up all of your dependencies. Useful for getting React to work because JSX Transformer was deprecated
- **[Griddle-react](http://griddlegriddle.github.io/Griddle/quickstart.html)** - Provides styling and functionality for our tables. Provides pagination for free.
- **React's Chrome Extension** - Makes debugging React a breeze. 


#####NPM
For phase 1, we used NPM in order to install Bower. In the future we may use a task manager such as Gulp or Grunt in order to help make developing faster and less error prone. They're especially useful installing linters to ensure that the code is following a specific style guide.

#####Bower
Bower is a front-end dependency manager which makes it easy to download all of the dependencies to run the front-end of the project. Updating, downgrading, and managing versions of our packages involves just curating the bower.json file. This means we also do not have to push any of our dependent packages onto Github, which has a repository size limit.

#####React
React is actually an open source library by Facebook. We decided to use React because some of our members had already begun learning it on the side. The documentation and quick start guide is somewhat confusing to follow as someone who is a beginner to React. Setting up React is difficult without a package manager. The CDN's that Facebook provides are of the minified scripts, and do not provide any debugging functionality. In fact, the minified React scripts will pop an error to download the non-minified scripts in order to see the full error messages. We also found the distinction between React, ReactDOM, JSXTransformer (now Deprecated) to be confusing.

#####Pip
We used pip in order to install flask. In the future we would like to take advantage of `pip install -r requirements.txt` in order to avoid having to paste a long command from the README. Pip is the PyPA tool that is recommended to install Python packages. This package manager was chosen as it appears to be deemed an industry standard, which helps emulate a real work setting and allows us to install packages easily like a real developer would.

#####Markdown2
We were originally going to use a package called toMarkdown in order to convert the Markdown format of our data into HTML, but this library turned out be incompatible with our tech stack. Instead, we `pip install`ed markdown2 and ran `markdown2` whenever an entity had a summary. We told Jijna templating that this was safe HTML to inject into our code, therefore displaying any related links. However, since we scraped the data from Crunchbase, this means the links are relevant to Crunchbases database. In order to fix this, we will have to massage the data that we have. We may choose not to massage the data either in favor of displaying content more quickly. The downside of not massaging our data will be a decreased user experience. The site will seem "broken" if the user is not aware of how our site is set up.

#####Griddle
Griddle provides sortable tables, pagination, and is built using the React library. Much of the requirements for this assignment are satisfiable using Griddle. We did not want to hardcode a table in this phase since we would have to switch to a dynamic table in Phase 2 anyways.

####Migrating from Phase 1 to Phase 2
In Phase 1 we merely used .json files that were grabbed from the file structure. The filenames contained no space in the names, and . In order to grab the file names, we removed all the spaces. For example, `ElonMusk.json` could be found at `startupfairy.com/people/ElonMusk`. This works for a static site, but not so well for a dynamic website. It is also not as user friendly to not be able to find Elon Musk's details at `startupfairy.com/people/elonmusk`. We want the url to not be case sensitive.

For Phase 2, we changed `views.py`. In `views.py` we were telling Flask to take a json file we passed based on the name of whatever model we were handling. We'd pass that json file to React and allow Griddle-React to handle displaying the information. 

We gave Griddle some configurations and rules to follow in order to display rows and columns that made sense. It does not make sense to display a summary of a person in a table. It also does not make sense to display a list that is hundreds of people long for a city object. Instead, we customize with React in order to display only a few people. That information should instead be displayed in the page dedicated to that object.

Another change we made from going phase 1 to phase 2, was how we choose which information to display. Now that we had a database, we were able to make SQL queries in order to grab information and have React and Flask populate the templates with information. At first we were worried that there would be a potential for SQL injection if we're using the database ID to grab the content, but because we will never be making a POST request with our given API, we decided this was a non issue.


####Migrating from Phase 2 to Phase 3
Since phase 2 we had all of the database information on the production droplet. However, this makes things very difficult for the front end developers on our team since we are not able to see if the database data is displaying correctly. In addition we had an issue with the Flask routes. Once we were able to fix the spaghetti tangle of a mess the import statements within Flask were, we were able to make use of the `create_db.py` and `populate_db.py`. However, `docker commit` on postgres does not save the database information within postgres. In the mean time, we have to always run these scripts whenever we create the docker containers from scratch.

## Back-end

The backend involves the use of the Python microframework, entitled, "Flask". This lightweight framework allows us to use RESTful request dispatching as necessary via the project requirements in further phases. The framework also allows for a lot of flexibility as well as a dev server.

A tutorial on how to use flask as well as install it can be found [here](http://flask.pocoo.org).

We used tools such as Pylint, PyDoc, and autopep8 to make it easier to maintain a consistent style among the Python files.

#### Installing Docker
In order to avoid having to install Postgres on our personal machines, we installed and made use of Downing's Python Docker image and added the rest of our front-end back end stack. Then we pushed the Docker image to Addy's docker hub twice so that we did not have to rebuild the image every time. We pushed the images twice, one tagged as base and the other tagged as latest. Latest will be updated in the future once we define our schema. The use use of Docker also took care of us not having to load in a virtual environment every time we needed to use flask or any other tooling that may require a virtual environment. This in turn has severely sped up the development process lifecycle and has allowed the team to work in better unison knowing that we were all running the same applications necessary to work on the product that we are trying to get out online and on the web.

In order to make development simpler, we built the base container and hosted it on Docker hub so that every person could easily set up their environment.

We ran our TravisCI tests inside docker containers also. When running tests, having our site up was a concern. Using a container strictly for about tests and a container strictly for our main database allows us to have a more robust site.

#### POSTGRES
We used the official POSTGRES docker image to set up our database with. Then we connect to our POSTGRES database using SQLAlchemy. PostGres being an open-source database allows for tremendous growth and will allow for better tools and features to be provided over the course of the years. With over fifteen years of open-source contributions provided to the postgres community, this database appears to be a good fit with a site that's meant to display a vast amount of information on startups.

A problem that arised from our stack was the entity made references to IDs and that do not exist in our database. This is because we only scraped a portion of the crunch base database. We may be working on massaging the data we send into the database so that we reduce the amount of work the front end has to do to make sure the website does not seem broke to the user.

## Embedded Media Services
For this phase we only used Twitter for our details page. Twitter provides an easy to use embedded timeline feed when we provide it the twitter username. If we have on hand the entities' twitter handle, then we are able to use that to display their Twitter feed.

Other useful embedded media services we may be able to embed in the future may be a stock ticker for companies or any other metric to evaluate companies with. Also, the use of other media services such as Facebook and startup pages that are on other mediums of social media may provide very useful information of that respective startup.

Social media has been a great tool in getting data out and quickly as to what companies are up to and what social impact they are exhibiting. Instagram may also be of use as images may provide a plethora of information of what the company is trying to show the media.

If we have time, we would like to use the Google Maps API in order to display the city or location that an entity is located at.

## Planning Poker

Planning Poker was used to provide scrum tools for us to allow the use of determining where time had to be allocated and estimations of how long each activity would take. The estimations appeared to help severely cut down the actual time it took to implement a feature as it felt more surreal with a time sensitive domain. The time to implement each feature mentioned on the Planning Poker scrum board took roughly 3/4 the time of the estimate across the board. Our board can be found [here](http://www.planitpoker.com/board/#/room/39d59f1eb5dc4d889b5d8c680ce14063).