# **Top 3 Movies**

Used for getting the 3 top rated movies. This API is called from the Home page and the Profile page on page initialization. It is used to get the 3 top rated movies from the database.

* **URL**

   /home

* **Method**

   `GET`

* **URL Params**

   None

* **Data Params**

   None

* **Success Response**

   Code: 200 

   Content:
 
       {

       m1:"Saw 1",

       m2:"Saw 2",

       m3:"Saw 3"

       }

{String} m1: Top rated movie 1 

{String}m2: Top rated movie 2

{String}m3: Top rated movie 3

* **Error Response**

   Code: ERROR

   Content: `{"ERROR"}`

{String} ERROR

* **Sample Call**

       const req = this.http.get('/home');
       req.subscribe(
           res => {
               var response = res["_body"];
               this.m1 = JSON.parse(response)['m1'];
               this.m2 = JSON.parse(response)['m2'];
               this.m3 = JSON.parse(response)['m3'];
           },
           err => {
               console.log("ERROR");
           }
       );


# **Movie Review**

Used for getting the review and other related information for a particular movie. This API is called from the Movie-Review page on page initialization. 

* **URL**

   /moviereview

* **Method**

   `POST`

* **URL Params**

   None

* **Data Params**

       {

       movie : "The Godfather"
   
       }

{String}movie: Movie name for which review is needed.

* **Success Response**

   Code: 200 

   Content:
 
       {

       budget:6000000,

       site:"http://www.thegodfather.com/",

       genres:["Drama","Crime"],

       des:"Spanning the years 1945 to 1955, a chronicle of the fictional Italian-American Corleone crime family. When organized crime family patriarch, Vito Corleone barely survives an attempt on his life, his youngest son, Michael steps in to take care of the would-be killers, launching a campaign of bloody revenge.",

       rel:"3/14/1972",

       run:175,

       tag:"An offer you can't refuse.",

       production:["Paramount Pictures","Alfran Productions"],

       title:"The Godfather",

       rating:8.4,

       user:5897

       }

{Integer} budget: budget of movie.

{String} site: movie website

{Array of String} genres: genres the move is tagged for.

{String} des: Description of movie.

{String} rel: Release date of the movie

{Integer} run: Number of days the movie ran.

{String} tag: The tag of the movie

{Array of String} production: List of production companies which produced the movie.

{String} title: Title of the  movie

{Integer} rating: Rating of movie on a scale of 10.

{Integer} user: Number of users who rated the movie

* **Error Response**

   None

* **Sample Call**

       const req = this.http.post('/moviereview', {movie:this.name});
       req.subscribe(
           res => {
               var response = res["_body"];
               this.name = JSON.parse(response)['title'];
               this.genres = JSON.parse(response)['genres'];
               this.budget = JSON.parse(response)['budget'];
               this.website = JSON.parse(response)['site'];
               this.run = JSON.parse(response)['run'];
               this.rel = JSON.parse(response)['rel'];
               this.des = JSON.parse(response)['des'];
               this.tag = JSON.parse(response)['tag'];
               this.production = JSON.parse(response)['production'];
               this.rating = JSON.parse(response)['rating'];
               this.users = JSON.parse(response)['user'];
           }
       );


# **Check Movie Watched**

Used for checking if the currently logged in user has watched a particular movie. This API is called from the Movie-Review page on page initialization. 
* **URL**

   /checkWatched

* **Method**

   `POST`

* **URL Params**

   None

* **Data Params**

       {

       movie:"The Godfather",

       username:"ABC"
   
       }

{String}movie: Movie name for which watch status is needed.

{String}username: Username of user.


* **Success Response**

   Code: 200 

   Content:
 
       {

       watch:true

       }

   OR

       {

       watch:false

       }

{boolean} watch: Indicates whether a user has watched the movie or not.

* **Error Response**

   None

* **Sample Call**

       const req = this.http.post('/checkWatched', {movie:this.name, username:this.userService.getCurrUser()});
       req.subscribe(
           res => {
               var response = res["_body"];
               if(JSON.parse(response)['watch'])
                   this.watchStatus = 'Watched';
               else
                   this.watchStatus = 'Add to watched list'
           }
       );



