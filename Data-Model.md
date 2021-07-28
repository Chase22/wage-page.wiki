# Data Model

## Relation
![](https://github.com/Chase22/wage-page/blob/main/images/relations.png)

## User
One User on the Website. Represents one Person

Field | Description
----- | ------
Username | A freely choosen username used for login and display
Full Name | The full name of the User. Optionally used as their account name
Email | Used to contact the User

## Job
A Job that One Person holds at a Company at a certain time. 

Field | Description
----- | ------
User | User Reference
Company | Company Reference
Start Date | Date since the Job started
End Date | The Date the User quit the job
Position | The position the Job is filling
Tags | Additional Tags to narrow in the Job into categories

## Wage
One set of benifits a Job offered during a given time frame. Each Job can only have 1 active Wage at any time

Field | Description
----- | ------
Job | Job Reference
Since | The date since when the user is getting this wage
Amount | The amount of money that is paid
Currency | The currency in which the amount is paid
Paid Leave | The number of paid vacation days per year
Work Hours | Weekly hours of work

## Company
A company in which a job is offered

Field | Description
----- | ------
Name | The name of the company or subcompany
City | The city the Company is situated in