# High level design

## Modules

This project will consist of three modules:
* A user-facing LTI Shim web application
* A separate web application for system administration
* A pseudonymous email remailer

### Deployment on AWS

```plain
   +----------+                      +----------+
   | LTI Shim |                      | LTI Shim |
   +----------+   ... multiple ...   +----------+
   |   ECS    |       instances      |   ECS    |
   +----------+                      +----------+
  ca-central-1a                     ca-central-1b

   (------------------)       (-------------------)
  (  RDS Aurora MySQL  )     (  ELastiCache Redis  )
  (      Multi-AZ      )     (      Multi-AZ       )
  (   (Persistence)    )     (  (Session storage)  )
   {------------------}       (-------------------)

         +----------+           +------------+
         | Remailer |           | Admin Site |
         +----------+           +------------+
         |   EC2    |           |    ECS     |
         +----------+           +------------+
       single instance         single instance
```

### Shim application

This is the main application and provides three major pieces of functionality:
* LTI message rewriting ("tool launch")
* LTI service proxying ("callbacks")
* Instructor tools:
  * Self-service resource link provisioning ("app store")
  * Pseudonymous identifier look-up tool

#### LTI message rewriting

When a user accesses an LTI link for a given tool, the link will be configured so that the platform will send a launch message to the shim instead of directly to that tool.

If this launch message is accepted by the shim, then a new launch message will be sent to the tool. The contents of the new launch message will depend on how the resource link and the tool are configured in the shim.

Depending on how the tool is configured, in between accepting the inbound launch message and sending the outbound launch message, the user may be prompted to acknowledge a message, or to set an attribute release policy for the resource link, or other actions as required.

This process must be stateful and must not permit jumping around between steps. That is, for example, the user must not be able to generate the outbound launch message without having acknowledged a mandatory message, and the user must not be able to generate multiple distinct outbound launch messages for the same inbound launch message.

#### LTI service proxying

If a platform supplies service capabilities in an inbound launch message, and the shim is configured to permit the tool to access these capabilities, then the shim should substitute its own endpoints in the outbound launch message. These shim endpoints should in turn call the platform endpoints, mapping and filtering the data in flight.

#### Resource link provisioning

A wizard allows instructors limited configuration of a tool, then the application calls the Canvas REST API to create a link in the course menu. This link should launch the shim which will in turn launch the tool.

#### Pseudonymous identifier look-up tool

Instructors and administrators may need to reveal the identity of a pseudonymous user indicated by the tool. This tool should facilitate this. Only identifiers associated with the current context should be accessible.

### Admin application

This is expected to be a basic, no-frills CRUD site. Authentication undecided between OAuth2 from Canvas and SAML.

Functionality here will be focused on system-wide configuration and any utilities required for system administrator level support.

This could be deployed together with the main shim application. In this case, they should maintain independent sessions, so that having an authenticated session in one has no effect on the other.

### Remailer

Pseudonymous email addresses will be provided to tools. If a tool sends email to such an address, the headers will be re-written and the email will be forwarded on to the intended recipient. If a reply is sent, the headers will be re-written on the reply and the reply will be forwarded back to the tool.

