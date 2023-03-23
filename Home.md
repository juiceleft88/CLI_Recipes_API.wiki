# Welcome to the CLI_Recipes_API wiki!
This command-line-interface will allow us to interact with a food recipes API by way of JavaScript and Node.js.

The API we have chosen is theMealDB.com, which features a collection of recipes that can be filtered and searched by category, 
recipe name, recipe id, first letter, random, and a few other ways. We decided to allow the user of our Command Line Interface to search for recipes by category, with the returned list allowing for a selection of a specific recipe which will return all the information for that recipe. We also included a functionality which will save the search history of the user and the results count for each search in a json file. 

To best layout this command line interface, we used 4 main files: cli.js, app.js, api.js, and history.json.

## Initializing the project
We started off the program by creating a package-json file with our project information, and importing all the dependencies needed. Next, we created a Github repository with branches for each member in order for us to collaborate efficiently. Then, we created the shells of the main files that we would need (cli.js, app.js, api.js, and history.json), and started outlining the logic that would need to go into each file.

#api.js
We started with this file in order to create the http connection in order to get the necessary information from the API. We used superagent in order to create the connection with the API, with two principal search functions: getCategory and getRecipe. The getCategory function connects to the URL, with the 'category' string argument replacing the ending portion of the URL, which will return different categories of recipes depending on the input (such as 'Seafood', 'Beef', and 'Goat' categories, among others). Once the URL of our desired category is configured, we request the connection asynchronously using superagent, then return the result body, which contains the list of all the recipes for that category.