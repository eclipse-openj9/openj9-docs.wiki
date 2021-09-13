Three hosting sites are available for OpenJ9 user documentation:

- Staging site for testing and reviewing pull requests
- Draft documentation site for preparing documentation for the next OpenJ9 release: https://eclipse-openj9.github.io/openj9-docs/
- Published documentation site for the latest release of OpenJ9: https://www.eclipse.org/openj9/docs/

All build processes associated with these sites are driven from Eclipse Jenkins infrastructure. 

## Eclipse Jenkins instance

Jobs run on the [Eclipse OpenJ9 Jenkins instance](https://openj9-jenkins.osuosl.org/view/Website-Doc/).

The user documentation jobs use Docker containers that run from an image that is pulled from [Docker hub](https://hub.docker.com/r/eclipse/openj9-docs).

### Building the Docker image

The image is built from the [`buildenv/DockerFile`](https://github.com/eclipse-openj9/openj9-docs/blob/master/buildenv/Dockerfile), which contains all the components required to build and test the user documentation. 

Changes to the image are tested and updated by using a pull request. Typing `Jenkins build container` in a PR that contains Dockerfile changes runs a [pipeline script](https://github.com/eclipse-openj9/openj9-docs/blob/master/JenkinsFile_build_container.groovy) that pushes a new Docker image to Docker Hub with a tag name that matches the PR number. You can pull this image and run a local build of the documentation source to verify changes. When verified, merge the PR and run [Build-Doc-Docker_Container](https://openj9-jenkins.osuosl.org/view/Website-Doc/job/Build-Doc-Docker_Container/) to update the image at Docker hub. 

:warning: When updating the container to use later versions of MkDocs and MkDocs-material, changes might be required to CSS and javascript files. 

:pencil: To run the pipeline script, you must be listed as an approved user in the Jenkins job.

## Staging site 

The staging environment is provided on GitHub pages, which is built from the [openJ9-docs-staging repository](https:/github.com/eclipse-openj9/openj9-docs-staging).

To stage updated docs, trigger a job from a pull request by typing `Jenkins doc stage` in a comment field. This comment triggers a [pipeline script](https://github.com/eclipse-openj9/openj9-docs/blob/master/JenkinsFile_build_doc.groovy) 
that builds and publishes the content to `https://eclipse.github.io/openj9-docs-staging/<pull_request_number>`. The pipeline script copies the `theme/base.html` file from the Material source in the Docker container and injects some HTML markup so that a banner is displayed on every page to distinguish it from the production documentation.

:pencil: To run the pipeline script, you must be listed as an approved user in the Jenkins job.

## Draft documentation

When a pull request is reviewed and approved, the PR is merged by a committer. The merge job triggers a [pipeline script](https://github.com/eclipse/openj9-docs/blob/master/JenkinsFile_build_doc.groovy)
that builds and publishes the documentation to the [Draft OpenJ9 user documentation](https://eclipse.github.io/openj9-docs/). The pipeline script copies the `theme/base.html` file from the Material source in the Docker container and injects some HTML markup so that a banner is displayed on every page to distinguish it from the production documentation.

## Published documentation

When the documentation for an OpenJ9 release is ready to publish (ie it's complete and there are no errors from the "mkdocs build" command in the log output from the [draft build](https://openj9-jenkins.osuosl.org/view/Website-Doc/job/Build-Doc-Push_to_ghpages/)), a release branch is created on the `openj9-docs` repository with the naming format `openj9-docs-0.XX.0`.

At the appropriate time, this branch is published to the Eclipse website by running the [Build-Doc-Push_to_Eclipse](https://openj9-jenkins.osuosl.org/view/Website-Doc/job/Build-Doc-Push_to_Eclipse/) job, 
which takes a parameter of `RELEASE_BRANCH` (i.e. `openj9-docs-0.XX.0`).

This job builds and deploys the release branch to the `master` branch of the [Eclipse OpenJ9 docs GIT repository](https://git.eclipse.org/c/www.eclipse.org/openj9/docs.git/). Changes to the `master`
branch trigger a publication to the [Eclipse OpenJ9 user documentation site](https://www.eclipse.org/openj9/docs/).

The job also runs a special build of the documentation for offline use and puts a zip (`openj9-docs-0.XX.0.zip`) of this content in the [Downloads](https://github.com/eclipse-openj9/openj9-docs/tree/master/downloads) directory of the `openj9-docs` repository (`master`). The special build adds a string to the MkDocs configuration file (`mkdocs.yml`) to set `use_directory_urls: false`, which is configured by the pipeline script during a merge request.

