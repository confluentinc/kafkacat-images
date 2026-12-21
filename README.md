[![Try Confluent Cloud - The Data Streaming Platform](https://images.ctfassets.net/8vofjvai1hpv/10bgcSfn5MzmvS4nNqr94J/af43dd2336e3f9e0c0ca4feef4398f6f/confluent-banner-v2.svg)](https://confluent.cloud/signup?utm_source=github&utm_medium=banner&utm_campaign=oss-repos&utm_term=kafkacat-images)

# Docker images for Kafkacat

This repo provides build files for [kcat](https://docs.confluent.io/current/app-development/kafkacat-usage.html) Docker images.

## Properties

Properties are inherited from a top-level POM. Properties may be overridden on the command line (`-Ddocker.registry=testing.example.com:8080/`), or in a subproject's POM.

- *docker.skip-build*: (Optional) Set to `false` to include Docker images as part of build. Default is 'false'.
- *docker.skip-test*: (Optional) Set to `false` to include Docker image integration tests as part of the build. Requires Python 2.7, `tox`. Default is 'true'.
- *docker.registry*: (Optional) Specify a registry other than `placeholder/`. Used as `DOCKER_REGISTRY` during `docker build` and testing. Trailing `/` is required. Defaults to `placeholder/`.
- *docker.tag*: (Optional) Tag for built images. Used as `DOCKER_TAG` during `docker build` and testing. Defaults to the value of `project.version`.
- *docker.upstream-registry*: (Optional) Registry to pull base images from. Trailing `/` is required. Used as `DOCKER_UPSTREAM_REGISTRY` during `docker build`. Defaults to the value of `docker.registry`.
- *docker.upstream-tag*: (Optional) Use the given tag when pulling base images. Used as `DOCKER_UPSTREAM_TAG` during `docker build`. Defaults to the value of `docker.tag`.
- *docker.test-registry*: (Optional) Registry to pull test dependency images from. Trailing `/` is required. Used as `DOCKER_TEST_REGISTRY` during testing. Defaults to the value of `docker.upstream-registry`.
- *docker.test-tag*: (Optional) Use the given tag when pulling test dependency images. Used as `DOCKER_TEST_TAG` during testing. Defaults to the value of `docker.upstream-tag`.
- *docker.os_type*: (Optional) Specify which operating system to use as the base image by using the Dockerfile with this extension. Valid values are `ubi9`. Default value is `ubi9`.


## Building

This project builds a Docker image with Maven. The image compiles [kcat](https://github.com/edenhill/kcat) from source on Red Hat UBI and does not install Confluent Platform packages, but Maven needs Confluent's public Maven repository for the parent POMs.

### 1. Check out a `-post` branch

Build from a release branch whose name ends in `-post`, for example `8.2.5-post`. These match released Confluent Platform versions whose parent POMs are public.

**Do not** build from `master`, `8.x` or `7.x`. These are development branches, and the parent POMs they need are not public, so the build fails.

```
git clone --branch 8.2.5-post https://github.com/confluentinc/kafkacat-images.git
cd kafkacat-images
```

### 2. Add Confluent's Maven repository to `~/.m2/settings.xml`

This repo's `pom.xml` inherits from `io.confluent:common-docker`, which is published only to `https://packages.confluent.io/maven/`. Add it to `~/.m2/settings.xml`:

```xml
<settings>
  <profiles>
    <profile>
      <id>confluent</id>
      <repositories>
        <repository>
          <id>confluent</id>
          <url>https://packages.confluent.io/maven/</url>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>confluent</id>
          <url>https://packages.confluent.io/maven/</url>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>confluent</activeProfile>
  </activeProfiles>
</settings>
```

### 3. Build the image

First, find which Maven profile builds the images on your branch. Newer releases build with `docker-fabric8`. On those releases the older `docker` profile still exists but no longer builds images, so the build reports `BUILD SUCCESS` without creating any:

```
mvn help:all-profiles -N | grep -q 'Profile Id: docker-fabric8' && echo docker-fabric8 || echo docker
```

Then build with that profile:

```
mvn clean package -P<profile> -DskipTests
```

For example, on `8.2.5-post` the profile is `docker-fabric8`, so the command is `mvn clean package -Pdocker-fabric8 -DskipTests`.

If the profile is `docker` and you are on a Mac with Apple Silicon, this command fails. See [Apple Silicon and the `docker` profile](#apple-silicon-and-the-docker-profile) below.

To confirm the image was built, check that the `cp-kcat` module takes minutes rather than seconds, and list it:

```
docker images | grep cp-kcat
```

The built image is tagged `placeholder/confluentinc/cp-kcat:<version>-ubi9`, for example `placeholder/confluentinc/cp-kcat:8.2.5-ubi9`. Set `-Ddocker.registry=<your-registry>/` to use a different prefix.

### Docker Desktop on macOS

Maven's Docker plugins look for Docker at `/var/run/docker.sock`. Docker Desktop on macOS uses `~/.docker/run/docker.sock`, so set `DOCKER_HOST` before building:

```
export DOCKER_HOST=unix://$HOME/.docker/run/docker.sock
```

Without it, the build fails with `No <dockerHost> given, no DOCKER_HOST environment variable`.

### Apple Silicon and the `docker` profile

Older branches (for example `8.2.0-post`) build with the `docker` profile, which uses an older Maven plugin (`dockerfile-maven-plugin`) that does not run on Apple Silicon. The build fails with `UnsatisfiedLinkError` and `missing compatible architecture (have 'i386,x86_64', need 'arm64e, arm64e.v1, arm64, arm64')`.

On those branches, build the image with `docker build` instead. Maven is not needed, because the Dockerfile only copies files that are already in the repository. Replace `8.2.0` with the version of the branch you checked out:

```
cd kcat
docker build -f Dockerfile.ubi9 \
    --build-arg PROJECT_VERSION=8.2.0 \
    --build-arg ARTIFACT_ID=cp-kcat \
    -t placeholder/confluentinc/cp-kcat:8.2.0-ubi9 .
```

## License

Usage of this image is subject to the license terms of the software contained within. Please refer to Confluent's Docker images documentation [reference](https://docs.confluent.io/platform/current/installation/docker/image-reference.html) for further information. The software to extend and build the custom Docker images is available under the Apache 2.0 License.
