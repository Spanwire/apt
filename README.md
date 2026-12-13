# Spanwire apt repository

Served at https://apt.spanwire.app (GitHub Pages; https://spanwire.github.io/apt redirects there). Holds [station](https://github.com/Spanwire/station) as the package `spanwire-station`, for amd64 and arm64.

```sh
sudo install -d -m 755 /etc/apt/keyrings
curl -fsSL https://apt.spanwire.app/spanwire-archive-keyring.gpg | sudo tee /etc/apt/keyrings/spanwire.gpg >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/spanwire.gpg] https://apt.spanwire.app stable main" | sudo tee /etc/apt/sources.list.d/spanwire.list
sudo apt update && sudo apt install spanwire-station
```

Updates come with `apt upgrade`. The repository is signed with the key `8108FA2BA1FA1F5E8A56B646CD69B5C3BBBA2F57`.

It keeps the last three versions; older ones are on the station's [GitHub releases](https://github.com/Spanwire/station/releases).

The station release writes `dists/` and `pool/`; don't edit them by hand.
