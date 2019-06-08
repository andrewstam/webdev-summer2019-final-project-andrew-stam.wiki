# CS 4550: Web Development Final Project Wiki
## Created by Andrew Stam
Last updated on June 08, 2019.

The API being used for this project is OMDb (The Open Movie Database), found here: http://www.omdbapi.com/

This API is able to perform searches for movies based on their titles. The summary results section lists up to 10 results found matching that search criteria. On the `/details/{detailId}` page, the details results are shown and display more information about the movie with the given `detailId`, including but not limited to:
* Title
* Release date
* Rating _(G, PG, PG13, R)_
* Runtime
* Director
* Genre(s)
* Plot summary
* Reviews

This code is deployed via Heroku and can be found here: https://andrew-stam-final-project.herokuapp.com/
