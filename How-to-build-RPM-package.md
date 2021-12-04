# Create a RPM package (e.g. for Fedora 35)

* Install RPM build binaries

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