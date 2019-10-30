# Sprint 3 Report
Clay N., Gionata B., Ryan E.

# Intended Progress
For Sprint 3, our plan was to get a working backend where we could connect our front-end, admin page and Mongo database together. We also wanted to have a separation between the admin and user page where the admin will eventually have the ability to update the Mongodb in real time. 

# Progress Reflection
At this point the backend can query the database for all the elements - there is a version of it capable of querying specific elements using one of the two keys (tag/_id), but it’s not currently active as it is easier to test the database using a “find all” function - and can write on the database. The API we are using to connect the database to the backend is called “Mongoose”: as of now we are certain we’ll use it to store elements in the database, as it allows us to define a schema for the database and declare keys and unique/optional elements, which makes it extremely helpful. As soon as we can test the lag between the moment a user requests the next question, and the moment the user can see the question, we will decide if we need to switch over to MongoDB’s own API when reading the database, since it is a fair amount faster than Mongoose. We will still use Mongoose to write onto the database, no matter what we decide to use to read it.
Following is the code used to define the schema:

![Schema](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Schema_s3.png)

The system defined _id is the main key made up of a hexadecimal value, which means it’s hard to use it in an admin page where a human user has to connect questions and answers using their key. Here is where the “tag” comes in: a user-defined unique key that is a twin to the _id field, this way the system can query the database using any one of the two keys, _id and tag.
The question field contains the string that the frontend will display to the user.
The code section at this point is not required, we are trying to move from the idea of storing the “tree-traversing” logic in the database, in favor of more specific questions and/or storing answers and using boolean logic (ANDs and ORs) to determine how the program traverses the tree.
The answer is a Map data list, the format of a map entry will be Map[“answer”]=tag, so that the answers are keys that point to tags, each tag pointing to the next question to be displayed.

Much of the work towards the admin front-end has been in coordination with the backend work on the format of the questions that will be inserted into the database. Currently the admin front-end is able to insert items into the database, however the rules for each question are not being enforced yet. Unfortunately, much of the effort for the admin front-end was spent separating the code from the front-end and getting the admin front-end to run on other machines. The progress towards the admin front-end has been good progress, even if most of the work is just trying to get it to fit in with the other pieces of the project.

The front end still has a ways to go in terms of stylizing the components. But the logic is there to pull from our database and edit components based off of that request. I am using redux to manage the state of the entire app as well as each component individually which means we do not have to manually modify our state, but we have to deal with the confusing nature of how action items and reducers affect our store. The intended progress for this sprint on the front end was to have a floating action button with the ability to pull up a modal that sits on the bottom right hand corner of the screen. The button has been created and has the ability to pull up a modal, however for this sprint i was not able to get it to sit in the lower right hand corner of the screen. 

![Button code](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Button_code.png)

The floating action button component sits in the lower right thanks to importing ‘react-floating-action-button”, we will be studying this code to get our whole container to sit lower right.

![Floating button](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Frontend_sample.png)

# Problems Encountered

One of the problems we tried to solve is how the communication between frontend and backend takes place. We identified the problem as “what kind of information we need to send to the frontend? What information do we get back from the frontend?”. To solve the problem we had to define a clear schema for the database: in our current schema we defined an element, called a tag, whose value is unique throughout the collection. That makes it possible to use it as a key other than the _id element created by MongoDB. Elements in the database have a data structure that contains the answers: this data structure is a map with the answer as key, and a tag as its value. The tag is just the key used as reference to load the next question. 
In our current version, the backend loads the question and the answers, and send them back to the frontend. The frontend sends to the backend the answer provided by the user. At that point, the backend is able to query the database for the next question by going through the map, get the value paired with the key/answer, and use it as the element to query the database for.

Another problem, that we have not solved yet, is the transition from a webapp to a wordpress plug-in: it seems like the whole process of converting a React app to a wordpress plug-in is tricky, as wordpress does not play nicely with React. For that reason, we decided to move the issue to the last Sprint, with the possibility that we will not be able to solve the issue.

Issues had arisen with the progress of the admin front end as well. There have been difficulties getting the front end to work on other machines as well as getting all of the code into source control. Most of the work for the admin front end has been focused on differentiating it from the user front-end and getting React to work on more than one machine. Troubles with Git and the inexperience with React has contributed to these hurdles. Even with these difficulties the Sprint goals were reached. 

The main issues encountered in the front end had to do with getting our components to sit in the correct part of the screen as well as ‘float’ if a user scrolled as described in the progress section. I spent many hours attempting to understand how components would have such properties and how to apply them to the rest of my items. Another issue encountered was importing and using icons. As react and server side javascript are new to me, I am continually learning and understanding. However, the use of images and icons continues to escape my understanding.


# Project Progress
Overall the progress of the project is going well. The main change to note is that the official connection of the front-end to the backend has been moved from Sprint 3 to Sprint 4. This will not impact the final deliverable of the project. Also due to the significant progress of Sprint 1 and Sprint 2 towards the front-end, the admin back-end has been changed from a backlog item to something we can currently work on. Ryan has been assigned to this and this work will be tracked as normal. The backend portion of the project is coming along well, and everything should be delivered as per the burn down chart below.

The front end is making slower progress than expected visually, but has exceeded my expectations for how we would connect it to the backend. I am very happy we connected the two before most of the components had been built out so we can correctly format our components for future use.


# Update of Burn Down Chart and Future Sprints

List of Sprints 3 - 6 (Sprint 1 - 2 on [Sprint 1 report](https://github.com/GionataB/CIS467-Capstone/wiki/Sprint-1#update-of-burn-down-chart), no changes have been made there):

## Sprint 3 
- ~~Setting up the backend~~
- Connect frontend and backend -> moved to Sprint 4
- ~~Pull data from the database~~

## Sprint 4
- Connect frontend and backend <- moved from Sprint 3
- Begin integration testing with testing units made in Sprint 3
- Create testing units for frontend and backend connection
- Resolve bugs and significant problems in the backend and database

## Sprint 5
- Continue integration testing with testing units made in Sprint 4
- Connect frontend and backend
- Begin displaying information pulled from the database in the frontend/chat box

## Sprint 6
- Users should be able to go through the whole program and get a result
- Complete testing
- Resolve all major bugs
- Begin resolve minor bugs

## Burn-down chart

![Burn-down chart](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/burndown_chart_s3.png)
As of the 19th, most of the work for Sprint 3 was done and we started working on Sprint 4.

# Conclusion
Overall, the project is going at a good pace. Much work was accomplished on the backend this sprint. All of Sprint 3 has been spent working towards the project and the final product. The main hiccups have been issues with GitHub and the learning hurdles of React, but we were able to solve them. Now that we are progressing through planned sprints we are seeing more payoff than the learning and planning curves of both Sprint 1 and Sprint 2.