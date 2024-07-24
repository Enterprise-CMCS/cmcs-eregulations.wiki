Each Django user group within eRegs is associated with an IDM EUA Job Code (with a login, see [details about the job codes](https://confluenceent.cms.gov/display/CED/Job+codes)). Permissions for the Django user groups are assigned within the Django admin system, and they vary based on Django's currently configured models and the methods configured for those models.

## General permissions

A Django user is first assigned the Active status field as a checkbox on their profile for any of the following permissions to apply.

To sign in to the admin site, whatever their group, a user is assigned the Staff status field as a checkbox on their profile. *Is this necessary and correct, or should it be handled by the groups?*

It's probably worth assigning this checkbox on the group level, if that is possible and the checkbox is necessary, so that we're not assigning user permissions in more than one place.

## EREGS_READER

This user group currently has no assigned permissions. Any permissions that are assigned through these methods apply only to the Django admin system, not to the front end of the website, which is the only part of the website that EREGS_READER users access.

## EREGS_EDITOR

This user group has manually assigned permissions to create, read, update, and delete resources. Resource objects inherit the properties of resources.

### Base class: Resources for regulations

#### Model: Federal Register Link
- Can add Federal Register Link
- Can change Federal Register Link
- Can delete Federal Register Link
- Can view Federal Register Link

#### Model: Internal Category
- Can add Internal Category
- Can change Internal Category
- Can delete Internal Category
- Can view Internal Category

#### Model: Internal file
- Can add Internal file
- Can change Internal file
- Can delete Internal file
- Can view Internal file

#### Model: Internal link
- Can add Internal link
- Can change Internal link
- Can delete Internal link
- Can view Internal link

#### Model: Internal Subcategory
- Can add Internal Subcategory
- Can change Internal Subcategory
- Can delete Internal Subcategory
- Can view Internal Subcategory

#### Model: Public Category
- Can add Public Category
- Can change Public Category
- Can delete Public Category
- Can view Public Category

#### Model: Public link
- Can add Public link
- Can change Public link
- Can delete Public link
- Can view Public link

#### Model: Public Subcategory
- Can add Public Subcategory
- Can change Public Subcategory
- Can delete Public Subcategory
- Can view Public Subcategory

#### Model: Subject
- Can add Subject
- Can change Subject
- Can delete Subject
- Can view Subject

## EREGS_MANAGER

This user group is manually assigned all of the previous permissions from EREGS_EDITOR. Additionally, managers receive the following additional capabilities.

### Base class: Resources for regulations

#### Model: Resource Group
It's possible that these capabilities will at some point be useful for EREGS_EDITOR users, but for now they are specific to EREGS_MANAGER and EREGS_ADMIN users.
- Can add Resource Group
- Can change Resource Group
- Can delete Resource Group
- Can view Resource Group

### Base class: postgres based search for regulations

#### Model: synonym
- Can add synonym
- Can change can change synonym
- Can delete synonym
- Can view synonym

## EREGS_ADMIN

This user group has no assigned permissions. Each user within the group is assigned the Superuser status field as a checkbox on their profile, giving them all capabilities on the site.

*It's probably worth doing this on the group level, if that is possible, so that we're not assigning user permissions in more than one place.*