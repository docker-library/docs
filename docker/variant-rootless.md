## `%%IMAGE%%:<version>-rootless`

For more information about using the experimental "rootless" image variants, see [docker-library/docker#174](https://github.com/docker-library/docker/pull/174).

**Note:** just like the regular `dind` images, `--privileged` is the simplest way to get rootless Docker-in-Docker functioning ([docker-library/docker#151](https://github.com/docker-library/docker/issues/151#issuecomment-483185972) & [docker-library/docker#281](https://github.com/docker-library/docker/issues/281#issuecomment-744766015)), which is a security issue that needs to be treated appropriately. Rootless itself needs less than `--privileged` grants (ie, seccomp and AppArmor disabled, unmasked `/proc` and `/sys` paths, and `/dev/net/tun`), but exactly how to grant that varies by host, so we do not document a specific recipe.

Even under `--privileged`, the daemon (and everything it runs) is an unprivileged user inside the container, so `root` in a nested container is not real `root` -- compared to the plain `dind` variant, that adds a layer, but it is defense-in-depth rather than a substitute for real isolation (a VM, for example).

Basic example usage:

```console
$ docker run -d --name some-docker --privileged %%IMAGE%%:dind-rootless
$ docker logs --tail=3 some-docker # to verify the daemon has finished generating TLS certificates and is listening successfully
time="xxx" level=info msg="Daemon has completed initialization"
time="xxx" level=info msg="API listen on [::]:2376"
time="xxx" level=info msg="API listen on /run/user/1000/docker.sock"
$ docker exec -it some-docker docker-entrypoint.sh sh # using "docker-entrypoint.sh" which auto-sets "DOCKER_HOST" appropriately
/ $ docker info --format '{{ json .SecurityOptions }}'
["name=seccomp,profile=builtin","name=rootless","name=cgroupns"]
```

To run with a different UID/GID than the one baked into the image (the default `1000` is likely to match a real user on the host, which matters if host paths are bind-mounted or if a container escape is in your threat model), modify `/etc/passwd`, `/etc/group`, and filesystem permissions (especially for the `rootless` user's home directory) as appropriate; for example:

```dockerfile
FROM %%IMAGE%%:dind-rootless
USER root
RUN set -eux; \
	sed -i -e 's/^rootless:x:1000:1000:/rootless:x:1234:5678:/' /etc/passwd; \
	sed -i -e 's/^rootless:x:1000:/rootless:x:5678:/' /etc/group; \
	chown -R rootless:rootless ~rootless
USER rootless
```

Arbitrary runtime UIDs (`docker run --user`, or OpenShift's random ones, for example) are not supported without this sort of change: the image needs matching `/etc/passwd`, `/etc/subuid`, and `/etc/subgid` entries for the UID.

**Note:** `--security-opt no-new-privileges` cannot be applied to the rootless container itself (the daemon fails to start with `newuidmap: Could not set caps`, because `newuidmap` relies on file capabilities and RootlessKit re-execs to gain capabilities in its new user namespace, and `no-new-privileges` blocks both), but it works as usual for containers run *inside* it.
