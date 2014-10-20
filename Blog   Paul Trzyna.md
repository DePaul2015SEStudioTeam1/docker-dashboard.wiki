## 10-12-2014 - Week 4
During week four our team defined the scope of the project. We selected team roles. We also made some progress on outlining the design and architecture of the program. My team decided on the technologies that will be used for the prototype. We also chose github as the central code repository. 

As part of my project management duties, I created the backlog of initial tasks. I create a project wiki page as well as a page for the alpha version of our product. I also outlined how labels should be used to mark tasks as they move through the development cycle. Backlog management will be done in github using "issues" application that comes bundled with a repo. This will allow us to keep the backlog together to code.

I also checked in project modules into the central repo hosted on github. For Java modules we are either going to use Spring or JWS. We are leaning towards Spring since it has more growth potential and provides modules that will be needed once the project gets rolling. Things like security or batch processing will be needed in the future and Spring provides easily configurable modules for these and many more things that will be needed.

For the user interface we decided to use Node.js. None of use are familiar with this framework but we thought that it will be good to learn something new and current.

Next steps on Monday will be setting up Jenkins for continuous integration. Dividing up tasks between team members and start of development. We are also planning on setting up the two machines in the team room with linux and exposing them to the outside world.

## 10-19-2014 - Week 5
During week five our team gathered more requirements, worked on more planning and divided components among the team members. Each member was assigned a component with the hope that they will make some headway and will be able to integrate our initial implementations on Monday when we are together in the team room.

I was assigned the design of the initial schema and services surrounding the operations database. For the database technology we are using MySQL. I spent some time this week setting up MySQL. Although I set up the database I ran into some issues with accessing the server. I'm hoping to resolve the issues on Monday with some help from my teammates. I also drafted a simple initial schema design that we will discuss on Monday.

A side from the database design I was tasked with creating RESTful services surrounding the database and allowing the Maestro and the Dashboard to interact with the server. I dove into creating a web application using Spring-MVC. I worked through several Spring-MVC tutorials and several tutorials about creating RESTful controllers using Spring-WEB. I created a very basic implementation of a RESTful service that I will expand into a central service that will allow interactions with the operations database.

On Monday we are planning on discussing our progress. We also plan on ironing out any issues we ran into during week five and setting up our servers. Once the servers are set up we are hoping to deploy the initial prototype of our application. During week six I'm also hoping that we will have some architectural documentation posted on our github site.