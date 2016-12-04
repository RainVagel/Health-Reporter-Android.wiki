# Peer review response

This is a response to the [peer review](https://github.com/health-reporter/health-reporter/wiki/Peer-review#bugs-and-ux) that Health Reporter Windows team did. 

## Code quality

Our peers expressed their concerns about several things but all of them have been fixed for the fourth iteration.

* While our code during the time of the peer review included a lot of code that had been commented out and/or unused variables still existed, currently most if not all comments should be descriptions of the code's purpose and function. In regards to the redundancy of test files, our release notes mentioned that some tests were non-functional because of a bug and are now fixed.

* We agree with the argument that InsertGroupActivity2 is not a good name but the name served our purposes until we decided which one we kept since InsertGroupActivity and InsertGroupActivity2 had some acute differences.

* Log messages using Estonian have been translated or removed.

## Bugs and UX

* Search functionality still has said bug.

* Workflow in the Clients and Groups view was agreed upon with the client and did not need to be altered. In regards to the workflow being questionable in some views at best at times. This has also been corrected in the Test Result view.

* Test result view had a lot of issues after the third iteration but for this iteration every problem mentioned  by our peers have been fixed and additional functionality has been added. Namely the user can now see the history of the tests and view a detailed test result. 

## Other

* Our peers pointed out that the minimum SDK needed to run our app was not mentioned anywhere. An appropriate note was put in the ["Getting the App"](https://github.com/RainVagel/Health-Reporter-Android/wiki/Getting-the-App) page in our Wiki.

* One requirement was not verified, namely the one that says "User has to be able to change test results". As noted before in this response, it is now fixed. 