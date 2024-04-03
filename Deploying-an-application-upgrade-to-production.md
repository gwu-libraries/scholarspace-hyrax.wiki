## Update the version label in `config/locales/hyrax.en.yml`

Update this property:

`local_product_version:  "2.1.0"`


## Tag the code base

Create the tag

`tag -a 2.1.0 -m '2.1.0'`

Push the new tag to GitHub

`git push origin 2.1.0`

## Create the release and create the docker image.

In the release notes landing page for the draft release note, edit associate the release notes, associate with a tag, and click Publish Release.

This kicks off the `Create and publish a Docker image` Github action.   The run should have the name of the tag, e.g. `2.1.0`.  This should run fairly quickly.

Confirm that Recent tagged image versions at https://github.com/gwu-libraries/scholarspace-hyrax/pkgs/container/scholarspace-app shows the new image.  Copy the path to the image, e.g. `ghcr.io/gwu-libraries/scholarspace-app:2.1.0`

## Edit `docker-compose.yml`

Update the app image path in `docker-compose.yml`.




