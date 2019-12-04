* Use lower camel case for JSON data element names in API requests and responses.  For example:
in [/clients/{clientId}/history](https://api.hslynk.com/?urls.primaryName=2020%20Apis#/default/GET_clients_clientId_history) , the GET response has this payload: 

> "groupBy": "dateUpdated"
            }
          ]
        }
      }
    },
    "enrollmentLinks": {
      "educations": {
        "1": {
          "2018-11-13T00:17": [
            {
              "data": [
                {
                  "rel": "3130d17b-c60a-473c-99f9-83e6886a9b7d",
                  "href": "/hmis-clientapi/rest/v2020/clients/00ba9b0a-bf0a-411f-9ad3-56194beb9e8a/enrollments/03c9fbfc-a3a0-42f4-b304-3f7dc3ad2113/educations/3130d17b-c60a-473c-99f9-83e6886a9b7d"
                }
              ],
              "groupBy": "submissionDate"

* for API signatures, use lower camel case like this: /clients/{clientId}/enrollments/{enrollmentId}/exits/{exitId}/exitHousingAssessments/{exitHousingAssessmentId}



 