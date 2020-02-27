This is a document containing all available API calls on the EXIT server. The EXIT server uses a REST API. The API can only be used by users that are logged in and have sufficient privilege to alter data.  

## /api/user
* Get: Returns the information about a user. Returns: JSON with user data. Expects: username or user id.
* Post: Creates a new user in the database. Returns: Status code. Expects: Information about the user. The mandatory data is: first name, last name, user type, and email. Data that should also be provided: KTH username, KTH email, phone number.
* Put: Updates the provided user. Returns: status code. Expects: data to be update
* Delete: Removes a user. Returns: status code. Expects: username or user id. 

## /api/project_information
* Get: Returns information about a project. Returns: Project information in a JSON. Expects: Project ID. 
* Post: Adds a project to the database. Returns: Status code. Expects: 
* Put: Updates a project. Returns: Status code. Expects: Project ID and the data that is to be updated in a JSON.
* Delete: Deletes a project from the database. Returns: Status code. Expects: Project ID