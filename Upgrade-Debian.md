# Debian must be up to date
```
apt update && apt dist-upgrade
apt clean
apt autoremove
```

# Upgrade Bookworm to Trixie

Upgrade to Trixie
```
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list
find /etc/apt/sources.list.d -name "*.list" -exec sed -i 's/bookworm/trixie/g' {} \;

apt update

apt upgrade --without-new-pkgs
apt full-upgrade

apt autoremove
apt autoclean
reboot
```

Verify
```
cat /etc/os-release
uname -a

apt update
```

Change to new Debian Sources
```
apt modernize-sources
```