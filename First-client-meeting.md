In attendance: Rain Vagel, Kaarel Sõrmus, Thomas Narbeshuber

Held over Skype

Duration: 1h 27min

* Is there a currently existing database and other back-end systems in place?
    * There are some legacy systems, but we will have to make everything ourselves.
* Can users add formulas themselves?
    * The Android app has to be able to evaluate a formula. If a formula can’t be evaluated, leave its field blank.
* Can clients view their own test results?
    * A client can look at his/her data on the app him/herself. Our customer would like us to explore the possibility of a client looking at her/his data. The client can not edit the report themselves.
* Are the tests categorized in any way?
    * We have a flat file table. Some of the tests are tests that will be recorded as data. Other tests are nonnumeric. They are used as markers for the start of a category. Some tests don’t have a lot of tests or any sub-categories. Table of tests must be able to be reorganized. All tests are in one table. Have to have a way to navigate tests. Maximum 3 level hierarchy.

People who do health testing need to get test results into a report. Mostly it’s done manually or with Excel. Pretty labour intensive. Used to compare test results against normative data. The aim of the project is to bring mobile phones into the industry. Clients can see their test results. The Android app might be client usable. User has to be able to sort their client list by many specifications (last name, first name, appraisal date etc.). Most labour intensive might be the part that lets users record new data. Our customer wants a screen that all the tests that have performed on a specific client to show results over time. For example heart rate while running over a month, years and so on. Some tests are not evaluated, only used in formulas. Detailed information about each test. Each category can have sub-categories, but sub-categories can't have sub-sub-categories.

On some tests there might be a debate on what is acceptable and what is not. A lot depends on the age of the client. Tests are not fixed in any certain category. Users have to be able to move tests around from one category to the other. There will be a worldwide international database. Every test will have a universal unique id. Currently there doesn't exist a SQLite database, we will have to create one ourselves.

Test descriptions are only used in reports, not in the app. They are only for the user's client. When users select tests, the description field will be left blank. Same for the interpretation field.

When somebody is adding a test to their client, for example adding percent body fat, then they have to add a formula to the test. If a formula is deleted, then don’t delete the tests themselves, let the users do it manually. Usually when adding a client, the user can add tests as a preset (collection of tests). Users have to be able to delete or add tests on a client-by-client basis. A user themselves makes a preset.

The app must be attractive and easy to use. Everything has to be very obvious. The client wants our code to be as short as possible.

The first time a person downloads the app, they have to register with the web service. The first time a person opens the app he can choose if he is a user or client. If he is a client, he gets some code or something like that that will enable him to just view his overall test history.