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
In the beginning of the week we presented our progress to the professor. We went over our individual component progress and demonstrated a simple working model of the system. Although this was not a complete working system, it showed how services will be communicating with each other and how data will be populating the data base. Remaining components that need to be integrated are the dashboard, agents and the docker deployer. 

During the week, I worked on developing a RESTful interface that will be used by the dashboard to retrieve information from the operations database. This set of RESTful APIs will be part of the operations-service. Operations service will be responsible for coordinating all communications from individual components to our central database. On Monday I hope to work with Roland and integrate the dashboard with the operations-service. Once we have that in place we will be able to see live data from the agents displayed in the dashboard.

Once the dashboard is integrated, I will work with Deonte on setting up several agents and having them report system statistics to the maestro-service and from there data will be relayed to the operations-service. Once we have the agents in place I hope that we can see the flow of data from the agents to the dashboard in a continuous fashion.

A side form the RESTful API work, I investigated logstash as a possible library/tool that can be used to collect and extract information from logs of applications running in docker containers. Logstash seems like a very promising technology that can be leveraged in our project and will save us lots development time. A side from logstash I added a wiki page of useful links for the team. This page holds links to tutorials, guides and explanations of various tools and technologies that we will be leveraging in the project. The idea is for everybody to be familiar with these tools and take advantage of them while working on our project. This page will also work as a quick reference. 

## 11-09-2014 - Week 8
During week 8 I managed to setup user accounts on both of the machines running in the team room. Both boxes can be accessed using our RSA keys. I modified the dashboard project so that it follows the normal WAR file structure and can be easily built and deployed using our continues integration and deployment system. As of now operations-service, dashboard and maestro-services are automatically deployed to tomcat. We might leverage RSA security to secure communications between the agents and the central "hub".

I also worked on exposing operations-service through a RESTful interface. I modified operations-service to provide methods that can return paginated results to the dashboard. I also added a method that returns all "containers". This method can be used to make testing easier. Next, I incorporated the operations-service into the RESTful Spring controller in order to leverage the functionality provided by this service through the RESTful urls and so that we are not duplicating code.

In the beginning of week 8 we wanted to get familiar with Logstache, a log parsing tool, we are thinking of incorporating into our application. Watching the introductory video made us realize that deploying of our own application might be too complicated. We are developing a distributed application that has to be deployed to multiple servers. If we want the tool to have proper uptake we should consider modifying the way it is architected.
We should consider refactoring it into a single, monolithic application that exposes an internal service on which the dashboard runs. 

Our application would be packaged in a jar file that can be easily executed on any JVM without a need to set up databases, java containers or any of the other infrastructure we currently have. Logstach uses a jetty server, which is deployed as part of the application. It provides the user interface that can be accessed from anywhere on the network. Updates of Logstache are extremely easy, all users need to do is to replace the old jar with a newer one. I believe that this is something that we should emulate in our own project. 

Next week we are planning on deploying several agents on different services and having them report stats to the dashboard. We are also going to discuss refactoring our application into a single, standalone jar that can be deployed anywhere with ease.

## 11-16-2014 - Week 9
During week 9 I worked with my other team members on getting all the components talking to each other. Maestro-service is working with the operations-service. We are able to have agents write information to the database. Dashboard is using and displaying information from the RESTful service provided by the operations-service component. We are making good progress towards a demo-able software application.

Besides the preparations for the upcoming demo, we started work on reorganizing the architecture of the application. As the first steps towards this reorganization, I started researching embedded servers. The first one I investigated was Jetty. This server is used in multiple open source project starting from eclipse, maven, all the way to nexus and logstache. The reason that this service is widely used is that it's versatile, easy to configure in a variety of ways and is easy to deploy along with the application. Aside from Jetty I also investigated embedded Tomcat. Since Tomcat is used already to deploy individual components, it might be easier to utilize it for our project. This will require some research.

As an experiment with Jetty, I created a new project and worked out how to integrate the Jetty server with Spring. We are using spring to provide dependency injection and we want to be sure that when we bundle the project into a single executable jar that the server and Spring will play nicely with each other. One obstacle that I ran into was a problem with a logging library used throughout the project. Apparently when using slf4j wrapper for log4j maven dependencies of slf4j must have matching versions otherwise class loaders load random versions and missing class exceptions appear at startup if the wrong library is loaded.

After I overcame these obstacles I started configuring the server. Unfortunately I will have to do more extensive research. It appears that the server at startup creates and deploys an exploded war file instead of executing our application from the jar and using files from the class path. This would be the ideal situation. It would make application deployment very easy and upgrades could be achieved by simply replacing the jar file. This is something that I will be investigating further.

Next steps on Monday are to integrate the deployment client and host in order to show that we can deploy docker containers. Aside from that we will work out the steps of the demo and we will discuss the test plan and the most optimal way to demonstrate that our software is working.

# WINTER

## 1-11-2015 - Week 1
During week one our main focus was to review the current state of our project. We discussed the architecture and the user interface. We brainstormed ideas for the dashboard display and discussed new technologies that we might want to leverage in our project. We created a few rough mockups of what we wanted the application to look like and discussed how we wanted the application to behave. Roland was in charge of turning our rough ideas into screen mockups. We also settled on a preliminary roadmap and a timeline. We talked about the deliverables and when we should have them ready.

My main focus this week was to refactor the code base into a single project. I combined the operations-service, maestro-service and the dashboard into a single git repository. I cleaned up the code and made sure that it compiled. I also worked with John Plante on figuring out how to incorporate Jetty into our project. Jetty is
