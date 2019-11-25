# Sprint 5 Report
Clay N., Gionata B., Ryan E.

# Intended Progress
We intended to reach full connectivity between the two front-ends and the backend, and migrate the database to a local host and store it on the same machine running the backend.
A really important requirement tackled on this Sprint was supporting multiple-choice answers, and to ideally have it working by the end of Sprint 5. Another requirement that we wanted to work on was to make the code more modular, and separate non-connected logic in separate files, to make the code easier to maintain in the future. At this point, not much testing needed to be done, as the core modules have already been went through a few Sprints and testing.
Finally, this Sprint was all about making so to have a running version of the app, with all parts working together.

# Progress Reflection

## Gionata Bonazzi
The back-end went through a much needed refactoring. The idea behind the refactoring was “modular code”, in this case to separate things like REST requests (routing/connectivity), from CRUD functions (querying/database management). Fortunately, the refactoring has been extremely quick, and all the code has been tested, making this requirement effectively reached as of the end of Sprint 5. Ideally, the CRUD functions would not care about requests, responses or the protocol used, and the REST requests would not care about the queries.

An example of this refactoring can be seen in the following comparison:

![Original_code](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Original_code.png)

In this example, we can see that all elements are connected together: the two CRUD functions (findOne and findById) both use elements that are part of the REST request (res). If some changes have to be made in the way the server handle the REST request, chances are the programmer will have to make changes in the CRUD functions as well. Now, the refactored code is:

![Refactoring_1](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Refactoring_1.png)
![Refactoring_2](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Refactoring_2.png)

The new code has been separated, the REST request  (get) can be changed without having to change the CRUD request (getNextElement), and the opposite is true as well. The only important part is to write the correct callback function in the REST request.

The biggest hurdle I have faced in this Sprint was supporting multiple-choice answers, as that required new logic, and database objects, made ad-hoc to solve this specific problem. Currently, the server supports for the creation of a list of “requirements”, meaning an array of _id, each corresponding to an answer. The requirements is not forced server-side, but the functionality of creating this list is provided, and for now it is possible to force the requirements in the front-end. 

If in the future we feel like we want to force the server to validate the requirements, I’ll make the change. It is also possible to store multiple answers, and every one linking to the same next question: that is useful if we want to create a question that requests the user for more information (like courses taken), but then we want to display the same question after, no matter the answer. For all I described, I had to create two new sub-documents, that can be seen in the code snippet of the schema:

![Link_schema](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Link_schema.png)
![Content_schema](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Content_schema.png)
![Answer_schema](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Answer_schema.png)

The linkSchema is basically an object that manages the reference to the next element, and the contentSchema manages the data contained in an answer. At a higher level, we have the answerSchema, that contains an array of contentSchema (to allow for multiple answers) and an array of linkSchema. Why do we store an array of linkSchema? The answer to that is to be found in the requirements of the project: if we have an answer that always takes you to the same question, we wouldn’t need an array; however, if we want to make it so selecting an answer takes you to a question based on other answers given prior to that, we need to make it so that one question, or a set of questions, can take you to different links at once (stored in an array).

The top-level schema, AKA the parent schema, is defined as follows:

![Question_schema](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Question_schema.png)

Logically, the schemas are connected this way, from top-down: QuestionSchema =[answerSchema] => ([contentSchema], [linkSchema]).

Other enhancements have been made to the queries provided by the server: things like updating an element with new fields, or deleting fields from one element, deleting fields from all elements, these are a few new functions supported by the server.

Another cool thing I was able to do for this sprint was the creation of session memory storage: now whenever an user-agent connects for the first time, the server begins storing data exclusive to that user-agent. The data is then stored in memory until the user-agent ends the chatbot experience (meaning the user reaches the end of the questions), or is idle for a specified amount of time (meaning the time between requests goes over a time limit, right now is 5 minutes). Using session data, I am able to show a special message if the user connects for the first time, and I can also store a few information about the session that allows me to restore the session in the case the user reloads the web page, or closes the browser web: as long as they reconnect in 5 mins, the server will restore their progress.
Unfortunately, that also means that a user won’t be able to restart the chat without first completing it, but I think that’s a front-end problem: I can restart a session, I already have the code for it, but the front-end must support some kind of “restart” button to send the server the message to wipe the session clean.

## Clay Negen
With all of us focusing on the get request error, I was not able to make the extra improvements to the front-end i was hoping to make. However, I was able to complete my goals for this sprint putting in extra work at the end of the sprint. The Get request was the majority of my focus because without it working, i was not able to populate the necessary fields on the front end and the app would crash. Once we finally got it working, I was able to make improvements to the UI. The pop up window is now located directly on the floating action button as we have been working for. Additionally it no longer brings up the grey background that distracts from the rest of the website. It looks and feels much cleaner. I was really hoping to get the new progress bar implemented this sprint, but I was not able to get a stable version working so it has been backlogged for the next sprint.

![Front_1](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Front_1.png)
![Front_2](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Front_2.png)

Overall the front end is making good progress with all things considered. I am the only one working on the front end so having to deal with issues like the get request error really dampens my progress as far as styling goes. But the functionality is there so I have really high hopes for the front end before the project deadline is upon us.

