# Updating
1. Put the MySql images on your registry, set `MYREGISTRY` to point to your private registry
    ```
    VERSION="8.1.0"
    MYREGISTRY=""

    docker image pull --platform=amd64 container-registry.oracle.com/mysql/community-server:${VERSION}
    docker image pull --platform=arm64 container-registry.oracle.com/mysql/community-server:${VERSION}-aarch64
    docker image tag container-registry.oracle.com/mysql/community-server:8.1.0 ${MYREGISTRY}/mysql/community-server:${VERSION}-amd64
    docker image tag container-registry.oracle.com/mysql/community-server:8.1.0-aarch64 ${MYREGISTRY}/mysql/community-server:${VERSION}-aarch64
    docker image push ${MYREGISTRY}/mysql/community-server:${VERSION}-aarch64
    docker image push ${MYREGISTRY}/mysql/community-server:${VERSION}-amd64

    docker manifest create ${MYREGISTRY}/mysql/community-server:8.1.0 \
        --amend ${MYREGISTRY}/mysql/community-server:8.1.0-aarch64 \
        --amend ${MYREGISTRY}/mysql/community-server:8.1.0-amd64

    docker manifest push ${MYREGISTRY}/mysql/community-server:8.1.0
    ```
1. Pull down the current repository
1. Make sure you're in the `trunk` branch. `git checkout trunk`
1. Add the Oracle repo if its not already there. `git remote add oracle git@github.com:mysql/mysql-operator.git`
1. Pull in the original Oracle repository over the `trunk` branch. `git pull oracle trunk`
1. Checkout `ec-mine`. `git checkout ec-mine`
1. Rebase from `trunk`.  `git rebase trunk`
1. Push to GitHub. `git push origin trunk && git push origin ec-mine`