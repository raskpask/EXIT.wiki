This is a document containing all available API calls on the EXIT server. The EXIT server uses a REST API. The API can only be used by users that are logged in and have sufficient privilege to alter data.  

## /api/user
* Get: Returns the information about a user. Returns: JSON with user data. Expects: username or user id.
* Post: Creates a new user in the database. Returns: Status code. Expects: Information about the user. The mandatory data is: first name, last name, user type, and email. Data that should also be provided: KTH username, KTH email, phone number.
* Put: Updates the provided user. Returns: status code. Expects: data to be update
* Delete: Removes a user. Returns: status code. Expects: username or user id. 

## /api/workYear
* Get: Returns the work year for a user. Returns: JSON with data. Expects: username or user id and year.
* Put: Updates the work year for a user. Returns: Status code. Expects: username/user id, year, work_hours_examiner, work_hours_supervisor,available_hours_examiner,available_hours_supervisor.

## /api/availableExaminers
* Get: Returns available examiners. Returns: JSON with data. Expects: year
 
## /api/project
* Get: Returns information about a project. Returns: Project information in a JSON. Expects: Project ID. 
* Post: Adds a project to the database. Returns: Status code. Expects: JSON object of a project(see docs for specifics).
* Put: Updates a project. Returns: Status code. Expects: Project ID and the data that is to be updated in a JSON.
* Delete: Deletes a project from the database. Returns: Status code. Expects: Project ID

## /api/expertise
* Get: Returns the expertise about a user. Returns JSON with data. Expects: username or user id.
* Post: Add expertise to a user. Returns Status code. Expects: Information of the expertise.
* Put: Updates the expertise of the user. Returns status code. Expects: Information of the expertise.
* Delete: Deletes the expertise of the user. Returns status code. Expects: username or user id.

## /api/budgetYear
* Get: Returns a budget year. Returns JSON with data. Expects: year (empty to show all budget years).
* Post: Adds a new budget year to the DB. Returns Status code. Expects: JSON object of a project(see docs for specifics).
* Put: Update a existing budget year. Returns Status code. Expects: JSON object of a project(see docs for specifics).
* Delete: Delete a budget year. Returns Status code. Expects: year.

Example requests can be found in the testing section.