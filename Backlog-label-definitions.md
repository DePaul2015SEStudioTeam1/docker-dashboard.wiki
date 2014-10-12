## Summary
We have two labels for each issue initially. First label is the component label and second label is severity. Third label is used once issue is ready for testing. At this stage issue is marked as "deployed". Label "deployed" has two meanings. First it marks an issue that has been deployed to the integration environment. Second, it signifies to QA that the issue is ready for testing. Severity labels have distinct colors to make them easily visible. These colors range from red to green: most severe to least respectively. Component labels are blue and life cycle methods are purple.

In addition to the above labels there is one additional label. Label "feedback needed" should be used to mark tickets that need clarification about requirements.

### Severity Labels
Severity label: these labels have colors to make them visually identifiable. It’s important to not have too many of these, to make the choice easy, here are some suggestions:
* blocking: drop everything you’re working on, this needs to be fixed today. color: red
* critical: this should be the next thing to work on, should be fixed within a few days. color: orange
* high priority: important to work on. color: yellow
* low priority: if you have some spare time this would be nice to have. color: green
    
### Component Labels
Component label: which aspect of the project the issue related to, such as “debugger”, “dashboard”, "agent", "infrastructure" etc.
* these labels correspond to modules or designate tasks that need to be performed on the infrastructure
* color: blue

### Life Cycle Labels
Issue life cycle labels: these labels are used to mark tickets as they go through the development life cycle
* As tickets get assigned, assignment designates a ticket as "in progress" (there is no special label for this)
* Once developer is done with the ticket and code is checked in they will mark issue as "deployed"
* When ticket is picked up from "deployed" for testing it will be marked as "testing"
* QA will have two additional labels: "done" and "reopen" If testing is completed successfully, issue will be tagged as "done". If issue fails, it will be tagged as "reopen" and returned for further development work. 
* color: purple

## Source
Our backlog labeling is based on suggestions in the following article:
http://www.stateofcode.com/2013/06/using-github-issues-effectively/