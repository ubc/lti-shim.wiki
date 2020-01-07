# Prototypes

This is a draft. Edit as things change.

## Prototype 1

### Goal: Intercept [LTI 1.3 Reference Implementation](https://lti-ri.imsglobal.org/) launch message.

- A LTI RI platform configured with a resource link that launches LTI Shim
- A LTI RI tool configured to accept a launch from LTI Shim
- LTI Shim relauncher rewrites claims and attributes
  - Remove PII - send minimum data in the launch
  - Substitute stable pseudonymous user identifiers
    - For first name / last name, choose a unique (no re-use) name from a pre-populated list of names of fictional characters.
- Support only one resource link and one tool
- Configuration can be loaded from disk (e.g. `.env` file)
- Log all launches and attempted launches to application log file

## Prototype LTI Advantage (are we supporting this?)

The resource link in prototype 1 launches into a course level context. There are several extension specs that provide additional flexibility, LTI has grouped 3 of them under the label "LTI Advantage": assignment/grades, names/roles, and deep linking.

### Assignment/Grades

Sync grades back to the platform.

### Names/Roles

Sync course enrolment.

### Deep linking

Deep link is intended to allow launches into a specific assignments/quizzes/etc in the course.

### Goal: Intercept a [deep link](https://www.imsglobal.org/spec/lti-dl/v2p0/) message.

## Prototype 2 (AWS)

### Goal: Figure out how to deploy to AWS

- Deployment to AWS
  - Setup VPC
  - Setup internet gateway
  - Setup application load balancer
  - Deploy Aurora MySQL instance
  - Deploy Fargate
  - Develop Terraform script
- PIA for 'public' LTI launch to AWS ca-central-1

## Prototype 3

### Goal: Replace RI Platform with Canvas test

- Build admin CRUD site
  - Local user accounts for superadmins
    - Consider different roles with different permissions in future
    - Consider SSO (SAML) in future
  - Data model for Platform, Deployment, Context, Resource Link, JWKs/JWKSs
  - Key generation / import
- Configure Canvas test with a resource link that launches LTI Shim relauncher
  - N.B. Canvas test will be refreshed regularly
- Configure LTI Shim relauncher to accept launch message from Canvas test
- Ensure LTI Shim relauncher continues to launch Reference Implementation tool as before
- Retain ability for Reference Implementation Platform to launch LTI Shim relauncher

## Development of LTI 1.3 capability in an in-house tool

## Prototype 4

### Goal: Replace RI Tool with in-house LTI 1.3 tool

NOTE: We probably don't need to do the tool, iPeer is being upgraded to LTI 1.3 right now (without deep linking support though).

- Continue development of admin CRUD site
  - Data model for Tool
- Configure claim/data mapping from launch data to relaunch data *TBD
- Configure LTI tool to accept launches from LTI Shim relauncher
  - Use a test instance, not prod
- Configure LTI Shim relauncher to launch LTI tool
- Retain ability for LTI Shim to launch Reference Implementation tool
      
