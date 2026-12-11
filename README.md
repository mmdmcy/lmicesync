# lmicesync

Peer-to-peer safety net for uncommitted work: it snapshots dirty Git repositories onto `auto/DEVICE` branches and swaps those snapshots between devices on the local network.

It never touches public remotes, never commits to real branches, never resolves a conflict.
Retired: `lmice sync`, with GitDCY underneath, replaced it. The code stays as it was.


## Layout

- `cmd/lmicesync/`: The `lmicesync` command.
- `internal/save/`: Snapshots through a temporary index; worktree and branch untouched.
- `internal/serve/`: The LAN agent: UDP beacon, HTTP bundle server, token and approval checks.
- `internal/sync/`: Fetches peers' bundles into `refs/peers/DEVICE/auto/...`, merges into `auto/merged`.
- `internal/scan/`, `internal/config/`: Repository discovery, the JSON config.
- `systemd/`, `install.sh`: User units (save every 15 min, sync every 5 min, the agent) and their install.
- `tests/smoke.sh`: Two machines with shared history: save, serve, discovery, sync, merge, conflict.


## Status

| Check                          | Linux |
|--------------------------------|-------|
| `go vet`, `go test`            | Y     |
| `tests/smoke.sh`               | Y     |

Transport is plain HTTP with one shared bearer token: run it on a trusted network or over a VPN.
Discovery is HMAC-signed with that token, so a rogue host cannot list itself as a peer; a passive sniffer can still read the token.
`require_approval` keeps the peer list tidy; it is not access control.


## Use

```sh
go build -o lmicesync ./cmd/lmicesync
./lmicesync init     # ~/.config/lmicesync/config.json
./lmicesync save     # snapshot dirty repositories now
./lmicesync serve    # the LAN agent
./lmicesync sync     # pull peers, merge into auto/merged
```

| Command | Does |
|---------|------|
| `save` | Snapshots each dirty repository under `roots` onto `auto/DEVICE`. |
| `serve` | UDP beacon on 10001, bundle server on `http_addr` (`:7370`). |
| `sync [--host H]` | Fetches discovered peers (or one host) and merges; a conflict aborts and is reported. |
| `peers` | Peers found on the LAN. |
| `init`, `version` | Writes the default config; prints the version. |

Config keys: `device`, `token`, `roots`, `http_addr`, `beacon_port`, `require_approval`, `save_interval`, `sync_interval`.
Environment overrides: `LMICESYNC_DEVICE`, `LMICESYNC_TOKEN`, `LMICESYNC_ROOT`, `LMICESYNC_HTTP_ADDR`, `LMICESYNC_BEACON_PORT`, `LMICESYNC_STATE_DIR`.
Approved peers: `~/.config/lmicesync/approval.json`.


## Test

```sh
go vet ./... && go test ./...
tests/smoke.sh
```


## License

MIT, see [LICENSE](LICENSE).
