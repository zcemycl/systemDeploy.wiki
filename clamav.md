## Macos
1. Install clamav.
```
brew install clamav
```
2. Initialise clamscan and freshclam.
```
cp /opt/homebrew/etc/clamav/freshclam.conf.sample /opt/homebrew/etc/clamav/freshclam.conf
cp /opt/homebrew/etc/clamav/clamd.conf.sample /opt/homebrew/etc/clamav/clamd.conf
# Comment out Example line from conf
freshclam
```