# Quick endpoint list
This page lists all the endpoints that this API offers, with a quick example of a valid request and response.
If an endpoint requires more information, a separate page for that endpoint will be available.

## Auth
### /auth-token-api/

POST username and password to obtain a Auth token.
***Token Auth is not functional at the time of writing this***

## Read Data
### GET /races/
*Race List*

Returns a list of all the races that are saved in it's database.

### GET /races/{pk}/
*Race Details*

Returns a paginated view of all the data points of the race {pk}. {pk} being the primary key of the race. 

*Use the url field from the /races/ list for easy access to race details*

## Save Data
All the requests to save data to the system require Authentication in the for of (for now) basic Auth.

To Authenticate, make sure you're sending a properly formatted Basic Auth header with a valid username and password.

### POST /races/
*Create a new race*

Send the required race informations to create a new race.

### POST /races/{pk}/add_data/
*Add data points to a race*

Send a data point list to this endpoint to add it to the race with the id {pk}, provided that race already exists.