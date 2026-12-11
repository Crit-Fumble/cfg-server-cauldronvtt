# cfg-server-cauldronvtt

Container image for [Cauldron VTT](https://gitlab.com/hsleisink/cauldron) — a lightweight,
license-free virtual tabletop — hosted per user by Crit-Fumble's Server Manager.

Cauldron exists in the platform to close a specific gap: **a user with no FoundryVTT license cannot
use VTT hosting at all.** Cauldron needs no license, so the only cost to the user is compute.

It is deliberately a different product from Foundry, not a cheaper clone. No character sheets, no
spell lists, no module ecosystem — a map, tokens, dice and Fog of War. Best for groups who want to
start playing in under a minute.

## What's in the image

One container runs these processes, supervised by `entrypoint.sh` under `tini`:

| Process | Role |
|---|---|
| **nginx** | serves static files, routes everything else to `index.php`, proxies `/websocket` to cauldrond |
| **php-fpm 8.3** | the application (Banshee framework) |
| **MariaDB** | Banshee ships exactly one DB driver — `mysqli` — so this is not optional |
| **cauldrond** | the realtime daemon (wsServer), listening on port `2001`, and on a unix socket for the platform's drop command |

They share one container because `KindAdapter.provision()` returns a single `ServerHandle`.

**One routed port (80).** nginx proxies the websocket internally, so the platform's TLS terminator
needs exactly one upstream. Port `8080` serves only nginx `stub_status`, published to the Docker host
for core-server's activity probe and never routed by Caddy.

## Upstream is fetched, not vendored

The Dockerfile clones upstream at build time pinned to a **commit SHA**.

The pin lives only in the Dockerfile (`ARG CAULDRON_COMMIT` + `CAULDRON_VERSION`) — read it there
rather than restating it here.

> Pin the commit, never the tag or an archive checksum. Tags are mutable, and GitLab's
> `/-/archive/` tarballs are **not byte-stable** — a `sha256` pin on one will fail spuriously.

The build changes upstream in these places, and stops if any no longer applies:

- `patches/cauldrond-seat-drop.patch` makes each table socket carry the member it was opened for,
  and lets the platform end one member's sockets ([Taking a seat back](#taking-a-seat-back)).
- `patches/map-dimensions-from-header.patch` reads a map's width and height from its header
  (`getimagesize`) instead of decoding the whole image, so a map of any size up to the upload
  limit saves on every size. Video maps are measured as upstream does.
- the spectator page opens its websocket on `/websocket`, as the table does (a `sed` in the Dockerfile).

## Licensing

This repository's own sources (Dockerfile, entrypoint, configs) are **AGPL-3.0-only**, like its
`cfg-server-*` siblings. Upstream is not vendored here. The files under `patches/` change
upstream's code and carry its license: `cauldrond-seat-drop.patch` GPL-3.0 (wsServer), and
`map-dimensions-from-header.patch` GPL-2.0-or-later (Cauldron). They and the Dockerfile are the source
of every change the built image makes to upstream.

The **built image** contains:

- **Cauldron VTT** — GPL-2.0-or-later, © Hugo Leisink
- **cauldrond**, derived from [wsServer](https://github.com/Theldus/wsServer) — GPL-3.0, © Davidson Francis

Both are copyleft and compatible with our AGPL-3.0 posture, and neither has network copyleft, so
hosting alone creates no source-disclosure obligation. Do not strip their `LICENSE` files or
headers from the image.

## Configuration

| Env | Default | Notes |
|---|---|---|
| `CAULDRON_ADMIN_PASSWORD` | — | **Required.** No default; the container refuses to boot without it |
| `CAULDRON_ADMIN_USERNAME` | `admin` | The seeded account |
| `CAULDRON_ADMIN_EMAIL` | `admin@localhost` | |
| `CAULDRON_WEBSOCKET_PORT` | `443` | The port the **browser** connects to, not the daemon's |
| `CAULDRON_DB_NAME` / `CAULDRON_DB_USER` | `cauldron` | |
| `CAULDRON_ENABLE_MARKET` | `yes` | Cauldron's market pages, where the host [imports an adventure](#importing-an-adventure). `no` hides them |
| `CAULDRON_EDGE_KEY` | — | The key the platform's edge signs its identity header with ([Sign-in](#sign-in)). Unset: password sign-in only |
| `CAULDRON_ADMIN_CERT_SERIAL` | — | The host's serial, which signs the host in as the admin |
| `CAULDRON_SEATS` | — | The members with a seat, one `<serial> <username> <full name>` line each. Unset: no account but the admin's is touched |
| `CAULDRON_DM_SERIALS` | — | The seats that get Dungeon Master, one serial per line, each also on `CAULDRON_SEATS`. Unset: nobody gets it |
| `CAULDRON_DM_REVOKED_SERIALS` | — | The accounts whose Dungeon Master the platform gave and takes back, one serial per line. Unset: nobody loses it |

The database password is **generated in-container** on first boot and persisted to `/data/.dbpass`.
It is deliberately not an env var: nothing outside the container can reach MariaDB (it listens on a
unix socket only, `skip-networking`), so an env var would only leak it into `docker inspect`.

Upstream seeds the admin account with the literal string `none` as its password — not a valid hash —
**and** with `status = 0`, which Banshee defines as `USER_STATUS_DISABLED` (its login query excludes
disabled rows). Either alone keeps the account unusable. The entrypoint applies
`CAULDRON_ADMIN_PASSWORD` **and** sets `status = 2` (`USER_STATUS_ACTIVE`) on every boot.

### Sign-in

Nobody types a password on a CFG-hosted server. Banshee has a client-certificate login: with
`HTTPS` on and `TLS_CERT_SERIAL` matching an account's `cert_serial`, it signs that account in and
makes its own session. No certificate reaches the container. The platform's edge vouches for the
member instead, with one header on each request it forwards:

```
X-Cfg-Kind-Identity: v1.<serial>.<expires>.<mac>
```

`<mac>` is the hex HMAC-SHA256 of `v1.<serial>.<expires>` under `CAULDRON_EDGE_KEY`, and
`<expires>` a Unix time at most five minutes ahead. `cfg-identity.php`, which php-fpm prepends to
every PHP request, checks both and only then sets `TLS_CERT_SERIAL`. Without the key a header
signs nobody in, so neither a client nor another container can forge one.

The host signs in as the admin (`CAULDRON_ADMIN_CERT_SERIAL`). A member with a seat has an account
of their own, a Player in the admin's group, which `cfg-seats.php` writes from `CAULDRON_SEATS` at
every boot, before the app starts:

- a seat with no account gets one, with no password that verifies;
- a deactivated account whose seat is back is active again, characters and all (accounts match by
  serial);
- an account that carries a serial and is no longer a seat is deactivated, never deleted.

A seat is a Player. While the host's switch on the platform is on, a member who holds the server's
GM grant or is one of its Co-Hosts is its Dungeon Master too:

- a seat on `CAULDRON_DM_SERIALS` gets Dungeon Master beside its other roles;
- an account on `CAULDRON_DM_REVOKED_SERIALS` loses Dungeon Master, which the platform gave it, and
  keeps its other roles;
- an account on neither list keeps the roles it has, so a Dungeon Master the host made stays.

The sync never takes Player, never touches the admin's account, and writes nothing else: names,
other roles and characters are the host's to change, in Cauldron. A malformed list stops the boot,
and so does a serial on both Dungeon Master lists or a Dungeon Master serial that is not a seat. Self-registration is off: a registered visitor would start a
group of their own on the host's server.

### Taking a seat back

When the host takes a seat back, or a member is banned or suspended, the platform's edge refuses
that member's next request. A table already open would stay open, and the Cauldron client never
reconnects, so restarting the daemon would end every table. Instead the daemon ends that member's
sockets alone:

- nginx reads the serial from the identity header on each `/websocket` upgrade and passes it on as
  `X-Cfg-Seat`; cauldrond keeps it with the socket. The spectator page connects there too.
- the platform POSTs `/cfg/drop-seat` on the container network with one header,
  `X-Cfg-Kind-Command: v1.drop.<serial>.<expires>.<mac>`: the HMAC-SHA256 of
  `v1.drop.<serial>.<expires>` under `CAULDRON_EDGE_KEY`, good for at most a minute.
  `cfg-drop-seat.php` checks it and tells cauldrond, over `/tmp/cauldron/cauldrond.sock`, to shut
  down every socket of that serial. It answers `{"dropped": <n>}`, 403 for a header that does not
  verify, 503 when the daemon does not answer.

The edge forwards no `/cfg` path, and nothing reaches the control socket but this container's uid.

### Volume

`/data` is the per-installation mount:

```
/data/mysql/       MariaDB datadir
/data/files/       Cauldron's own files and user uploads → symlinked to public/files
/data/resources/   user resources    → symlinked to public/resources
/data/.dbpass      generated DB password (0600)
```

The files Cauldron ships in `public/files` (the default adventure image, the empty map, the
effects, brushes and the rest) are kept in the image at `/usr/share/cauldron/files`.
Each boot copies any of them that `/data/files` lacks, one file at a time, and never replaces a
file that is already there, so a host's own file under the same name stays. A shipped file the host
deleted comes back at the next boot. A file that cannot be copied (a full disk) is logged and the
server boots without it.

Nothing in the container runs as root. It starts as `www-data` (uid 82), or as any uid given with
`--user`, and every process in it runs as that one uid. `/data` must belong to it: the entrypoint
never changes ownership, and it refuses to start on a mount it cannot write. The MariaDB `root`
account has no password; it is reachable only through a unix socket in a directory that uid alone
can enter. A volume created by an earlier, root-based image works for any uid: its first boot here
moves that root to the same login and drops the anonymous and `www-data` accounts and the test
database that image left.

### Importing an adventure

Cauldron exports an adventure as a `.cva` file: its maps, walls, doors, lights and zones, and where
each token stands, but no images. This image imports one with Cauldron's own importer, unchanged:

1. In the Cauldron that has the adventure, sign in as the admin, open **DM's Vault**, **Adventures**
   and the adventure, and press **Export adventure**. Rename the file to `adventure.cva`.
2. In the new one, upload the images it uses under **Resources**, with the same names and folders,
   and a token for each kind it places under **Tokens**. The import stops if the adventure places
   tokens and there are none to choose from.
3. Upload `adventure.cva` under **Files**, in the folder `market/import`. To import another later,
   delete the first one there (right-click it), then upload the next.
4. Under **Adventures**, press **Browse adventure market**, then **Import adventure**, and choose
   which of your tokens stands for each of the adventure's.

Cauldron reads its market from `files/market/<folder>/`, each folder described by an `adventure.txt`.
Upstream ships none, so the market here has one entry: the `market/import/adventure.txt` this image
adds, which points at the host's `adventure.cva`. It reaches no other server. Only the admin can
upload to **Files**. A Dungeon Master can import what the admin put there, and a Player sees no
market. nginx refuses to serve a `.cva` under `/files`, because it holds the DM's notes and the
hidden tokens. The same setting opens the map market, which is empty.

## Sizing

Fits the **`nano`** tier (0.25 thread / 512 MB).

These choices in the image earn that, and each should be understood before changing it:

- **nginx + php-fpm on musl, not Apache + mod_php.** Saves ~40 MB, which is the difference between
  comfortable and OOM-under-load at this tier.
- **MariaDB tuned in `my.cnf.d/cauldron.cnf`.** Stock defaults assume a dedicated database host;
  `performance_schema` alone costs ~80–100 MB.

> ⚠️ **`pm.max_children = 3` is bounded by argon2, not by throughput.** Banshee hashes with
> `PASSWORD_ARGON2I` (`banshee.php`) and PHP's argon2i defaults to `m=65536`, so **every**
> password hash or verify transiently allocates ~64 MB. The realistic worst case is a whole party
> hitting the login form at once when a session starts. Three children bounds that at ~192 MB.
> **Raise it only together with the memory tier — they are coupled.**

## Security notes

**Only `index.php` and the platform's drop-seat script execute.** nginx uses an exact `location =`
for each, not a `\.php$` regex, and explicitly denies `.php` under `/files` and `/resources`. Users upload map images and video into
those trees; an Apache + mod_php deployment would execute a `.php` dropped there. Do not add a
generic PHP handler.

**Realtime isolation is client-side only — this is inherent to upstream.** `cauldrond` has no
authentication. A client joins a group by sending a group key, and each frame goes to every other
client in the sender's group; `adventure.js` filters on arrival. The group key is an HMAC of the
adventure's title keyed by the site secret (`secret_website_code`), which the entrypoint sets on
first boot. Upstream's dump leaves it empty, and an empty secret makes every group key computable
from a title. Per-container hosting makes the broadcast domain exactly one user's install, which
resolves cross-tenant leakage. It does **not** fix visibility inside an adventure: a player with
devtools can see DM-private frames — hidden tokens, unrevealed fog, secret rolls, whispers — in
their own adventure's group.

This matches what a user gets self-hosting Cauldron, and it matches Cauldron's own positioning
("groups who trust each other"). **It differs from our Foundry offering and must be stated plainly
in the UI, not buried.**

`MAX_CLIENTS` is compiled at 32 (`ws.h`), i.e. 32 concurrent players per install — ample for one
group, and a recompile if that ever changes.

## Local development

```bash
docker build -t cfg-server-cauldronvtt:local .

mkdir -p /tmp/cauldron-data
docker run --rm -p 8090:80 --user "$(id -u):$(id -g)" \
  -v /tmp/cauldron-data:/data \
  -e CAULDRON_ADMIN_PASSWORD=changeme \
  cfg-server-cauldronvtt:local
```

`--user` makes the container run as you, so it can write the directory you just made. Without it
the container runs as uid 82, and on Linux the directory must then belong to 82
(`sudo chown 82:82 /tmp/cauldron-data`).

Then <http://localhost:8090> — sign in as `admin`.

Verify the realtime path separately, since a plain page load does not exercise it:

```bash
curl -i --max-time 4 --http1.1 \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  http://127.0.0.1:8090/websocket
# expect: HTTP/1.1 101 Switching Protocols
```

## Upgrading upstream

1. Bump `CAULDRON_COMMIT` (and `CAULDRON_VERSION`) in the Dockerfile to the new tag's commit.
2. Rebuild and boot against an **empty** `/data` — confirm the schema imports, the setup module
   is disabled, the log sets the resources key and the site secret, and a token uploaded in the
   Vault lands under `/data/resources/<key>/tokens/`. The entrypoint reads the resource
   directories from upstream's `USER_SUB_DIRECTORIES`, so a new type needs no change here.
3. Boot against an **existing** `/data` — confirm the seed guard logs `already provisioned` and no
   data is lost. Upstream ships no migration tooling, so a schema change between releases is
   something you must check for by hand. A file new to upstream's `public/files` is copied in at
   that boot; one upstream changed under the same name is not, since it may be the host's.
4. Re-run the websocket check above; `cauldrond` is versioned independently inside the tarball.
   If `patches/cauldrond-seat-drop.patch` no longer applies, the build stops. Remake it against the
   new `src/ws.c` and `src/cauldrond.c`, keeping the seat read before the handshake parser and the
   cleared `client_sock` under the global mutex; the build's drop-seat smoke test ends one seat's
   socket and checks the others still talk.
5. Confirm the sign-in still holds: Banshee's certificate login still reads `TLS_CERT_SERIAL` and
   `users.cert_serial` (`models/banshee/login.php`, `user::login_ssl_auth`), and the `users` and
   `user_role` columns `cfg-seats.php` writes are unchanged. The build's sign-in smoke test fails if
   either moved.
6. If `patches/map-dimensions-from-header.patch` no longer applies, the build stops. Remake it against
   the new `models/vault/map.php` (`get_image_dimensions`), keeping the header read; the build's map
   smoke test measures a map larger than nano's `memory_limit`.
7. Import an exported adventure ([Importing an adventure](#importing-an-adventure)). If upstream
   begins to ship a `public/files/market`, the build stops: decide what this image's market offers
   before removing that check.
