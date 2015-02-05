# **Q2 Week 4: 1/27 - 2/02**

This week, I worked on refactoring some of the Agent code as well as structuring some unit tests for deployment. I also worked on tweaking the structure of what a Log Message should look like, as well as walking through with deonte for deciding what the Agent loop should look like when parsing the JSON data.

I also worked with Paul to integrate the "Armada API" into the Armada project, which allows a common logging format from our Agents to armada, similar to how we had "Maestro" set up last quarter. Now, I worked on also blueprinting what the "Agent API" should look like, which will allow Armada to talk back to the agent for deployment commands.

Next week, I plan on implementing this API, as well as helping structure an integration environment now that we have the Armada API in place.

# **Q2 Week 3: 1/20 - 1/26**

This week, I primarily worked on setting up the new schema for tracking individual logs from a Container, and adding the models for it in Armada. I worked on coming up with the bare minimum schema for representing a "Container" (tweaking what we had before), and a "ContainerLog", a new table that represents an timestamped snapshot of the stats of a specific container at a point in time. The idea is that we can have a large database of these logs, and we can provide an API on top of it that allows you to pull out specific info, like "averageCpuUsage(ContainerId)", "returnListOfLogs(ContainerId)", etc, so we can start creating graphs and lists of logs over time.

I worked on implementing the Hibernate model for this new object, and providing the API for storage in our db. What's next to-do here is to expand upon our operations API to provide those retrieval commands that the front end will use.

I also wrapped up our Agent as a deployable jetty-ized jar, that runs as its own webserver. This will allow us to set up RPC communictation next between the Agent and Armada, which provides deployment commands to be executed and utilize the docker-java framework I wrote a class for inside the Agent. I plan on working more on this this upcoming week and discuss the new "AgentAPI" we will specify for commands to pass between the components. I've also been guiding the direction Deonte is taking with parsing JSON from cAdvisor so we can hook up the Agent to Armada this upcoming week and provide integration tests to aggregate data over time in a simulated environment, which we can hopefully show off to the professor in the next week.

# **Q2 Week 2: 1/13 - 1/19**

For this week, I helped direct the group towards the future of our Agent, and how to implement cAdvisor correctly.

In class, I thoroughly discussed the possibilities and power that cAdvisor gives us for docker log collection, while at the same time discussing where it falls short. We decided to utilize it, going down the route of retrofitting our agent to grab the timestamped JSON logs from cAdvisor locally, and sending them to Maestro/log collector in the same pipeline from before. 

In terms of development, I worked on organizing the parts of the Agent that will continue to do what the Agent did. I looked into the operations service of Paul's and worked on trying to get messages to pass from some service to the Agent, now running with the Deployment component. I was having problems, so I'll bring that up in class today and discuss how we can set up this backwards pipeline to allow the dashboard to send commands to our Agent for container management. I also worked on concepting how the Agent can get a list of running processes within each container, utilizing "docker top". I also compiled together a simple script that can deploy cAdvisor on a host box, and will work on integrating that script in with the Agent.

I plan on continuing to work with Deonte to make sure our Agent parses the JSON from cAdvisor correctly, and working on utilizing timestamped data in the database for better statistics. I'll also focus on how long we should keep the timestamped data for, and implementing some sort of toggle in the dashboard and working that into the operations service.

# **Q2 Week 1: 1/5 - 1/12**

This week, I focused on prototyping the best way to condense our "Agent" and our "deployer". Fundamentally, I want to pull out the agent from having to run in each container, and have it run in it's own container outside of the rest of the containers running locally. Then, it can amass statistics from all the containers at once, and gather more accurate metrics to send to our log collection service. 

Part of this goal was discovering if there are tools already out there that can help us in our quest. I primarily looked into cAdvisor, an open source application built in Golang by engineers at Google that does exactly what we need - get all kinds of statistical info from containers. Setting it up in its own container, I found that it can also present a webpage locally that someone can access on the machine it's running on and see the logs it's reading. Those logs can also be accessed RESTfully and presented in JSON. 

I also found that we could extend cAdvisor to log directly to InfluxDB, an open source database that was built especially for timeseries data and log collection. Influx can be queried directly from a javascript API, completely erasing our need for an operations service if we went that route.

I'm morally conflicted because of this. For the nature of learning to develop something and make our own solution, I think I'm leaning towards keeping our operations services and log collection services to show what we've done in the past, and I'm leaning towards keeping our Agent and Deployer as well. If I were building this myself right now, however, I'd probalby go the InfluxDB/cAdvisor route.

Other than that, I worked on consolidating the Agent and the deployer into the same project, laying the groud for integrating the Docker-java API into the agent so it can get all container information at once rather than utilizing sigar to get information about the computer hardware. This week, I aim to help Deonte with this, and perhaps consider gutting this component and utilizing cAdvisor. It might be easier, honestly. In that case, I'll work with Deonte and other group members to build a service to parse the JSON if we won't use Influx DB.

# **Week 9: 11/11 - 11/17**

