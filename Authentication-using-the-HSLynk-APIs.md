You need to construct the authorization header

'authorization': 'Basic:ASDFASDFdsnfnalsdfk',


Code sample:

https://github.com/ctagroup/home-app/blob/przemyslaw/imports/api/hmis-api/hmis-client.js
 
authorization is a combination of trusted app id  : app secret and then base64 encoded. (edited)


 ```
const authorization = new Buffer(`${appId}:${appSecret}` || '');

      responseContent = HTTP.post(url, {
        headers: {
          'X-HMIS-TrustedApp-Id': appId,
          Authorization: authorization.toString('base64'),
          Accept: 'application/json',
          'Content-Type': 'application/json',
        },
```