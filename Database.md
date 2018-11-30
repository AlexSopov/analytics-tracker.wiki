## Overview
In tracking events we have 2 main domain objects: project - for which event is executed, and event - directly event that is raised for project. <br>
As there can be different types of event, each event type is stored in different table and has reference to project for which it was raised.<br> 
You can see database declaration [here](https://github.com/AlexSopov/analytics-tracker/tree/master/app/tracker/models) <br>
As test and development database engine SQLite is used. On production server, PostgreSQL will be used.


## Schema
### Table: project
Simple info about project. Just unique name.

| Column   |      Type      |  Description |
|----------|:-------------:|:------|
| Name |  String(120) | Unique name and identifier for project |

### Table: event
Generic info for each project. Because each event *must* belong to project, this table stores info about event and project for which it is executed.

| Column   |      Type      |  Description |
|----------|:-------------:|:------|
| id |  Integer | Unique identifier for event |
| project_name |  String(120) | Name of project for which event is executed |

### Table: purchase_event <- *event*
Event of purchase. Inherits *event* and adds one more specific attribute: customer_id

| Column   |      Type      |  Description |
|----------|:-------------:|:------|
| customer_id |  Integer | Customer id of purchase action |

### Table: purchase_event <- *event*
Event of click. Inherits *event* and adds one more specific attribute: track_id

| Column   |      Type      |  Description |
|----------|:-------------:|:------|
| track_id |  String(15) | Track id of click event |