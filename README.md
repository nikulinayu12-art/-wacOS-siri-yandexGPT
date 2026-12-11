README.md


WacOS-AppleIntelligence-Siri-YandexGPT.patch


.gitignore





Scope: только Apple Intelligence e Siri / Apple Intelligence & Siri; не весь WacOS; patch отдельно от repo.

Baseline: WacOS build-69, a3f6361, чистый checkout; git apply --check, git apply, git diff --check.

6 files / +56 / −7:

rust-teste/apps/ajustes/src/paginas2.rs
rust-teste/comum/src/siri.rs
rust-teste/shell/src/siri.rs
rust-teste/shell/src/siri_agente_api.rs
src/comum/idioma_en.inc
src/comum/idioma_ru.inc


YandexGPT:
индекс 13, без сдвига старых provider indexes;
Formato::Yandex;
https://llm.api.cloud.yandex.net/v1/chat/completions;
Authorization: Api-Key, не Bearer;
gpt://<folder_id>/<model>/latest, name/version, full gpt://;
модели yandexgpt, yandexgpt-lite, yandexgpt-32k, yandexgpt-5-pro, yandexgpt-5-lite.
Settings: YandexGPT, Pasta do Yandex Cloud, Colar ID, Chave da API, Colar chave.
Where key/folder live: siri_yandex_pasta, siri_yandex_pasta + siri-chave-13.bin DPAPI; siri-provedor=13 corrected as siri_provedor=13.


Folder ID constraints: A-Z a-z 0-9 - _, max 64, no empty overwrite.
Agent mode: ilha_ia_agente, ilha_ia_agente_api, Formato::OpenAi | Formato::Yandex, run_powershell, tool_calls, user_confirmed, ag_destrutivo, security notes.
RU/EN: exact strings Pasta do Yandex Cloud, Colar ID, Yandex Cloud folder, Paste ID, Папка Yandex Cloud, Вставить ID.
Build / install / backup / restore; apply patch; test ping; wacos-ajustes, wacos-shell, build-rust.ps1 -Unica -Versao build-69.
Verification: cargo check, cargo build, generated page test, no real Unknown api key, what was / wasn't tested.
Secrets: 0; actual API key, folder_id, DPAPI blob checks false; no .env, .bin, ajustes.txt, key blobs, siri-chave-*, logs, screenshots, tests, secrets.


Not included: spotlight.rs hotfix separate; repo README unchanged; no full repo; no local user key/folder; known spotlight.rs:1291 issue.



Rollback patch reverse + key delete + settings restore.
Minimal usage.
