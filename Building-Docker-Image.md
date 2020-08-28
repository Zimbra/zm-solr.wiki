The docker image is built using the `make build-zmc-solr` command in the `zm-docker` repo.

Unfortunately, changes made in the `zm-solr` repo are not immediately reflected by the build process. Instead, the contents of `zm-solr` are packaged in a tarball and uploaded to an S3 bucket as a snapshot. The Dockerfile fetches this snapshot and unpacks its contents accordingly.

Creating this tarball is done with the `ant gen-zm-solr-docker` target. This creates a tarball with all the necessary pieces:
* `solrplugins.jar` (containing all custom solr components)
* `zm-common.jar` (fetched from zm-mailbox directory)
* `javax.mail` jar (fetched from local ivy cache)
* Configsets and other config files

This ant target takes two properties as parameters:
* `ivy.cache.dir` points to the absolute location of the ivy cache, so that the `javax.mail` jar can be located (defaults to `/home/zimbra/.ivy2/cache`)
* `zm.mailbox.dir` points to the relative location of the zm-mailbox repo, so that `zm-common.jar` can be located (defaults to `../zm-mailbox`)

The resulting tarball is called `zm-solr-docker-deps-{YYYYMMDD}.tar.gz`. 

This tarball then needs to be manually uploaded to the `docker.zimbra.com/assets` S3 bucket, and the solr Dockerfile needs to be updated to fetch this latest snapshot.

In summary, the steps to having a change in the zm-solr repo be reflected in a Docker image are:
1. Make the required changes in the `zm-solr` repo (solr plugins, schema, solrconfig…)
2. Run `ant gen-zm-solr-docker`, specifying the ivy cache and zm-mailbox location if necessary
3. Upload the resulting tarball to `docker.zimbra.com/assets` S3 bucket
4. Update the permissions on this file in S3, adding READ permissions for the “Everyone” grantee.
5. Update `zm-docker/solr/Dockerfile` by changing the S3 target in the `RUN curl -s -k…` step to the latest snapshot.
6. `make build-zmc-solr` will now build an image using this new snapshot.
