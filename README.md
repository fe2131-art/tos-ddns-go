# ddns-go for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ddns-go v6.18.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/jeessy2/ddns-go
Help / documentation: https://github.com/jeessy2/ddns-go
Publisher: fe2131-art

## Package contents

The submitted package (`ddnsgo-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `ddnsgo-fe2131art.lang`, `ddnsgo-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: nothing is contacted until you configure a DNS provider; then ddns-go calls that provider's API (for example Cloudflare, Aliyun, Tencent Cloud, Dnspod, Huawei Cloud, Porkbun, GoDaddy, Namecheap, NameSilo, Dynadot, deSEC or a custom Callback URL) with the credentials you enter, queries the public-IP lookup URLs you configure (the UI offers api.ipify.org, 4.ipw.cn, 6.ipw.cn, ddns.oray.com, ip.3322.net, myip.ipip.net and similar), and calls an optional webhook URL you set. No analytics or telemetry. No fixed default credentials and no unauthenticated first-run setup: a random admin password is generated on first start into data/initial-credentials.txt in the app data folder and pre-seeded into the config before the server listens, with public-network access blocked. Plain HTTP, trusted LAN only, never expose it to the internet.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: nothing is contacted until you configure a DNS provider; then ddns-go calls that provider's API (for example Cloudflare, Aliyun, Tencent Cloud, Dnspod, Huawei Cloud, Porkbun, GoDaddy, Namecheap, NameSilo, Dynadot, deSEC or a custom Callback URL) with the credentials you enter, queries the public-IP lookup URLs you configure (the UI offers api.ipify.org, 4.ipw.cn, 6.ipw.cn, ddns.oray.com, ip.3322.net, myip.ipip.net and similar), and calls an optional webhook URL you set. No analytics or telemetry. No fixed default credentials and no unauthenticated first-run setup: a random admin password is generated on first start into data/initial-credentials.txt in the app data folder and pre-seeded into the config before the server listens, with public-network access blocked. Plain HTTP, trusted LAN only, never expose it to the internet.
