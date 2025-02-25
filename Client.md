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

**Note: The token returned in this URL is not the `accessToken`; it is a temporary `requestToken`. This `requestToken` will later be used to obtain the `accessToken`.

To do this, the client must send a separate request to the endpoint:

```
{URL}/api/sso/token?requestToken=${REQUESTTOKEN}
```

This request exchanges the `requestToken` for the `accessToken`, which is then used to authenticate future requests made by the user.

The response from this request will look like this:

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "access_token": "string",
  "expires": "2025-02-23T08:50:15.850Z",
  "token_type": "string"
}
```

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

- `iss` (issuer) and `aud` (audience) is set by the name of the application.

## Client authentication

In Single Sign-On (SSO) systems utilizing JSON Web Tokens (JWTs), it's imperative to ensure consistency across certain JWT parameters between the Identity Provider (IdP) and the Service Provider (SP). This alignment guarantees seamless and secure authentication processes.

### Key Parameters:

- **Issuer (iss)**:
  - The `iss` claim within the JWT specifies the entity that issued the token, i.e., the IdP.
It serves as a digital signature indicating the source of authentication.
The SP must validate that the "iss" claim matches the expected IdP to ensure the authenticity of the JWT.

- **Audience (aud)**:
  - The `aud` claim defines the intended recipient(s) of the JWT, typically the SP.
It ensures that the token is only accepted by authorized parties.
The SP should verify that the "aud" claim matches its own identifier to prevent unauthorized token usage.

- **Issuer Signing Key(IssuerSigningKey)**:
  - The cryptographic key utilized by the IdP to sign JWTs.
It ensures the integrity and authenticity of the token.
The SP must possess the corresponding `IssuerSigningKey` to verify the signature of incoming JWTs.  
    
    
  - In the architecture of Single Sign-On (SSO) systems, the `IssuerSigningKey`, often represented as a **PEM** file, plays a crucial role in verifying JSON Web Tokens (JWTs) issued by the Identity Provider (IdP). The **PEM file** contains the public key that the client must use to validate the JWT's authenticity.

  - When the **PEM file** (typically named `public_key.pem`) is located in the **root folder** of the **SSO system**, it simplifies the process of accessing and managing the cryptographic key. This setup allows clients to retrieve the public key efficiently for use in validating the JWTs received from the IdP.

### Recommendations for Client
- Verify that the `iss` claim matches the expected IdP identifier.
- Ensure that the `aud` claim corresponds to the SP's identifier.
- Obtain and securely manage the **PEM** file containing the `IssuerSigningKey` for signature verification. This is crucial for authentication.
- Encryption used: The encryption method used for the `IssuerSigningKey` is **RSA**, which ensures a high level of security for the token verification process.

For more info, please visit this [link](https://devblogs.microsoft.com/dotnet/jwt-validation-and-authorization-in-asp-net-core/).

## Signing-out

To perform logout request, app needs to navigate to... `{URL}/logout?applicationid={APPID}&callbackUrl={CALLBACKURL}`

This will ensure **cookies** are removed and client will be navigated to app's log-in screen.