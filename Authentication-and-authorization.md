## Authentication

We use two authentication systems:

1. [CMS Identity Management (IDM)](https://www.cms.gov/data-research/cms-information-technology/cms-identity-management), which we tend to call "EUA" informally. This is a single-sign-on system built on Okta, and it includes multi-factor authentication.
2. [Django user authentication](https://docs.djangoproject.com/en/5.0/topics/auth/), which is a simple username-and-password system.

Users in our production environment use CMS IDM. Team members use Django login for development purposes.

Dev info:
* [Working with CMS Single-Sign-On](../../blob/main/README.md#working-with-cms-single-sign-on) in our readme.
* [Team developer guide (requires login)](https://docs.google.com/document/d/1ddF4Zl7FhaSmfUWYV3mAbkcqMaWIM7LK7qCqvzPYJ80/edit)

## How to log in

1. CMS IDM: `/login/`
2. Django authentication: `/admin/`

## Authorization

We have four roles: reader, editor, manager, admin.

Django includes a "groups" feature for managing permissions. We have one group for each role.

CMS IDM is connected to a "job code" system that manages authorization: individual users request a specific job code appropriate to their role for each CMS application they use. We have four job codes per IDM environment, one for each role. Each job code is connected to a Django group.

So the expected process for an IDM user is:
1. Have an IDM account
1. Request an eRegs job code within the CMS system
1. Job code is approved
1. Log into eRegs
1. eRegs automatically creates the user with the appropriate group according to their job code

[More documentation of job codes and roles (requires login)](https://confluenceent.cms.gov/display/CED/Job+codes).

For Django username-and-password authentication for team members, we create users, manage permissions, and deactivate users by hand.

## Environments

Options supported in each environment:

* Dev local
  * Django login
* Experimental branches
  * Django login
  * One branch is configured to enable Test IDM
* Dev environment
  * Django login
  * Test IDM
* Val environment
  * Django login
  * Val IDM
* Prod environment
  * Django login
  * Prod IDM