# landing-helpers

Contains helpers for landing creations.

Два независимых хелпера, оба раздаются с jsDelivr из этого репозитория.

## helper.js — обычные лендинги

```html
<script src="https://cdn.jsdelivr.net/gh/devsenocom/landing-helpers@latest/helper.js"></script>
```

Редирект на игру с пробросом трекинговых параметров, подстановка title/favicon,
legal-футер, опциональный сбор визитов (`track_visits`, см. ниже).
counter.dev и Яндекс.Метрика сейчас отключены.

Кастомные события здесь **не используются**: флаг `send_attribution` у `blur_vpn`
оставлен только ради обратной совместимости с уже залитыми лендингами.
Новые кастом-лендинги — на `helper-custom.js`.

## helper-custom.js — кастом-лендинги

```html
<script src="https://cdn.jsdelivr.net/gh/devsenocom/landing-helpers@latest/helper-custom.js"></script>
```

Всё то же самое плюс кастомные события: событие шлётся при каждом редиректе,
для **любого** проекта (в `helper.js` это было включено только у `bv`).

Эндпоинт собирается как `https://actions.lu-analytics.com/track/<attribution_project>/`,
где `attribution_project` — слаг проекта из конфига.

API:

| Способ | Что делает |
| --- | --- |
| `onclick="goToSite()"` | событие + редирект |
| `<button data-action="play-redirect">` | событие + редирект |
| `<button data-event="my_event">` | только событие, без редиректа |
| `trackEvent("my_event")` | только событие, из своего JS |

Имя события по умолчанию — `install`, переопределяется полем `attribution_event`
в конфиге проекта.

### Фаст-редирект (лендинг без кнопки)

Для «пустой страницы» / страницы с надписью `Redirecting…`, которая сама шлёт
событие и уводит пользователя, есть атрибуты на `<body>` (только
`helper-custom.js`):

| Атрибут | Что делает |
| --- | --- |
| `data-auto-redirect` | на загрузке шлёт кастом-событие, затем редиректит по платформе — тот же путь, что и клик по кнопке |
| `data-redirect-delay="600"` | необязательная пауза в мс перед уходом (чтобы экран успел отрисоваться); по умолчанию `0` |

Событие (`keepalive`-fetch) успевает уйти до навигации, платформа выбирается
как обычно: `game_url_android` / `game_url_ios` / `game_url`. Шаблон —
[landing-redirect.html](landing-redirect.html); для BlurVPN это
`<body data-project="bv" data-auto-redirect>`.

В fast-redirect-флоу (и **только** в нём) дополнительно шлётся визит в наш
ingest (`analytics_url`, `action: "visit"`) — сразу на загрузке, до паузы и
редиректа. Это даёт «знаменатель»: сколько раз страница загрузилась, против
того, сколько кастом-событий доехало в таблицу. На остальных лендингах визиты
шлются только у проектов с `track_visits: true` (см. ниже).

## Сбор визитов (`track_visits`)

По умолчанию визиты в ingest **не шлются** — их отключили из-за нагрузки.
Для отдельного проекта сбор включается флагом в `projects.json`:

```json
"laguna_rosa": {
  ...
  "track_visits": true
}
```

С флагом оба хелпера на каждой загрузке страницы шлют `POST` в
`analytics_url` проекта с `action: "visit"`, исходным URL, referrer и
`utm_full`. Лендинги перезаливать не нужно: флаг доезжает до живых страниц
вместе с релизом хелпера на `@latest`. Флаг также есть галочкой в редакторе
landing-helpers в Alviss.

Значение должно быть именно `true`/`false` — строку `"true"` `build.js`
отклоняет. В fast-redirect флоу визит уходит в любом случае и не дублируется.

## Подключение проекта

Код проекта задаётся атрибутом на `<body>`:

```html
<body data-project="bv">
```

Шаблоны: [landing.html](landing.html) (обычный), [landing-custom.html](landing-custom.html) (кастомный), [landing-redirect.html](landing-redirect.html) (фаст-редирект).

## Конфиги проектов

Данные и код разделены. Конфиги живут в [projects.json](projects.json) — это
**единственный источник правды**:

```
projects.json                    данные: aliases + projects
src/helper.template.js           код с плейсхолдерами __ALIASES__ / __PROJECTS__
src/helper-custom.template.js
build.js                         подставляет JSON в шаблоны
helper.js                        ← собирается, коммитится, раздаётся с CDN
helper-custom.js                 ← собирается, коммитится, раздаётся с CDN
```

Чтобы поменять конфиг:

```bash
# правим projects.json
node build.js          # пересобирает оба хелпера
node build.js --check  # проверяет, что артефакты не разошлись с источником
```

`helper.js` и `helper-custom.js` — **сборочные артефакты**. Править их руками
бесполезно: следующая сборка перезапишет. Всё, что меняется, меняется в
`projects.json` или в шаблонах.

Артефакты лежат в репозитории намеренно: jsDelivr раздаёт содержимое
репозитория на теге, а не ассеты релиза, так что несобранный файл — это
протухший CDN.

### Формат `projects.json`

- `aliases` — код из `data-project` → имя проекта (бывший `URL_MAPPER`).
  Несколько алиасов на один проект — норма.
- `projects` — конфиг проекта (бывший `URL_CONFIG`).

Обязательные поля проекта: `game_url`, `game_url_android`, `analytics_url`,
`attribution_project`, `landing_path_code`, `title`. `build.js` падает, если
какого-то нет, если алиас указывает на несуществующий проект или если URL не
http(s) — битый конфиг не доедет до CDN.

`landing_path_code` — путь к лендингу, которым пользуются сторонние сервисы.
Значение **намеренно не уникально**: зеркала и enjoylix-варианты одного проекта
делят общий путь. Сейчас используются шесть: `everlustinglife`, `lustgoddess`,
`lagunarosa`, `blurvpn`, `lustfrontiers`, `primedesire`. Проверяется на
URL-безопасность (нижний регистр, без пробелов).

Необязательный `track_visits` (boolean) включает сбор визитов, см. выше.

Поля `send_attribution` и `attribution_url` у `blur_vpn` — легаси ради обратной
совместимости `helper.js`; `helper-custom.js` их игнорирует и собирает эндпоинт
из `attribution_project`.

## Релизы

Релиз создаётся на **любой** пуш в `main`, кроме правок `*.md`, `.github/**`,
`.vscode/**`, `.gitignore` и `.gitattributes`. Всё остальное в репозитории —
контент, который раздаётся с CDN, поэтому триггер сделан списком исключений, а
не списком путей: новая папка проекта с фавиконкой (`lyssa/favicon.webp`)
выкатывается сама, без правки workflow.

Дальше: сборка → коммит пересобранных файлов → новый тег (patch +1) →
GitHub Release → purge кеша jsDelivr.

Пуржатся оба хелпера плюс все файлы, затронутые этим пушем. Это важно для замены
существующей картинки: без purge перезалитая фавиконка осталась бы в кеше CDN в
старом виде.

Коммит со сборкой делается токеном `GITHUB_TOKEN`, а такие пуши не запускают
workflow повторно — рекурсии не будет.

Линейка тегов общая на репозиторий: правка одного файла бампает версию и второму —
на `@latest` это не влияет.
