# Create a RPM package (e.g. for Fedora 35)

* Enable RPMfusion: https://rpmfusion.org/Configuration

* Install RPM build binaries

`dnf install rpm-build`

* Install RPM build requirements

`dnf install vdr-devel alsa-lib-devel ffmpeg-devel fontconfig-devel freetype-devel liba52-devel libmad-devel`

## Create a RPM package (e.g. for Fedora 35) from sources

* Create RPM build structure

`$ cd ~; rpmdev-setuptree`

* Change to SPEC directory

`$ cd ~/rpmbuild/SPECS`
* Download latest version of SPEC file

`$ wget https://github.com/pbiering/vdr-plugin-reelbox/raw/master/contrib/vdr-reelbox.spec` 
* Build binary RPMs by fetching required sources

`$ rpmbuild --undefine=_disable_source_fetch -bb vdr-reelbox.spec`

* Install RPM (as root)

`# rpm -Uhv /$LOCATION/vdr-reelbox-$VERSION.$ARCH.rpm`

## Create a RPM package from release

```
# specify version
VERSION=3.3.3

# download release
wget https://github.com/pbiering/vdr-plugin-reelbox/archive/v$VERSION/vdr-plugin-reelbox-$VERSION.tar.gz

# create a SRPMS to download and package additional sources
rpmbuild --undefine=_disable_source_fetch -ts vdr-plugin-reelbox-$VERSION.tar.gz

# rebuild (example 3.3.3 on Fedora 36)
rpmbuild --rebuild $HOME/rpmbuild/SRPMS/vdr-reelbox-3.3.3-1.fork.pbiering.fc36.src.rpm
```