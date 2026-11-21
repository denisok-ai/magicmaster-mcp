# Magic Master MCP — мастеринг аудио для ИИ-агентов

Удалённый [MCP](https://modelcontextprotocol.io)-сервер, с которым Claude, ChatGPT, Cursor, VS Code, Claude Code, OpenAI Codex и любой другой MCP-клиент могут **мастерить аудио**: выводить трек на целевую громкость (LUFS) с ограничением True Peak, снимать **цифровой след Suno / Udio**, сравнивать пресеты на 24-секундном превью и мастерить целый альбом с сохранением относительной громкости. Результаты приходят с измеренными цифрами и «паспортом мастеринга» прямо в чат.

- Сервер: `https://magicmaster.pro/mcp` (streamable HTTP; редакции протокола `2026-07-28`, `2025-11-25`, `2025-06-18`)
- Точка входа OAuth (для клиентов, которые не умеют передавать заголовки, например пользовательские коннекторы Claude Desktop и ChatGPT): `https://magicmaster.pro/mcp/oauth`
- Плейбук для агентов: <https://magicmaster.pro/agents.md> · машинный манифест: <https://magicmaster.pro/agent.json> · OpenAPI (публичная часть): <https://magicmaster.pro/openapi-public.json>
- Страница для людей (RU/EN): <https://magicmaster.pro/mcp>
- Версия сервиса: 3.15.0 (её отдаёт `get_service_info`)

Ничего устанавливать не нужно: сервер работает в облаке. Этот репозиторий содержит инструкции по подключению и небольшой stdio-мост для клиентов, которые не умеют HTTP.

## Инструменты

Сервер предоставляет 11 инструментов. Описания ниже сокращены из живого ответа `tools/list`; главный источник — живой текст.

| Инструмент | Что делает | Стоимость |
|---|---|---|
| `get_service_info` | Что делает Magic Master, что бесплатно, что стоит токен и где лежат правила. Вызывать один раз в начале сессии. | бесплатно |
| `list_presets` | Все 24 пресета мастеринга с целевой громкостью в LUFS. Выдаёт точные ключи, которые принимают `master_track` и `batch_master`. | бесплатно |
| `get_pricing` | Актуальные пакеты токенов и способы оплаты (в рублях). Цены читаются в момент запроса, а не берутся из памяти. | бесплатно |
| `check_limits` | Баланс токенов, остаток бесплатной квоты и когда она обновится, лимит загрузки, доступность PRO-модулей. | бесплатно |
| `analyze_track` | Интегральная громкость LUFS, пиковый уровень сэмпла, длительность, частота дискретизации и стереокорреляция — без обработки. True Peak и диапазон громкости приходят из `get_job` после мастеринга. | бесплатно |
| `clean_ai_trace` | Снимает след генератора Suno / Udio; громкость и тембр остаются прежними. Возвращает идентификатор задачи. | бесплатно |
| `preview_styles` | Мастерит средние 24 секунды сразу в 2–6 пресетах и возвращает громкость каждого и ссылку для прослушивания. | бесплатно, 6 в сутки |
| `master_track` | Мастерит один трек. Стоит 1 токен, если на балансе аккаунта есть токены; иначе работает на бесплатной квоте без PRO-модулей. Возвращает идентификатор задачи. Передайте `dry_run=true`, чтобы сначала увидеть цену и действующие настройки. | 1 токен |
| `batch_master` | Мастерит до 10 треков за один вызов с одинаковыми настройками. `album_mode` (по умолчанию `true`) сохраняет относительную громкость между треками. Возвращает по одному идентификатору задачи на трек. | 1 токен на трек |
| `get_job` | Статус и результат задачи: громкость, true peak, диапазон громкости, готовность к площадке. Когда мастер готов, добавляет подписанную ссылку `download_url`. | бесплатно |
| `create_topup_link` | Готовит для человека ссылку на покупку токенов. Агент не может провести оплату сам. | бесплатно |

Типичный порядок действий: `analyze_track` → (`clean_ai_trace` для треков, сгенерированных ИИ) → при необходимости `preview_styles` → `master_track` → опрос `get_job`.

## Адреса и авторизация

| Адрес | Авторизация | Когда использовать |
|---|---|---|
| `https://magicmaster.pro/mcp` | не нужна или `X-API-Key: mm_…` | вы пишете код, используете Claude Code / Cursor / VS Code / Codex с заголовком или нужны только бесплатные инструменты |
| `https://magicmaster.pro/mcp/oauth` | OAuth 2.1 (authorization code + PKCE `S256`, область `mastering`) | клиент не умеет передавать свои заголовки (Claude Desktop, коннекторы ChatGPT) |

- Без ключа бесплатные инструменты работают на `/mcp`.
- На `/mcp` заголовок `Authorization: Bearer` означает **токен доступа OAuth**. JWT аккаунта, отправленный туда, получает `401` и ломает даже бесплатные вызовы. На `/mcp` используйте `X-API-Key` или подключайтесь через `/mcp/oauth`.
- `/mcp/oauth` отвечает на запрос без авторизации кодом `401` и заголовком `WWW-Authenticate`, который указывает на `https://magicmaster.pro/.well-known/oauth-protected-resource`, поэтому совместимый клиент сам начнёт вход.
- Метаданные OAuth: `/.well-known/oauth-authorization-server`; регистрация клиента: `/oauth/register`. Токены доступа живут один час; refresh-токены меняются при каждом использовании. Токены выдаются только для ресурса `https://magicmaster.pro/mcp`.
- Ключи API (`mm_…`) выдаются в профиле после покупки токенов; активных ключей может быть до 10.

## Установка

**Claude Code**

```bash
claude mcp add --transport http magicmaster https://magicmaster.pro/mcp
```

Бесплатные инструменты работают сразу. Для платных добавьте ключ:

```bash
claude mcp add --transport http magicmaster https://magicmaster.pro/mcp --header "X-API-Key: mm_YOUR_KEY"
```

**Claude Desktop и claude.ai (пользовательский коннектор, OAuth)**

Settings → Connectors → *Add custom connector* → URL `https://magicmaster.pro/mcp/oauth` → войдите на странице согласия. Используйте `https://magicmaster.pro/mcp`, если нужны только бесплатные инструменты.

**Claude Desktop через stdio-мост** (если удобнее конфигурационный файл)

```json
{
  "mcpServers": {
    "magicmaster": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://magicmaster.pro/mcp/oauth"]
    }
  }
}
```

**Cursor (`.cursor/mcp.json`)**

```json
{ "mcpServers": { "magicmaster": { "url": "https://magicmaster.pro/mcp" } } }
```

**VS Code (`.vscode/mcp.json`)**

```json
{ "servers": { "magicmaster": { "type": "http", "url": "https://magicmaster.pro/mcp" } } }
```

**OpenAI Codex (`~/.codex/config.toml`)**

```toml
[mcp_servers.magicmaster]
url = "https://magicmaster.pro/mcp"
```

**ChatGPT (Developer mode → Connectors → Create):** URL `https://magicmaster.pro/mcp/oauth`, авторизация OAuth.

**Клиенты только со stdio** — npm-пакет оборачивает тот же мост:

```json
{ "mcpServers": { "magicmaster": { "command": "npx", "args": ["-y", "magicmaster-mcp"] } } }
```

По умолчанию мост указывает на `https://magicmaster.pro/mcp/oauth`. Чтобы использовать анонимный адрес, задайте `MAGICMASTER_MCP_URL=https://magicmaster.pro/mcp`.

Кнопки установки в один клик: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=magicmaster&config=eyJ1cmwiOiJodHRwczovL21hZ2ljbWFzdGVyLnByby9tY3AifQ==) · VS Code: `vscode:mcp/install?{"name":"magicmaster","type":"http","url":"https://magicmaster.pro/mcp"}`

