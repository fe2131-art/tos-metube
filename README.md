# MeTube for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[MeTube](https://github.com/alexta69/metube) — the open-source
web interface for yt-dlp: paste a link from YouTube or hundreds
of other sites and download video, audio, subtitles and
thumbnails straight to your NAS, including playlists, channels
and subscriptions — for TerraMaster NAS devices running TOS 7.0+.

Single container, no external database. Packaged from the
official MeTube container image,
`ghcr.io/alexta69/metube:2026.12.07` (package version is
2026.12.07, upstream calendar versioning).

## License

MeTube is licensed under the **AGPL-3.0** license (see
`upstream-LICENSE.txt`). There is no commercial carve-out in
the shipped image.

## First run

MeTube has no built-in login and no account is packaged:
anyone who can reach the port can queue downloads and manage
the queue. Use it only on a trusted LAN and do not expose it
beyond the LAN. Download only content you are entitled to.

Downloaded files and the queue/history state (in the
`.metube` subfolder, which may hold uploaded cookies) live in
the TOS data folder. Back the whole TOS data folder up with
the rest of the NAS data, and keep the backup private.

Only the web interface port is published (18133 → 8081).

## Package contents

The submitted package (`metube-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide: `config.ini`, `metube-fe2131art.lang`,
`metube-fe2131art.svg` and `docker-compose.yml` at the archive
root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- MeTube project:
  https://github.com/alexta69/metube
