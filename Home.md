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

