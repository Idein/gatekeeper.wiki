Welcome to the gatekeeper wiki!

## Release Sequence

1. Read [official document](https://doc.rust-lang.org/cargo/reference/publishing.html)
1. Put your API token to `~/.cargo/credentials`
1. Make a release branch
1. Bump up version
    1. Update `Cargo.toml > version`
    1. `cargo build` (updating `Cargo.lock`)
1. Check test passing
    ```
    $ cargo build
    $ cargo doc
    $ cargo test
    # expensive test
    $ docker-compose build
    $ docker-compose up -d
    $ cargo test -- --ignored
    ```
1. Build and push latest docker image
    - on ARMv7 machine:
        ```
        $ cd /path/to/gatekeeper
        $ git checkout release/x.y.z && git pull origin release/x.y.z
        $ docker build -t idein/gatekeeper:latest-arm32v6 -f Dockerfile.arm32v6 .
        $ docker push idein/gatekeeper:latest-arm32v6
        $ docker build -t idein/gatekeeper:latest-arm32v7 -f Dockerfile.arm32v7 .
        $ docker push idein/gatekeeper:latest-arm32v7
        ```
1. Check docker image working
    - on ARMv6 machine:
        ```
        $ docker pull idein/gatekeeper:latest-arm32v6 && docker run -itd --network=host --userns=host --name=gatekeeper idein/gatekeeper:latest-arm32v6 && sleep 3 && curl -LI google.com --proxy socks5h://127.0.0.1:1080 && docker stop gatekeeper && docker rm gatekeeper
        ```
    - on ARMv7 machine:
        ```
        $ docker pull idein/gatekeeper:latest-arm32v7 && docker run -itd --network=host --userns=host --name=gatekeeper idein/gatekeeper:latest-arm32v7 && sleep 3 && curl -LI google.com --proxy socks5h://127.0.0.1:1080 && docker stop gatekeeper && docker rm gatekeeper
        ```
1. Check packaging passing
    ```
    $ cargo package
    ```
1. Push the branch
    ```
    $ git push release/x.y.z
    ```
1. Make a pull request
1. Merge the pull request
1. Sync to master
    ```
    $ git checkout master
    $ git pull origin/master
    ```
1. Add a new tag like `vX.Y.Z`
    ```
    $ git tag vX.Y.Z
    $ git push origin vX.Y.Z
    ```
1. Deploy docker images for `arm32v6`, `arm32v7`
    ```
    $ ssh <Raspberry PI>
    rpi:~$ cd /path/to/gatekeeper
    rpi:gatekeeper$ git checkout vX.Y.Z
    rpi:gatekeeper$ MAJOR=X
    rpi:gatekeeper$ MINOR=Y
    rpi:gatekeeper$ PATCH=Z
    rpi:gatekeeper$ echo ${MAJOR}.${MINOR}.${PATCH}
    rpi:gatekeeper$ TARGET=arm32v6
    rpi:gatekeeper$ docker build -t idein/gatekeeper:${MAJOR}-${TARGET} -t idein/gatekeeper:${MAJOR}.${MINOR}-${TARGET} -t idein/gatekeeper:${MAJOR}.${MINOR}.${PATCH}-${TARGET} -f Dockerfile.${TARGET} .
    rpi:gatekeeper$ docker push idein/gatekeeper:${MAJOR}-${TARGET}
    rpi:gatekeeper$ docker push idein/gatekeeper:${MAJOR}.${MINOR}-${TARGET}
    rpi:gatekeeper$ docker push idein/gatekeeper:${MAJOR}.${MINOR}.${PATCH}-${TARGET}
    rpi:gatekeeper$ TARGET=arm32v7
    rpi:gatekeeper$ docker build -t idein/gatekeeper:${MAJOR}-${TARGET} -t idein/gatekeeper:${MAJOR}.${MINOR}-${TARGET} -t idein/gatekeeper:${MAJOR}.${MINOR}.${PATCH}-${TARGET} -f Dockerfile.${TARGET} .
    rpi:gatekeeper$ docker push idein/gatekeeper:${MAJOR}-${TARGET}
    rpi:gatekeeper$ docker push idein/gatekeeper:${MAJOR}.${MINOR}-${TARGET}
    rpi:gatekeeper$ docker push idein/gatekeeper:${MAJOR}.${MINOR}.${PATCH}-${TARGET}
    ```
1. Update Readme of the docker image on [hub.docker.com:idein/gatekeeper](https://hub.docker.com/repository/docker/idein/gatekeeper).
1. Clone to the new working directory
    ```
    $ git clone file:///home/idein/gatekeeper newkeeper
    $ cd newkeeper
    $ git checkout vX.Y.Z
    ```
1. Packaging (at new working dir)
    ```
    newkeeper$ cargo package
    ```
1. Calm down
    ```
    newkeeper$ cargo publish --dry-run
    ```
    (This is subtly different from `cargo package`)
1. Publish (at new working dir)
    ```
    newkeeper$ cargo publish
    ```
1. Add owner (only for the 1st time)
    ```
    newkeeper$ cargo owner --add github:Idein:Engineers
    ```
1. :tada:

