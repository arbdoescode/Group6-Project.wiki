# Week 1
## First dissusion with the team
Presented the idea of the project which was **Web API for a Postal firm**, decided the languages we were going to use for frontend backend and how to set up our database.
## Technology we decided to use
As a team we agreed to use **ReactJS** for frontend, **C#** for backend and set up our database with **Azure** or **SQLite**

***

# Week 2
## Work seperation
As the team leader I split the tasks for this project. Xhoi Muca and Vanesa Myftari will be in charge of the frontend, me and Romeisa Aliu will be in charge of the backend, and Pellumb Sina will keep records of all our meeting and report every week our team progress, the 6th guy was not present in any of the meetings our classes. 

***

# Week 3
## Database setup
I decided to create the database with Azure, cause it was free for students and I will be able to monitor all my teams work, instead of exporting and importing sql files in local databses
## Creation of backend architecture
Backend will be developed with C# ASP.NET: which wil consist of 3 components
### Api(ASP.NET Core app)
In here will be created all the functions of the backend.
* Models: Request and Respones classes
* Controllers: Login Controller and Pod Controller that will be catch the call from frontend
* Service: Pod class that will hold all the functions
* MiddleWare: Will hold the security protocol that will check every api call with UserKeyValidator class
### ApiCore(ASP.NET Web Application Framework)
Will ensure the startup of the backend
### Data(Class Library)
Will set up the database, with Entity Framework Data Model