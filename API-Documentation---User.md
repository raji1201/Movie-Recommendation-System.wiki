# **Sign up User**

Used for signing up new users. This API is called from the Sign up page. It is used to modify the database to add the new user.

* **URL**

   /signupuser

* **Method**

   `POST`

* **URL Params**

   **Required:**

   `name=[string]`

   `email=[string]`

   `password=[string]`

   `verifyPassword=[string]`


* **Data Params**

       {

       email : "abc@gmail.com"

       name : "ABC"

       password : "abc"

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

Used for logging in existing users to get their information. This API is called from the Login page.

* **URL**

   /loginuser

* **Method**

   `POST`

* **URL Params**

   **Required:**

   `email=[string]`

   `password=[string]`


* **Data Params**

       {

       email : "abc@gmail.com"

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