[A. Creating a new client](#a-creating-a-new-client)  
[B. Modifying a client](#b-modifying-a-client)  
[C. Removing a client](#c-removing-a-client)  
[D. Viewing client's data](#d-viewing-clients-data)  
[E. Viewing clients' list](#e-viewing-clients-list)  
[F. Changing clients ordering](#f-changing-clients-ordering)  
[G. Searching for a client](#g-searching-for-a-client)  

--


#### A. Creating a new client &nbsp;&nbsp;&nbsp;&nbsp; `currently possible to add only one new client`

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - Create a new client.

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor** - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions** - User must be logged in
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input** - Personal client data
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  - New client has been created

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario** - 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.  User goes to main screen. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Presses the plus button in the south-east corner. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Chooses group where to add the client.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. User enters client's data:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  First name  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Last name  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Gender (F or M)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Email address  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Birthday  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.  User presses "Add Client" button.

___
 
#### B. Modifying a client

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - Edit client's data.

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor**  - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions**  - User is logged in and has an existing client.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input** - Personal client data.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  - Clients' data has been modified.

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario**   - 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. User goes to main screen.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. User finds the client he wants to modify.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Makes a long press on the client's name.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. Chooses 'Edit' in the pop-up window.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. Updates fields to be changed:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  First name  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Last name  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Gender (F or M)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Email address  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Birthday  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Group from group list under 'Select group' button

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. User presses 'Edit client' button.

___

#### C. Removing a client

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - Remove a client

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor**  - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions**  - Logged in and has an existing client.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input**  - Client to be removed.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  - User removes client successfully.

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario**    - 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. User goes to main screen.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. User finds the client he wants to delete.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. User makes a long press on the client's name and a pop-up appears.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. User presses 'Delete' in the pop-up window.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. User presses "Yes" button in the confirmation window. `not yet implemented`

___

#### D. Viewing client's data &nbsp;&nbsp;&nbsp;&nbsp; `not yet implemented`

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - View client's personal information (age, sex) and .

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor** - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions** - User must be logged in
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input** - Client
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  - Client data

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario** - 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. User goes to main screen. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. User makes a long press on the client's name and a pop-up appears. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. User chooses view client information in the pop-up.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. New window appears with client's personal data.

___

#### E. Viewing clients' list

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - See a list of clients

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor**  - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions**  - User is logged in.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input** - Clients' list
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  - User sees the clients' list.

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario**   - 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. User goes to the main screen.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Client list is then displayed under 'CLIENTS' tab.

___

#### F. Changing clients ordering

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - Change the order of the clients

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor**  - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions**  - User is logged in and has more than one client
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input** - Clients' list
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  - Client ordering in the clients' list has been changed to descending or ascending.

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario**  -

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. User goes to the main screen.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Clients' list is then displayed.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. User presses reorder button on the top of the screen.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. Pop-up apperas with choices 'Order clients by first name' and 'Order clients by last name'

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5a. User presses 'Order clients by first name'

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6a. Clients' list is displayed in ascending order by first names.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5b. User presses 'Order clients by last name'

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6b. Clients' list is displayed in ascending order by last names.

___

#### G. Searching for a client  

&nbsp;&nbsp;&nbsp;&nbsp;**Objective**  - Find a client in the clients' list

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor**  - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions**  - User is logged in and has a client.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input**  - Client's name
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output**  - Clients that matched the search parameters

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario**  -

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. User goes to the main screen.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. User presses on the search bar which is above the clients list.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. User writes the name of the desired client and presses search button on keyboard.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. All users that match the search word are displayed on the screen.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. User can press on the searchable client for further activities.