This week I focused on the Deployer Client component. I added jax-ws functionality for the client to act as a java web service and accept RPC to call the API that manages the docker containers. A lot of the work behind this was just reading about the best way to set the service up, as well as integrating into spring without problems. 

In the end, after a week with toiling with it, I have a groundwork for how the web service SHOULD look, but might refactor it in the coming week as I'm experiencing build problems when I try to manage my Spring Beans. I've begun looking into implementing a direct web socket and thread pool for now, implementing the most basic form of web communication just to proof-of-concept run this for the end of quarter presentation. I would like to also write a quick script or main method that kicks off an integration test to deploy a container with our agent within it and use that to start running the presentation.

# **Week 8: 10/29 - 11/10**

This week, I worked on implementing the operations service inside of the deployer host, as well as setting up an api that the deployer host will talk with the deployer client through. Over the past week as a team we have decided to utilize a central RPC component that will control communication between components. We have also decided to try and consolidate as many components as we can to a single box. It might not be within our scope over the next few weeks, but we'd ideally like a single box that has the Dashboard, database, log collector, deployer host, and operations services on. Then, each server that's running our comoponents will have the deployer client and agent running on them, keeping track of logging information for the containers and receiving deployment commands.

This week, I'd like to finalize the communication between the deployer components, and set it up in such a way that we can run an integration test on it. If I have time, I'd like to work on the agent with Deonte as well, sorting out how the agent will collect logs from individual containers utilizing the docker remote api. In fact, it makes sense to condense the agent and deployer-client to a single component, so I might lay out the plans for this to ease setting up our demo and integration tests.

# **Week 7: 10/28 - 11/03**

This week I continued to work on the Deployer Host and Deployer Client. I troubleshooted pushing the image to our remote docker registry for a while but was having trouble providing certification and authentication due to my docker java api being out of date and not finding an easy way to update the dependency. After going full circle I decided that we should not focus on this aspect of the deployer host. Realistically actually, the docker image will be pushed to a registry probably through a continuous integration service that the user presumably already uses. If we just assume that the image already exists on the registry, this makes our immediate work much easier. It makes sense in the grand scheme of things, since our project is more about setting up existing images and monitoring them as they run as-is.

I also tried to expand the deployer client a bit by adding a building factory that keeps track of all the existing images and containers, allowing easier tearing down and starting/stopping of all images or containers. This could be especially useful if a server shuts down and needs to restart everything that was up beforehand.

This week in class I plan on discussing implementing RPC calls between the deployer components using the opearations service paul is working on. Hopefully we can implement this in class, and then we can discuss controlling all of this through the front end service. Presumably this will go through the operations service as well, routing calls in a standard format between the deployer and the front end dashboard. I'd like to get this up and running next week, as well as implement a better way to control mass stopping and starting of containers and prototype this running with the agent service as a part of it.

# **Week 6: 10/21 - 10/27**

This week, I began to break ground on implementing the Deployer for our project. Speaking of the project, we decided on a name: Armada, representing a figurative fleet of ships that will transport, protect, maintain, and watch over the containers that you deploy.

For the Deployer, I decided to implement the docker-java API open source project, which translates docker's restful API into a Java library API. Upon diving into the code of the API, it seemed to me like the best solution would be to have 2 components to the deployer: a deployer client, which runs locally on a server and controls the containers and images on that given server, and a deployer host which runs on a separate server and controls all the deployer clients. There is a one-to-many relationship between the deployer host and the deployer client - one host will control the actions of many clients in a distributed fashion. This will allow us to logically separate out groups of clients in the future, and to add scalability logic. I'm thinking of renaming this component to Puppetmaster or something along those lines, since it controls all the different "client" agents. 

The flow of creating the dockerized components will look like this:

Host steps:
1. deployer-host builds a dockerized image from a Dockerfile (blueprint file) that's on the host machine. (IN PLACE)

2. deployer-host pushes that newly built docker image to the docker registry (currently just on hub.docker.com) (IN PROGRESS)

3. deployer-host can now send messages to the clients as needed. (IN PROGRESS)


Client steps:
1. deployer-client can search for an image in its configured registry somewhere on the cloud (IN PLACE)

2. deployer-client can pull down a docker image from the registry (IN PLACE)

3. deployer-client can build a container from the image (IN PLACE)

4. deployer-client can start and stop a container that has been built (IN PLACE)

5. deployer-client can remove any containers or images it has locally (IN PLACE)

6. deployer-client can receive the messages from it's host to tell it to do these things as the maintainer requests, and can send confirmation messages back to the deployer-host (IN PROGRESS)


Our group also decided to extract out each separate component and put it in its own repository in Github, so I made two new repositories for our group: deployer-client and deployer-host. I also made a general powerpoint to go over for our presentation today (monday 10/27) to talk about the structure of our project, what's in place right now, and what we need to put in place in the future.

# **Week 5: 10/14 - 10/20**

I went through a lot of research and simple iterations this past week and have been juggling around what is necessary for this component to work. Sorry I don't have any code up on github yet but a lot of it has been trying to do some discovery work of what solution actually fits our needs realistically.

