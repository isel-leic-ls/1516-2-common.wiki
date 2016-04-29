1. Clone the group repo to a new folder.
1. Checkout the phase 2 tag.
1. Use gradle to clean the project.
1. Build project and run tests with gradle.
1. Use gradle to clean the project.
1. Run tests again.
1. Run the application with the `Nothing` argument.
1. Run `OPTIONS` command directly from the console (not from inside the application). Ensure the application ends after showing the available commands.
1. List movies directly from the console. Ensure the application ends after showing an empty list.
1. Start the application without any parameters and execute the following commands from inside the application.
1. Add three movies to the catalog
1. Try to add another without a releaseYear
1. List all movies, for each one of the following options: 
	* `text/plain` - output directly to the console.
	* `text/html` - output to a file.
	* without headers - Sorted descending by the date the movie was added to the catalog.
1. Submit ratings for the first movie added:
	* rating 3 - 1 vote
	* rating 5 - 3 votes
	* try rating 7
1. Show the rating average and the number of votes for each rating value of the previous movie
1. Create two reviews for the second movie, with rating values 1 and 4
1. List all reviews for the two movies using the `text/html` format and the a file output
1. Show the details for the movie with the lower average rating
1. List the 2 movies with higher review count
1. List movies using the `text/html` format and paging parameters top=2 and skip=1
1. List the movies using a page of length 2, going through all the pages, and using the following sort orders:
  * `addedData` - sorted by the date the movie was added to the catalog
  * `yearDesc` - sorted descending by the year the movie was released
  * `title` - sorted by the movie title.
  * `ratingDesc` - sorted descending by the movie rating.
1. Create two collections
1. Add two movies to the second collection
1. List collections, using the `text/plain` format
1. List the movies in the second collection, using the `text/html` format
1. Remove one movie from the second collection
1. List again the movies in the second collection, using the `text/html` format
1. Exit the application.