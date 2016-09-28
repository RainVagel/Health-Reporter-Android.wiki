### Definitions
* User - Health professional. Somebody who takes and performs tests on his/her patient and then records them with the Health Reporter system.
* Client - Health professional's patient/client. Can see tests about himself only in read-only mode.
* Preset - A collection of tests that the user can apply to a client.
* Divider - A sub-category. It's goal is to decrease clutter and keep tests within a category ordered with a minimalistic touch.

### 1. CLIENT
User has to be able to:
*  Add a new client
*  Remove a client
*  Edit a client 
*  View client's data
*  Search for clients
*  View client list
*  Order the client list

### 2. CLIENT GROUP
User has to be able to:
* Create a new client group
* Remove a client group
* Search for client groups
* Move clients into groups
* Remove clients from groups
* Move clients between groups

### 3. CATEGORY
User has to be able to:
* Create a new category
* Remove a category
* Search for test categories
* Move tests between categories
* Order tests in a category

### 4. DIVIDER
User has to be able to:
* Create a divider
* Remove a divider
* Move tests into a divider
* Remove tests from a divider

### 5. PRESET
User has to be able to:
* Create a new preset
* Remove a preset
* Search for a preset
* Add tests to presets
* Remove tests from presets

### 6. TEST RESULT
User has to be able to:
* Evaluate test results
* Evaluate formula results
* Insert new test results
* Change test results
* View test results

### 7. TEST
User has to be able to:
* Search for tests
* Add a test to a client

### 8. APPRAISAL RESULT
User has to be able to:
* View their general appraisal results
* View their detailed appraisal results

### 9. SYNCHRONIZATION
The application must be able to synchronize with a central database over an internet connection. The synchronization        time will be chosen by our client. When something is synchronized, it must store a timestamp in a table which states when it was last synchronized. The local database can be modified without an internet connection.
