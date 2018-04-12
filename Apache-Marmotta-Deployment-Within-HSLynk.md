Apache Marmotta is being evaluated as the mechanism by which we implement [Entity Support](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/Entity-Support-in-HSLynk) within HSLynk.


# Steps:
1. LDP Authentication request from external 3rd-party web client to HSLynk Gateway/OAuth 2 Server
2. HSLynk OAuth 2 Server authenticates and sends back to the 3rd party web client an OAuth2 token they can use to make further requests (no HAL in this step; that comes later)
3. 3rd party web client makes an LDP resource request with the OAuth2 token they just obtained, attached to it.  ldp requests will have a projectId in the URI (eg GET /project/{projectId}/park/tree).  There will be a LDP-BC for each /project/{projectid}
4. LDP request gets routed to Marmotta Access Layer (MAL) for processing
5. MAL gets from HSLynk Access Layer (HAL) the user policy associated with the presented OAuth2 token.  HAL gives to MAL the project group, role, properties, etc.
6. MAL determines, based on these policy, role, properties, etc. whether this user can make this kind of request (GET/POST/PUT,etc).  [that is, MAL validates the request using the policy information]
7. MAL make request through the LDP server.
8. MAL filters the response based on policy information access.
9. MAL returns the LDP REST response to the external 3rd-party web client.

# Considerations
* Access Control: Making sure a user can only see data from the project they are a member of (or also from projects sharing with their project).  HSLynk already has a service allowing/disallowing this.

