Peer review for Üleeestiline atesteeritud ja kutseliste giidide andmebaas project

**Code review**  
After analyzing the code we came to conclusion, that most of the code looks very clean and is well structured. However we had an issue with the low number of comments. Most of the java files were short and comments are not so necessary but for example the AppController.java file is 400 lines long and basically zero comments. So in conclusion generally we approve the style of the code.  

**Installation test**  
Three of us tried to follow the instructions in README file to get the app running and we ran into the same error message:
'Connector configured to listen on port 8080 failed to start.'
However, one of our team members was able to start in through the steps written in the README without any problems at all. This was done on a Macbook.


**Acceptance test**  
*	 We found a bug, where after registering new user and giving it permission to make new questions, then the site said that we don't have privileges. However if the user logs out and in again the issue is gone. 
*	The second that we found is that, when user is taking an exam it shows all the questions at the same time, although in the functional requirements it is written that questions are shown one at a time.
*	Third bug we found is that, exam questions should have a certain amount of time for the examinee to answer, but the time limit does not exist.
