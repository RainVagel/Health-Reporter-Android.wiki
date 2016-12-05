[A. Creating a new client group](#a-creating-a-new-client-group)  
[B. Moving client into a group](#d-moving-client-into-a-group)    
[C. Removing client from a group](#e-removing-client-from-a-group)  
[D. Searching for a client group](#f-searching-for-a-client-group)  

--


#### A. Creating a new client group &nbsp;&nbsp;&nbsp;&nbsp; `currently possible to add only one new group`

&nbsp;&nbsp;&nbsp;&nbsp;**Objective** - Create a new client group.

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor** - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions** - User is logged in and has existing clients.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input** - Different clients and name of said group.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output** - A group that contains clients selected before.

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario**   

1. User goes to the main screen.

2. Taps on the 'GROUPS' tab.

3. User taps the "+" icon on the bottom right corner of the screen.

4. Screen with a list of groups appears.

5. User taps the "+" icon on the bottom right corner of the screen.

6. User enters the group name (and selects desired clients to be added to the group `not yet implemented`)

7. User presses "Add group" button and group is created (with said clients and name).
___
#### B. Moving client into a group &nbsp;&nbsp;&nbsp;&nbsp; `not yet implemented`

&nbsp;&nbsp;&nbsp;&nbsp;**Objective** - Adding a client to a group.

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor** - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions** - User is logged in and has atleast one existing group.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Client to be added

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Group where the Client is to be added.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output** - Said Client is added to wished group

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario**  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. User navigates to the main screen and Groups view.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. User find the group where the client is to be added.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. User makes a long press on the Group name and a pop-up window appears.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. User selects Edit in the pop-up window and a new window appears.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. User selects add a client.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. User selects client(s) to be added and presses Done.

___
#### C. Removing client from a group &nbsp;&nbsp;&nbsp;&nbsp; `not yet implemented`

&nbsp;&nbsp;&nbsp;&nbsp;**Objective** - Removing a client from a group

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor** - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions** - User is logged in and has atleast one existing group.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input** - Certain Client and group where to be removed from.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output** - Group size is decreased by one.

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. User navigates to the main screen and Groups view.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. User finds Group where Client is to be removed.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. User makes a long press after which a pop-up window appears.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. User selects edit.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. User finds the Client in the Clients' list.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. User makes a long press and presses Delete in the pop-up window.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7. User confirms.
___
#### D. Searching for a client group

&nbsp;&nbsp;&nbsp;&nbsp;**Objective** - Finding a desired group in a list of groups. 

&nbsp;&nbsp;&nbsp;&nbsp;**Primary Actor** - User
  
&nbsp;&nbsp;&nbsp;&nbsp;**Preconditions** - User is logged in and has at least one existing group.
 
&nbsp;&nbsp;&nbsp;&nbsp;**Input** - Search parameters
 
&nbsp;&nbsp;&nbsp;&nbsp;**Output** - Client groups that match the search parameters.

&nbsp;&nbsp;&nbsp;&nbsp;**Main success scenario**  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. User goes to the main screen.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. User presses on the 'GROUPS' tab.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. User presses on the search bar which is above the groups' list.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. User types the search parameters in the search bar and presses search button on keyboard.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. Groups which match the parameters are displayed.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. User can press on the searchable group for further activities.  

