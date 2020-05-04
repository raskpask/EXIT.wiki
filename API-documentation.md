This is a document containing all available API calls on the EXIT server. The EXIT server uses a REST API. The API can only be used by users that are logged in and have sufficient privilege to alter data.  

## /api/user
* Get: Returns the information about a user. Returns: JSON with user data (see code for specifics). Expects:  user id.
* Post: Creates a new user in the database. Returns: Status code. Expects: Information about the user. The mandatory data is: user_type_id, and email. Data that should also be provided: firstName, lastName, username,  phoneNumber.
* Put: Updates the provided user. Returns: status code. Expects: data to be updated, in accordance with the data above. 
* Delete: Removes a user. Returns: status code. Expects:  user id. 

## /api/workYear
* Get: Returns the work year for a user. Returns: JSON with data (see docs for specifics). Expects: user id and year.
* Put: Updates the work year for a user. Returns: Status code. Expects: user id, year, work_hours_examiner, work_hours_supervisor,available_hours_examiner,available_hours_supervisor.

## /api/availableExaminers
* Get: Returns available examiners. Returns: JSON with data (see docs for specifics). Expects: year.

## /api/availableSupervisors
* Get: Returns available examiners. Returns: JSON with data (see docs for specifics). Expects: year.

## /api/profile
* Get: Returns profile info. Returns: JSON with data (see docs for specifics). Expects: year, username.

## /api/project
* Get: Returns information about a project. Returns: Project information in a JSON (see docs for specifics). Expects: examinerID and year.
* Post: Adds a project to the database. Returns: Status code. Expects: JSON object of a project(see docs for specifics).
* Put: Updates a project. Returns: Status code. Expects: Project ID and the data that is to be updated in a JSON (see docs for specifics)..
* Delete: Deletes a project from the database. Returns: Status code. Expects: project_ID

## /api/expertise
* Get: Returns the expertise about a user. Returns JSON with data (see docs for specifics). Expects: user_id.
* Post: Add expertise to a user. Returns Status code. Expects: Information of the expertise.
* Put: Updates the expertise of the user. Returns status code. Expects: Information of the expertise.
* Delete: Deletes the expertise of the user. Returns status code. Expects: user_id.

## /api/budgetYear
* Get: Returns a budget year. Returns JSON with data. Expects: year (empty to show all budget years).
* Post: Adds a new budget year to the DB. Returns Status code. Expects: JSON object of a project(see docs for specifics).
* Put: Update a existing budget year. Returns Status code. Expects: JSON object of a project(see docs for specifics).
* Delete: Delete a budget year. Returns Status code. Expects: year.

## /api/notes

* Put: Update the notes of a project. Returns Status code. Expects: projectID, message

## /api/projectNotes

* Put: Update the status of a project. Returns Status code. Expects: projectID, supervisorID, projectStatus, 

Example requests can be found in the testing section.