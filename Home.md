
Introduction : 

 

We have developed a site that brings together many clinics in three sections (general clinics, beauty clinics and animal care clinics). It aims to serve those looking for medical and cosmetic services by bringing together many clinics and reliable medical centers in one place. The user can browse the clinics available on the site and visit their own sites, and he can book an appointment through the site for a specific clinic. 


HTML/CSS : 
                                            
![Screenshot (2168)](https://github.com/AGamra/My_clinic/assets/95383719/b53d0097-4462-4c82-989a-10a4b0906e45)
                                              Home page

![Screenshot (2170)](https://github.com/AGamra/My_clinic/assets/95383719/6f9d3943-6d49-4f65-8a24-f852a2a06f18)

![Screenshot (2172)](https://github.com/AGamra/My_clinic/assets/95383719/6c1b97e3-6f18-4661-9bcb-3dc279c1a67d)

![Screenshot (2174)](https://github.com/AGamra/My_clinic/assets/95383719/20434d5c-d8dd-4cbf-a92e-979837851a9a)

![Screenshot (2176)](https://github.com/AGamra/My_clinic/assets/95383719/7533cc50-a49e-4ef8-87a9-4efa461b8a82)

![Screenshot (2178)](https://github.com/AGamra/My_clinic/assets/95383719/f8370f7a-64c0-46ad-a3b4-5fb1b7b4ab1e)


#MongoDB

![Screenshot (2183)](https://github.com/AGamra/My_clinic/assets/95383719/0dd6d5c6-78ef-4770-8bde-751520ac96e8)

We have imported the Mongoose library to utilize it in our MongoDB database, which we are hosting on MongoDB Atlas. Our database comprises three collections, namely Signup, Login, and Booking. The Signup collection encompasses fields for name, email, and password, while the Login collection includes fields for email and password. Finally, the Booking collection consists of fields for booking name, service type, date, and time.

Presently, our database is not linked to our application, and we need to establish a connection to enable our application to access the data stored in these collections. By leveraging Mongoose, we can define data models to represent each collection and utilize Mongoose functions to carry out various operations on our database, such as creating, reading, updating, and deleting data.

To establish a connection to our MongoDB Atlas database, we must provide our connection string, username, and password to our application. Once the connection is established, we can begin to query our database and retrieve data from our collections, as well as perform various CRUD operations. By utilizing MongoDB and Mongoose, we can efficiently manage and store our application data, ensuring that it is easily accessible and modifiable.


***


#app.js

![Screenshot (2187)](https://github.com/AGamra/My_clinic/assets/95383719/4a435e43-e629-4979-8d72-e38b4f0ae45e)
![Screenshot (2187)](https://github.com/AGamra/My_clinic/assets/95383719/f255c3b0-1172-46f4-919b-79931cb13457)
![Screenshot (2189)](https://github.com/AGamra/My_clinic/assets/95383719/433895d4-a086-4ba5-b63c-5c726e46117d)

in the app.js we use ejs Template  

install express 

and routing  

The app.js file represents the main application file that is run in a web application. It contains a set of requirements and settings that are defined to run the application correctly. The file includes requirements such as express, path, and LoginCollection, which are called using the require() function.

The application has three main collections (Signup, Login, Booking), which represent tables in the database that are dealt with in the application. Each collection contains a set of variables that hold the relevant data for each collection, which can be accessed using functions such as findOne() and insertMany().

In addition, the app.js file includes a number of other settings, such as determining file and folder paths in the application using the path.join() function, specifying the view engine used in the application using the app.set() function, and dealing with requests and responses from the browser using the app.get() and app.post() functions.

Furthermore, the file includes a number of actions listed in the app.post() functions, such as responding to requests sent from the form filled out on the web page, storing the entered data in the database, and determining the actions required to navigate between different pages in the application.

The application is run using the app.listen() function, which is used to specify the port on which the application is run and enable the application to access the various resources required in the application.


## Group members

Qamra Abdulrhman Almutairi : 440019252 

Rahf turki alsubaiei: 440022571 

Latifa Khaled aljurayyad: 440026321 

Sara mfarh Alshammari : 444013109 
