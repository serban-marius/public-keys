# public-keys

My SSH public keys.

- `ssh/mac-mini.pub` — main key (mac mini, also on GitHub)
- `ssh/globant.pub` — Globant work key
- `ssh/claude-geck-deploy.pub` — agent deploy key for the geck servers
- `ssh/claude-pi-deploy.pub` — agent deploy key for the Raspberry Pi
- `authorized_keys` — all of the above in one file

Install on a server:

```sh
curl -fsSL https://raw.githubusercontent.com/serban-marius/public-keys/main/authorized_keys >> ~/.ssh/authorized_keys
```
