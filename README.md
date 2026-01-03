Create a postgreSQL Database with columns

column type meaning

id |UUID| unique Task
title |TEXT| Task name
description | TEXT| Optional
status |VARCHAR| todo/in-progress/done
priority |VARCHAR| low/medium/high
created_at |Timestamp| whenCreated

//How to create...
$npm createvite@latest jira-clone -- --template react-ts

{
id:1,
title: "Fix Login Bug",
status: "todo"
}

Each status can be todo, in-progress, done

Decide which task goes where

Update task status when user moves it

Front-End:
UI/ Board/Columns/Tasks/ MakeAPI calls

DataBase:
Stores: tasks/ status/ timestamps

Backend:
RestAPIs / Business Logic/ Validation/Talks to DB.
