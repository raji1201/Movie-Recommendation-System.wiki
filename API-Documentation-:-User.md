# **Sign Up User**

Used for signing up new users. This API is called from the Sign up page on clicking the sign up button. It is used to modify the database to add the new user. The request has email, name, password and verifyPassword of type String. The success and error JSON response have content of String type.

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

* **Success Response**

   Code: 200 

   Content: `{name:"ABC"}`

* **Error Response**

   Code: ER_DUP_ENTRY

   Content: `{name:"DUPLICATE"}`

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

Used for logging in existing users to get their information. This API is called from the Login page on clicking the login button. The request has email, password of type String. The success and error JSON response have content of String type.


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

* **Success Response**

   Code: 200 

   Content: `{name:"ABC"}`

* **Error Response**

   Code: ERROR

   Content: `{name:"ERROR"}`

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

Used for getting the top 3 recommended movies for a particular user. This API is called from the Profile page on page initialization. The request has username of type String. The success response has 3 fields of type String and error of String type.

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

* **Success Response**

   Code: 200 

   Content:
          
         {
          
          r1:"Godfather I",
          
          r2:"Godfather II",
          
          r3:"Godfather III"

          }

* **Error Response**

   Code: ERROR

   Content: `{"ERROR"}`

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

Used for getting the top 10 recommended movies for a particular user. This API is called from the Recommended page on page initialization. The request has username of type String. The success response has movies as array of Strings and error of String type.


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

* **Success Response**

   Code: 200 

   Content:
          
         {
          
          movies: ["Godfather I", "Godfather II", "Godfather III", "Harry Potter I", "Harry Potter II", "Harry Potter III", "Harry Potter IV", "Saw I", "Saw II", "Saw III"]
          
         }

* **Error Response**

   Code: ERROR

   Content: `{"ERROR"}`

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
