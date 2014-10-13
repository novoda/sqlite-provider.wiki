# Releasing to bintray

The project can be released from the CI by triggering a manual build and checking the `MANUAL_PUBLISH` box:
![](https://s3-eu-west-1.amazonaws.com/uploads-eu.hipchat.com/25686/374624/GUA5ZfPood5kUSi/90fab69c-4eec-11e4-80c7-1b4d4598e228.png)

That value is set to false by default so every time a PR is merged it won't publish to bintray, it will only publish when the build is triggered manually and the checkbox is checked.

## How it works

The Job configuration on the CI already contains the credentials to publish to bintray so you don't have to worry about it. The task that must be used to deploy is `publishReleaseToBintray`. This task runs both `generateRelease` and `bintrayUpload`, this means all the necessary files to publish to a maven repo will be generated first and then the bintray upload will be executed which will publish the new version of the library.

## Credentials

In order to release we use hal's credentials in bintray (using Github login), which are passed in as command line parameter in the CI.