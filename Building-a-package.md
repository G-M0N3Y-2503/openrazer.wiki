> Please note, that this page is not complete and is just to be used as a reference.

> Distributions marked with ?? are just, that instructions have not been written yet.

---

# Ubuntu / Linux Mint
`scripts/build_debs.sh`

# Fedora
Note: openSUSE should be similar
```
sudo dnf install rpm-build rpmdevtools
rpmdev-setuptree
cd ~/rpmbuild/SPECS
curl -O https://raw.githubusercontent.com/openrazer/OBS-packaging/master/openrazer.spec
spectool -g -R openrazer.spec
sudo dnf -y builddep openrazer.spec
rpmbuild -bb openrazer.spec
sudo dnf install ../RPMS/noarch/*.rpm
```

# Arch Linux
Just build the package from the AUR

# Gentoo
??

# Debian
??