# Release instructions #

We are hosting the release binaries on Google Cloud Storage service.
Here is how to push the compiled binaries to the bucket:

    gcloud storage cp bazel-bin/espcli gs://endpoints-release/$VERSION/bin/$OSTYPE/amd64/
    gcloud storage objects update gs://endpoints-release/$VERSION/bin/$OSTYPE/amd64/espcli --predefined-acl=public-read
    
Make sure your version matches git tag as well as the name in `version.go` source file.
ESP CLI Version follows semantic version convention (for example, v1.0.3).
$OSTYPE should be either `darwin` or `linux`. Make sure to compile the static binary on
the destination OS before pushing the binaries.