## Docker

Для клиентов без Node, а также для сборки Glama, которая проверяет безопасность:

```bash
docker build -t magicmaster-mcp .
docker run -i --rm magicmaster-mcp
```

Образ содержит только мост; сам сервер остаётся в облаке по адресу `https://magicmaster.pro/mcp`. Образ собирается из этого репозитория (`npm ci`), поэтому `mcp-remote` вшит внутрь, и для работы контейнеру нужен только исходящий HTTPS до `magicmaster.pro`. По умолчанию образ использует анонимный адрес. Чтобы работать через OAuth (он же открывает платные инструменты), запустите его с `-e MAGICMASTER_MCP_URL=https://magicmaster.pro/mcp/oauth`.

Параметры сборки для релиза в Glama (платформа задаёт рецепт у себя, Dockerfile она не читает):

- шаги сборки: `npm ci --omit=dev`
- команда запуска: `node bin/magicmaster-mcp.js`
- окружение: `MAGICMASTER_MCP_URL=https://magicmaster.pro/mcp`

## Бесплатно и токены

- **Бесплатно, без аккаунта:** `analyze_track`, `clean_ai_trace`, `preview_styles` (6 в сутки), `get_job`, `get_pricing`, `list_presets`, `get_service_info`, `check_limits`, `create_topup_link`.
- **Гостевой мастеринг (без аккаунта):** 3 базовых мастера в календарный месяц с одного IP. «Базовый» значит без PRO-модулей.
- **Бесплатный аккаунт:** 1 мастер в сутки по UTC (3 в первые 24 часа после регистрации). Тоже базовый.
- **Пробный период для агентов:** регистрация агента один раз (`POST /api/agents/register` с JWT аккаунта в `Authorization: Bearer`) даёт 3 полных PRO-мастера и ключ API. Коннектор MCP пробный период не выдаёт, это делает только указанный вызов. См. `agents.md`.
- **Токены:** 1 токен = 1 полный PRO-мастер (любой пресет, все PRO-модули, любой формат экспорта). Токены не сгорают, подписок нет. В некоторых пакетах есть бонусные токены. Актуальные пакеты и цены: `get_pricing` (в рублях) или `GET https://magicmaster.pro/api/tokens/packages`.
- **Оплату проводит человек.** Агент не может провести платёж картой. Вызовите `create_topup_link`, передайте человеку ссылку на оплату и опрашивайте `check_limits`, пока баланс не пополнится. Карта, выпущенная вне России, может быть отклонена; см. `https://magicmaster.pro/wallet`.
- `master_track` и `batch_master` принимают `dry_run=true`: они показывают цену и действующие настройки, ничего не списывая.

