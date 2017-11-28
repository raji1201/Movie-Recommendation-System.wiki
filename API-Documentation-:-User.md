# **Sign Up User**

Used for signing up new users. This API is called from the Sign up page on clicking the sign up button. It is used to modify the database to add the new user.

* **URL**

   /signupuser

* **Method**

   `POST`

* **URL Params**

   None

* **Data Params**

       {

       email : "abc@gmail.com",

       name : "ABC",

       password : "abc",

       verifyPassword : "abc"

       }

   {String} email: Email of user

   {String} name: Username of user

   {String} password: password of user

   {String} verifyPassword: password of user



* **Success Response**

   Code: 200 

   Content: `{name:"ABC"}`

   {String} username: username of user. 

* **Error Response**

   Code: ER_DUP_ENTRY

   Content: `{name:"DUPLICATE"}`

   {String} name: If the user already exists in the database, then MySQL gives an error. That error is caught and correspondingly a DUPLICATE output is sent back. If the two passwords do not match a output of NOTEQUAL is sent back to show that the passwords do not match.

* **Sample Call**

       const req = this.http.post('/signupuser', formData);
       req.subscribe(
           res => {
               var response = res["_body"];
               var name = JSON.parse(response)['name'];
               if(name == "DUPLICATE")
                   this.router.navigate(['/']);
               else
                   this.router.navigate(['/profile', name]);
               this.userService.setUserLoggedIn(name);
           },
           err => {
               console.log("ERROR");
           }
       );


# **Login User**

Used for logging in existing users to get their information. This API is called from the Login page on clicking the login button. 

* **URL**

   /loginuser

* **Method**

   `POST`

* **URL Params**

    None

* **Data Params**

       {

       email : "abc@gmail.com",

       password : "abc"

       }

   {String} email: email of user

   {String} password: password of user



* **Success Response**

   Code: 200 

   Content: `{name:"ABC"}`

   {String} name: success response containing the username. 


* **Error Response**

   Code: ERROR

   Content: `{name:"ERROR"}`

   {String} name: The word ERROR is sent back signifying that there was some mistake in either email or password and should be rechecked.

* **Sample Call**

       const req = this.http.post('/loginuser', formData);
       req.subscribe(
           res => {
               var response = res["_body"];
               var name = JSON.parse(response)['name'];
               if(name == "ERROR")
               {
                   alert('Login unsuccessful');
                   this.router.navigate(['/']);
               }
               else
               {
                   this.router.navigate(['/profile', name]);
                   this.userService.setUserLoggedIn(name);
               }
            },
            err => {
                   console.log("ERROR");
           }
       );


# **Top 3 Recommended Movies**

Used for getting the top 3 recommended movies for a particular user. This API is called from the Profile page on page initialization. 

* **URL**

   /reco

* **Method**

   `POST`

* **URL Params**

   None

* **Data Params**

       {

       username: "abc"

       }

   {String} username: username of user

* **Success Response**

   Code: 200 

   Content:
          
         {
          
          r1:"Godfather I",
          
          r2:"Godfather II",
          
          r3:"Godfather III"

          }

   {String} r1: Top recommended movie 1

   {String} r2: Top recommended movie 2

   {String} r3: Top recommended movie 3



* **Error Response**

   Code: ERROR

   Content: `{"ERROR"}`

   {String} name: response when an error is encountered

* **Sample Call**

       const req1 = this.http.post('/reco', {username:this.name});
       req1.subscribe(
           res => {
                var response = res["_body"];
                this.r1 = JSON.parse(response)['r1'];
                this.r2 = JSON.parse(response)['r2'];
                this.r3 = JSON.parse(response)['r3'];
           },
           err => {
                console.log("ERROR");
           }
       );


# **Top 10 Recommended Movies**

Used for getting the top 10 recommended movies for a particular user. This API is called from the Recommended page on page initialization. 

* **URL**

   /recommended

* **Method**

   `POST`

* **URL Params**

   None

* **Data Params**

       {

       username: "abc"

       }

   {String} username: username of user

* **Success Response**

   Code: 200 

   Content:
          
         {
          
          movies: ["Godfather I", "Godfather II", "Godfather III", "Harry Potter I", "Harry Potter II", "Harry Potter III", "Harry Potter IV", "Saw I", "Saw II", "Saw III"]
          
         }

   {String[]}: response containing the array of recommended movies

* **Error Response**

   Code: ERROR

   Content: `{"ERROR"}`

   {String} response containing error

* **Sample Call**

       const req = this.http.post('/recommended', {username:this.name});
       req.subscribe(
           res => {
               var response = res["_body"];
	       this.movies = JSON.parse(response)['movies'];
	       if(this.movies.length == 0)
  	       {
  	           this.movies = ['No results!'];
  	       }
  	    },
	    err => {
	        console.log("ERROR");
	    }
       );
