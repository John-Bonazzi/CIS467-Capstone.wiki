# Team GVSU Chat Bot
Clay N., Gionata B., Ryan E.

# Project Description

## Overview

With the increased functionality of websites, and the growing demand for online support in the modern world, automated chat services can be a great opportunity. Having the ability to get  answers to your questions without having to click through pages and pages of Q and A’s is a bonus in and of itself; but being able to talk in layman’s terms like its every day dialogue and receive these answers is what makes online support so appealing. Automating this online support in the form of a Chatbot can be incredibly beneficial to a website or company, specifically for Grand Valley State University’s School of Computing. The intent of this chatbot is to ask the user specific questions to guide them towards a future in a Grand Valley computing related field.

## Languages

The frontend will be written in HTML and Javascript made with the React framework in order to keep the front end modular, interactive, and attractive. It will be hosted with Node JS and opened with npm and react scripts. Amazon Lex will be used as a text recognition for questions with user input. Lex will also give us the necessary tools to communicate the front end with our backend if need be. The backend will consist of a collection of JSON documents that hold the weight of the answers to the presented questions for the chatbot. Javascript will also be used to connect the front end answers and the data from the JSON documents. 

## Frameworks, Libraries, APIs

The React framework will be used in conjunction with our Javascript and HTML to build out the fundamentals of our frontend. React’s basic components will allow us to build a fluid application that will be mobile friendly as well as browser friendly. The React-bootstrap library by UNPKG will be used for styling and user interaction as well as displaying feedback. We will be using the Node.js library to create our server and build out a hostable package. We will be using our personal domains from the CIS department to host our webapp for testing. The Amazon Lex API will be used for natural language processing on user input. Our backend will use JSON files to hold the answer values. The base Javascript libraries will be used to communicate with the backend. 

## Code Repository Organization

### Branches

The master branch will contain the newest code version, but not the most stable. Only code that has been tested can be merged into the master branch, but that does not mean the code itself is entirely bug-free. Before each sprint, a branch will be created; the code in the branch will be tested and polished, making it the most stable version up to that point.
One branch will be used to store data used by the wiki, like pictures that we do not want to host on an external service.
A branch might be created to store files used in a presentation if it is needed.

### Wiki and Documentation

Documentation for the project will be done in two versions: Google Drive files and Markdown files.
Google Drive files will be the first version we work on, as the team can work on them simultaneously. Once the Google Docs are done, they will be slowly converted to Markdown and added as pages to the wiki.
The reason we want to have a Markdown version as well is so that the whole documentation can be found in a single space, the GitHub Wiki section.
For each document in the Wiki, a link to the original Google Doc will be provided.

# Architecture

## Overall Architecture

The user will interact with our front-end to answer a series of questions presented. The number of questions asked will be decided upon setting up the system, and can be later changed from the database settings. Having a precise starting point and ending point will be easier, as we don’t want to create cases where our system asks too many questions and the users simply leave the page because it takes too long. While the final number of questions, and the questions themselves, will be decided in the future by the faculty, we assume between 5 to 7 questions are the “sweet spot” for survey-style questions. 
The database will be stored in JSON format, and the files will be parsed by the client. While not a requirement, it is possible that in the future the application will be expanded to support open ended questions with user-input; in the case that the input is so complex to require a natural language processor, we think of making our app compatible with external services like Amazon Lex. The user-interface will have the ability to display multiple types of questions and answer format.

![Architecture](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Diagram.png)

The web app below shows the direction that our architecture will stem from. The user will be able to directly interact with the web app and answer questions as they are presented.

![Wireframe](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Wireframe.png)

## Database and Knowledge Tree Structure

The original requirements asked for a system that could base the answers on an arbitrary number of previously given answers. Such structure, in a tree graph format, would look like the following:

![Generic graph tree](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Database%20demo.png)

In this example, the final solution “CIS 163” requires experience in programming and knowledge of Java from the user. The structure we are planning on using is based on “tags”, keywords associated with the solutions, the questions and their answers. Before diving into how the database will work, it is important to define some words used in the database:
- Solutions: the set of elements that the system uses to choose the final result to display to the user.
- Questions: the body of the survey that will give the system the data necessary to decide a solution to show the user.