## Форматы, лимиты и хранение

- **Вход** (из `agent.json`): `aac`, `aif`, `aiff`, `amr`, `flac`, `m4a`, `mp3`, `ogg`, `wav`, `webm`. Формат определяется по содержимому.
- **Выход:** `wav`, `wav24`, `mp3`, `flac`, `opus`, `aac`. Битрейты MP3 — 128/192/256/320; Opus — 128/192.
- **Лимиты загрузки:** на сайте и в API — 160 МБ без оплаты; после покупки токенов — до 1000 МБ (WAV). Через этот MCP-сервер `master_track` и `batch_master` принимают до **100 МБ на файл**, а `batch_master` — до **300 МБ за вызов** (10 треков). `check_limits` возвращает действующий потолок для этого канала (`max_upload_mb_via_mcp`).
- **Источник аудио:** публичная ссылка `https` (`audio_url`). Ссылки на страницы песен Suno/Udio, Google Drive и Dropbox превращаются в файл.
- **Хранение готовых мастеров:** результаты гостей хранятся недолго (в памяти); у бесплатных аккаунтов — 1 день; после покупки токенов — 30 дней. `get_job` возвращает подписанный `download_url` примерно на час; по нему файл скачивается без авторизации.
- **Время обработки:** 20–60 секунд на мастер; до 10 минут для длинного трека с реставрацией. Опрашивайте `get_job` или передайте `webhook_url` в `master_track`, чтобы получить POST-уведомление.

