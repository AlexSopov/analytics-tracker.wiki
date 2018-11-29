# Tracking 
Tracking API handler requests for tracking different types of events.
### /track/\<project\>
**Description**: Track event data for project specified in \<project\> parameter (stores appropriate data in database). **NOTE** appropriate data should be sent for each event type. See valid data in [database section](https://github.com/AlexSopov/analytics-tracker/wiki/Database).<br>
**Method**: POST <br>
**Parameters**:<br>
* *project* - the project for which event is executed. Must be valid.<br>

**Body**:<br>
* *event* - event type.
* *data* - data of event.

**Response**
* *204* - OK on success.
* *400* - if project doesn't exists, or validation failed.

*Request example*:
```JSON
POST /track/acme
{
    "event": "purchase",
    "data": {"customer_id": 111}
}
```
Response: 204