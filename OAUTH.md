1 Authorization Endpoint
Purpose

This endpoint is used by the client to obtain authorization from the HMIS user via user-agent (typically a web browser) redirection.It handles active session lookup (via cookie), authenticating the user, and user consent.

GET /oauth/authorize?<query_string_parameters...>

response_type 
client_id 
redirect_uri 
state 
access_type
approval_prompt 