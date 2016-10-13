* Bugs:

    * In ClientActivity when floating button is pressed and screen is dimmed,
    user can still press on other elements.
    * After adding a new test - doesn't display correct tests.
    * TestActivity does not display tests that have same appraisalID
    * In Clint view, on tablet, the search bar after pressing search button does not fit to the screen correctly.


* Not working:

    * In ClientActivity cant add new clients nor new Groups.
    * In ClientActivity cant edit clients.
    * In ClientActivity cant delete clients.
    * In ClientActivity cant edit groups.
    * In ClientActivity cant delete groups.
    * In ClientActivity cant search for groups.
    * In ClientActivity under Groups tab, when pressed on a group, it does not show clients
within that group.

* Working:

    * We have a working Database.
    * Database has mock-data.
    * ClientActivity connects to database and is able to display Client names and client groups.
    * In ClientActivity when pressed on the Group tab it displays all groups in the database.
    * In ClientActivity when pressed on a client, then the CategoryActivity is displayed. This
Activity then shows the clients Categories.
    * Custom toolbars added to ClientActivity, CategoriesActivity and TestActivity.
    * Custom toolbar has search widget in ClientsActivity.
    * In ClientActivity user can search for clients with the search widget.
    * In ClientActivity when user presses on the floating action button, it dims the background and then two new buttons appear.
    * In CategoryActivity when user presses on a Category then the user will be taken to the TestActivity, which then displays tests within that Category.
