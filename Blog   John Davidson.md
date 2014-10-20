**Week 5: 10/14 - 10/20**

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


**Week 4: 10/06 - 10/13**

This past week, we've divided up different roles and responsibilities related to the project. I'm the technical lead/architect for now, and have been responsible for shaping how we want our project to function on a technical level in terms of the service we're trying to provide - an open source, easy-to-use Docker-based service for application monitoring and deployment.

Paul originally came up with the idea of a microservice monitoring dashboard for companies to use. This intrigued me, since that's a very broad thing to make. What could set us apart? And more importantly, what could make us push new boundaries with cutting edge software that people would actually want to use? I've shaped the project into being built from the ground up and centered around the functionality of Docker, an open source tool for harnessing the power of the wild bull that are Linux Containers - a new addition to the linux kernal. Over the past year, companies have been in an arms race with each other in trying to change their architecture to utilize Docker and containerization for applications. Ultimately, I've been shaping the technical direction of our project to leverage this new software, and create a new platform that makes it easier for more people to utilize this technology.

I've been responsible as one of the main people theorizing the technical diagrams of how all the software will fit together as a whole, as well as overseeing the calls on what software we need to decide on for each component. 

In terms of personal work this week, I dove into the fine details of the different components of docker (the docker image, repository, and container), and how we can set up a container with software running in it. I made an AWS ubuntu instance that I've been ssh'ing into and playing around with as a blank canvas for docker learning. I worked this week with keeping track and setting up different docker containers through Dockerfiles, blueprints for what each container can contain, and I've been working on documenting what's going on behind the scenes on a low level with this technology, and what we can do with it. I worked on containers talking with each other and how to get metrics of a running container, and I've also been looking into utilizing cAdvisor, google's open source tool to monitor containers. I think cAdvisor might help us by providing a logging utility within the container, and need to prototype possibly how that could work next. So, as a whole, it's been a lot of Linux handywork and basic scripting this week.

I've been planning out how to possibly deploy these different docker images, and hierarchically plan out how we'll control them, which I plan on discussing next class. My next steps will hopefully be to build the web service that controls the building processes and categorization of these containers on provided servers. I'll also oversee the discussions on which web service to use (JAX-WS vs Spring for example), exactly which javascript frameworks to harness for the front end, and what the control of metrics and information should look like in the big picture.