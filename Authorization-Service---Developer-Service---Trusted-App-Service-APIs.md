	//OAUTH
	GET /authorization-service/authorize
	GET /authorization-service/{clientId}/consentmessages	  	
	POST /authorization-service/revocations
	POST /authorization-service/tokens

	//TRUSTED APP
	POST /{clientId}/clientsecret
	POST /{clientId}/redirecturis
	GET /{clientId}/redirecturis
	POST /{clientId}/approvalsubmission
	POST /{clientId}/approvaldecision
	
	// TRUSTED APP DEVELOPER COMPANY
	PUT /developer-service/developercompanies/{developerCompanyId}
	POST /developer-service/developercompanies
	DELETE /developer-service/developercompanies/{developerCompanyId}
	GET /developer-service/developercompanies/{developerCompanyId}
	POST /developer-service/{username}/owneddevelopercompanies
	
	// TRUSTED APP DEVELOPER SERVICE - A SERVICE CAN HAVE MULTIPLE TRUSTED APPS
	GET /developer-service/services/{serviceId}
	POST /developer-service/services
	DELETE /developer-service/services/{serviceId}
	PUT /developer-service/services/{serviceId}
	POST /developer-service/services/{serviceId}/apimethods
	
	POST /developer-service/services/{serviceId}/clients
	GET /developer-service/services/{serviceId}/clients
	POST /{serviceId}/approvalsubmission
	POST /{serviceId}/approvaldecision
	