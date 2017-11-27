# **Top 3 Movies**

Used for getting the 3 top rated movies. This API is called from the Home page and the Profile page. It is used to get the 3 top rated movies from the database.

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

       m1:"Saw 1"

       m2:"Saw 2"

       m3:"Saw 3"

       }

* **Error Response**

   Code: ERROR

   Content: `{"ERROR"}`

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