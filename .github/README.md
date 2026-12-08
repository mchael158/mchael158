<p align="center">
  <img src="https://img.shields.io/badge/.github-mchael158-0b0d10?style=for-the-badge&labelColor=f74c00&logo=github&logoColor=white" alt=".github" />
  <img src="https://img.shields.io/badge/sync-crates.io-f74c00?style=for-the-badge&labelColor=0b0d10&logo=rust&logoColor=f74c00" alt="crates sync" />
  <img src="https://img.shields.io/badge/schedule-daily-2088FF?style=for-the-badge&labelColor=0b0d10&logo=githubactions&logoColor=2088FF" alt="schedule" />
</p>

<pre>
$ cd ~/mchael158/.github && ls -la --color
</pre>

<table>
<tr>
<td width="42%" valign="top">

```
📁 .github/
├─ 📄 README.md          ← here
├─ 📁 workflows/
│  └─ ⚙️  update-crates-readme.yml
└─ 📁 scripts/
   └─ 📁 update-crates-readme/
      ├─ 📄 Cargo.toml
      ├─ 📄 Cargo.lock
      └─ 📁 src/
         └─ 🦀 main.rs
```

<p>
  <img src="https://img.shields.io/badge/owner-mchael158-f74c00?style=flat-square&logo=github&logoColor=white" alt="owner" />
  <img src="https://img.shields.io/badge/user__id-407044-7C3AED?style=flat-square" alt="uid" />
  <img src="https://img.shields.io/badge/lang-Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="rust" />
</p>

</td>
<td width="58%" valign="top">

### 📄 `README.md`

<p>
  <img src="https://img.shields.io/badge/role-profile%20automation-16A34A?style=flat-square" alt="role" />
  <img src="https://img.shields.io/badge/writes-README.md-2088FF?style=flat-square" alt="writes" />
</p>

Keeps the profile workspace synced with  
**[crates.io/users/mchael158](https://crates.io/users/mchael158)**.

| key | value |
|:---|:---|
| 🧡 **owner** | `mchael158` |
| 💜 **user_id** | `407044` |
| 💙 **schedule** | daily `09:00` UTC + manual |
| 💚 **markers** | `<!-- CRATES-START -->` … `END -->` |

</td>
</tr>
</table>

---

<p>
  <img src="https://img.shields.io/badge/⚙️_workflows-2088FF?style=for-the-badge&labelColor=0b0d10" alt="workflows" />
</p>

### `update-crates-readme.yml`

<p>
  <img src="https://img.shields.io/badge/trigger-cron%200%209%20*%20*%20*-FCC624?style=flat-square&labelColor=0b0d10&logo=githubactions&logoColor=FCC624" alt="cron" />
  <img src="https://img.shields.io/badge/trigger-workflow__dispatch-16A34A?style=flat-square&labelColor=0b0d10" alt="manual" />
  <img src="https://img.shields.io/badge/cache-cargo-f74c00?style=flat-square&labelColor=0b0d10&logo=rust&logoColor=white" alt="cache" />
</p>

```yaml
jobs.sync:
  1. checkout
  2. rust toolchain + cargo cache
  3. cargo run --release   # scripts/update-crates-readme
  4. commit README.md      # only if changed
```

<img src="https://img.shields.io/badge/run-Actions%20→%20Sync%20crates%20→%20Run%20workflow-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="run" />

---

<p>
  <img src="https://img.shields.io/badge/🦀_scripts-f74c00?style=for-the-badge&labelColor=0b0d10" alt="scripts" />
</p>

### `update-crates-readme/`

Rust binary → crates.io API → rewrites the profile `crates/` tree.

<p>
  <img src="https://img.shields.io/badge/binary-update--crates--readme-f74c00?style=flat-square&logo=rust&logoColor=white" alt="bin" />
  <img src="https://img.shields.io/badge/edition-2021-DEA584?style=flat-square" alt="edition" />
  <img src="https://img.shields.io/badge/tls-rustls-7C3AED?style=flat-square" alt="tls" />
</p>

```powershell
$env:CRATES_IO_USER_ID = "407044"
$env:CRATES_IO_USERNAME = "mchael158"
cargo run --release --manifest-path ".github/scripts/update-crates-readme/Cargo.toml"
```

| env | required | purpose |
|:---|:---:|:---|
| 🧡 `CRATES_IO_USER_ID` | no* | public listing (`407044`) |
| 🩵 `CRATES_IO_USERNAME` | no | display login |
| 💜 `CRATES_IO_TOKEN` / `CRATESIO` | no | optional `/me` |

\* defaults to **`407044`** if unset.

---

<p>
  <img src="https://img.shields.io/badge/🔐_secrets-DC382D?style=for-the-badge&labelColor=0b0d10" alt="secrets" />
</p>

| name | needed? | used for |
|:---|:---:|:---|
| 🔑 `CRATESIO` | optional | crates.io token |
| 🤖 `GITHUB_TOKEN` | auto | commit from Actions |

---

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,githubactions,git,linux,docker" />
</p>

```
$ tree .github -L 3
.github/
├── README.md
├── workflows/
│   └── update-crates-readme.yml
└── scripts/
    └── update-crates-readme/
        ├── Cargo.toml
        └── src/main.rs
```

<p align="center">
  <img src="https://img.shields.io/badge/stack-Rust%20·%20Actions%20·%20crates.io-0b0d10?style=for-the-badge&labelColor=f74c00" alt="stack" />
</p>
