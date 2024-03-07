# Client

This guide will walk you through the process of setting up the client application to utilize the SSO.

## Requirements

2 parameters are needed for both SSO and the client app...
- `applicationId` - The unique identifier (ID) of the application
- `callbackUrl` - The url of the client that will handle the token which can be configured on the app's **General info** tab
![alt text](assets/CALLBACK.jpg "Callback settings")

## Initializing login request

To perform login request, app needs to navigate to...
`{URL}/api/authentication?applicationid={APPID}&callbackUrl={CALLBACKURL}`

It should launch the app's login screen...
![alt text](assets/DUMMY.jpg "Login app screen")

If the login is successful, the application would generate a **token** and redirect the user to the `callbackUrl` with the `token` as a parameter in the URL. This token can then be used by the user to authenticate and access protected resources in the application.

For example, if the callbackUrl is https://example.com/callback, the redirect URL after successful login would look something like:

```
https://example.com/callback?token=abc123xyz
```

This URL would then be handled by the application to extract the token and store it securely for the user session. This token can then be used to authenticate future requests made by the user.

## Token decoding

The token is a JSON Web Token (JWT) that can be effortlessly decoded to view the essential roles and claims contained within.

Here's an example of what a decoded token looks like...
```json
{
  "nameid": "e706effe-4d7c-4997-8ceb-42d3ac30cede",
  "given_name": "Juan dela Cruz",
  "role": "Admin",
  "permissions": [
    "app-dummy-management",
    "role-dummy-management",
    "user-dummy-management"
  ],
  "nbf": 1709777270,
  "exp": 1709863670,
  "iat": 1709777270,
  "iss": "dummy",
  "aud": "dummy"
}
```

- `iss` (issuer) and `aud` (audience) is set by the name of the applicaion.