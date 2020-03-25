### How to create a survey and a section within it
 1. Create Survey: POST /v2/surveys
    * Doc: https://docs.hslynk.com/?urls.primaryName=Survey%20Service%20Api#/default/POST_v2-surveys
 1. Create Sections: POST /surveys/{surveyid}/surveysections 
    * Doc: https://docs.hslynk.com/?urls.primaryName=Survey%20Service%20Api#/default/POST_surveys-surveyid-surveysections

### How to copy an existing survey to modify it.
  * API not available for copy survey, but it could be scripted on the client side, which we have seen performed successfully, easily enough  
  * API to modify survey: PUT /v2/surveys/{surveyid} 
   
### How to create custom questions
 1. First we need to create a question group. 
    * API POST /questiongroups
    * Doc: https://docs.hslynk.com/?urls.primaryName=Survey%20Service%20Api#/default/POST_questiongroups
 1. Create questions in a group: 
    * API: POST /v2/questiongroups/{questiongroupid}/questions
    * Doc: https://docs.hslynk.com/?urls.primaryName=Survey%20Service%20Api#/default/POST_v2-questiongroups-questiongroupid-questions

### How to use a hard-coded 2020 HMIS question in a survey section
  * there are two ways:
  1. Create same HMIS question in Survey
      * API: POST /v2/questiongroups/{questiongroupid}/questions
      * Doc: https://docs.hslynk.com/?urls.primaryName=Survey%20Service%20Api#/default/POST_v2-questiongroups-questiongroupid-questions
  1. Maintain question information in surveyDefinition attribute as Stringified JSON.
      * API: POST /v2/surveys
      * Doc: https://docs.hslynk.com/?urls.primaryName=Survey%20Service%20Api#/default/POST_v2-surveys
  * For actually populating the HMIS version specific schemas with responses (double-posting to the HMIS schema and to the Survey response), please see this related how-to: * see this in-depth how-to on the subject: https://github.com/servinglynk/hslynk-open-source-docs/wiki/How-to-use-the-survey-builder-tool-in-HSLynk-to-capture-APR-reportable-HMIS-data-elements
      
### How to copy custom questions from one survey to another
  * API not available yet, though this could be scripted on the client side, which we have seen performed successfully, easily enough  

### How to make the survey live
  * API: GET /v2/surveys/{surveyid}
  * Doc: https://docs.hslynk.com/?urls.primaryName=Survey%20Service%20Api#/default/GET_v2-surveys-surveyid