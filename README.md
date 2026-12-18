# urocissa for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for urocissa 3.4.3,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/hsa00000/Urocissa
Help / documentation: https://github.com/hsa00000/Urocissa
Source repository: https://github.com/fe2131-art/tos-urocissa
Publisher: fe2131-art

## Package contents

The submitted package (`urocissa-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `urocissa-fe2131art.lang`, `urocissa-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-urocissa#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-urocissa (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: (1) Telemetry: none. A full source grep of the upstream 3.4.3 tree found no telemetry, analytics or update-check code; the web UI is fully self-contained and loads no external fonts, scripts or CDN resources. (2) The only outbound connection is an optional Discord webhook for error notifications, which is disabled by default (discordHookUrl is null) and sends error details only to a webhook URL an administrator configures. It is not configured in this package. (3) No SMTP or other external service is configured in this package. (4) Data sent outside the NAS: none by default, except (2) when an admin opts in. This package is not affiliated with or endorsed by the Urocissa project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: (1) Telemetry: none. A full source grep of the upstream 3.4.3 tree found no telemetry, analytics or update-check code; the web UI is fully self-contained and loads no external fonts, scripts or CDN resources. (2) The only outbound connection is an optional Discord webhook for error notifications, which is disabled by default (discordHookUrl is null) and sends error details only to a webhook URL an administrator configures. It is not configured in this package. (3) No SMTP or other external service is configured in this package. (4) Data sent outside the NAS: none by default, except (2) when an admin opts in. This package is not affiliated with or endorsed by the Urocissa project.
