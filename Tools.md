## Front-end

Our front-end stack consists of the following tools and frameworks:
- **NPM** - we use this package manager to install Bower to manage our other front-end back end frameworks. In the future we may use a task manager such as Gulp or Grunt in order to help make developing faster and less error prone. They're especially useful installing linters to ensure that the code is following a specific style guide.
- **Bower** - to manage our front end dependencies such as Bootstrap and React.
- **React** - one of the hottest front-end JavaScript library open-source library by Facebook.
- **ReactDOM** - React's virtual DOM
- **[Bootstrap](getbootstrap.com)** - Twitter's front end framework that makes it easy to make a responsive website.
- **[Browserify](http://browserify.org/)** - Lets you require('modules') in the browser by bundling up all of your dependencies. Useful for getting React to work because JSX Transformer was deprecated
- **[Griddle-react](http://griddlegriddle.github.io/Griddle/quickstart.html)** - Provides styling and functionality for our tables. Provides pagination for free.
- **React's Chrome Extension** - Makes debugging React a breeze. 

###React
React is actually an open source library by Facebook. We decided to use React because some of our members had already begun learning it on the side. The documentation and quick start guide is somewhat confusing to follow as someone who is a beginner to React. Setting up React is difficult without a package manager. The CDN's that Facebook provides are of the minified scripts, and do not provide any debugging functionality. In fact, the minified React scripts will pop an error to download the non-minified scripts in order to see the full error messages. We also found the distinction between React, ReactDOM, JSXTransformer (now Deprecated) to be confusing.

###Griddle
Griddle provides sortable tables, pagination, and is built using the React library. Much of the requirements for this assignment are satisfiable using Griddle. We did not want to hardcode a table in this phase since we would have to switch to a dynamic table in Phase 2 anyways.


## Back-end


## Embedding Media Services

### Twitter
We use the Twitter embedded widget for our detail pages. If we have on hand the entitie's twitter handle, then we are able to use that to display their Twitter feed.

Other useful we may be able to embed in the future may be a stock ticker for companies or any other metric to evaluate companies with.