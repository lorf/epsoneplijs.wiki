### Building packages

See https://wiki.debian.org/PackagingWithGit for detailed instructions.

#### Build binary packages (don't sign them)
    gbp buildpackage --git-builder='debuild -i -I -us -uc -b'
#### Build source packages for pushing to ppa
    gbp buildpackage --git-builder='debuild -i -I -S' \
        --git-tag --git-retag
#### Build source packages for pushing to ppa including original tarball
    gbp buildpackage --git-builder='debuild -i -I -S -sa' \
        --git-tag --git-retag
#### Clean up after buld
    git checkout .
    git clean -df
#### Upload to PPA
    dput ppa:frol/ppa <source.changes>