# Ultimate Doom Builder Website

This repo is for building an deploying the UDB website.

It uses [Jekyll](https://jekyllrb.com/) for building static pages.

The workflow is based on [jekyll-gh.pages.yml](https://github.com/actions/starter-workflows/blob/main/pages/jekyll-gh-pages.yml) from the starter workflows repository.

## How building the website works
To properly build the website the workflow does the following:

1. Get the info of the latest 5 releases from the regular UDB repository. This info is put into the Jekyll directory structure for the build step
2. Download the files of the latest 5 releases. The files are put into the Jekyll directory structure to be uploaded to the website. We can't simply link to the files in the release, since the updater expects the files to be on the webserver
3. The `changes-in-*` files are copied into the Jekyll directory structure for inclusion in the build step
4. Revision numbers are gathered from the latest release and put into version files. These are required by the updater to check if the user's version is current or not
5. Build and deploy the website

The workflow is currently not run automatically, so after creating a release for UDB the website workflow has to be started manually.