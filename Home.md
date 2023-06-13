# LTI Shim Overview
The LTI Shim acts like a Learning Tools Interoperability (LTI) 1.3 proxy with the goal of protecting student privacy. A Platform (such as Canvas) will add the LTI Shim as a Tool. A Tool, such as math homework system Webwork, adds the LTI Shim as a Platform. The LTI Shim can then be configured to connect these two Platform and Tool together. LTI requests is first passed through a privacy filter that replaces real personal information with an anonymized identity (or vice versa in reverse), then forwarded to the target Platform or Tool.

[[https://github.com/ubc/lti-shim/blob/prototype4/doc/img/lti_shim_overview.png|Chart with overview of data flow in LTI Shim]]

The LTI Shim implements the LTI 1.3 spec and aims to be compatible with any LTI 1.3 compliant implementations for both Platform and Tool. LTI service specs such as the LTI Advantage suite is implemented (NRPS, AGS, Deep Linking).

## Basic Usage Flow

It is assumed that Platforms contain real identity information and we're trying to prevent leakage of real personal information to Tools.

The choice of whether to use an anonymized identity is up to the student. On the first initial launch, a student will pause on a page in the Shim to pick whether they want to permit the usage of their real identity.

If a student permits the usage of their real identity, then the Shim will pass the personal information through as is with no modification. Such as during LTI Launch:

[[https://github.com/ubc/lti-shim/blob/prototype4/doc/img/lti_shim_launch_real_identity.png|Chart showing pass through of real identity during LTI Launch]]

If a student choose to use an anonymized identity, then the Shim will generate an anonymized identity to take the place of the student's real personal information. Such as during LTI Launch:

[[https://github.com/ubc/lti-shim/blob/prototype4/doc/img/lti_shim_anonymized_launch.png|Chart showing a fake identity used during LTI Launch]]

This anonymized identity is consistent for the same course and the same tool. If it's a different course in the same tool, then a new anonymized identity will be generated.

The anonymized identity will be deanonymized if the Tool sends back information, such as grades. This allows the platform to record assignment progress and grades for the real student:

[[https://github.com/ubc/lti-shim/blob/prototype4/doc/img/lti_shim_deanonymized_service_call.png|Chart showing deanonymized grade passback]]