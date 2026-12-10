# gokapi for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for gokapi 2.2.4,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/Forceu/Gokapi
Help / documentation: https://gokapi.readthedocs.io/
Publisher: fe2131-art

## Package contents

The submitted package (`gokapi-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `gokapi-fe2131art.lang`, `gokapi-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no external service is contacted by default; uploaded files, the database, users and settings stay on this NAS. S3 storage and OpenID Connect login connect only to services the administrator configures. Root-start exemption: the official f0rc3/gokapi image declares no user and runs as root by default; the upstream DOCKER_NONROOT switch is deprecated and the documented --user alternative needs volume ownership this package cannot guarantee on TOS

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no external service is contacted by default; uploaded files, the database, users and settings stay on this NAS. S3 storage and OpenID Connect login connect only to services the administrator configures.
