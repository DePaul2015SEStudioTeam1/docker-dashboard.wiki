Week 5

During week 5, I continued to work on the agent that I was tasked with. The team discussed the agent that I had developed and noticed that the agent will only run in one type of operating system, Dos based.
The agent should work in both Dos and Unix/Linux based operating system.

The second iteration of the agent determines which type of operating system it is running it and then executes the appropriate script. For the Dos OS I have the agent write a .batch file in order to extract info from the OS. For the Unix/LinuxOS, the agent performs the same duties except it writes a command to extract info from the operating system.

The updated agent takes advantage of the Sigar api. Sigar is a information gathering tool that performs certain "command line" command in order to extract information from the operating system. Commands are usually different between OS' when obtaining system information, but with Sigar I can use the same commands for different OS types. This allows for more uniform and predictable code on my end.

Week 4

This week our team discussed and finalized some tools to be used for our project. We figured out a starting point for our project and split it up into various components. These initial components were then prioritized and split into different tasks, depending on the priority level.

I created a team wiki site and team blog for project related materials and discussion. We later found out that our version control tool, github, can provide all that we need in one environment. We will be discussing in our next meeting moving all materials aquired thus far into your version control environment.

This week I sat down and got intimate with our version control tool. I setup github on my operating systems in order to sync with my GitHub online account and the team repository. I also familiarized myself with the basic commands of git and merged it with my development environment, eclipse. I much more familiar with out VC after writing some git.

The component that I had been tasked with was our project agent. The agent is responsible for collecting system data, creating and placing this data into a log file to be sent off to our database, the "Maestro". I created a sample agent to present to the team during our next meeting. The agent gathers information from a windows operating system, creates and displays that info in an html file. The info collected by the agent for now:
* Free memory
* Used memory
* Free and Used disk space
* IP addresses
* System Manufacturer & model