## Ryan Eisenbarth
Overall, the progress for the admin side of things was much slower than expected this sprint. Issues that will be detailed later have pushed back a little work into the Thanksgiving holiday sprint. Most of the work being done on the admin side of things was to fix the status 200 issue where the admin would work properly on Postman and node.js but not in React. After collaborating with Gionata, we have crafted a solution that required changes on both sides (admin and backend). We created a new way to contact the backend that will circumvent the issues that React has been posing. The admin side can now properly contact the backend and perform the three necessary actions of getting the questions, posting a new one, and deleting a question. Thanks to Gionata’s changes, the admin-side of things will run much smoother and will be on track to completion. Another change made to the admin was to enforce what parts of the questions can be submitted. 

![Admin_1](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Admin_1.png)

Now when clicking the add question button, all the required fields will display and for the user to input. After clicking the add question, a POST request will be sent to the backend to add the question to the database. Overall, the progress was slow but the required parts of the admin have been completed.

# Problems Encountered

## Gionata Bonazzi
A big problem I faced during refactoring was the logic for the GET request from the user-side front-end. Initially, I was given two elements from the request: the question ‘tag’ (as the unique key in the database), and the answer provided. With those two pieces of information, I would query the database to get the ‘link’ portion of the selected answer. Then, I would query the database one more time using the ‘link’ to get the new question, put it in the response message, and send it back to the front-end. Unfortunately, once I moved the query code in a separate module, something with the complex selection syntax I was using was returning null objects from the database. Initially, I started working on a fix for this ‘double-query’, but in the end I figured out that the best way to solve this problem is to simplify the query altogether: now, the GET message contains only one piece of information, the ‘link’; with that, I can query the database to get the next question. With this, I am able to get the same result as before, in less than half the lines of code, half the time, and working even when put in separate modules.

Another problem related to refactoring is how node.js handles asynchronous events: when writing queries, I would return the database element, or throw an error; then the function caller would get the returned value, and send it back as a response. The logic is sound, and that’s how I have always understood, and worked with, functions. Unfortunately, due to the asynchronous nature of Node.js, I saw that the server would send back a null response; with a bit of testing, I found out that the server was executing the code to send back a response before waiting for a return value from the query function. To solve that I had to look more in-depth how to use “callback” functions instead of returning a value: basically, the callback function is a function called inside a function, so that everything gets executed in a sequential order without mishap.

Finally, for some of the most complex queries I had to dive a bit deeper into mongoose, straight to the source and work with MongoDB native queries for some things like deleting a specific field but keeping the rest of the element intact.

## Clay Negen
The biggest problem I faced was attempting to fix the GET request issue. I really needed it to get fixed because the main goal this spring was to ditch my backend I was using for testing the front end and implement Gio’s. It didn't go very well because of the get request issue: none of the correct information was getting passed to our reducers, so nothing was getting mapped to state which resulted in the app crashing. This caused me to switch my focus from improving the front end and help with the other issue.

Another issue I ran into was implementing the new progress bar. What our sponsor asked for was a progress bar that would show the current out of total, with an emphasis on total to keep user attention. I am working on implementing a new library, ‘material-ui’ and it was difficult working with components created with this library. Overall this was a sprint altering issue for me and i will have to push back the progress bar to the next sprint

## Ryan Eisenbarth

The major issue that was encountered was an issue with the admin/front-end contacting the backend. By the end of the sprint Gionata and I were able to resolve this issue, but it did hinder progress throughout the sprint. The main issue we were having was connecting the admin/front-end to the backend. When we attempted to connect to the backend a 200 Response was given but the data field remained null. The 200 response threw us off the trail for a while and as a result the expected time it would take to fix this issue was underestimated. After connecting to the api successfully with Postman, nodeJS Fetch, and nodeJS Axios, we eventually concluded it to be an issue specific to React. After further investigation into the backend, we found that the server was returning a 200 response even if there was an error thrown. This led us to finding out that React was not sending any sort of body in the GET request. After changes to both ends, we were able to send requests using params instead of the body. Overall this issue was much more problematic due to its misleading nature and our inexperience with React.

# Project Progress
The back-end side of the project is going rather well, and we are on time with our schedule.
Unfortunately, both front-ends development have been side-tracked by the request problem, which has been solved, fortunately. Because of that, we decided to support only the most important HTTP requests admin-side, those being GET (one or all), POST (one), and DELETE (one).

The rest of the things that are supported by the server will not be supported by the front-end web pages, as we do not believe to have everything ready for Project Day.

# Update of Burn Down Chart and Future Sprints

## Burn-down chart

![Burn-down chart](https://github.com/GionataB/CIS467-Capstone/blob/Wiki_Files/Sprint%205/Burn_chart.png)

# Conclusion
This sprint was one of the most important ones because we are finally seeing everything connect and come together for the final sprint. The progress for this sprint has been a little slower than expected, but the overall progress has been good. The projected deliverables for this project have not changed. As previously mentioned, it is exciting to see the work coming together, and we hope to have room in the next sprint for any enhancements possible. Possible enhancements that we are considering will be improved UI for both the front-end and admin-side. The team has been working well this sprint in their communications, deliverables, and their ability to craft solutions together. The final sprint will wrap up the rest of the project into a final product ready for presentation. 