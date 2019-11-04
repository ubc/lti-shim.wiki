```text

Tool pushes a new grade into Canvas

Previously, during tool launch:

        Browser         Canvas          Shim            Database/API    Tool

        ------------------------------->
        POST form to /lti1p3/launch/<tool id number>
        (OIDC authentication response)
        id_token=<JWT {
          ...
          "https://purl.imsglobal.org/spec/lti-ags/claim/endpoint": {
            "scope": [
              "https://purl.imsglobal.org/spec/lti-ags/scope/lineitem",
              "https://purl.imsglobal.org/spec/lti-ags/scope/result",
              "https://purl.imsglobal.org/spec/lti-ags/scope/score"
            ],
            "lineitems": <URL supplied by Canvas>,
            "lineitem": <URL supplied by Canvas>
          }>

                                        --------------->
                                        DB: Persist scope and service endpoints
                                        (per course-tool-person)

        ... later ...

        --------------------------------------------------------------->
        POST form to tool authorization endpoint
        (OIDC authentication response)
        id_token=<JWT {
          ...
          "https://purl.imsglobal.org/spec/lti-ags/claim/endpoint": {
            "scope": [
              "https://purl.imsglobal.org/spec/lti-ags/scope/lineitem",
              "https://purl.imsglobal.org/spec/lti-ags/scope/result",
              "https://purl.imsglobal.org/spec/lti-ags/scope/score"
            ],
            "lineitems": "https://lti-shim/lti1p3/lineitems/<tool id number>",
            "lineitem": "https://lti-shim/lti1p3/lineitem/<tool id number>'
          }>



Tool calls service endpoint via Shim:

        Tool            Shim            Database/API    Canvas

        --------------->
        POST https://lti-shim/lti1p3/token // Configured during tool setup
        grant_type=client_credentials
        client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer 
        client_assertion=<JWT {
          iss: <Tool name>,
          sub: <GUID assigned by Shim during tool setup>,
          aud: "https://lti-shim",
          iat: <epoch time>,
          exp: <epoch time + validity>,
          jti: <random>
        }>
        scope=https://purl.imsglobal.org/spec/lti-ags/scope/lineitems
         https://purl.imsglobal.org/spec/lti-ags/scope/lineitem
         https://purl.imsglobal.org/spec/lti-ags/scope/score

                        --------------->
                        DB: Retrieve scope, service endpoints,
                        other data and configuration, for course-tool-person
                        <---------------

                        ------------------------------->
                        POST https://canvas.ubc.ca/login/oauth2/token
                        grant_type=client_credentials
                        client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer 
                        client_assertion=<JWT {
                          iss: "LTI Shim",
                          sub: <Canvas instance id + Canvas tool id>,
                          aud: "https://canvas.instructure.com",
                          iat: <epoch time>,
                          exp: <epoch time + validity>,
                          jti: <random>
                        }>
                        scope=https://purl.imsglobal.org/spec/lti-ags/scope/lineitems
                         https://purl.imsglobal.org/spec/lti-ags/scope/lineitem
                         https://purl.imsglobal.org/spec/lti-ags/scope/score
                        <-------------------------------
                        {
                          access_token: <opaque; likely actually a JWT>,
                          token_type: "bearer",
                          expires_in: <integer>,
                          scope: "https://purl.imsglobal.org/spec/lti-ags/scope/lineitems
                           https://purl.imsglobal.org/spec/lti-ags/scope/lineitem
                           https://purl.imsglobal.org/spec/lti-ags/scope/score"
                        }

        <---------------
        {
          access_token: <random>,
          token_type: "bearer",
          expires_in: <integer>,
          scope: "https://purl.imsglobal.org/spec/lti-ags/scope/lineitems
           https://purl.imsglobal.org/spec/lti-ags/scope/lineitem
           https://purl.imsglobal.org/spec/lti-ags/scope/score"
        }



        --------------->
        POST https://lti-shim/lti1p3/lineitem
        Authorization: Bearer <access_token from Shim>
        with some parameters

                        --------------->
                        API: Map course-tool SP-PUID to PUID (Canvas SP-PUID in future)
                        <---------------

                        ------------------------------->
                        POST <service endpoint>
                        Authorization: Bearer <access_token from Canvas>
                        Rewrite parameters to use Canvas identifiers
                        <-------------------------------

        <---------------
        Rewrite response values to use Tool identifiers

```
