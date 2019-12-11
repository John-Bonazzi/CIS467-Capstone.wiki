# Final Report
Clay N., Gionata B., Ryan E.

# Abstract
The GVSU Exploration Bot is a chatbot designed to guide users through a series of GVSU Computing question with the intent to guide them towards a future in computing. 
This chatbot will present multiple types of questions and display a result of GVSU classes tailored to the answers given. 
Users will undergo a guided session of these questions and answers to get suggested classes. Additionally, administrators will have the ability to add and remove the questions asked with an admin tool.

# Introduction
The project is divided into three parts, as that is the number of members in the group. A part was assigned to each member:

 - Clay Negen: Website’s chat box
 - Ryan Eisenbarth: Website’s admin portal
 - Gionata Bonazzi: Server and Database

The most important aspect of the project is the chat box, as that is the main project’s representative. 
The experience as a whole resembles a survey where the user provides answers taken from a predetermined set of answers provided and, at the end, a special card is shown in the chat box; for example, the card could be a course with its description taken from the GVSU course catalog, and provides a link to redirect the user to a page with more information on the course.
We believe that for people, current students and future students alike, this whole process represents a good starting point in the case their ideas about their education’s pursuit is not clear.

The admin’s portal can be described as a work-in-progress that was not originally part of the project.
We started working on it when it was clear that a guided tool for adding or removing items would be needed for the less tech savvy: no coding or understanding of file formats, like JSON, are required. Instead, a card is shown with a few blank spaces to fill, similar to a sign-up form usually seen in websites.

The server was created to pull information from a database and feed it to any website connecting to it.
It provides a variety of tools that abstract many database queries, and puts limits in place for the operations that can be done on the database. While it limits the database operations a website can do, it does not force a website to undergo a certain path. How the “exploration” experience goes is entirely up to the website; the server is a tool that does not limit its use to certain, very specific limits, but instead is flexible and accommodates changes easily.

# GVSU Exploration Bot

## Project Video

