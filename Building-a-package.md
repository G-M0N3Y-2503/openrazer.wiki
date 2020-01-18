> Please note, that this page is not complete and is just to be used as a reference.

> Distributions marked with ?? are just, that instructions have not been written yet.

---

# Ubuntu / Linux Mint
```
git clone https://github.com/openrazer/openrazer -b TARGET_BRANCH
cd openrazer
sudo apt install debhelper dh-python linux-headers-generic python3-setuptools lsb-release dkms # build dependencies
./scripts/build_debs.sh
sudo dpkg -i ./dist/*.deb
```

# Fedora
```
sudo dnf install rpm-build rpmdevtools
rpmdev-setuptree
cd ~/rpmbuild/SPECS
curl -O https://raw.githubusercontent.com/openrazer/OBS-packaging/master/openrazer.spec
# To build from custom sources, pause here to edit openrazer.spec:
# Replace the line with "#define gitcommit" with "%define gitcommit $yourcommit"
# Optionally you will have to edit the first "Source0:" line to point to a different repository than openrazer/openrazer.
spectool -g -R openrazer.spec
sudo dnf -y builddep openrazer.spec
rpmbuild -bb openrazer.spec
sudo dnf install ../RPMS/noarch/*.rpm
```

# openSUSE
```
sudo zypper install rpmdevtools rpm-build
rpmdev-setuptree
curl -O https://raw.githubusercontent.com/openrazer/OBS-packaging/master/openrazer.spec
# To build from custom sources, pause here to edit openrazer.spec, see the Fedora section for details.
rpmdev-spectool -g -R openrazer.spec
# install the build dependencies (can't find a better command)
sudo zypper install python3-devel
rpmbuild -bb openrazer.spec
sudo zypper install ../RPMS/noarch/*.rpm
```

# Arch Linux
Just build the package from the AUR

# Gentoo
??

# Debian (9)
```
git clone https://github.com/openrazer/openrazer -b TARGET_BRANCH
cd openrazer
sed -i '/linux-headers-generic/d' debian/control
sudo apt install debhelper linux-headers-amd64 python3-setuptools lsb-release dkms # build dependencies
./scripts/build_debs.sh
sudo dpkg -i ./dist/*.deb
```