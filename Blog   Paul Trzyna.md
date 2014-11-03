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

## 10-26-2014 - Week 6
This week I finally got some servers up for us to play with. First server I set up is used as a build/development machine. I configured nexus to hold all of our artifacts in a central location. Nexus is a central repository management tool. It works as a proxy to speed up dependency downloads from remote repos and it allows our own artifacts to be available to the whole team. Since we are a distributed team it made sense to have a way to share artifacts easily and conveniently. 

The next tool I set up and configured was Jenkins. Jenkins is a continuous build tool. Periodically it checks for changes in our github repository. If it finds that something has changed, code is pulled down from github, compiled, packaged, and unit tested automatically. On success, artifact is stored in nexus. On failure, admin and developer who broke the build receives an email with details. At this point, developers can use maven to pull in the freshly baked artifact and use it for development. Continuous integration has many advantages. It automates unit test execution. It notifies developers of problems early. Early notification allows issues to be resolved quickly and efficiently while developers are still in the mind frame of the fix that was put in.

Another tool that was set up was the tomcat container. This tomcat container is running on the build server. The goal here is to have Jenkins deploy artifacts to this tomcat instance in order that we have a demo ready version of the software up at all times.

Currently we have four projects being built by Jenkins. In the upcoming week I will add the other components: agent, dashboard as well as the deployer. After that I will create a script that will deploy the artifacts to tomcat after a successful build. 

On the development front. I have the operations-service working. Service can accept calls from other services. It uses hibernate to interact with the mysql db. I also chained up the agent, maestro-service and operations-service to show the data flow. I'm planning on showing this in the demo today. In the upcoming week, I plan to add a RESTful service to the operations-service in order that the dashboard can pull data from the db. Currently dashboard has fake/mocked up data.

On the project management front; I noticed that I am not communicating my intents well with the team. This is something I'm working on and hope to improve very soon. There is a knowledge gap between different members of the team. Some of us have worked in the industry for a while and are familiar with the development lifecycle and various bedrock technologies, such as continuous integration, while others are new to these. This is understandable and will need to be addressed. I'm working on a set of wiki pages that will give guidelines on how various tools should be used. I'm also outlining and refining requirements. 

My plan is to discuss the development process with the team and give them a refresher on the frameworks and tools we are using. The development process, the way it is now is lacking. It's ad hoc and is not sustainable in the long run. I need to work on organising the development process and getting the team to buy into it, otherwise the project might not succeed.

## 11-02-2014 - Week 7
In the past week I worked on developing a RESTful interface that can be used by the dashboard to retrieve information from the operations database. These RESTful APIs will allow the dashboard to retrieve information that will be used to display gauges, graphs and other visual components populated with data collected from distributed containers.

As part of helping the team learn about the development process I created a wiki with useful links. This wiki provides links to tutorials as well as explanations of the tools we are using. This page will grow over time as we introduce more tools and libraries.

