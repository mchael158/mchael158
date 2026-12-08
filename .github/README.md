# `.github` — automação do perfil

Este diretório mantém o README do perfil sincronizado com o [crates.io](https://crates.io/users/mchael158).

## O que existe aqui

| Caminho | Função |
|---|---|
| `workflows/update-crates-readme.yml` | Action diária + disparo manual |
| `scripts/update-crates-readme/` | Binário Rust que lê a API e reescreve o bloco de crates |

## Como funciona

1. Busca as crates públicas do user id `407044` (`mchael158`)
2. Ordena por downloads
3. Substitui o conteúdo entre `<!-- CRATES-START -->` e `<!-- CRATES-END -->` no `README.md`
4. Faz commit automático se houver mudanças

## Rodar localmente

```powershell
$env:CRATES_IO_USER_ID = "407044"
$env:CRATES_IO_USERNAME = "mchael158"
cargo run --release --manifest-path ".github/scripts/update-crates-readme/Cargo.toml"
```

Token (`CRATESIO` / `CRATES_IO_TOKEN`) é opcional — a listagem pública funciona só com o user id.

## Secrets

| Secret | Obrigatório | Uso |
|---|---|---|
| `CRATESIO` | Não | Token crates.io (só se quiser `/me`) |
| `GITHUB_TOKEN` | Automático | Commit via Actions |
