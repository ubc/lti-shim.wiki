JWK is a standard for describing cryptographic public and private keys using JSON. In LTI 1.3, these keys are used to sign and verify JWTs (e.g.: `id_token` in the [[authentication response|Launch-Parameters#authentication-response-platform-to-tool]]).

## Key Generation
LTI security framework does not specify who will generate the keys, so pretty much anything goes. It seems they want to see what the market adopts before specifying one.

It probably makes more sense for the platform and the tool to independently generate their own set of keys and exchange the public keys with each other, since that's how every other public key cryptography protected services work on the internet.

## Key Distribution

As an alternative to out-of-band key distribution: Public keys can be distributed as a JSON at some public endpoint, as long as it follows the format: {"keys": [{...}, ...]}

This is called a JSON Web Key Set (often abbreviated JWKS).

[Example from the IMS Test Tool](https://lti-ri.imsglobal.org/platforms/643/platform_keys/656.json).

## Params

Each key is described by a JSON object with the following params.

### Common Params

Note that RFC7517 only defines these as "common" params, there's no hard requirement that they must all be present.

* kty (key type): The cryptographic algorithm used to generate the key, common identifiers are registered at [IANA](https://www.iana.org/assignments/jose/jose.xhtml#web-key-types). LTI 1.3 currently only requires support for "RSA" in this field.

* use: How the key should be used. Since LTI 1.3 only uses the key for signatures, the value here should be "sig".

* key_ops: What operations should the key be used for. Since we're using it for signatures, this should be a JSON array of "sign" and "verify".

* alg: The algorithm used with the key. Acceptable values are defined in [RFC7518](https://www.rfc-editor.org/rfc/rfc7518.html#page-6). This should be "RS256". The LTI security framework is a bit ambiguous in this section. In many places, it says that we SHOULD use RS256 and that using other algorithms limits interoperability. But it also says that RS256 MUST be used "as a minimum", which seems to imply that the stronger RS384 and RS512 might also needs to be supported?! We'll just use RS256 for now.

* x5\* params: X.509 certificate params that we shouldn't have to worry about.

### Public Key Required Params

These were specified by LTI 1.3 as required params for public keys

* _kid_ (key ID): This can be any kind of string that uniquely identifies a key. This is an optional param in RFC7517 but is a required param in LTI for key management. Technically, the LTI security framework says we can reuse the key ID if it's a different key type. So if we ever support anything other than RSA, we probably should pair kid with the kty param, if it exists, for use as an identifier.

* _n_: modulus for the RSA public key. Base64urlUInt-encoded.

* _e_: exponent for the RSA public key. Base64urlUInt-encoded.

