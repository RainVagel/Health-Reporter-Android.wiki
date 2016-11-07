* Bugs:

    * Category scores are static.
    * Due to the way that the current system for adding new clients and groups is added, one can not create more than one new client or group. This will change in the production version where all of the IDs will be UUIDs that are generated. Right now for ease of mocking the data, they are handled as integers.
    * In InsertClientActivity, EditClientActivity when new date is picked from the calendar, the textView with month is incorrect (current month - 1 for some reason)

    * Can not add presets.


* Not working:

    * All tests except (*) that are commented out are running locally but somehow don't always pass in Greenhouse
    * (*) including testAddingNewClient, orderByFirstNameTest, orderByLastNameTest, checkTestCategories, testEditingClient, checkIfCorrectDateIsDisplayed in EditClientTest, due to bug when picking date from calendar

* Working:

    * Added settings menu on the Client Activity toolbar. (three dots)
    * Added two options to settings menu - sort by last name and sort by first name.
    * Can now sort client lists by first name and last name.
    * Can now delete and edit clients by long pressing on the client.
    * Can now search by group names when under the group tab in the main view.
    * When pressed on a group under the group tab shows all clients belonging to that group.
    * When pressed on a group, client list withing that group appear and pressing on a client there takes the user to the category view of that certain client.
    * User can now add new groups.
    * User can now add new clients.
    * We now have basic implementation of visualization of category scores although they are static.
    * In TestActivity for every test user can see test result next to the test name.
    * User can now edit the test result between values of 0-25.
    * Dividers are shown to the user, but because of the insufficient mock data there are no dividers in the database, so to show how dividers work we have put a divider in every category after the first test.
    * User can now add tests to the client by pressing the floating action button in categories view. The click of that button leads the user to a new view where the user can choose a category and then the application displays those tests that that client does not currently have.
    
