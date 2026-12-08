<pre>
$ cd ~/mchael158/.github && ls -la
</pre>

<table>
<tr>
<td width="40%" valign="top">

```
📁 .github/
├─ 📄 README.md          ← you are here
├─ 📁 workflows/
│  └─ ⚙️ update-crates-readme.yml
└─ 📁 scripts/
   └─ 📁 update-crates-readme/
      ├─ 📄 Cargo.toml
      ├─ 📄 Cargo.lock
      └─ 📁 src/
         └─ 🦀 main.rs
```

</td>
<td width="60%" valign="top">

### 📄 `README.md`

Automation for the profile workspace.

Keeps `../README.md` in sync with
[crates.io/users/mchael158](https://crates.io/users/mchael158).

| | |
|:---|:---|
| **owner** | `mchael158` |
| **user_id** | `407044` |
| **schedule** | daily `09:00` UTC + manual |
| **writes** | `<!-- CRATES-START -->` … `<!-- CRATES-END -->` |

</td>
</tr>
</table>

---

### ⚙️ `workflows/update-crates-readme.yml`

```
on:
  schedule:        "0 9 * * *"
  workflow_dispatch: true

jobs.sync:
  1. checkout
  2. rust toolchain + cargo cache
  3. cargo run --release  (scripts/update-crates-readme)
  4. commit README.md only if changed
```

Run it: **Actions → Sync crates → README → Run workflow**

---

### 🦀 `scripts/update-crates-readme/`

Rust binary. Talks to crates.io, rewrites the profile tree block.

```powershell
$env:CRATES_IO_USER_ID = "407044"
$env:CRATES_IO_USERNAME = "mchael158"
cargo run --release --manifest-path ".github/scripts/update-crates-readme/Cargo.toml"
```

| env | required | purpose |
|:---|:---:|:---|
| `CRATES_IO_USER_ID` | no* | public listing (`407044`) |
| `CRATES_IO_USERNAME` | no | display login |
| `CRATES_IO_TOKEN` / secret `CRATESIO` | no | optional `/me` |

\*defaults to `407044` if unset.

---

### 🔐 secrets/

| name | needed? | used for |
|:---|:---:|:---|
| `CRATESIO` | optional | crates.io token |
| `GITHUB_TOKEN` | auto | commit from Actions |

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
