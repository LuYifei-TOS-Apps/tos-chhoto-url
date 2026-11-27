# Chhoto URL for TOS 7

Open Chhoto URL from App Center or visit `http://NAS:19562` on a trusted network. Read `initial-password` from `DockerAppData/chhoto-url` on the selected volume and use it to sign in. The same directory contains `api-key` for API clients. Both credentials are created per installation.

Keep the application data directory private and back it up as a whole. It contains the short links and SQLite journal as well as the credentials. Use an HTTPS reverse proxy before exposing the service to other networks.

[Upstream configuration](https://github.com/SinTan1729/chhoto-url/blob/7.11.10/docs/INSTALLATION.md) · [API guide](https://github.com/SinTan1729/chhoto-url/blob/7.11.10/docs/CLI.md) · [Privacy policy](PRIVACY.md)
