# R&R-rar

R&R-rar is a Linux desktop app for quiet time with books, music, and games. It keeps an offline books library, including the KJV Bible and public-domain classics, read aloud in a natural narrator voice with an audio visualiser. A music player sits alongside the library, and the games include Hearthblock, Riftfront, Hive Siege, Scribble Swap, Flag Frenzy, and Noodle Rush.

Switch between Online and Offline mode whenever you like. R&R-rar is built on Holochain and packaged as an Electron app.

## Download

The latest build is on the [GitHub release](../../releases/latest):

- [rr-rar.deb](../../releases/latest/download/rr-rar.deb) — Ubuntu and Debian
- [rr-rar.AppImage](../../releases/latest/download/rr-rar.AppImage) — portable Linux build

### Ubuntu / Debian

```bash
sudo apt install ./rr-rar.deb
```

### AppImage

```bash
chmod +x rr-rar.AppImage && ./rr-rar.AppImage
```

### SHA256 checksums

```
146df5933c7451ef78086166a619c62020b37de59aa7e1942ea460166d4ea063  rr-rar.deb
bf168cad4c90b2a093d9ba3ff617ace881ada66593167dc72c00db91499f6c88  rr-rar.AppImage
```

The same lines are in [`SHA256SUMS`](SHA256SUMS). After you download a file, check it with `sha256sum -c SHA256SUMS`.

## Test build: 0.2.3 (Linux) and 1.5 (Android)

The latest test build is on the [0.2.3 pre-release](../../releases/tag/v0.2.3). It hasn't been tested on real devices yet, so the stable download above is still 0.2.1. The earlier [0.2.2 pre-release](../../releases/tag/v0.2.2) is still available.

- `rr-rar_0.2.3_amd64.deb`: Ubuntu and Debian, now running Holochain 0.7.2. Updates 0.2.1 or 0.2.2 and keeps your books and Holochain data.
- `rr-rar-1.5.apk`: Android 7 or newer (unchanged from 0.2.2). Updates the earlier Android app in place.

Checksums are in the release notes and in the `SHA256SUMS` file attached to the release.

## Support

Donations in HoloFuel are welcome via Unyt to agent key `uhCAk4nGjLdaNQrsFwoA2v1Akr6HVYWh4FPBVeZWENx-HIBW4wlIG`.
