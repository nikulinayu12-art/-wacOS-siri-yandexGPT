Что даёт патч:

POST https://llm.api.cloud.yandex.net/v1/chat/completions
Authorization: Api-Key
gpt://<folder_id>/<model>/latest
gpt://<folder_id>/<model>/version и готовый gpt://...
модели yandexgpt, yandexgpt-lite, yandexgpt-32k, yandexgpt-5-pro, yandexgpt-5-lite
ключ: DPAPI %APPDATA%\Shell\siri-chave-13.bin
folder_id: siri_yandex_pasta, кнопка Colar ID, поле Pasta do Yandex Cloud
RU/EN переводы
только патч для Apple Intelligence & Siri; не включает spotlight.rs, README, .git, бинарники, сборку, тесты, локальные данные.
Проверка
git apply --check — OK на чистом checkout a3f6361 (build-69)
git apply — OK
git diff --check — OK
secrets scan — 0 API keys/tokens/secrets
git apply + git diff проверены, что patch не трогает spotlight / README
Применить
cd C:\Users\nikul\WacOS-src
git apply C:\Users\nikul\WacOS-AppleIntelligence-Siri-YandexGPT.patch
