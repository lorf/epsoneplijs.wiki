### Building packages

See https://wiki.debian.org/PackagingWithGit for detailed instructions.

#### Build binary packages (don't sign them)
    git-buildpackage --git-debian-branch=ubuntu --git-builder='debuild -i -I -us -uc -b'
#### Build source packages for pushing to ppa
    git-buildpackage --git-debian-branch=ubuntu --git-builder='debuild -i -I -S' \
        --git-tag --git-retag --git-debian-tag='ubuntu/%(version)s'
#### Build source packages for pushing to ppa including original tarball
    git-buildpackage --git-debian-branch=ubuntu --git-builder='debuild -i -I -S -sa' \
        --git-tag --git-retag --git-debian-tag='ubuntu/%(version)s'
#### Clean up after buld
    git checkout .
    git clean -df
#### Upload to PPA
    dput ppa:frol/ppa <source.changes>