So, here's what I dove into:

    I did all kinds of work with docker files, going through the steps of deploying a custom jar inside of a docker container through the Dockerfile.
    I looked into the docker-java library for managing docker through a java api (https://github.com/docker-java/docker-java)
    I looked into the docker restful API
    I looked into CoreOS (https://coreos.com/)
    I looked into Citadel and I looked into Shipyard (http://citadeltoolkit.org/) (http://shipyard-project.com/)

So, here's my thoughts:

First of all, the products that already exist. CoreOS is actually it's very own Linux distro built from the ground up to *only* host applications as docker containers, distributed evenly across a central cluster. Sounds pretty useful, right? Problem is, it's pretty much our whole project wrapped up in its own linux distribution package. I believe it does a lot of what we are trying to make this project do, but it requires you to re-outfit each of your servers with this new linux operating system.

Second of all is this interesting open source toolset called Citadel. It seems to provide not only deployments to a cluster, but cluster management and fault tolerance if an application goes down. You can also explicitly specify how much memory you want each container to use, which I'm still a little hazy on how that's really working. Problem is, it's written in Go, and I'm not familiar with Go and debating if I should dive into it and see how it works.

Third, is this tool called Shipyard, which is actually built with the Citadel toolset. Actually, Shipyard seems to be... exactly what we're developing. lol. The thing is, I don't know how good Shipyard's UI is and how well it works, since it's written in Go as well and I haven't dove too deep into it. I don't think we can utilize Shipyard since it's really a competitor to our service, but we might be able to leverage Citadel yet. 


So, this ties back to what I've been working on, which has really been testing little things here and there to see how viable they are. I was initially hesitant about Citadel due to it being written in Go, so I tried to look into the Java api's that exist out there. I dove into docker-java, and at first it seems very useful. They have an API for most operations you would do in Docker, most areas of image building and management and building containers from these images. The problem is, I want to bend this tool to do remotely build the image. The more I dove into it, the more it seems like it was made for running on the client machine, which seems counterintuitive. The documentation was sparse and obscure as well, and I probably wasted more time trying to bend it to my needs rather than coming up with a new solution.


Speaking of bending to my needs, it's been a little complex to bend my AWS ubuntu instance to my needs. In order to send any restufl request, or SSH in, you need to provide very specific custom security ID's provided on your AWS dashboard, and although I could get docker up and listening to a port from inside of my instance, I had trouble sending simple REST requests to that instance.


So, in the end, I ended up looking more into building our own restful deployer service rather by utilizing the docker restful API myself. I might need to ditch AWS for the moment and maybe run docker on a VM, or run it on our own server once we get that up, and I think I'll build it in the Spring route that John P. is building our log collector in.

TL;DR

    I want to utilize the docker-java open source API, but I'm not sure how easy that might be when working over a network.
    If not, I want to utilize the docker restful API, but I've been having problems sending correct RESTful requests to the docker client
    If possible, I want to look back into Citadel and maybe just use that tool under the hood to control all deployment management.


# **Week 4: 10/06 - 10/13**

This past week, we've divided up different roles and responsibilities related to the project. I'm the technical lead/architect for now, and have been responsible for shaping how we want our project to function on a technical level in terms of the service we're trying to provide - an open source, easy-to-use Docker-based service for application monitoring and deployment.

Paul originally came up with the idea of a microservice monitoring dashboard for companies to use. This intrigued me, since that's a very broad thing to make. What could set us apart? And more importantly, what could make us push new boundaries with cutting edge software that people would actually want to use? I've shaped the project into being built from the ground up and centered around the functionality of Docker, an open source tool for harnessing the power of the wild bull that are Linux Containers - a new addition to the linux kernal. Over the past year, companies have been in an arms race with each other in trying to change their architecture to utilize Docker and containerization for applications. Ultimately, I've been shaping the technical direction of our project to leverage this new software, and create a new platform that makes it easier for more people to utilize this technology.

I've been responsible as one of the main people theorizing the technical diagrams of how all the software will fit together as a whole, as well as overseeing the calls on what software we need to decide on for each component. 

In terms of personal work this week, I dove into the fine details of the different components of docker (the docker image, repository, and container), and how we can set up a container with software running in it. I made an AWS ubuntu instance that I've been ssh'ing into and playing around with as a blank canvas for docker learning. I worked this week with keeping track and setting up different docker containers through Dockerfiles, blueprints for what each container can contain, and I've been working on documenting what's going on behind the scenes on a low level with this technology, and what we can do with it. I worked on containers talking with each other and how to get metrics of a running container, and I've also been looking into utilizing cAdvisor, google's open source tool to monitor containers. I think cAdvisor might help us by providing a logging utility within the container, and need to prototype possibly how that could work next. So, as a whole, it's been a lot of Linux handywork and basic scripting this week.

I've been planning out how to possibly deploy these different docker images, and hierarchically plan out how we'll control them, which I plan on discussing next class. My next steps will hopefully be to build the web service that controls the building processes and categorization of these containers on provided servers. I'll also oversee the discussions on which web service to use (JAX-WS vs Spring for example), exactly which javascript frameworks to harness for the front end, and what the control of metrics and information should look like in the big picture.