[![Video link](http://img.youtube.com/vi/MrGrGU1d7xE/0.jpg)](https://youtu.be/MrGrGU1d7xE)

[Download](https://drive.google.com/file/d/1RTcvSWwO0IQTTmBpQAjbhr25ivwUhHeL/view?usp=sharing)

## User Front-End - Clay Negen
When starting the creation of the front end, I had no knowledge of web development or anything of the nature. After 6 sprints and a completed project, I have learned so much about Web Development, API’s, hosting, and so much more. As described before, the front end appears as a chat-like window in the lower right-hand corner of the screen and acts as a question / answer guide that results in a recommended CIS course. 

![Chat Box Question](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Final%20Report/Chat_Box_1.png)
![Chat Box Showing Description](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Final%20Report/Chat_Box_2.png)
![Chat Box Button Icon](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Final%20Report/Button_Icon.png)

The front end is written in React which uses JavaScript and JSX to create and place components within the webpage. It uses Axios for our requests to the server, and returns those to our Redux Store. The state of the front end is managed by Redux. Redux is a predictable state container which allows for consistent management of state. Events that happen in our components are turned into ‘actions’ which are dispatched (using Axios) to a ‘reducer’ which in turn tells our ‘store’ how the current state should be updated. Implementing Redux posed a challenge, but once the overhead is all set up it’s an amazing tool for managing our state and reducing our requests to the backend into State changes.

Upon mounting, the components ask the database for the requested element and maps it to our state. With this state we are able to map parts of each JSON object to a part within the component. By combining all of these requested elements into our state, we can dynamically shape our front end to read / act exactly how we ask it to. Upon selecting an answer, the front end makes another request with the new information provided by passing the “Answer” part of the state into the request. This in turn activates our reducer and maps the new state (the new element returned) onto our chat window. This method of getting new elements allows the survey portion of the window to basically build itself by correctly implementing elements into the database. Correctly implementing new elements into the database is done through the Admin Front-End.

### [Link to the User Front-End](https://salty-shore-58080.herokuapp.com/)

## Admin Front-End - Ryan Eisenbarth

The admin front-end became a part of the project that allowed me to grow familiar with React and develop a meaningful tool for this project. The main purpose of this tool is to allow any admin to modify the database with no programming knowledge. This goal was achieved through a simple UI shown below.

![Admin Main Page](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Final%20Report/Admin_1.png)

This is the main page that will greet the admins upon connecting to the tool. This appropriately displays the current questions and classes that are a part of the database. The admin has the option to delete any of the current questions with the red X. The intent was to make this UI as easy to understand and use as possible.


![Admin Add Element](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Final%20Report/Admin_2.png)

The submit form is accessed with the add question button at the top of the page. The form shown above will appear and give the admin the opportunity to communicate to the database through our server back-end. The structure of each entry is not simple and a strict entry form has to be followed to add the question correctly. Since the database is set up as a linked tree, each question needs to be linked to a question before and a question or course after it. This can be shown with the link input field. Each DBref attaches an answer to it’s child node. Type is used to indicate what kind of entry the child node is. The question input form will display the intended question and the tag can be used as an admin administered ID for each question. Overall the admin-side gives admins the necessary tools to create a set of questions perfect for the front-end.

## Server Back-End - Gionata Bonazzi

Writing code for the server allowed me to explore new technologies: cookies, sessions, CORS, hosting services, NoSQL databases, the code base quickly became a sort of playground for me to explore new possibilities, and learn in the process.
The server started as a plain Node.JS application that connected to the database and then expanded with the Express web framework to define different routes inside my application.
Initially, instead of a database I tried to save data into JSON files stored locally with the source code, but talking it out with my peers I received good advice and settled for a free-to-use solution: MongoDB. 

MongoDB is a NoSQL database that stores data in a format called BSON, or Binary JSON, and provides a nice cloud-based solution called MongoDB Atlas that comes with a neat interface to inspect and edit the database.

To accommodate basic CRUD (Create, Read, Update, Delete) operations, I changed the source code for the server to become a RESTful app, meaning code that supports one, or more, HTTP request types.
The types of requests supported by the server are four: GET, POST, PUT and DELETE.

- The GET request, as the name implies, is used to request something from the server, for example an element from the database, or all the elements from the database.
- The POST request is used to store data into the database, providing functionality to store a single element, or multiple elements at once into the database.
- The DELETE request is used to delete one or more elements; while it is possible to delete all the elements from the database, that should be done only for testing purposes.
- The PUT request is the only request that is not currently being supported by the website, allowing the requester to make changes to parts of an element in the database.

Cookies are supported and can be toggled on/off, they provide short-term storage of data that can be used in a variety of ways: do something special when a user connects for the first time, restore a session if a user disconnects, store a record of all answers provided, and so forth.

Finally, the server comes with documentation that serves as an instruction manual: currently the manual has been used by Ryan to get information on the syntax to use to create requests.

Both the server and its documentation have been hosted online.
The server is currently hosted on the Heroku platform and my GitHub dev branch is connected to it, so that every updated code pushed to the branch is then pushed on Heroku, allowing my teammates to always work on the most up-to-date version of the server without worrying about pulling code, installing dependencies, and running locally.
The documentation has been generated with the JSdoc compiler in the form of a website and hosted on an Amazon Web Services S3 Bucket: comments have been further formatted with html to look nice (code samples, lists, etc…).
The documentation can be accessed by anyone just by connecting to the server’s root address, and they will be redirected to the documentation’s website.

### [Link to the Server](https://nameless-depths-96465.herokuapp.com/)

# Software Engineering Code of Ethics and Professional Practice

### 1.1 Contribute to society and to human well-being, acknowledging that all people are stakeholders in computing

This principle embodies the core of this project because of its intent on inclusion. THe point of this project is to show that Grand Valley has something to offer people no matter their current situation. This application is contributing directly to society by showing people that they can take night classes if they work during the day, or they can switch majors if they have a little background in computing. Everyone has opportunity in computing.

### 1.6 Respect privacy

Both front-ends do not make use of cookies, nor store user information in any way: any person connecting to the website is anonymous to the system. The server provides cookies support, but that can be toggled on/off, does not store any IP address, nor has storing capabilities for any kind of user-originated information. However, the platform used to host the source code keeps a log of requests and user-agents, but the log gets wiped after a set amount of time has passed and is used only as a helper for diagnostics in case the server crashes or bugs are found.

### 2.3 Know and respect existing rules pertaining to professional work

With this principle in mind, this project was designed using the latest techniques and tools. React, JSON, Git, and JavaScript were all used because all of these tools are industry standard of today. This project wanted to use the latest and most relevant tools of today in order to respect the current development environment. Since most of this project is more of a proof of concept it is important to respect the future developers by using relevant tools they can also pick up and use.

### 2.4 Accept and provide appropriate professional review

The decision on using a database, and what database to use, was entirely based on a review we received during the feasibility study. We also had weekly meetings together as a group to review our parts and provide feedback on what to change and what to keep.

### 2.6 Perform work only in areas of competence

This principle was upheld throughout the development of this project and can be reflected in all of our journals. In all of the early journal entries there can be “research” or “learning React” found throughout. The time was taken to become competent in the development environment before the product was produced.

### 2.9 Design and implement systems that are robustly and usably secure

The security of this project can be seen in multiple ways. The first way was through the design of not collecting user information, thus eliminating the need to secure user data. The second was through our use of the highly secure MongoDB system. By using well-known and established tools the user and developers can be assured that all sensitive data is secure. If the database needs to be accessed, it can only be changed in ways our backend system allows. 

### 3.3 Manage personnel and resources to enhance the quality of working life

This principle can be seen through all of the teamwork that was displayed throughout the development process. Every team member brings unique knowledge and experiences to the team and that needs to be used as a resource to fully utilize and enhance the potential of the project. When something needed to be done with the database Gionata was contacted, or if there was a question about the admin side Ryan was asked. Everyone offered their time and talent to create a better working environment.

### 3.5 Create opportunities for members of the organization or group to grow as professionals

Each one of us took upon ourselves a part of the project, and were given freedom on the technologies to use. Gionata used his part as a growth experience and used new technologies or frameworks that he never used before. Having to meet the requirements, along with the intellectual freedom provided has been an important experience that gave us a sneak peek of what means being a professional; doing research to solve a problem, provide documentation for your peers and colleagues, test code often, and keep track of your progress through a journal. 

# Teamwork Reflection

## Clay Negen

It was tough for all of us having incredibly busy semesters, trying to communicate and decide who would do what. But we managed to get everything sorted out relatively quickly into the project and each made tremendous progress on our own sections. Overall I’m happy with the way the project turned out considering we had little to no direction on where to go with the project specifics, and I think this could be picked up by a future group and turned into something really professional and useable by the CIS department here at Grand Valley.

## Ryan Eisenbarth

The biggest issue that I had was the lack of knowledge of React. Due to this we needed to rely more heavily on each other in the early sprints of project. This coupled with the early vague project specifications of the project led to a slow start. By the end of the busy semester however, we were able to pull together as a team and work with each other in a way to meet all of the project specifications. I am confident that this project is in a good spot for others to continue on with in the future. 

## Gionata Bonazzi

For starters, none of us had prior experience in web developing. We had to pick up technologies like NoSQL databases, the language, as well as frameworks like Express and React, along the way. Communication has been somewhat lacking, but we kept a weekly meeting to see and discuss our progress. Not all requirements were clear at the beginning, and many changes have been made around the middle of the semester. The final product is not perfect, but provides a good skeleton that could be picked up by a future group and be expanded upon.

# Conclusions

In conclusion, the project was a ton of fun to work on and watch it come to life as we each completed our parts. The backend has incredibly functionality thanks to Gio, the front end looks smooth and works well thanks to Clay, and we are able to make this an amazing time saver thanks to the Admin side created by Ryan. 

We were asked to create this project as a proof of concept, and we really succeeded in showing that it could be done. After everything has been said and done, I think we all would have changed a few things on the tools we used and how we implemented. However, we made use of really powerful, current technology and its apparent in the quality / smoothness of our final product. We are excited to see where this could go in the future and would love to see it implemented by the CIS department.
