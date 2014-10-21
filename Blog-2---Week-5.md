Week 5

During week 5, I continued to work on the agent that I was tasked with. The team discussed the agent that I had developed and noticed that the agent will only run in one type of operating system, Dos based.
The agent should work in both Dos and Unix/Linux based operating system.

The second iteration of the agent determines which type of operating system it is running it and then executes the appropriate script. For the Dos OS I have the agent write a .batch file in order to extract info from the OS. For the Unix/LinuxOS, the agent performs the same duties except it writes a command to extract info from the operating system.

The updated agent takes advantage of the Sigar api. Sigar is a information gathering tool that performs certain "command line" commands in order to extract information from the operating system. Commands are usually different between OS' when obtaining system information, but with Sigar I can use the same commands for different OS types. This allows for more uniform and predictable code on my end.