The first things that the database needs are the solutions: to each solution a varying number of tags are associated with a numeric value. After at least one solution has been created, the system will allow for the creation of questions: when a question is made, the system will ask for the possible answers, and to associate at least one tag to the answer.
The questions will be manually organized in levels, representing the depth of a three, so that a question of level 1 can only be followed up by a question of level 2, and so forth.
Once the user selects an answer, the tags associated with that answer are stored and used to decide the next question as the question whose tags best match the tags stored for the user.
Once the user answers the last question the system will do a similar matching to display the best matching solution based on the tags.
If we try to represent the database as the previously shown graph tree, we get something that looks like the following:

![JSON graph tree](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Database%20demo_2.png)

Using this method, it is possible to describe complex outcomes like the case of the “CIS 163” solution without the need to store all the answers given in their entirety.
At least 2 JSON files will be required by the database: one for the questions, one for the solutions.
Each object in the JSON files will have an ID, a name that could be the question (if the object is a question) or the solution’s name (if the object is a solution), a number of tags used by the system to match the best question to ask next, or the best solution to display, and finally the list of answers and their tags only if the object is a question. Following there is a sample of how the solutions’ JSON file could look like:

![JSON sample](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/JSON%20sample.png)

## Development

The webapp portion of the project will be developed locally using Visual Studio and hosted to local host via a terminal for testing until placed on our personal domains. The backend portion will be developed with Visual Studio code with git implemented for easy commits to our repository.

## Test Plan

As mentioned in our code structure and management we will test in the normal agile format. Every card that we create and complete will be tested individually and approved by another team member. Any bugs that arise will be addressed in the same way with a ticket created and action taken. As we near the completion of the project we will put more focus on end to end testing making sure the end user has the intended experience. 

## Non-trivial Requirements

### Web-app

We will be creating a web-app interface to have users enter input to our program and receive feedback on. We will be developing a single page web-app created with React. The web-app will resemble a text chat over mobile and when applied to a mobile interface will look very similar to a messaging app. The goal at the end of the web-app development is to transform it into a Wordpress plug in, or a hosted server Wordpress’ rest API can receive information from. Hopefully the CIS department will then be able to use our Wordpress plug in to attach the web-app to cis.gvsu.edu

### Database

The challenge we encountered in the database part of the project was how to represent a complex, non-binary tree where questions and solutions are based on more than one answer. We wanted to make a system that does not require us to store every single answer the user gives and compare all of them each time a new question, or a solution, is chosen. We think we reached a good point with the system described in the database part of this study.
However, we want to add that during the in-class presentation on Monday, the 16th we received a lot of feedback. Specifically, the fact that using JSON files could become a bottleneck in the system, and that we should look into some other nonSQL database (one student advised to look into MongoDB for example). While we listened to the feedback, we have not reached a conclusion as a group as to whether rethink the database part or not.

# Organization

## Division of Labor

### Clay

I will be assisting in research into what data structures we should use and how we can effectively represent our knowledge tree. My main workload will be creating the front end of the project, aka the web and mobile interfaces for our mobile app. This will take a considerable amount of time seeing as I will begin learning React along the way. Additionally I will be creating an interface to modify the database, an admin portal if you will.

### Gionata

I will be working on the database and data manipulation part of the project, while supporting both Clay and Ryan on the integration process of database and interface. It is possible that I will be contributing in the creation of an administrator’s panel, a web app that allows people to modify the database.

### Ryan

I will primarily be working on the integration between the front-end and the backend and the implementation of any necessary external libraries. I will work heavily with Gionata with the backend while assisting Clay with any necessary parts of the front end.

## Deliverables and Milestones

### Sprint 1

- Basic web interface to display a chat box
- Diving into mongoDB as possible database replacement.

### Sprint 2

- Host the website on a public domain.
- Set up the database
- Convert the program as a plug in (possibly Wordpress)
- Have a demo ready to showcase different types of user inputs.

### Sprint 3

- Integration testing

[Original copy](https://docs.google.com/document/d/1WWi6HeytuWCTvHyRKxLzBktV_HdJF5OJDPMc-c84LP8/edit?usp=sharing)