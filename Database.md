# UML
![AppTrackUML drawio](https://github.com/user-attachments/assets/27b98a3f-aeae-45e6-b3e7-60917b8d382b)

_Created in drawio. May be subject to change in the future._

I am aware this may not be a proper UML, however it should show what my database is.

## User

Holds information about the user, including an email and a hashed password.

_NOTE: Emails are unique as well, but users still have a unique number ID tied to them._

## JobApplication

Holds information about a job application made by a user. FK2 and FK3 are closely tied as they keep track of the job type and closed reason for the application.

## JobType and ClosedReason

They hold a set amount of rows for specific job types and reasons a job application could be closed. The reason they are separated from JobAppliation is to avoid repetitive information from being stored

### Job Types

At the time this was written the job types were:

* Full-Time
* Part-Time
* Internship
* Contract
* Temporary
* Freelance
* Seasonal
* On-Call
* Apprenticeship

_Note: I am unsure whether some of these should be included._

### Closed Reasons

At the time this was written the job types were:

* Not hiring
* Position already filled
* Looking for other people
* Declined by self
* Interview
* Accepted

_Note: Some of these are vague and the list may change_

## Login

This table keeps track of a user's login information not including their email or password.
