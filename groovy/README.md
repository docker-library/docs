<!--

********************************************************************************

WARNING:

    DO NOT EDIT "groovy/README.md"

    IT IS AUTO-GENERATED

    (from the other files in "groovy/" combined with a set of templates)

********************************************************************************

-->

**Note:** this is the "per-architecture" repository for the `ppc64le` builds of [the `groovy` official image](https://hub.docker.com/_/groovy) -- for more information, see ["Architectures other than amd64?" in the official images documentation](https://github.com/docker-library/official-images#architectures-other-than-amd64) and ["An image's source changed in Git, now what?" in the official images FAQ](https://github.com/docker-library/faq#an-images-source-changed-in-git-now-what).

# Quick reference

-	**Maintained by**:  
	[the Apache Groovy project](https://github.com/groovy/docker-groovy)

-	**Where to get help**:  
	[the Docker Community Slack](https://dockr.ly/comm-slack), [Server Fault](https://serverfault.com/help/on-topic), [Unix & Linux](https://unix.stackexchange.com/help/on-topic), or [Stack Overflow](https://stackoverflow.com/help/on-topic)

# Supported tags and respective `Dockerfile` links

-	[`7.0.0-alpha-1-jdk21`, `7.0-jdk21`, `7-jdk21`, `7.0.0-alpha-1-jdk21-noble`, `7.0-jdk21-noble`, `7-jdk21-noble`, `7.0.0-alpha-1-jdk`, `7.0-jdk`, `7-jdk`, `7.0.0-alpha-1`, `7.0`, `7`, `7.0.0-alpha-1-jdk-noble`, `7.0-jdk-noble`, `7-jdk-noble`, `7.0.0-alpha-1-noble`, `7.0-noble`, `7-noble`](https://github.com/groovy/docker-groovy/blob/4361461f8b148d132189ac9c70e5206590be4ee8/groovy-7/jdk21/Dockerfile)

-	[`7.0.0-alpha-1-jdk17`, `7.0-jdk17`, `7-jdk17`, `7.0.0-alpha-1-jdk17-noble`, `7.0-jdk17-noble`, `7-jdk17-noble`](https://github.com/groovy/docker-groovy/blob/4361461f8b148d132189ac9c70e5206590be4ee8/groovy-7/jdk17/Dockerfile)

-	[`7.0.0-alpha-1-jdk25`, `7.0-jdk25`, `7-jdk25`, `7.0.0-alpha-1-jdk25-noble`, `7.0-jdk25-noble`, `7-jdk25-noble`](https://github.com/groovy/docker-groovy/blob/4361461f8b148d132189ac9c70e5206590be4ee8/groovy-7/jdk25/Dockerfile)

-	[`6.0.2-jdk21`, `6.0-jdk21`, `6-jdk21`, `jdk21`, `6.0.2-jdk21-noble`, `6.0-jdk21-noble`, `6-jdk21-noble`, `jdk21-noble`, `6.0.2-jdk`, `6.0-jdk`, `6-jdk`, `jdk`, `6.0.2`, `6.0`, `6`, `6.0.2-jdk-noble`, `6.0-jdk-noble`, `6-jdk-noble`, `jdk-noble`, `6.0.2-noble`, `6.0-noble`, `6-noble`, `noble`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-6/jdk21/Dockerfile)

-	[`6.0.2-jdk17`, `6.0-jdk17`, `6-jdk17`, `jdk17`, `6.0.2-jdk17-noble`, `6.0-jdk17-noble`, `6-jdk17-noble`, `jdk17-noble`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-6/jdk17/Dockerfile)

-	[`6.0.2-jdk25`, `6.0-jdk25`, `6-jdk25`, `jdk25`, `6.0.2-jdk25-noble`, `6.0-jdk25-noble`, `6-jdk25-noble`, `jdk25-noble`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-6/jdk25/Dockerfile)

-	[`5.1.5-jdk21`, `5.1-jdk21`, `5-jdk21`, `5.1.5-jdk21-noble`, `5.1-jdk21-noble`, `5-jdk21-noble`, `latest`, `5.1.5-jdk`, `5.1-jdk`, `5-jdk`, `5.1.5`, `5.1`, `5`, `5.1.5-jdk-noble`, `5.1-jdk-noble`, `5-jdk-noble`, `5.1.5-noble`, `5.1-noble`, `5-noble`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-5/jdk21/Dockerfile)

-	[`5.1.5-jdk17`, `5.1-jdk17`, `5-jdk17`, `5.1.5-jdk17-noble`, `5.1-jdk17-noble`, `5-jdk17-noble`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-5/jdk17/Dockerfile)

-	[`5.1.5-jdk11`, `5.1-jdk11`, `5-jdk11`, `jdk11`, `5.1.5-jdk11-jammy`, `5.1-jdk11-jammy`, `5-jdk11-jammy`, `jdk11-jammy`, `5.1.5-jdk-jammy`, `5.1-jdk-jammy`, `5-jdk-jammy`, `jdk-jammy`, `5.1.5-jammy`, `5.1-jammy`, `5-jammy`, `jammy`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-5/jdk11/Dockerfile)

-	[`5.1.5-jdk25`, `5.1-jdk25`, `5-jdk25`, `5.1.5-jdk25-noble`, `5.1-jdk25-noble`, `5-jdk25-noble`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-5/jdk25/Dockerfile)

-	[`4.0.34-jdk21`, `4.0-jdk21`, `4-jdk21`, `4.0.34-jdk21-noble`, `4.0-jdk21-noble`, `4-jdk21-noble`, `4.0.34-jdk`, `4.0-jdk`, `4-jdk`, `4.0.34`, `4.0`, `4`, `4.0.34-jdk-noble`, `4.0-jdk-noble`, `4-jdk-noble`, `4.0.34-noble`, `4.0-noble`, `4-noble`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-4/jdk21/Dockerfile)

-	[`4.0.34-jdk17`, `4.0-jdk17`, `4-jdk17`, `4.0.34-jdk17-noble`, `4.0-jdk17-noble`, `4-jdk17-noble`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-4/jdk17/Dockerfile)

-	[`4.0.34-jdk11`, `4.0-jdk11`, `4-jdk11`, `4.0.34-jdk11-jammy`, `4.0-jdk11-jammy`, `4-jdk11-jammy`, `4.0.34-jdk-jammy`, `4.0-jdk-jammy`, `4-jdk-jammy`, `4.0.34-jammy`, `4.0-jammy`, `4-jammy`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-4/jdk11/Dockerfile)

-	[`4.0.34-jdk8`, `4.0-jdk8`, `4-jdk8`, `jdk8`, `4.0.34-jdk8-jammy`, `4.0-jdk8-jammy`, `4-jdk8-jammy`, `jdk8-jammy`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-4/jdk8/Dockerfile)

-	[`4.0.34-jdk25`, `4.0-jdk25`, `4-jdk25`, `4.0.34-jdk25-noble`, `4.0-jdk25-noble`, `4-jdk25-noble`](https://github.com/groovy/docker-groovy/blob/aa6f19b98984bc1daeb25e55339f589ef3ad8051/groovy-4/jdk25/Dockerfile)

-	[`3.0.25-jdk21`, `3.0-jdk21`, `3-jdk21`, `3.0.25-jdk21-noble`, `3.0-jdk21-noble`, `3-jdk21-noble`, `3.0.25-jdk`, `3.0-jdk`, `3-jdk`, `3.0.25`, `3.0`, `3`, `3.0.25-jdk-noble`, `3.0-jdk-noble`, `3-jdk-noble`, `3.0.25-noble`, `3.0-noble`, `3-noble`](https://github.com/groovy/docker-groovy/blob/65664ae079b398fe7f9a30781593540d76c9dedd/groovy-3/jdk21/Dockerfile)

-	[`3.0.25-jdk17`, `3.0-jdk17`, `3-jdk17`, `3.0.25-jdk17-noble`, `3.0-jdk17-noble`, `3-jdk17-noble`](https://github.com/groovy/docker-groovy/blob/65664ae079b398fe7f9a30781593540d76c9dedd/groovy-3/jdk17/Dockerfile)

-	[`3.0.25-jdk11`, `3.0-jdk11`, `3-jdk11`, `3.0.25-jdk11-jammy`, `3.0-jdk11-jammy`, `3-jdk11-jammy`, `3.0.25-jdk-jammy`, `3.0-jdk-jammy`, `3-jdk-jammy`, `3.0.25-jammy`, `3.0-jammy`, `3-jammy`](https://github.com/groovy/docker-groovy/blob/65664ae079b398fe7f9a30781593540d76c9dedd/groovy-3/jdk11/Dockerfile)

-	[`3.0.25-jdk8`, `3.0-jdk8`, `3-jdk8`, `3.0.25-jdk8-jammy`, `3.0-jdk8-jammy`, `3-jdk8-jammy`](https://github.com/groovy/docker-groovy/blob/65664ae079b398fe7f9a30781593540d76c9dedd/groovy-3/jdk8/Dockerfile)

-	[`3.0.25-jdk25`, `3.0-jdk25`, `3-jdk25`, `3.0.25-jdk25-noble`, `3.0-jdk25-noble`, `3-jdk25-noble`](https://github.com/groovy/docker-groovy/blob/65664ae079b398fe7f9a30781593540d76c9dedd/groovy-3/jdk25/Dockerfile)

# Quick reference (cont.)

-	**Where to file issues**:  
	[https://github.com/groovy/docker-groovy/issues](https://github.com/groovy/docker-groovy/issues?q=is:issue+is:pr)

-	**Supported architectures**: ([more info](https://github.com/docker-library/official-images#architectures-other-than-amd64))  
	[`amd64`](https://hub.docker.com/r/amd64/groovy/), [`arm32v7`](https://hub.docker.com/r/arm32v7/groovy/), [`arm64v8`](https://hub.docker.com/r/arm64v8/groovy/), [`ppc64le`](https://hub.docker.com/r/ppc64le/groovy/), [`riscv64`](https://hub.docker.com/r/riscv64/groovy/), [`s390x`](https://hub.docker.com/r/s390x/groovy/)

-	**Published image artifact details**:  
	[repo-info repo's `repos/groovy/` directory](https://github.com/docker-library/repo-info/blob/master/repos/groovy) ([history](https://github.com/docker-library/repo-info/commits/master/repos/groovy))  
	(image metadata, transfer size, etc)

-	**Image updates**:  
	[official-images repo's `library/groovy` label](https://github.com/docker-library/official-images/issues?q=label%3Alibrary%2Fgroovy)  
	[official-images repo's `library/groovy` file](https://github.com/docker-library/official-images/blob/master/library/groovy) ([history](https://github.com/docker-library/official-images/commits/master/library/groovy))

-	**Source of this description**:  
	[docs repo's `groovy/` directory](https://github.com/docker-library/docs/tree/master/groovy) ([history](https://github.com/docker-library/docs/commits/master/groovy))

# What is Groovy?

[Apache Groovy](http://groovy-lang.org/) is a powerful, optionally typed and dynamic language, with static-typing and static compilation capabilities, for the Java platform aimed at improving developer productivity thanks to a concise, familiar and easy to learn syntax. It integrates smoothly with any Java program, and immediately delivers to your application powerful features, including scripting capabilities, Domain-Specific Language authoring, runtime and compile-time meta-programming and functional programming.

![logo](https://raw.githubusercontent.com/docker-library/docs/bb5fc730ed18c45d86425f9fa4265d50cb795ec8/groovy/logo.png)

# How to use this image

Note that if you are mounting a volume and the uid running Docker is not `1000`, you should run as user `root` (`-u root`).

## Starting Groovysh

`docker run -it --rm groovy`

## Running a Groovy script

`docker run --rm -v "$PWD":/home/groovy/scripts -w /home/groovy/scripts ppc64le/groovy groovy <script> <script-args>`

## Reusing the Grapes cache

The local Grapes cache can be reused across containers by creating a volume and mounting it in `/home/groovy/.groovy/grapes`.

```console
docker volume create --name grapes-cache
docker run --rm -it -v grapes-cache:/home/groovy/.groovy/grapes ppc64le/groovy
```

# License

View [license information](http://www.apache.org/licenses/LICENSE-2.0.html) for the software contained in this image.

As with all Docker images, these likely also contain other software which may be under other licenses (such as Bash, etc from the base distribution, along with any direct or indirect dependencies of the primary software being contained).

Some additional license information which was able to be auto-detected might be found in [the `repo-info` repository's `groovy/` directory](https://github.com/docker-library/repo-info/tree/master/repos/groovy).

As for any pre-built image usage, it is the image user's responsibility to ensure that any use of this image complies with any relevant licenses for all software contained within.
