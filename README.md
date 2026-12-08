```text
mchael158/
├── README.md                 # you are here
├── Cargo.toml                # workspace: backend · hardware · embedded
├── about/
│   ├── who.txt               # Rust systems between wire and service
│   ├── focus.rs              # async backends + no_std protocols
│   └── contact.link          # github.com/mchael158 · crates.io/users/mchael158
├── src/
│   ├── backend/
│   │   ├── axum_edge.rs      # HTTP APIs / Tokio
│   │   ├── sqlx_pg.rs        # typed PostgreSQL
│   │   ├── redis_hot.rs      # cache · sessions · limits
│   │   └── jobs.rs           # background / event pipelines
│   ├── embedded/
│   │   ├── frame.rs          # fixed headers
│   │   ├── crc_ack.rs        # integrity + windowing
│   │   ├── link.rs           # P2P Node / PeerLink
│   │   └── no_std.rs         # heapless targets
│   └── runtime/
│       ├── actors.rs         # M:N scheduler
│       ├── hop.rs            # Atomic Hop (Message+Cap)
│       ├── supervisor.rs     # restart policy
│       └── host_io.rs        # device ↔ host bridge
├── crates/                   # published on crates.io (see ls below)
├── repos/
│   ├── byteflow-actors/      # embeddable flow runtime
│   ├── byteflow-io/          # host I/O for Byteflow
│   ├── PSICOSE/              # heapless reliable link
│   ├── CUDA-G834L8MD0SD0K3/  # low-level / compute
│   ├── Registrator/          # systems tooling
│   └── terminal-prompt/      # terminal UX
└── .ops/
    ├── Dockerfile
    ├── linux/
    └── .github/workflows/    # CI + crates sync
```

<p>
  <a href="https://crates.io/users/mchael158"><img src="https://img.shields.io/badge/crates.io-mchael158-f74c00?style=flat-square&logo=rust&logoColor=white" alt="crates.io" /></a>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/no__std-111111?style=flat-square" alt="no_std" />
  <img src="https://img.shields.io/badge/backend-111111?style=flat-square" alt="backend" />
  <img src="https://img.shields.io/badge/embedded-111111?style=flat-square" alt="embedded" />
</p>

---

### `cat about/who.txt`

```text
I work on systems that sit between the wire and the service layer.
Backend services in Rust, embeddable runtimes, and protocols for
constrained hardware — frames, ACK/CRC, and deterministic links.
```

### `ls crates/`

<!-- CRATES-START -->
```text
crates/
├── byteflow-actors/     v0.9.28  · ↓525 · [docs] [source]
├── psicose/             v0.4.3   · ↓131 · [docs] [source]
└── byteflow-io/         v0.2.0   · ↓48 · [docs] [source]
```

| path | version | ↓ total | ↓ recent | versions | links |
|---|---|---:|---:|---:|---|
| [byteflow-actors/](https://crates.io/crates/byteflow-actors) | `0.9.28` | **525** | 368 | 35 | [docs](https://docs.rs/byteflow-actors) · [src](https://github.com/mchael158/byteflow-actors) |
| [psicose/](https://crates.io/crates/psicose) | `0.4.3` | **131** | 131 | 10 | [docs](https://docs.rs/psicose) · [src](https://github.com/mchael158/PSICOSE) |
| [byteflow-io/](https://crates.io/crates/byteflow-io) | `0.2.0` | **48** | 48 | 4 | [docs](https://docs.rs/byteflow-io) · [src](https://github.com/mchael158/byteflow-io) |

```text
# crate notes
byteflow-actors/    # Embeddable flow runtime: M:N scheduler, Atomic Hop (Message+Cap), s…
psicose/            # no_std heapless reliable link motor: 4-byte frame, ACK/CRC, window …
byteflow-io/        # Host-side I/O integration layer for the Byteflow runtime
```

<sub>ls crates/ · synced `2026-12-08 02:34 UTC`</sub>
<!-- CRATES-END -->

---

### `find repos/ -type d -maxdepth 1`

| path | README one-liner |
|---|---|
| [`repos/byteflow-actors/`](https://github.com/mchael158/byteflow-actors) | Embeddable flow runtime — M:N scheduler, Atomic Hop, supervisor |
| [`repos/byteflow-io/`](https://github.com/mchael158/byteflow-io) | Host-side I/O layer for the Byteflow runtime |
| [`repos/PSICOSE/`](https://github.com/mchael158/PSICOSE) | Heapless reliable link — frame / ACK / CRC / PeerLink |
| [`repos/CUDA-G834L8MD0SD0K3/`](https://github.com/mchael158/CUDA-G834L8MD0SD0K3) | Low-level / compute experiments |
| [`repos/Registrator/`](https://github.com/mchael158/Registrator) | Systems tooling |
| [`repos/terminal-prompt/`](https://github.com/mchael158/terminal-prompt) | Terminal UX utilities |

---

### `git log --stat`

<p>
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=mchael158&show_icons=true&theme=dark&hide_border=true&bg_color=0d1117&title_color=f74c00&icon_color=f74c00&text_color=c9d1d9" alt="stats" />
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mchael158&layout=compact&theme=dark&hide_border=true&bg_color=0d1117&title_color=f74c00&text_color=c9d1d9" alt="languages" />
</p>

```text
$ pwd
/home/mchael158
```
