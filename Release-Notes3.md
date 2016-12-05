* Bugs:

    * Sometimes when you go from the TestActivity to the CategoriesActivity, it will not load the categories.
    * Pressing on a preset while adding them will pop the toast "TODO:Not implemented"
    * App crashes when adding either presets or tests to clients
    * When adding a new test result, will not show it with the actual old data.


* Not working:

   * Dividers are static

* Changes:

    * In ClientActivity, the user can change and create new appraiser when opening the settings menu.
    * Formulas are evaluated
    * Category scores are evaluated correctly
    * User can view test history
    * User can view detailed appraisal results
    * Fully functional test results adding and editing
    * Fixed date entry
    * Added several (unit) tests  
    * More consistent UI
    * Previous test results are displayed when clicked on the test. 
    * When test result are updated, pressing 'back' button leads to test categories view  
    * No more commented out code, all tests are passing  
    * When pressing '+' button in the main screen, appropriate toolbar title ('Add client or group') is displayed to make it clear as what the button is supposed to do  
    * All tags are in English   
    * Database queries refactored into special class with special transporter classes.
    * If no appraiser is selected, it will automatically select the last used appraiser ID.

* Non-functional requirements can be found [here](https://github.com/RainVagel/Health-Reporter-Android/wiki/Non-functional-requirements). They work as intended and meet the requirements.

* Please note that for some reason merging the development branch into the master branch caused 4 tests to fail. However no tests failed before on our computers and neither did they fail in Greenhouse on the development branch or on the pull request between the master and development branches. We are unsure what caused this.
    
