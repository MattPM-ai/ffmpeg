# FFmpeg binaries for ScreenJournal

Mirror of the third-party static FFmpeg builds that the ScreenJournal desktop
app bundles. CI downloads from here instead of from the upstream hosts, because
those hosts delete old versions (osxexperts.net and gyan.dev both dropped 8.1.x
in December 2026, which broke the release pipeline).

**This repo contains no code and no builds of our own.** Each release holds the
upstream archive byte-for-byte, so the `sha256` pins in
`apps/desktop/scripts/resources.config.js` (in the app repo) verify these files
exactly as they would the originals.

## Rules

- **Never replace or delete a published asset.** To change a binary, publish a
  new tag. Changing an asset under an existing tag breaks every pinned build.
- Tags are `<platform>-<ffmpeg version>`, for example `darwin-aarch64-9.1`.
- Every release lists where the archive came from, how its checksum was
  checked, and includes the matching FFmpeg source tarball.

## Releases

| Tag | Upstream archive | Checksum provenance |
|---|---|---|
| `darwin-aarch64-9.1` | https://www.osxexperts.net/ffmpeg91arm.zip | The `ffmpeg` binary inside matches the SHA-256 published on osxexperts.net (same host). |
| `darwin-x86_64-8.1.2` | https://evermeet.cx/ffmpeg/ffmpeg-8.1.2.zip | Matches the upstream GPG signature (key `0x476C4B611A660874`, via keys.openpgp.org). |
| `windows-x86_64-9.1` | https://www.gyan.dev/ffmpeg/builds/packages/ffmpeg-9.1-essentials_build.zip | gyan.dev's `.sha256` sidecar and its GitHub mirror (GyanD/codexffmpeg) agree. |

## License

These are builds of [FFmpeg](https://ffmpeg.org), configured with
`--enable-gpl --enable-version3`, so they are distributed under the GNU GPL
v3. Each release includes the corresponding FFmpeg source tarball and its
upstream signature from https://ffmpeg.org/releases/. Build scripts and
third-party library versions are published by each builder:

- Apple Silicon: https://www.osxexperts.net/
- Intel Mac: https://evermeet.cx/ffmpeg/
- Windows: https://www.gyan.dev/ffmpeg/builds/
