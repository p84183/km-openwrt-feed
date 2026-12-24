# km-openwrt package feed

Built automatically from p84183/km-openwrt. The root is the stable
channel (tag builds, 0.4.2),
test/ is the test channel (main builds, 0.4.2-4-g50815a3).
Every publish replaces its channel and keeps the other; the repository
holds only the latest of each. installer/ holds the PC installers of
the latest stable (macOS via a .command launcher), linked by the
download page. Do not edit by hand.
Routers use it through `kmvpn-upgrade` (see docs/FEED.md in km-openwrt).