## Настройки мастеринга

- **Пресеты** (24, из `list_presets`): например, `standard` (−14 LUFS), `edm` (−9), `pop` (−12), `hiphop` (−13), `podcast` (−16), `unlimiter` (−12), `voice` (−16), `audiobook` (−19). Сравнить от двух до шести из них на 24 секундах можно бесплатно через `preview_styles`.
- **Целевая громкость:** `target_lufs` переопределяет пресет, например `-14` для Spotify. Ограничение True Peak соответствует ITU-R BS.1770-5.
- **Вывод:** `out_format`, `bitrate`, `dither_type` (`tpdf`, `ns_e`, `ns_itu`, для 16-битного WAV).
- **Плотность:** `intensity` от 0.5 (мягче) до 1.5 (плотнее); 1.0 — пресет как задумано.
- **Реставрация:** `restore_dynamics` раскрывает «запиленный» (brickwalled) источник перед мастерингом и работает в паре с пресетом `unlimiter`. `denoise_strength` (0–1) задаёт шумоподавление; 0 его отключает. На веб-странице реставрации есть также шаги подавления гула и щелчков, которых в MCP-инструментах по имени нет.
- **Очистка Suno / Udio:** `remove_watermark=true` в `master_track` и `batch_master` тоже снимает след ИИ, бесплатно. Отдельный инструмент — `clean_ai_trace`.
- **Режим альбома:** `batch_master` с `album_mode` (по умолчанию `true`): самый громкий трек попадает в цель, остальные сохраняют свои отступы, так что тихий интерлюд не поднимается до уровня одиночного трека. Для не связанных между собой синглов используйте `album_mode=false`.

## Чего нет в MCP

Эти функции есть на сайте (или в API), но **не являются инструментами MCP**:

- Мастеринг стемов (от 2 до 8 стемов сводятся и мастерятся как один трек): API `POST /api/v2/master/stems`, 1 токен.
- Бесплатное удаление вокала и разделение на стемы на сайте: <https://magicmaster.pro/stems-separation> (бесплатно; бесплатный аккаунт получает четыре стема).
- Смена тональности, −6…+6 полутонов, бесплатно: <https://magicmaster.pro/tools/key-changer>.
- Бесплатная нарезка аудио: <https://magicmaster.pro/tools/audio-cutter>.
- Проверка клиппинга (бесплатно) и де-клиппер: <https://magicmaster.pro/declipper>.
- Проверка готовности к релизу: <https://magicmaster.pro/release-ready>. **Ещё не запущено**: заявки принимаются, ничего не списывается.
- Сведение с живым инженером: <https://magicmaster.pro/mixing-engineer>. **Ещё не запущено**: заявки принимаются, ничего не списывается.

## Ссылки

Условия <https://magicmaster.pro/terms> · Конфиденциальность <https://magicmaster.pro/privacy> · Цены <https://magicmaster.pro/pricing> · API для разработчиков <https://magicmaster.pro/developers> · Поддержка support@magicmaster.pro

---

## История версий

### 0.3.2

- Список инструментов приведён к живым 11 инструментам: добавлены `preview_styles` (бесплатное сравнение, 6 в сутки) и `batch_master` (режим альбома, до 10 треков за вызов); в README версии 0.3.0 их не было.
- README: добавлены Codex, подключение Claude Code с заголовком API-ключа и подробности OAuth (`/mcp/oauth`, PKCE, область `mastering`); лимиты и форматы взяты из живого манифеста.
- Мост (`bin/magicmaster-mcp.js`) использует поставляемый `mcp-remote`, если он установлен; `npx` — только как запасной вариант.
- Метаданные пакета: расширены описание и ключевые слова.

---

English-speaking users: the server speaks English to English clients;
this page is in Russian.
