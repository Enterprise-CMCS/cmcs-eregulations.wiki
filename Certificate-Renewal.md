On a yearly basis the certificate for regulations-pilot.cms.gov must be renewed.  To do that you must follow the following steps.  These steps assume you are using a mac or other linux based system.

Create a CSR (Certificate Signing Request) by running "openssl req -new -newkey rsa:2048 -nodes -keyout regulations-pilot.cms.gov.key -out regulations-pilot.cms.gov.csr"

You will be prompted to answer several questions and to create a password (write this down)

Send regulations-pilot.cms.gov.csr to CMS (the specific person may change)

Receive an e-mail from Entrust with the new certificate attached.  Download and unzip the attached .zip file

Log into AWS and go to certificate manager.  Select import certificate.
The next screen asks for the following 3 things:

Certificate body - ServerCertificate.crt from E-mail from entrust

Certificate private key - The .key file generated in step 1

Certificate chain - SRoot.crt from E-mail from entrust

Go to API Gateway and choose "prod-cmcs-eregs-site"
click edit and choose the new certificate

Check the certificate using your browser.  You may need to refresh FF (https://support.mozilla.org/en-US/kb/refresh-firefox-reset-add-ons-and-settings?redirectslug=reset-firefox-easily-fix-most-problems&redirectlocale=en-US)

This should smooth the process next time.