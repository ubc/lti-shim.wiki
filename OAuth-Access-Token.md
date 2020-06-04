If we include the LTI launch, then there's 3 different ways to request an OAuth access token in LTI:
1. LTI launch's auth request & response, this page will not be covering this, see [[Launch Parameters]] for this. Also see [OAuth Authorization Code Grant](#oauth-authorization-code-grant).
2. using a preconfigured shared secret via OAuth client credentials grant as specified in [RFC6749 Section 4.4](https://tools.ietf.org/html/rfc6749#section-4.4)
3. using a JWT for client authentication as specified in [RFC7523 Section 2.2](https://tools.ietf.org/html/rfc7523#section-2.2)

Both 2 and 3 can be used when a tool talks to the platform directly for the LTI service specs. However, for LTI 1.3, we only need to implement 3.

# Requesting an access token

## OAuth Client Credentials Grant using JWT

LTI 1.3 requires that access tokens be requested using the JWT method.

### Request

This is a form post request with these parameters:

* *grant_type* - Set to "client_credentials".
* *client_assertion_type* - Set to "urn:ietf:params:oauth:client-assertion-type:jwt-bearer".
* *client_assertion* - Set to JWT specified below.
* *scope* - This is a list of space delimited strings indicating what services we want to access. Each LTI service spec will have their own set of scope strings. For example, the scope string for the "Names and Role Provisioning Service" is "https://purl.imsglobal.org/spec/lti-nrps/scope/contextmembership.readonly".

*Italicized* parameters are required, but since all parameters are required, this is more to keep consistency with other pages in the wiki.

#### JWT

This is a JWT with signature (JWS), same as the ones used in the LTI launch. As many of the parameters are also used by the LTI launch, [[Launch Parameters]] might have more parameter details.

* *typ* - "JWT", the LTI security spec specifically requires this
* *alg* - "RS256", the LTI security spec specifically requires this
* kid - Key ID. Recommended if you have a key set (JWKS) so you know which key to actually use. Otherwise, it seems like the expectation is for you to try all keys.
* *iss* - Issuer. Unless you have an advanced OAuth setup with a separate OAuth server, this is just the tool's url.
* *sub* - The client id given to this tool by the platform.
* *aud* - This identifies the platform. The platform should document what you need to put in this field. For example, Canvas documentation has you putting in [the URL to Canvas' token endpoint](https://canvas.instructure.com/doc/api/file.oauth_endpoints.html#post-login-oauth2-token).
* *iat* - Issued at. Timestamp when this JWT was created.
* *exp* - Expiry. Timestamp after which this JWT is invalid.
* *jti* - JWT Identifier. This is optional in RFC7523 but is required by LTI. This should be a unique value. Unfortunately, the LTI security spec does not say what this is used for. Looking back at the RFC though, it appears to be a security mechanism against replay attacks. If the platform has already issued a token identified by jti and a second request using the same jti comes in, the platform may choose to regard this second request as a replay attack and refuse to issue a token. A jti is only valid within the expiry window, once this JWT has expired, the same jti may be reused.

### Response

Returns a JSON object that has an 'access_token' param. The access token will only contain ASCII characters and should be at least 15 characters long. IMS recommends expiration time of 1 hour.

```json
{
    "access_token" : "dkj4985kjaIAJDJ89kl8rkn5",
    "token_type" : "bearer",
    "expires_in" : 3600,
    "scope" : "https://purl.imsglobal.org/spec/lti-ags/scope/lineitem https://purl.imsglobal.org/spec/lti-ags/scope/result/read"
}
```

## OAuth Client Credentials Grant using HTTP basic auth

Looks like this is for non-LTI 1.3 but including it here just in case it turns out we need it.

### Request

This is done using an HTTP form post request.

You need to have preconfigured a key and secret on the platform for this to work. The spec calls it key and secret, but since it's actually using HTTP Basic Authentication, we can just call it a username and password.

To perform HTTP Basic Authentication, we first combine username, a colon, and then the password into a single string. Then we base64 encode this string. Then put it in the HTTP Authorization header:

* Authorization: Basic <base64(username:password)>

Example from RFC2617, if we have username "Aladdin" and the password "open sesame", the header looks like:

```http
Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==
```

Along with the header, these form request parameters must be in the body.

* *grant_type* - Set to "client_credentials"
* *scope* - This is a list of space delimited strings indicating what services we want to access. Each LTI service spec will have their own set of scope strings. For example, the scope string for the "Names and Role Provisioning Service" is "https://purl.imsglobal.org/spec/lti-nrps/scope/contextmembership.readonly".

### Response

The response should be a JSON object, with one of the keys being the access token:

```json
{
    "access_token" : "2YotnFZFEjr1zCsicMWpAA",
    "stenotype" : "bearer",
    "expires_in" : 3600,
    "scope" : "scopename1 scopename2 scopenamex"    
}     
```

## OAuth Authorization Code Grant

This is the more common browser mediated OAuth flow. I think the security spec expects that direct Tool to Platform service calls must use the client credential grants described above, so we probably don't need to worry about this. It looks like a modified form of this flow is used for the LTI launch.

# Using an access token to make service calls

The resulting access token needs to be included in the authorization header. I'm guessing this is referring to [RFC6750](https://tools.ietf.org/html/rfc6750). So we just need to add this header to our service calls:

```http
Authorization: Bearer <Access Token>
```
