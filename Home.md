This is Ubuntu/Debian packaging for [Epson EPL-5x00L/EPL-6x00L Printer Driver](http://sourceforge.net/projects/epsonepl/).

#### Binary packages

Binary packages are available in [PPA](https://launchpad.net/~frol/+archive/ubuntu/ppa).

#### Building packages

See [[BuildingPackages]].

#### Git branches

* upstream - epsoneplijs upstream source branch, imported from
  [CVS](http://sourceforge.net/p/epsonepl/code/) MAIN branch.
* patch-* - feature branches for generating quilt patches. patch-use-system-libs and patch-build
  are based on patches from [OpenSUSE package](https://build.opensuse.org/package/show/home:zhonghuaren/epsoneplijs).
* ubuntu - branch for ubuntu packaging work, patches should be generated from "patch-*" branches

Patches for packaging are generated from "patch-*" feature-branches. Ubuntu packaging is committed to and released from "ubuntu" branch.
