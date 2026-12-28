# Upstream digest ledger

Pinned sha256 digests for the upstream sources this kit builds from. Each
build script verifies its download against the digest recorded here
(`sha256sum -c`) before anything is compiled or shipped.

When bumping a version: download the new source from the official URL listed
below (HTTPS, official host), record its digest with the fetch date, and bump
the `sha256sum -c` line in the matching build script.

| component | version | source URL (official host) | sha256 | recorded |
| --- | --- | --- | --- | --- |
| bfs | 4.1.1 | https://codeload.github.com/tavianator/bfs/tar.gz/refs/tags/4.1.1 | `23f72223733d08393e9a5309c6a38b175e32d9afa65b15517edc316bd02a1f4f` | 2026-12-28 |
| PCRE2 | 10.44 | https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.44/pcre2-10.44.tar.gz | `86b9cb0aa3bcb7994faa88018292bc704cdbb708e785f7c74352ff6ea7d3175b` | 2026-12-28 |
| ugrep | 7.8.4 | https://github.com/Genivia/ugrep/archive/refs/tags/v7.8.4.tar.gz | `b16b3503e80890c78a5c845f8c141f239f3904359f1e41900ca566c86e120172` | 2026-12-28 |

Note: `node` is verified separately in `fetch-node.sh` against the
`SHASUMS256.txt` published by `unofficial-builds.nodejs.org` (the canonical
distribution host for the glibc-217 builds). `node-pty` and `koffi` come from
the npm registry at exact pinned versions — registry versions are immutable
and npm verifies the tarball against the published integrity digest
automatically; their build dependencies install with `--ignore-scripts`.
