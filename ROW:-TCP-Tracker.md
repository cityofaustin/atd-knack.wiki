This module is currently in the [Data Tracker application](https://data.mobility.austin.gov/data-tracker/#), called `Traffic Control Plans`. 

Basic structure: 

* `+ TCP record created (Parent)`- Status reflects what TCP submission status is
  * `TCP submission entry`- Status: `Returned`
  * `TCP submission entry`- Status: `Review In Progress`

On `tcp_tracking_submissions` object table

Fields:

* `STATUS APPROVED` - w/ conditional rules 
  * (SUBMISSION STATUS is `APPROVED`, custom value = 1; SUBMISSION STATUS is not `APPROVED`, custom value = 0)

* `STATUS RETURNED`- w/ conditional rules 
  * (SUBMISSION STATUS is `RETURNED`, custom value = 1; 
  * SUBMISSION STATUS is not `RETURNED`, custom value = 0)
* `STATUS REVIEW IN PROGRESS`- w/ conditional rules 
  * (SUBMISSION STATUS is `REVIEW IN PROGRESS`, custom value = 1; 
  * SUBMISSION STATUS is not `REVIEW IN PROGRESS`, custom value = 0)
* `STATUS PENDING`- w/ conditional rules 
  * (SUBMISSION STATUS is `PENDING`, custom value = 1; 
  * SUBMISSION STATUS is not `PENDING`, custom value = 0)
* `STATUS REJECTED`- w/ conditional rules 
  * (SUBMISSION STATUS is `REJECTED`, custom value = 1; 
  * SUBMISSION STATUS is not `REJECTED`, custom value = 0)
* `STATUS NO REVIEW REQUIRED` - w/ conditional rules 
  * (SUBMISSION STATUS is `NO REVIEW REQUIRED`, custom value = 1; 
  * SUBMISSION STATUS is not `NO REVIEW REQUIRED`, custom value = 0)
