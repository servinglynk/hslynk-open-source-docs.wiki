Let's give an example of how to store the new 2020 HUD HMIS Data elements in HSLynk, specifically the new coordinated entry ones.  These instructions could be easily generalized to apply to any HMIS data element from any HMIS Data Standard year 2014-2020, which HSLynk supports.

These instructions would be shorter, if one were just making custom surveys with custom questions, but these instructions require an extra step, to show how to get the question and response data also into the HMIS schema as well. When the data is in the very strictly controlled HMIS Schema, then you can run the required HMIS reports HUD requires, such as the 2020 HMIS Annual Performance Report.  If you don't take this extra step, your questions and response data will be stored and retrievable, but you won't be able to get HMIS reports.

Step 1: Create a new survey

[curl command here]
POST: "/v2/surveys"
POST: "v2020/clients/{clientid}/enrollments/{enrollmentid}/assessments"

Step 2: Add pre-made 2020 HMIS Questions to the new survey you just made

[curl commands here]

POST: /clients/{clientid}/enrollments/{enrollmentid}/assessmentquestions

Step 3: Now that the survey is built, have someone take the survey, and add responses to the Coordinated Entry questions

[curl commands here]

POST: /clients/{clientid}/enrollments/{enrollmentid}/assessmentresults

Step 4: Copy the responses to the HMIS 2020 schema 

[curl commands here]
Assessments are always tied to enrollment. So you need to have the clientid and enrollmentid before posting your response to the HMIS 2020 Schema.
For example, if you want to update EventDate for an Event.
4.20.1	EventDate

PUT: /v2020/clients/{clientid}/enrollments/{enrollmentid}/events/{eventid}


related to issue #787 https://github.com/servinglynk/hslynk-open-source-docs/issues/787