# **Movie Watched**

Used for updating the database that the currently logged in user has watched a particular movie. This API is called from the Movie-Review page when the watched button is clicked.

* **URL**

   /watched

* **Method**

   `POST`

* **URL Params**

   None

* **Data Params**

       {

       movie:"Whiplash",

       username:"ABC"
   
       }

{String}movie: Movie name for which watch status needs to be updated..

{String}username: Username of user.

* **Success Response**

   Code: 200 

   Content: None
 
* **Error Response**

   None

* **Sample Call**

       const req = this.http.post('/watched', {movie:this.name, username:this.userService.getCurrUser()});
       req.subscribe(
           res => {
               this.watchStatus = 'Watched';
           }
       );


# **Update Movie Rating**

Used for updating the movie rating in the database using the rating given by the currently logged in user for a particular movie. This API is called from the Movie-Review page when the rating is clicked. The request JSON has String parameters which are movie and username and rating of type number. The JSON response has rating and users of type number. 

* **URL**

   /updateRating

* **Method**

   `POST`

* **URL Params**

   None

* **Data Params**

       {

       movie:"Whiplash",

       username:"ABC",

       rating: 10
   
       }

{String}movie: Movie name for which watch status needs to be updated.

{String}username: Username of user.

{Integer}rating: rating the user gives to the movie

* **Success Response**

   Code: 200 

   Content: 

       {

       rating:8.3,

       users:4256

       }

{Integer}rating: rating of the movie after user rates it.

{Integer}users: Total ratings the movie has received.

* **Error Response**

   Code: ERROR

   Content: {"ERROR"}

{String} ERROR: Response when an error is encountered.


* **Sample Call**

       const req = this.http.post('/updateRating', {movie:this.name, username:this.userService.getCurrUser(), rating:n});
       req.subscribe(
           res => {
               var response = res["_body"];
               this.rating = JSON.parse(response)['rating'];
               this.users = JSON.parse(response)['users'];
           }
       );


# **Watched Movies**

Used for getting the movies watched by the currently logged in user. This API is called from the Movieswatched page on page initialization. The request JSON has username of type String and the response JSON has array of Strings.

* **URL**

   /watchedmovies

* **Method**

   `POST`

* **URL Params**

   None

* **Data Params**

       {

       username: "ABC"
   
       }

{String}username: Username of user.


* **Success Response**

   Code: 200 

   Content:
 
       {

       movies:["Captain America: Civil War","Coyote Ugly","Logan","The Godfather","The Godfather: Part II","The Hobbit: The Desolation of Smaug","The Shawshank Redemption","War"]

       }

* **Error Response**

   Code: ERROR

   Content: {"ERROR"}

* **Sample Call**

       const req = this.http.post('/watchedmovies', {username:this.name});
       req.subscribe(
           res => {
               var response = res["_body"];
               this.movies = JSON.parse(response)['movies'];
               if(this.movies.length == 0)
  	       {
  		    this.movies = ['No results!'];
  	       }
           }
       );



# **Top 10 Movies**

Used for getting the top 10 rated movies. This API is called from the Trm (Top Rated Movies) page on page initialization. The JSON response has an array of type Strings for the field 'movie'.

* **URL**

   /seemore

* **Method**

   `GET`

* **URL Params**

   None

* **Data Params**

    None

* **Success Response**

   Code: 200 

   Content:
 
       {

       movie:["The Shawshank Redemption","The Godfather","Fight Club","Pulp Fiction","Schindler's List","Whiplash","Spirited Away","The Godfather: Part II","The Dark Knight","Forrest Gump"]

       }

* **Error Response**

   Code: ERROR

   Content: {"ERROR"}

* **Sample Call**

       const req = this.http.get('/seemore');
       req.subscribe(
           res => {
               var response = res["_body"];
               this.movies = JSON.parse(response)['movie'];
           },
           err => {
               console.log("ERROR");
           }
       );