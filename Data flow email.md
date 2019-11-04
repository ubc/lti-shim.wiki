```text

Mail from tool vendor

        Tool vendor     UBC mail relay  Remailer        UBC mail relay  User's mail servers

                --------------->
                MAIL FROM:<bounces@vendor.example.com>
                RCPT TO:<100a6656-52b2-4b70-a39e-8e807ce98ef1@lti-shim>
                Received: from internal.vendor.example.com by mail.vendor.example.com
                From: "Vendor" <info@vendor.example.com>
                To: "User Pseudonym" <100a6656-522-4b70-a39e-8e807ce98ef1@lti-shim>
                Reply-To: do-not-reply@vendor.example.com
                Errors-To: bounces@vendor.example.com
                <img src="https://vendor.example.com/tracking?12345">

                                --------------->
                                MAIL FROM:<bounces@vendor.example.com>
                                RCPT TO:<100a6656-52b2-4b70-a39e-8e807ce98ef1@lti-shim>
                                Received: from vendor.example.com by mail-relay.ubc.ca for 100a6656-52b2-4b70-a39e-8e807ce98ef1@lti-shim
                                Received: from internal.vendor.example.com by mail.vendor.example.com
                                From: "Vendor" <info@vendor.example.com>
                                To: "User Pseudonym" <100a6656-522-4b70-a39e-8e807ce98ef1@lti-shim>
                                Reply-To: do-not-reply@vendor.example.com
                                Errors-To: bounces@vendor.example.com
                                <img src="https://vendor.example.com/tracking?12345">

                                                --------------->
                                                MAIL FROM:<nobody@ubc.ca> // Suppress bounces at this point
                                                RCPT TO:<user@user.example.org>
                                                From: "Vendor <info@vendor.example.com>" <81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim>
                                                To: "User Pseudonym" <100a6656-522-4b70-a39e-8e807ce98ef1@lti-shim> // Will be exposed when replying
                                                Reply-To: "do-not-reply@vendor.example.com" <218b5fa8-8a11-42c1-adb1-f2343ca51c76@lti-shim>
                                                Errors-To: nobody@ubc.ca
                                                <img src="urn:nowhere"> // Best efforts sanitization

                                                                --------------->
                                                                MAIL FROM:<nobody@ubc.ca>
                                                                RCPT TO:<user@user.example.org>
                                                                Received: from lti-shim by mail-relay.ubc.ca for user@user.example.org
                                                                From: "Vendor <info@vendor.example.com>" <81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim>
                                                                To: "User Pseudonym" <100a6656-522-4b70-a39e-8e807ce98ef1@lti-shim>
                                                                Reply-To: "do-not-reply@vendor.example.com" <218b5fa8-8a11-42c1-adb1-f2343ca51c76@lti-shim>
                                                                Errors-To: nobody@ubc.ca
                                                                <img src="urn:nowhere">


Reply to tool vendor

        Tool vendor     UBC mail relay  Remailer        UBC mail relay  User's mail servers

                                                                <---------------
                                                                MAIL FROM:<user@user.example.org>
                                                                RCPT TO:<81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim>
                                                                Received: from smtp-submit.user.example.org (logged in as user) for 81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim
                                                                From: Real User <user@user.example.org>
                                                                To: "Vendor <info@vendor.example.com>" <81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim>

                                                <---------------
                                                MAIL FROM:<user@user.example.org>
                                                RCPT TO:<81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim>
                                                Received: from smtp.user.example.com by mail-relay.ubc.ca for 81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim
                                                Received: from smtp-submit.user.example.org (logged in as user) for 81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim
                                                From: Real User <user@user.example.org>
                                                To: "Vendor <info@vendor.example.com>" <81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim>

                                <---------------
                                MAIL FROM:<nobody@ubc.ca>
                                RCPT TO:<info@vendor.example.com>
                                // Whitelist acceptable headers - Received is not allowed
                                From: "User Pseudonym" <100a6656-522-4b70-a39e-8e807ce98ef1@lti-shim>
                                To: "Vendor <info@vendor.example.com>" <81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim>
                                Errors-To: nobody@ubc.ca

                <---------------
                MAIL FROM:<nobody@ubc.ca>
                RCPT TO:<info@vendor.example.com>
                Received: from lti-shim by mail-relay.ubc.ca for info@vendor.example.com
                From: "User Pseudonym" <100a6656-522-4b70-a39e-8e807ce98ef1@lti-shim>
                To: "Vendor <info@vendor.example.com>" <81532085-e584-43a4-acf5-537be9ff4a6a@lti-shim>
                Errors-To: nobody@ubc.ca

```
