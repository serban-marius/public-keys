# public-keys

My SSH public keys.

- `ssh/main.pub` — main key (mac mini and MacBook Pro, also on GitHub)
- `ssh/globant.pub` — Globant work key (mac mini and MacBook Pro)
- `ssh/softonic.pub` — Softonic work key (MacBook Pro)
- `ssh/bitbucket-sourcetree.pub` — Bitbucket work key made by Sourcetree (MacBook Pro)
- `ssh/claude-geck-deploy.pub` — agent deploy key for the geck servers
- `ssh/claude-pi-deploy.pub` — agent deploy key for the Raspberry Pi
- `authorized_keys` — all of the above in one file

Install on a server:

```sh
curl -fsSL https://raw.githubusercontent.com/serban-marius/public-keys/main/authorized_keys >> ~/.ssh/authorized_keys
```
