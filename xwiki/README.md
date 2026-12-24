<!--

********************************************************************************

WARNING:

    DO NOT EDIT "xwiki/README.md"

    IT IS AUTO-GENERATED

    (from the other files in "xwiki/" combined with a set of templates)

********************************************************************************

-->

**Note:** this is the "per-architecture" repository for the `arm64v8` builds of [the `xwiki` official image](https://hub.docker.com/_/xwiki) -- for more information, see ["Architectures other than amd64?" in the official images documentation](https://github.com/docker-library/official-images#architectures-other-than-amd64) and ["An image's source changed in Git, now what?" in the official images FAQ](https://github.com/docker-library/faq#an-images-source-changed-in-git-now-what).

# Quick reference

-	**Maintained by**:  
	[the XWiki Community](https://github.com/xwiki-contrib/docker-xwiki)

-	**Where to get help**:  
	[the XWiki Forum](https://dev.xwiki.org/xwiki/bin/view/Community/Discuss) or [the XWiki Chat](https://dev.xwiki.org/xwiki/bin/view/Community/Chat)

# Supported tags and respective `Dockerfile` links

-	[`18`, `18.10`, `18.10.1`, `18-mysql-tomcat`, `18.10-mysql-tomcat`, `18.10.1-mysql-tomcat`, `mysql-tomcat`, `stable-mysql-tomcat`, `stable-mysql`, `stable`, `latest`](https://github.com/xwiki/xwiki-docker/blob/faf486121dff869ab60b740f969e205f3ecb046f/18/mysql-tomcat/Dockerfile)

-	[`18-postgres-tomcat`, `18.10-postgres-tomcat`, `18.10.1-postgres-tomcat`, `postgres-tomcat`, `stable-postgres-tomcat`, `stable-postgres`](https://github.com/xwiki/xwiki-docker/blob/faf486121dff869ab60b740f969e205f3ecb046f/18/postgres-tomcat/Dockerfile)

-	[`18-mariadb-tomcat`, `18.10-mariadb-tomcat`, `18.10.1-mariadb-tomcat`, `mariadb-tomcat`, `stable-mariadb-tomcat`, `stable-mariadb`](https://github.com/xwiki/xwiki-docker/blob/faf486121dff869ab60b740f969e205f3ecb046f/18/mariadb-tomcat/Dockerfile)

-	[`18.4`, `18.4.10`, `18.4-mysql-tomcat`, `18.4.10-mysql-tomcat`](https://github.com/xwiki/xwiki-docker/blob/318ccea89c77313a63e48fb60fdfc112297a1aa1/18.4/mysql-tomcat/Dockerfile)

-	[`18.4-postgres-tomcat`, `18.4.10-postgres-tomcat`](https://github.com/xwiki/xwiki-docker/blob/318ccea89c77313a63e48fb60fdfc112297a1aa1/18.4/postgres-tomcat/Dockerfile)

-	[`18.4-mariadb-tomcat`, `18.4.10-mariadb-tomcat`](https://github.com/xwiki/xwiki-docker/blob/318ccea89c77313a63e48fb60fdfc112297a1aa1/18.4/mariadb-tomcat/Dockerfile)

-	[`17`, `17.10`, `17.10.16`, `17-mysql-tomcat`, `17.10-mysql-tomcat`, `17.10.16-mysql-tomcat`, `lts-mysql-tomcat`, `lts-mysql`, `lts`](https://github.com/xwiki/xwiki-docker/blob/47e9f2edaa4c112e60f07e30272e3c3e2faddae8/17/mysql-tomcat/Dockerfile)

-	[`17-postgres-tomcat`, `17.10-postgres-tomcat`, `17.10.16-postgres-tomcat`, `lts-postgres-tomcat`, `lts-postgres`](https://github.com/xwiki/xwiki-docker/blob/47e9f2edaa4c112e60f07e30272e3c3e2faddae8/17/postgres-tomcat/Dockerfile)

-	[`17-mariadb-tomcat`, `17.10-mariadb-tomcat`, `17.10.16-mariadb-tomcat`, `lts-mariadb-tomcat`, `lts-mariadb`](https://github.com/xwiki/xwiki-docker/blob/47e9f2edaa4c112e60f07e30272e3c3e2faddae8/17/mariadb-tomcat/Dockerfile)

-	[`16`, `16.10`, `16.10.21`, `16-mysql-tomcat`, `16.10-mysql-tomcat`, `16.10.21-mysql-tomcat`](https://github.com/xwiki/xwiki-docker/blob/e9129cd5f655f976203ac2029cca5b32965369dc/16/mysql-tomcat/Dockerfile)

-	[`16-postgres-tomcat`, `16.10-postgres-tomcat`, `16.10.21-postgres-tomcat`](https://github.com/xwiki/xwiki-docker/blob/e9129cd5f655f976203ac2029cca5b32965369dc/16/postgres-tomcat/Dockerfile)

-	[`16-mariadb-tomcat`, `16.10-mariadb-tomcat`, `16.10.21-mariadb-tomcat`](https://github.com/xwiki/xwiki-docker/blob/e9129cd5f655f976203ac2029cca5b32965369dc/16/mariadb-tomcat/Dockerfile)

# Quick reference (cont.)

-	**Where to file issues**:  
	[the XWiki Docker JIRA project](https://jira.xwiki.org/browse/XDOCKER)

-	**Supported architectures**: ([more info](https://github.com/docker-library/official-images#architectures-other-than-amd64))  
	[`amd64`](https://hub.docker.com/r/amd64/xwiki/), [`arm64v8`](https://hub.docker.com/r/arm64v8/xwiki/)

-	**Published image artifact details**:  
	[repo-info repo's `repos/xwiki/` directory](https://github.com/docker-library/repo-info/blob/master/repos/xwiki) ([history](https://github.com/docker-library/repo-info/commits/master/repos/xwiki))  
	(image metadata, transfer size, etc)

-	**Image updates**:  
	[official-images repo's `library/xwiki` label](https://github.com/docker-library/official-images/issues?q=label%3Alibrary%2Fxwiki)  
	[official-images repo's `library/xwiki` file](https://github.com/docker-library/official-images/blob/master/library/xwiki) ([history](https://github.com/docker-library/official-images/commits/master/library/xwiki))

-	**Source of this description**:  
	[docs repo's `xwiki/` directory](https://github.com/docker-library/docs/tree/master/xwiki) ([history](https://github.com/docker-library/docs/commits/master/xwiki))

# What is XWiki

[XWiki](https://xwiki.org) is a free wiki software platform written in Java with a design emphasis on extensibility. XWiki is an enterprise wiki. It includes WYSIWYG editing, OpenDocument based document import/export, semantic annotations and tagging, and advanced permissions management.

As an application wiki, XWiki allows for the storing of structured data and the execution of server side script within the wiki interface. Scripting languages including Velocity, Groovy, Python, Ruby and PHP can be written directly into wiki pages using wiki macros. User-created data structures can be defined in wiki documents and instances of those structures can be attached to wiki documents, stored in a database, and queried using either Hibernate query language or XWiki's own query language.

[XWiki.org's extension wiki](https://extensions.xwiki.org) is home to XWiki extensions ranging from [code snippets](https://snippets.xwiki.org) which can be pasted into wiki pages to loadable core modules. Many of XWiki's features are provided by extensions which are bundled with it.

![logo](https://raw.githubusercontent.com/docker-library/docs/6fb07a8dacbad5cc548b87e4c267823a4aa98660/xwiki/logo.png)

# Usage

Please check the [documentation](https://www.xwiki.org/xwiki/bin/view/documentation/xs/admin/installation/methods/install-xwiki-docker/) to learn how to use the XWiki Docker images.

# License

XWiki is licensed under the [LGPL 2.1](https://github.com/xwiki/xwiki-docker/blob/master/LICENSE).

The Dockerfile repository is also licensed under the [LGPL 2.1](https://github.com/xwiki/xwiki-docker/blob/master/LICENSE).

As with all Docker images, these likely also contain other software which may be under other licenses (such as Bash, etc from the base distribution, along with any direct or indirect dependencies of the primary software being contained).

Some additional license information which was able to be auto-detected might be found in [the `repo-info` repository's `xwiki/` directory](https://github.com/docker-library/repo-info/tree/master/repos/xwiki).

As for any pre-built image usage, it is the image user's responsibility to ensure that any use of this image complies with any relevant licenses for all software contained within.
