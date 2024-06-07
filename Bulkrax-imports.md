## Importing ETDs from ProQuest

TODO:  Adapt instructions from https://github.com/gwu-libraries/scholarspace-hyrax/pull/555

## Importing works in general

TODO

## Troubleshooting FAQ

Q: When I create an importer, the administrative set that I wish to import to isn't showing up in the dropdown list.

 
A: This can occur when your user has the `admin` role and can therefore access `/importers` but does not have the `contentadmin` role; `contentadmin`s can import to any admin set.  Try adding the `contentadmin` role to your administrative user.