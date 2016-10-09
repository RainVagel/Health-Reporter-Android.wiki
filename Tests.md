[A. Inserting a new test result](#a-inserting-a-new-test-result)   
[B. Changing a test result](#b-changing-a-test-result)   
[C. Viewing a test result](#c-viewing-a-test-result)  
[D. Evaluating a test result](#d-evaluating-a-test-result)  
[E. Ordering a test in a category](#e-ordering-a-test-in-a-category)  
[F. Moving a test to another category](#f-moving-a-test-to-another-category)  

--

#### A. Inserting a new test result

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - Entering a new test result under a client.

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor**  - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions**  - User is logged in and has existing clients.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Client name (and group).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Test data including test name, results and person who did the test.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. New entry is made in the appraisal_tests table and new test result is  displayed in the TestActivity.

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario**   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. User goes to the main screen.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. User presses on desired client.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. In the categories activity user presses the add button.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4. User enters Appraiser and then selects the test.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5. User enter test data and presses complete button.
___

#### B. Changing a test result

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - Changing test result value.

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor**  - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions**  - User is logged in and has existing clients who themselves have existing test   results.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Name and category of the old test result

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. New result of the test
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  - Test result value has changed.

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. User goes to the main screen.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. User presses on test category.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. User navigates in the tests list to the test user wishes to edit.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4. User presses on the value of the result

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5. A new window opens where user enters up to date data and presses done    button.
___

#### C. Viewing a test result

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - Viewing a test result

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor** - User or Client
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. User has existing clients with existing test results.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. Client has existing tests with test results.

&nbsp;&nbsp;&nbsp;&nbsp;**Input** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. Test to be viewed.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. Test results

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. Client logs in

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. Client selects category

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. Client presses on test name to see current and previous results. 
___

#### D. Evaluating a test result  

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - Give worded description of a test result.

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor**  - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions**  - User has existing clients with test results.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input** - Evaluation
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  - Users evaluation of the test result.

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. User navigates to the client's test results activity.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. User click on the test that he/she wishes to evaluate.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. On the bottom screen a text box appears and users taps it.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4. User is directed to a new activity where user enters evaluation and presses Done.