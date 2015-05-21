	*Note: moved to [https://anypoint.mulesoft.com/apiplatform/hmis-api/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/17340/versions/18531 ](https://anypoint.mulesoft.com/apiplatform/hmis-api/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/17340/versions/18531)

        //OAUTH
	GET /authorization/authorize
	GET /authorization/{clientId}/consentmessages	  	
	POST /authorization/revocations
	POST /authorization/tokens

	//TRUSTED APP
	POST /{clientId}/clientsecret
	POST /{clientId}/redirecturis
	GET /{clientId}/redirecturis
	POST /{clientId}/approvalsubmission
	POST /{clientId}/approvaldecision
	
	// TRUSTED APP DEVELOPER COMPANY
	PUT /developer/developercompanies/{developerCompanyId}
	POST /developer/developercompanies
	DELETE /developer/developercompanies/{developerCompanyId}
	GET /developer/developercompanies/{developerCompanyId}
	POST /developer/{username}/owneddevelopercompanies
	
	// TRUSTED APP DEVELOPER SERVICE - A SERVICE CAN HAVE MULTIPLE TRUSTED APPS
	GET /developer/services/{serviceId}
	POST /developer/services
	DELETE /developer/services/{serviceId}
	PUT /developer/services/{serviceId}
	POST /developer/services/{serviceId}/apimethods
	
	POST /developer/services/{serviceId}/clients
	GET /developer/services/{serviceId}/clients
	POST /{serviceId}/approvalsubmission
	POST /{serviceId}/approvaldecision
	