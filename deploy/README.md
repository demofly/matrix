<!-- [AITS] 2026-08-30T21:13:55Z -->
# Matrix Synapse — Ansible Deployment

Ansible playbook для развертывания Matrix Synapse сервера на Ubuntu 24.04+ / Debian 12+.

Архитектурные решения, их обоснование и диаграммы — [docs/AA/](../docs/AA/README.md);
незакрытые расхождения — [реестр разрывов](../docs/AA/Ideas.md).

## Компоненты

Версии закреплены в `group_vars/all.yml`; проверены на актуализации 2026-08-28.

| Компонент | Описание |
|---|---|
| **Synapse** | Matrix homeserver (apt, matrix.org репозиторий). Пустая `synapse_version` — обновление до последней версии репозитория, заданная — закрепление точной |
| **PostgreSQL** | База данных для Synapse. Мажорная версия — из состава ОС: репозиторий разработчиков (PGDG) не подключается, поэтому она меняется только вместе с выпуском ОС |
| **nginx** | Reverse proxy с SSL, federation listener :8448 |
| **coturn** | TURN/STUN сервер для VoIP-звонков |
| **Let's Encrypt** | TLS-сертификаты (certbot, webroot) |
| **Element Web** | Веб-клиент Matrix |
| **LiveKit** | SFU для Element Call / MatrixRTC (опционально) |
| **lk-jwt-service** | JWT-мост Matrix ↔ LiveKit (опционально) |
| **Squid** | Не входит в поставку: компонент соседнего проекта (AI Assistants Proxy), размещённого на том же узле. Здесь упомянут потому, что делит с Matrix порт 443 через общий маршрутизатор SNI (внешний, интегрируется через nginx) |
| **CrowdSec** | IPS с TI-фидами: автоматическая блокировка атак через nftables |
| **synadm** | Средство администрирования Synapse из командной строки: разворачивается ролью `synadm`, настраивается файлом `/root/.config/synadm.yaml` |

## Структура

```
deploy/
├── playbook.yml              # Главный playbook
├── ansible.cfg               # Конфигурация Ansible (pipelining, SSH multiplexing, fact cache)
├── inventory/hosts.yml       # Инвентарь серверов
├── group_vars/all.yml        # Все переменные
├── .gitignore
├── roles/
│   ├── common/               # Базовые пакеты, UFW, sysctl
│   ├── postgresql/           # PostgreSQL + БД Synapse
│   ├── synapse/              # Matrix Synapse
│   ├── nginx/                # Reverse proxy + SSL + SNI-роутинг
│   ├── certbot/              # Let's Encrypt
│   ├── coturn/               # TURN/STUN
│   ├── element_web/          # Element Web
│   └── livekit/              # LiveKit SFU + lk-jwt-service (Element Call)
│   # Каждая роль содержит defaults/main.yml и meta/main.yml
└── README.md
```

## Требования

- **Сервер**: Ubuntu 24.04 LTS+ или Debian 12 (Bookworm)+
- **Управляющая машина**: Ansible 2.15+
- **DNS**: A-записи для всех доменов должны указывать на IP сервера
- **Порты**: 22, 80, 443, 8448, 3478, 5349, 7881/tcp (LiveKit), 49152-54999/udp (coturn), 55000-60000/udp (LiveKit)

### Установка Ansible коллекций

```bash
ansible-galaxy collection install community.general community.postgresql
```

## Быстрый старт

### 1. Настройте DNS

Создайте A-записи для трёх доменов:

```
matrix.example.com  → IP_СЕРВЕРА
element.example.com → IP_СЕРВЕРА
turn.example.com    → IP_СЕРВЕРА
```

### 2. Создайте рабочие конфигурации из образцов

Рабочие `group_vars/all.yml` и `inventory/hosts.yml` содержат действительные
реквизиты доступа и адрес узла, поэтому раскрытию не подлежат и исключены из
контроля версий. В репозитории лежат образцы с перечнем ключей без значений:

```bash
cp -r example/group_vars example/inventory .
```

Отредактируйте `group_vars/all.yml`:
- Укажите ваши домены
- Сгенерируйте секреты:

```bash
# Генерация случайных секретов
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Заглушки в образце подобраны так, что проверка в начале плейбука
останавливает развёртывание, пока значения не заменены.

### 3. Настройте инвентарь

Отредактируйте `inventory/hosts.yml` — укажите IP-адрес сервера.

### 4. Запустите playbook

```bash
# Проверка синтаксиса
ansible-playbook -i inventory/hosts.yml playbook.yml --syntax-check

# Dry-run
ansible-playbook -i inventory/hosts.yml playbook.yml --check

# Развертывание
ansible-playbook -i inventory/hosts.yml playbook.yml
```

## Проверка после развертывания

```bash
# Synapse API
curl https://matrix.example.com/_matrix/client/versions

# Делегация федерации
curl https://matrix.example.com/.well-known/matrix/server

# Element Web
curl -I https://element.example.com
```

### Проверка федерации

Откройте в браузере: `https://federationtester.matrix.org/#example.com`

### Регистрация первого пользователя

```bash
ssh root@IP_СЕРВЕРА
register_new_matrix_user -c /etc/matrix-synapse/homeserver.yaml http://localhost:8008
```

## Бюджет памяти узла

Пределы служб вычисляются от объёма RAM и проверяются на выполнимость: если сумма
не помещается в выделяемый объём, развёртывание **останавливается**. Обоснование —
[ADR-000003](../docs/AA/ADR/ADR-000003.md).

Выделяемый объём зависит от размещения. **Одиночное:** RAM − резерв ядра
(`memory_reserve_share`, 25 %). **Совместное с другим проектом:** объявленная доля узла —
`memory_share_when_shared`, по умолчанию 50 % (ведущему проекту узла отходит 35 %,
ядру и системным службам — 15 %). Доля превышается, если сумма неснижаемых пределов
служб её больше: понижение ниже этих границ ломает службы, и о превышении развёртывание
предупреждает.

**Предел службы = доля ВЫДЕЛЯЕМОГО объёма**, а не памяти узла, но не ниже нижней
границы. База существенна: доли служб в сумме составляют около трёх четвертей, и при
отсчёте от памяти узла они не уложились бы в долю при совместном размещении — проверка
бюджета отказывала бы при любом исправном состоянии.

**Общие службы узла в сумму не входят, когда их пределы задаёт не этот проект:**
маршрутизация — при обнаруженном соседе, обнаружение вторжений — при внешней установке.
Признак исключения совпадает с признаком, по которому пропускается сама задача, задающая
предел: расходиться им нельзя, иначе чужая память считается дважды.

**Нижние границы измерены по боевому узлу**, а не назначены: база данных потребляет там
144 МБ при прежней границе 96, обнаружение вторжений — 116 при 96, служба сообщений —
103 при 160. Границы подняты до 176, 144 и оставлены 160 соответственно.

| Служба | Доля RAM | Нижняя граница | При 1 ГБ | При 2 ГБ |
|---|---|---|---|---|
| Synapse | 22 % | 160 МБ | 225 МБ | 450 МБ |
| PostgreSQL | 16 % | 96 МБ | 163 МБ | 327 МБ |
| CrowdSec | 11 % | 96 МБ | 112 МБ | 225 МБ |
| LiveKit | 9 % | 64 МБ | 92 МБ | 184 МБ |
| coturn | 4 % | 40 МБ | 40 МБ | 81 МБ |
| nginx | 4 % | 24 МБ | 40 МБ | 81 МБ |
| Служба авторизации MatrixRTC | 3 % | 24 МБ | 30 МБ | 61 МБ |
| Firewall bouncer | 3 % | 24 МБ | 30 МБ | 61 МБ |
| **Сумма (все службы включены)** | | | **732 из 768** | **1470 из 1536** |

Отключение служб сразу освобождает их пределы: `livekit_enabled: false` — 122 МБ,
`crowdsec_enabled: false` — 142 МБ. При 1 ГБ запас невелик (36 МБ), поэтому добавление
новой службы требует пересмотра долей, а не просто ещё одного предела.

## Медиа: предельный размер и пережатие

Предельный размер файла — `synapse_max_upload_size` (8 ГБ). Одно значение управляет
тремя местами сразу: пределом Synapse, пределом тела запроса в nginx и «ведром»
приёма медиа с других серверов. Путь загрузки и отдачи потоковый: nginx не буферизует
ни тело запроса, ни ответ во временные файлы, поэтому размер файла не превращается
в требование к памяти. Устойчивость службы при пиках — [ADR-000001](../docs/AA/ADR/ADR-000001.md).

**Пережатие видео при отправке со стороны развёртывания не включается** — включать
нечего:

| Звено | Пережатие при отправке | Управление |
|---|---|---|
| Мобильный клиент (Element X) | есть, включено по умолчанию: изображения приводятся к длинной стороне 2048 точек, видео перекодируется | настройка на устройстве («Расширенные» → оптимизация качества медиа); со стороны сервера не задаётся |
| Веб-клиент (Element Web) | отсутствует как функция: в реестре настроек нет параметров сжатия, изменения размера или качества при отправке | — |
| Сервер (Synapse) | медиа не перекодирует; строит только эскизы изображений | — |

Причина не в недоработке: в зашифрованных комнатах сервер получает шифротекст и
перекодировать содержимое не может в принципе. Пережатие возможно только на клиенте
до шифрования. Известные особенности мобильного клиента отслеживаются в
[реестре разрывов](../docs/AA/Ideas.md), GAP-009: видео пережимается и при выключенной
настройке, а на нестандартном соотношении сторон пережатие способно увеличить размер файла.

## Управление пользователями

### Первичная регистрация администратора

После развертывания открытая регистрация отключена (`synapse_enable_registration: false`).
Первого пользователя (администратора) необходимо создать через CLI на сервере:

```bash
ssh root@IP_СЕРВЕРА

# Интерактивный режим — запросит имя, пароль и флаг admin
register_new_matrix_user -c /etc/matrix-synapse/homeserver.yaml http://localhost:8008
```

При запросе `Make admin [no]:` введите `yes` — это даст пользователю права
администратора Synapse (доступ к Admin API).

Неинтерактивный режим:

```bash
register_new_matrix_user \
  -c /etc/matrix-synapse/homeserver.yaml \
  -u admin \
  -p 'НАДЁЖНЫЙ_ПАРОЛЬ' \
  -a \
  http://localhost:8008
```

Флаг `-a` означает создание администратора. Без `-a` создаётся обычный пользователь.

### Регистрация обычных пользователей

**Способ 1 — через CLI на сервере** (рекомендуется при закрытой регистрации):

```bash
register_new_matrix_user \
  -c /etc/matrix-synapse/homeserver.yaml \
  -u username \
  -p 'ПАРОЛЬ' \
  --no-admin \
  http://localhost:8008
```

**Способ 2 — через Synapse Admin API** (из скрипта или удалённо):

```bash
# Получить nonce
NONCE=$(curl -s http://localhost:8008/_synapse/admin/v1/register | jq -r '.nonce')

# Вычислить HMAC (используется registration_shared_secret из homeserver.yaml)
SECRET="ваш_registration_shared_secret"
HMAC=$(printf '%s\0%s\0%s\0%s' "$NONCE" "username" "password" "notadmin" \
  | openssl dgst -sha1 -hmac "$SECRET" | awk '{print $2}')

# Зарегистрировать пользователя
curl -X POST http://localhost:8008/_synapse/admin/v1/register \
  -H "Content-Type: application/json" \
  -d "{\"nonce\": \"$NONCE\", \"username\": \"username\", \"password\": \"password\", \"admin\": false, \"mac\": \"$HMAC\"}"
```

**Способ 3 — открытая регистрация через Element Web**:

Если нужна самостоятельная регистрация пользователей через веб-интерфейс:

1. Измените в `group_vars/all.yml`:
   ```yaml
   synapse_enable_registration: true
   ```
2. Примените изменение:
   ```bash
   ansible-playbook -i inventory/hosts.yml playbook.yml --tags synapse
   ```
3. Пользователи смогут регистрироваться через Element Web по адресу `https://ВАШ_ELEMENT_ДОМЕН`.

> **Внимание**: открытая регистрация позволяет любому создать аккаунт на вашем сервере. Для приватного сервера оставьте `synapse_enable_registration: false` и создавайте пользователей через CLI.

### Управление существующими пользователями

Развёрнутое средство `synadm` избавляет от ручной работы с административным
интерфейсом: оно само хранит адрес узла и токен в `/root/.config/synadm.yaml`, поэтому
подставлять их в каждую команду не нужно.

Первый запуск требует входа — он запишет токен в конфигурацию:

```bash
synadm matrix login
```

Основные операции:

```bash
# Список пользователей
synadm user list

# Сведения о пользователе
synadm user details @user:ВАШ_ДОМЕН

# Сброс пароля
synadm user password @user:ВАШ_ДОМЕН

# Деактивация (без удаления сообщений)
synadm user deactivate @user:ВАШ_ДОМЕН
```

**Запасной путь — прямые вызовы административного интерфейса.** Применяется, когда нужной
операции у `synadm` нет. Учтите: токен администратора попадает в историю оболочки и в список
процессов, поэтому предпочтителен первый способ.

```bash
# Получить токен администратора
ACCESS_TOKEN=$(curl -s -X POST https://ВАШ_MATRIX_ДОМЕН/_matrix/client/v3/login \
  -H "Content-Type: application/json" \
  -d '{"type": "m.login.password", "user": "admin", "password": "ПАРОЛЬ"}' \
  | jq -r '.access_token')

# Список пользователей
curl -s "http://localhost:8008/_synapse/admin/v2/users?from=0&limit=100" \
  -H "Authorization: Bearer $ACCESS_TOKEN" | jq

# Деактивация пользователя
curl -X POST "http://localhost:8008/_synapse/admin/v1/deactivate/@user:ВАШ_ДОМЕН" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"erase": false}'
```

Полная документация административного интерфейса:
https://element-hq.github.io/synapse/latest/usage/administration/admin_api/

## Порты и firewall

| Порт | Протокол | Назначение |
|---|---|---|
| 22 | TCP | SSH |
| 80 | TCP | HTTP (→ HTTPS redirect, certbot) |
| 443 | TCP | HTTPS (Synapse API, Element Web) |
| 8448 | TCP | Matrix federation |
| 3478 | TCP/UDP | TURN/STUN |
| 5349 | TCP/UDP | TURN/STUN over TLS |
| 7881 | TCP | LiveKit ICE TCP fallback (если LiveKit включён) |
| 49152-54999 | UDP | TURN relay (coturn) |
| 55000-60000 | UDP | LiveKit ICE media (если LiveKit включён) |

## Теги для частичного запуска

```bash
# Только обновить Synapse конфигурацию
ansible-playbook -i inventory/hosts.yml playbook.yml --tags synapse

# Только обновить nginx
ansible-playbook -i inventory/hosts.yml playbook.yml --tags nginx

# Только обновить Element Web
ansible-playbook -i inventory/hosts.yml playbook.yml --tags element

# Только обновить LiveKit (Element Call)
ansible-playbook -i inventory/hosts.yml playbook.yml --tags livekit
```

## Развёртывание без контейнеров

Все службы ставятся системными пакетами и распаковкой выпусков: контейнерный движок
не требуется ни одной из них и развёртыванием не устанавливается.

Если движок на узле есть — от прежних решений или от соседней службы, — развёртывание
осматривает его и сообщает, когда он работает вхолостую: нет ни контейнеров, ни образов.
Такой движок занимает память узла, **не входя ни в один бюджет**: пределов ему никто
не задаёт, а потребление выглядит системным. На узле, где это обнаружено, движок
и его вспомогательная служба держали около 160 МБ при 1967 МБ памяти узла.

| Переменная | Назначение | Умолчание |
|---|---|---|
| `remove_unused_container_engine` | Снять движок, если он есть, но не используется ни одним контейнером и ни одним образом | `false` |

Умолчание — не трогать: причина установки может лежать вне этого проекта, а удаление
пакетов необратимо в рамках прогона. Прежде чем включать, стоит убедиться, что движок
не нужен другим службам узла.

## Загрузка выпусков через прокси

Element Web и LiveKit скачиваются архивами выпусков. Там, где прямое обращение
к хранилищу объектов не устанавливается, загрузка идёт через прокси-службу.

Признак блокировки именно такой: сам `github.com` отвечает, а перенаправление на
хранилище объектов выпусков — нет, и развёртывание падает на скачивании с истечением
срока ожидания.

| Переменная | Назначение | Умолчание |
|---|---|---|
| `download_proxy` | Прокси для всех внешних загрузок роли: `http://пользователь:пароль@адрес:порт` | `""` — прямая загрузка |

Прокси применяется ко **всем** внешним загрузкам сразу: частичное применение оставило бы
развёртывание падать на первой же необёрнутой.

## Переход на новые версии

Развёртывание различает два действия:

- **сведение конфигурации** — обычный прогон плейбука. Версии установленного не двигаются, службы перезапускаются только при изменении своей конфигурации;
- **переход на новые версии** — отдельное решение оператора.

Компоненты делятся по способу перехода.

**Версия задана номером** (`element_web_version`, `livekit_version`, `lk_jwt_service_version`, `synapse_version`). Переход — смена номера в `group_vars/all.yml` и прогон соответствующего тега. Установленная версия хранится на узле в файле-метке и сверяется с заданной при каждом прогоне, поэтому удалять что-либо руками не нужно, а повторный прогон с прежним номером не делает ничего:

```bash
# Element Web: метка /var/www/.element-web-version
ansible-playbook -i inventory/hosts.yml playbook.yml --tags element

# LiveKit и lk-jwt-service: метки в /usr/local/lib/livekit/
ansible-playbook -i inventory/hosts.yml playbook.yml --tags livekit
```

Смена версии двоичного файла (LiveKit, lk-jwt-service) перезапускает свою службу: работающий процесс держит открытым прежний файл и новую версию сам не подхватывает. Element Web вводится в работу переименованием готового каталога — nginx не отдаёт наполовину распакованную сборку, а сорванная загрузка рабочую версию не трогает.

Необязательная сверка целостности загружаемого: задайте `element_web_sha256`, `livekit_sha256`, `lk_jwt_service_sha256` (sha256 без префикса). Пустое значение — проверка не выполняется.

**Пакеты операционной системы** (PostgreSQL, coturn). Их обновление перезапускает службу: PostgreSQL рвёт соединения Synapse, coturn — идущие звонки. Поэтому в обычном прогоне версия не двигается, а переход выполняется в назначенное окно:

```bash
ansible-playbook -i inventory/hosts.yml playbook.yml -e service_upgrades_enabled=true
```

В окне после обновления PostgreSQL роль явно перезапускает пару в порядке «PostgreSQL → Synapse».

**Synapse** обновляется при каждом прогоне, если `synapse_version` пуста (принятый режим; заданное значение закрепляет версию). Перед сменой версии роль снимает дамп базы в `/var/backups/matrix-synapse/`: миграции схемы Synapse необратимы, и без дампа возврат на прежнюю версию пакета неосуществим. Отключается переменной `synapse_pre_upgrade_dump: false` — с принятием невозможности отката.

## Обновление сертификатов

Certbot настроен на автоматическое обновление через systemd timer. Проверка:

```bash
ssh root@IP_СЕРВЕРА "systemctl status certbot.timer"
ssh root@IP_СЕРВЕРА "certbot renew --dry-run"
```

## Технические детали реализации

### Ускорение Ansible (ansible.cfg)

Конфигурация `ansible.cfg` включает оптимизации для быстрого деплоя:

| Параметр | Значение | Эффект |
|---|---|---|
| `pipelining` | `true` | Передача модулей через stdin SSH (без scp+tmp) |
| `ControlPersist` | `300s` | SSH multiplexing — повторные подключения мгновенны |
| `gathering` | `smart` | Факты собираются только если нет в кэше |
| `fact_caching` | `jsonfile` | Кэш фактов в `.ansible_fact_cache/` (TTL 3600s) |
| `forks` | `5` | Параллелизм (ускоряет loop-задачи) |
| `profile_tasks` | включён | Показывает время выполнения каждой задачи |

**Требование**: на сервере в sudoers НЕ должно быть `requiretty` (для pipelining).

### Двухфазный подход nginx + certbot

Playbook использует двухфазный подход для решения проблемы «курица и яйцо» (nginx нужны сертификаты, certbot нужен nginx):

1. **Фаза 1**: nginx запускается с HTTP-only конфигурацией для certbot webroot validation
2. **Фаза 2**: после получения сертификатов nginx переключается на полную SSL-конфигурацию

### Валидация конфигурации nginx

Перед каждым reload и restart nginx автоматически запускается `nginx -t`. Если конфигурация невалидна, play останавливается до применения изменений — nginx продолжает работать со старой конфигурацией. Реализовано через механизм `listen` в Ansible handlers.

### coturn и сертификаты

coturn не может читать файлы Let's Encrypt напрямую (права root). Сертификаты копируются в `/etc/turnserver/` с правами пользователя `turnserver`. Renewal-hook автоматически обновляет копии при обновлении сертификатов.

### Безопасность coturn

В `turnserver.conf` заблокированы все приватные IP-диапазоны (RFC 1918, RFC 6598 и др.) через `denied-peer-ip`, чтобы предотвратить использование TURN-сервера как прокси во внутреннюю сеть.

### Ограничение потребления RAM

Пределы служб и их проверка описаны в разделе [«Бюджет памяти узла»](#бюджет-памяти-узла).
Здесь — только контроль результата на узле:

```bash
systemctl show matrix-synapse --property=MemoryHigh --property=MemoryMax
systemctl show coturn --property=MemoryMax
sudo -u postgres psql -c "SHOW shared_buffers; SHOW work_mem;"
```

### Загрузка больших файлов (до 8 ГБ)

Максимальный размер загружаемых файлов — 8 ГБ (`synapse_max_upload_size` в `group_vars/all.yml`).

Для поддержки больших аплоадов:
- nginx проксирует тело запроса потоково (`proxy_request_buffering off`) без буферизации на диск
- Таймауты увеличены до 3600 секунд (1 час) для медленных каналов
- Лимит действует и для федерации (порт 8448)

### LiveKit (Element Call)

Опциональный SFU-сервер для голосовых/видеозвонков через MatrixRTC (Element Call). Заменяет устаревший Jitsi для групповых звонков.

**Компоненты:**
- **LiveKit server** — SFU (Selective Forwarding Unit), обрабатывает WebRTC media
- **lk-jwt-service** — JWT-мост: валидирует Matrix OpenID токен через Synapse, выдаёт LiveKit JWT

**Как работает:**
1. Клиент обнаруживает LiveKit через `.well-known/matrix/client` → `org.matrix.msc4143.rtc_foci`
2. Клиент получает OpenID token от Synapse
3. Клиент отправляет OpenID token в lk-jwt-service → тот валидирует через Synapse → возвращает LiveKit JWT
4. Клиент подключается к LiveKit SFU через WebSocket → WebRTC media через UDP

**Интеграция:**
- Оба сервиса проксируются через nginx на `matrix_hostname` (новый домен не нужен):
  - `/_livekit/jwt/` → lk-jwt-service (JWT выдача)
  - `/_livekit/sfu/` → LiveKit (WebSocket signaling)
- WebRTC ICE media: UDP 55000–60000 (напрямую, без nginx)
- ICE TCP fallback: порт 7881 (для клиентов за строгим firewall)

**Включение:**

1. Сгенерируйте API key и secret:
   ```bash
   python3 -c "import secrets; print('key:', secrets.token_urlsafe(16)); print('secret:', secrets.token_urlsafe(32))"
   ```

2. В `group_vars/all.yml` установите:
   ```yaml
   livekit_enabled: true
   livekit_api_key: "сгенерированный_key"
   livekit_api_secret: "сгенерированный_secret"
   ```

3. Запустите playbook:
   ```bash
   ansible-playbook -i inventory/hosts.yml playbook.yml --tags livekit,nginx,synapse,element
   ```
   Теги `nginx`, `synapse`, `element` нужны для обновления well-known, homeserver.yaml и config.json.

**Проверка:**
```bash
# Статус сервисов
systemctl status livekit
systemctl status lk-jwt-service

# well-known должен содержать org.matrix.msc4143.rtc_foci
curl -s https://ВАШ_MATRIX_ДОМЕН/.well-known/matrix/client | jq

# Health check lk-jwt-service
curl -s http://localhost:8090/healthz

# Тестовый звонок — создайте приватный звонок в Element Web/Mobile
```

**Порты для coturn:** при включении LiveKit диапазон relay-портов coturn сужается до 49152–54999, чтобы не пересекаться с LiveKit ICE (55000–60000). Playbook автоматически валидирует отсутствие пересечений.

## Планирование ёмкости

Все ресурсные лимиты рассчитываются автоматически от двух параметров в `inventory/hosts.yml`:

| Параметр | Описание | Пример |
|---|---|---|
| `max_concurrent_users` | Пиковое число одновременных пользователей | `10`, `50`, `200` |
| `memory_reserve_share` | Доля RAM под ядро и системные службы | `0.25` = 25% |
| `memory_share_when_shared` | Доля памяти узла при совместном размещении. Превышается, если неснижаемые пределы служб того требуют | `0.50` |
| `memory_foreign_reserved_mb` | Устарело: механизм вычитания доли соседа заменён объявленными долями | `0` |
| `memory_foreign_effective_mb` | Действующий резерв под соседей. Применяется ТОЛЬКО при одиночном размещении (при совместном бюджет задаёт доля выше). Вычисляется плейбуком, в файлах переменных не задаётся | вычисляется |

### Формулы от max_concurrent_users (U)

| Параметр | Формула | Мин. | U=10 | U=50 | U=200 |
|---|---|---|---|---|---|
| **PostgreSQL** | | | | | |
| `pg_max_connections` | U×2 + 10 | 30 | 30 | 110 | 410 |
| `synapse_db_cp_min` | U/10 | 5 | 5 | 5 | 20 |
| `synapse_db_cp_max` | U/5 | 10 | 10 | 10 | 40 |
| **coturn** | | | | | |
| `coturn_total_quota` | U×4 | 100 | 100 | 200 | 800 |
| `coturn_user_quota` | U/2 + 4 | 8 | 9 | 29 | 104 |
| `coturn_bps_capacity` | max_bps × U × 0.5 | max_bps×2 | 15 MB/s | 75 MB/s | 300 MB/s |
| **Synapse** | | | | | |
| `synapse_event_cache_size` | U×1000 | 10000 | 10000 | 50000 | 200000 |
| `synapse_rc_message_burst` | U | 10 | 10 | 50 | 200 |
| `synapse_rc_login_burst` | U/3 | 3 | 3 | 16 | 66 |
| **nginx** | | | | | |
| `nginx_worker_connections` | U×20 | 256 | 256 | 1000 | 4000 |
| `nginx_per_ip_conn` | U×5 | 50 | 50 | 250 | 1000 |
| `nginx_federation_conn` | U×10 | 100 | 100 | 500 | 2000 |
| `nginx_stream_per_ip` | U×5 | 50 | 50 | 250 | 1000 |
| `nginx_zone_size` | U/50 + 1 | 2m | 2m | 2m | 5m |

### Формула предела памяти службы

Предел = `max(доля_полной_RAM, U × коэффициент, нижняя_граница)`. Доля берётся
от полного объёма RAM узла, а не от промежуточного бюджета: на выполнимость
проверяется сумма самих пределов. Значения долей и границ — в разделе
[«Бюджет памяти узла»](#бюджет-памяти-узла).

Пример для узла 1 ГБ, U=10, все службы включены:

```
Выделяемо = 1024 − 25% резерва ядра = 768 MB
Synapse:    max(1024×0.22, 10×3, 160) = 225 MB
PostgreSQL: max(1024×0.16, 10×2,  96) = 163 MB
CrowdSec:   max(1024×0.11,       96) = 112 MB
LiveKit:    max(1024×0.09, 10×2,  64) =  92 MB
coturn:     max(1024×0.04, 10×1,  40) =  40 MB
nginx:      max(1024×0.04,        24) =  40 MB
авторизация MatrixRTC + bouncer        =  60 MB
Итого:      732 MB из 768 → развёртывание продолжается
```

Превышение выделяемого объёма останавливает развёртывание, а не выдаёт
предупреждение.

### systemd MemoryMax + LimitNOFILE

Каждый сервис ограничен через systemd override:

| Сервис | Предел памяти | LimitNOFILE | TasksMax |
|---|---|---|---|
| PostgreSQL | `pg_memory_mb` | `pg_max_connections×3 + 256` (мин. 1024) | — |
| Synapse | `synapse_memory_mb` (мягкий порог — 80% от него) | `U×20 + 1024` (мин. 4096) | — |
| coturn | `coturn_memory_mb` | `coturn_total_quota×2 + 1024` (мин. 4096) | `U×8` (мин. 128) |
| nginx | `nginx_memory_mb` | `nginx_worker_connections×4` (мин. 4096) | — |
| LiveKit | `livekit_memory_mb` | `U×20 + 4096` (мин. 8192) | — |
| Служба авторизации MatrixRTC | `lk_jwt_memory_mb` | 4096 | — |
| CrowdSec | `crowdsec_memory_mb` | — | — |
| crowdsec-firewall-bouncer | `crowdsec_fw_bouncer_memory_mb` | — | — |

Проверка после деплоя:
```bash
systemctl show matrix-synapse --property=MemoryMax,LimitNOFILE
systemctl show coturn --property=MemoryMax,TasksMax,LimitNOFILE
systemctl show nginx --property=MemoryMax,LimitNOFILE
systemctl show livekit --property=MemoryMax,LimitNOFILE
systemctl show lk-jwt-service --property=MemoryMax,LimitNOFILE
systemctl show crowdsec --property=MemoryMax
systemctl show crowdsec-firewall-bouncer --property=MemoryMax
```

## Тюнинг PostgreSQL

### Память и WAL

| Параметр | Формула | Описание |
|---|---|---|
| `shared_buffers` | 50% от pg_memory_mb | Основной кэш данных |
| `effective_cache_size` | 75% от pg_memory_mb | Подсказка планировщику о размере кэша ОС |
| `work_mem` | 2% от pg_memory_mb (мин. 4 MB) | Память на сортировку/хеш-join |
| `maintenance_work_mem` | 10% от pg_memory_mb | VACUUM, CREATE INDEX |
| `wal_buffers` | ~3% от shared_buffers (мин. 1 MB) | Буфер журнала записи |
| `max_wal_size` | 2× pg_memory_mb (мин. 256 MB) | Максимальный объём WAL |

### I/O оптимизация (SSD/VPS)

```
random_page_cost = 1.1          # SSD: почти как seq scan
effective_io_concurrency = 200  # SSD: параллельные I/O операции
huge_pages = off                # VPS обычно не предоставляют hugepages
checkpoint_completion_target = 0.9  # Размазать I/O записи при checkpoint
```

### Проверка

```bash
sudo -u postgres psql -c "SHOW shared_buffers; SHOW work_mem; SHOW wal_buffers; SHOW max_wal_size; SHOW random_page_cost; SHOW effective_io_concurrency;"
```

## Тюнинг Synapse

### Кэш событий

`event_cache_size` масштабируется от U: `U × 1000` (мин. 10000). Контролирует количество событий Matrix (сообщений, state events) в оперативной памяти.

### Cache global_factor

`caches.global_factor` масштабируется от бюджета памяти: `synapse_memory_mb / 1600`, ограничен диапазоном 0.1–1.0. Значение 1.0 при ~1600 MB, 0.5 при ~800 MB, 0.1 при малых инстансах.

### Rate limiting

| Зона | per_second | burst | Масштабируется |
|---|---|---|---|
| `rc_message` | 0.2 | U (мин. 10) | Да |
| `rc_registration` | 0.17 | 3 | Нет (жёсткий лимит) |
| `rc_login` (address/account/failed) | 0.17 | U/3 (мин. 3) | Да |

## Архитектура сети: SNI-роутинг

### Порт 443 — TCP маршрутизация без терминации SSL

nginx stream модуль читает SNI (Server Name Indication) из TLS ClientHello и маршрутизирует TCP-соединение целиком:

```
Клиент → :443 → nginx stream (ssl_preread)
                  ├── matrix_hostname      → 127.0.0.1:8443 (nginx http, SSL-терминация)
                  ├── element_hostname     → 127.0.0.1:8443 (если отдельный домен)
                  └── default (всё остальное) → Squid :3128 (HTTP/HTTPS прокси)
```

### Порт 8443 — SSL-терминация

nginx http принимает от stream-роутера и терминирует TLS:
- `.well-known/matrix/server` и `/client` — делегация федерации (+ MatrixRTC focus)
- `/_matrix/*`, `/_synapse/client/*` — проксирование к Synapse :8008
- `/_livekit/jwt/*` — проксирование к lk-jwt-service :8090 (если LiveKit включён)
- `/_livekit/sfu/*` — WebSocket к LiveKit :7880 (если LiveKit включён)
- `/_synapse/admin/*` — доступ только с localhost
- `/` — Element Web (статические файлы)

### Порт 8448 — федерация

Отдельный SSL-listener для Matrix federation API. Отдельные rate limits (30 req/s per IP, burst 60).

### Squid интеграция

Домены, не совпадающие с известными SNI, маршрутизируются в Squid. Squid — внешний компонент, развёрнутый отдельно. nginx выступает как точка входа на порту 443.

### Ограничения подключений

Все connection limits масштабируются от U:
- Stream (порт 443): `U×5` (мин. 50) TCP-соединений на IP
- HTTP (порт 8443): `U×5` (мин. 50) на IP
- Federation (порт 8448): `U×10` (мин. 100) на IP
- Proxy timeout в stream: 300s

### Зоны rate limiting (nginx)

Размер зон масштабируется: `U/50 + 1` MB (2m–10m). Каждый мегабайт хранит ~16000 IP-адресов.

| Зона | Rate | Burst | Применяется к |
|---|---|---|---|
| `matrix_api` | 10 req/s | 20 | `/_matrix/*`, `/_synapse/client/*` |
| `matrix_login` | 2 req/s | 5 | `/_matrix/client/(r0|v3)/(login|register)` |
| `matrix_federation` | 30 req/s | 60 | Порт 8448 (весь трафик) |
| `squid_proxy` | 100 req/s | 200 | Проксирование в Squid (порт 80, default_server) |
| `per_ip_conn` | — | `U×5`/`U×10` | Лимит одновременных соединений |

### nginx workers

- `worker_processes auto` — по числу CPU
- `worker_connections` = `U×20` (мин. 256)
- `worker_rlimit_nofile` = `nginx_worker_connections × 4` (мин. 4096)

## Безопасность

### Firewall (UFW)

Политика: `deny incoming`, `allow outgoing`. Открыты порты:

| Порт | Протокол | Назначение |
|---|---|---|
| 22 | TCP | SSH |
| 80 | TCP | HTTP (certbot, редирект на HTTPS) |
| 443 | TCP | HTTPS (SNI-роутер) |
| 8448 | TCP | Matrix federation |
| 3478 | TCP/UDP | TURN/STUN |
| 5349 | TCP/UDP | TURN/STUN over TLS |
| 7881 | TCP | LiveKit ICE TCP (если включён) |
| 49152–54999 | UDP | TURN relay (coturn) |
| 55000–60000 | UDP | LiveKit ICE media (если включён) |

### CrowdSec IPS

CrowdSec — система IPS (Intrusion Prevention System). CrowdSec Agent парсит логи nginx и sshd, обнаруживает атаки через сценарии (YAML), LAPI принимает решения (ban IP), firewall bouncer блокирует через nftables до UFW.

**Коллекции** (установленные наборы сценариев):

| Коллекция | Описание |
|---|---|
| `crowdsecurity/linux` | SSH brute-force, system events |
| `crowdsecurity/nginx` | HTTP-атаки, сканеры, bad user agents |
| `crowdsecurity/http-cve` | Эксплуатация известных CVE |
| `crowdsecurity/whitelist-good-actors` | Whitelist CDN, поисковиков, мониторинга |

**TI-фиды**: автоматически через CAPI (Community API) — crowd-sourced blocklists от 70k+ серверов.

**Память**: пределы CrowdSec и bouncer входят в бюджет узла (доли 11% и 3% RAM).

**Проверка:**
```bash
# Статус сервисов
systemctl status crowdsec
systemctl status crowdsec-firewall-bouncer

# Зарегистрированные bouncer'ы
cscli bouncers list

# Установленные коллекции и сценарии
cscli collections list
cscli scenarios list

# Текущие решения (заблокированные IP)
cscli decisions list

# Подключение к Community TI
cscli capi status

# nftables — таблица crowdsec существует
nft list tables | grep crowdsec
```

### Совместное развёртывание с ai-assistants-proxy

Matrix поддерживает бесконфликтный co-deployment на одном сервере с проектом [ai-assistants-proxy](https://github.com/Microolap/ai-assistants-proxy) через модульную архитектуру nginx stream.

**Архитектура co-deployment (Composable Stream Configuration):**

Каждый проект управляет только своими файлами. Общая инфраструктура (listener :443, SNI map, fallback) создаётся первым задеплоенным проектом и не перезаписывается.

```
/etc/nginx/stream.d/
  00-sni-router.conf              # Shared: map + listen 443 (first deployer wins, force: no)
  10-matrix-upstreams.conf        # Matrix: upstream matrix_https [+ squid_ssl_backend]
  10-matrix-squid-ssl.conf        # Matrix: SSL-termination для Squid (условный)
  10-aiproxy-upstreams.conf       # ai-proxy: upstream aiproxy_mtproxy
  sni-map.d/
    matrix.conf                   # Matrix: hostname → upstream маппинги
    aiproxy.conf                  # ai-proxy: hostname → upstream маппинги
```

| Сценарий | Результат |
|----------|-----------|
| Только Matrix | `00-sni-router.conf` + `10-matrix-*` + `sni-map.d/matrix.conf` |
| Только ai-proxy | `00-sni-router.conf` + `10-aiproxy-*` + `sni-map.d/aiproxy.conf` |
| Оба на одном хосте | Один `00-sni-router.conf`, оба набора upstream + SNI маппингов |

**Автоматическое обнаружение co-deployment:**

Playbook автоматически определяет наличие других проектов:
- **CrowdSec:** если активен — Matrix не устанавливает его заново (`crowdsec_external: true`)
- **Shared host:** если в `sni-map.d/` есть конфиги других проектов — пропуск UFW reset и sysctl overwrite

**Ручное переопределение** в `group_vars/all.yml`:
```yaml
shared_host: true        # Пропуск UFW reset и sysctl overwrite
crowdsec_external: true   # Только collections, без установки CrowdSec
```

**Порядок развёртывания:** произвольный. Первый проект создаёт shared router, второй использует существующий.

**Проверка:**
```bash
# Проверить SNI маппинги
ls /etc/nginx/stream.d/sni-map.d/
# Ожидается: matrix.conf [aiproxy.conf]

# Проверить nginx binding
ss -tlnp | grep nginx
# Ожидается: :443 (stream) и :8443 (Matrix HTTP)

# Проверить nginx конфигурацию
nginx -t
```

### TLS/SSL

- Протоколы: TLS 1.2, TLS 1.3
- Шифры: ECDHE-ECDSA/RSA-AES128/256-GCM-SHA256/384, CHACHA20-POLY1305, DHE-RSA
- HSTS: `max-age=63072000` (2 года), includeSubDomains, preload
- OCSP stapling включён
- SSL session tickets отключены (forward secrecy)

### Security headers

```
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
```

### Admin API

`/_synapse/admin/*` доступен только с `127.0.0.1` / `::1`. Удалённый доступ запрещён nginx-правилом `deny all`.

### coturn: блокировка приватных IP

TURN relay запрещает создание сессий к приватным сетям:
- RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
- RFC 6598: `100.64.0.0/10`
- Link-local: `169.254.0.0/16`
- Loopback: `127.0.0.0/8`
- Documentation, benchmarking, multicast диапазоны

Дополнительно: `no-tcp-relay` (только UDP), `stale-nonce` (ротация nonce, предотвращение replay-атак), `relay-threads=4` (ограничение числа relay-потоков для экономии памяти).

## Системный тюнинг (sysctl)

Профиль: ядро 6.8+ (Ubuntu 24.04), смешанная нагрузка — reverse proxy (nginx), БД (PostgreSQL), WebSocket (Synapse), UDP relay (coturn). Автоматически применяется при деплое:

| Параметр | Значение | Описание |
|---|---|---|
| **Память** | | |
| `vm.swappiness` | 10 | Минимизировать использование swap |
| **TCP listen backlog** | | |
| `net.core.somaxconn` | U×4 (мин. 512) | Макс. очередь listen backlog (nginx default backlog=511) |
| `net.ipv4.tcp_max_syn_backlog` | U×4 (мин. 512) | Очередь SYN для TCP |
| **Эфемерные порты** | | |
| `net.ipv4.ip_local_port_range` | 1024–65535 | Диапазон эфемерных портов |
| **Переработка соединений** | | |
| `net.ipv4.tcp_tw_reuse` | 1 | Переиспользование TIME_WAIT сокетов |
| `net.ipv4.tcp_fin_timeout` | 15 | Быстрое освобождение FIN_WAIT2 (default 60s) |
| **TCP keepalive (WebSocket, federation)** | | |
| `net.ipv4.tcp_keepalive_time` | 600 | Начало проб через 600s (default 7200s) |
| `net.ipv4.tcp_keepalive_intvl` | 30 | Интервал между пробами (default 75s) |
| `net.ipv4.tcp_keepalive_probes` | 5 | Количество проб до разрыва |
| **Congestion control** | | |
| `net.ipv4.tcp_slow_start_after_idle` | 0 | Нет сброса cwnd на idle HTTP/2 соединениях |
| **UDP буферы (coturn TURN relay)** | | |
| `net.core.rmem_max` | 2621440 (2.5 MB) | Макс. размер приёмного буфера UDP |
| `net.core.wmem_max` | 2621440 (2.5 MB) | Макс. размер передающего буфера UDP |
| `net.core.rmem_default` | 262144 (256 KB) | Приёмный буфер UDP по умолчанию |
| `net.core.wmem_default` | 262144 (256 KB) | Передающий буфер UDP по умолчанию |
| **Обработка пакетов** | | |
| `net.core.netdev_max_backlog` | U×10 (мин. 1000) | Очередь сетевого интерфейса |
| **Защита от SYN flood** | | |
| `net.ipv4.tcp_syncookies` | 1 | Синкуки при переполнении SYN backlog |

Итого детекция мёртвых соединений: 600s + 5×30s = **750s** (вместо 7200s + 9×75s = 7875s по умолчанию).

## Логирование

| Компонент | Файл | Ротация |
|---|---|---|
| Synapse | `/var/log/matrix-synapse/homeserver.log` | Ежедневная (midnight), хранение 7 дней |
| coturn | `/var/log/turnserver/turnserver.log` | Ежедневная (logrotate), хранение 7 дней, сжатие |
| nginx | `/var/log/nginx/access.log`, `error.log` | Стандартная logrotate (из пакета) |
| PostgreSQL | `log_min_duration_statement = 1000` ms | Медленные запросы > 1 сек, checkpoints |

Уровни логирования Synapse: `WARNING` (root), `WARNING` (SQL storage).

## Фазы развертывания

Playbook выполняет 12 фаз последовательно:

| Фаза | Роль/задача | Теги |
|---|---|---|
| 1 | **common** — пакеты, UFW, sysctl | `common` |
| 2 | **postgresql** — БД, пользователь, тюнинг | `postgresql`, `database` |
| 3 | **synapse** — homeserver, systemd | `synapse` |
| 4 | **nginx** — HTTP-only конфиги (для certbot) | `nginx` |
| 5 | **certbot** — получение SSL-сертификатов | `certbot`, `ssl` |
| 6 | Переключение nginx на полные SSL-конфиги | `nginx`, `ssl` |
| 7 | **coturn** — TURN/STUN сервер | `coturn` |
| 8 | **element_web** — веб-клиент | `element` |
| 9 | **livekit** — LiveKit SFU + lk-jwt-service (если включён) | `livekit` |
| 10 | **crowdsec** — IPS с TI-фидами | `crowdsec`, `security` |
| 11 | Финальный reload nginx | `nginx` |

### Двухфазный nginx + certbot

Проблема «курица и яйцо»: nginx нужны сертификаты для SSL, certbot нужен nginx для webroot validation.

Решение: на фазе 4 nginx запускается с HTTP-only конфигурацией (порт 80, certbot webroot). После получения сертификатов (фаза 5) конфиги заменяются на полные SSL-версии (фаза 6).

## Справочник переменных

### inventory/hosts.yml (на уровне хоста)

| Переменная | Тип | Описание |
|---|---|---|
| `memory_reserve_share` | float 0.0–1.0 | Доля RAM под ядро и системные службы |
| `max_concurrent_users` | int ≥ 1 | Пиковое число одновременных пользователей |

### group_vars/all.yml

| Переменная | По умолчанию | Описание |
|---|---|---|
| **Домены** | | |
| `matrix_server_name` | — | Имя сервера для федерации (@user:domain) |
| `matrix_hostname` | — | FQDN Synapse API |
| `element_hostname` | — | FQDN Element Web |
| `turn_hostname` | — | FQDN TURN/STUN |
| **Секреты** | | |
| `postgres_synapse_password` | — | Пароль БД Synapse |
| `synapse_registration_shared_secret` | — | Секрет регистрации пользователей |
| `synapse_macaroon_secret_key` | — | Секрет подписи токенов |
| `synapse_form_secret` | — | Секрет CSRF-защиты |
| `coturn_auth_secret` | — | Секрет TURN-авторизации |
| **Версии** | | |
| `service_upgrades_enabled` | `false` | Окно обновления: разрешает переход пакетов ОС (PostgreSQL, coturn) на новый выпуск с перезапуском служб |
| **Synapse** | | |
| `synapse_enable_registration` | `false` | Открытая регистрация |
| `synapse_max_upload_size` | `8G` | Макс. размер загрузки |
| `synapse_pre_upgrade_dump` | `true` | Снимать дамп базы перед сменой версии пакета |
| `synapse_backup_dir` | `/var/backups/matrix-synapse` | Каталог дампов перед сменой версии |
| **coturn** | | |
| `coturn_min_port` | `49152` | Мин. порт TURN relay |
| `coturn_max_port` | `54999` | Макс. порт TURN relay (не пересекается с LiveKit) |
| `coturn_max_bps` | `3145728` | Макс. bandwidth на сессию (3 MB/s) |
| `coturn_call_fraction` | `0.5` | Доля пользователей в звонках |
| **Element Web** | | |
| `element_web_version` | `1.12.26` | Версия Element Web; смена номера ведёт к переустановке (метка `/var/www/.element-web-version`) |
| `element_web_sha256` | `""` | sha256 архива выпуска; пусто — сверка целостности не выполняется |
| **LiveKit** | | |
| `livekit_enabled` | `true` | Включить/отключить LiveKit (Element Call) |
| `livekit_version` | `1.13.6` | Версия LiveKit server; смена номера заменяет двоичный файл и перезапускает службу |
| `lk_jwt_service_version` | `0.6.0` | Версия службы авторизации MatrixRTC; смена номера — как у `livekit_version` |
| `livekit_sha256` | `""` | sha256 архива LiveKit; пусто — сверка не выполняется |
| `lk_jwt_service_sha256` | `""` | sha256 двоичного файла lk-jwt-service; пусто — сверка не выполняется |
| `livekit_port_range_start` | `55000` | Начало UDP диапазона ICE media |
| `livekit_port_range_end` | `60000` | Конец UDP диапазона ICE media |
| `livekit_rtc_tcp_port` | `7881` | TCP порт ICE fallback |
| `livekit_api_port` | `7880` | Локальный порт API/WebSocket (за nginx) |
| `lk_jwt_service_port` | `8090` | Локальный порт JWT сервиса (за nginx) |
| `livekit_api_key` | — | API key для связи LiveKit ↔ lk-jwt-service |
| `livekit_api_secret` | — | API secret для связи LiveKit ↔ lk-jwt-service |
| **CrowdSec** | | |
| `crowdsec_enabled` | `true` | Включить/отключить CrowdSec IPS |
| **Squid** | | |
| `squid_listen_address` | `127.0.0.1` | Адрес Squid |
| `squid_listen_port` | `3128` | Порт Squid |
| **Распределение памяти** | | |
| `memory_share_postgresql` | `0.16` | Доля бюджета для PostgreSQL |
| `memory_share_synapse` | `0.22` | Доля бюджета для Synapse |
| `memory_share_coturn` | `0.04` | Доля бюджета для coturn |
| `memory_share_livekit` | `0.09` | Доля бюджета для LiveKit SFU |
| `memory_share_nginx` | `0.04` | Доля бюджета для nginx |
| `memory_share_crowdsec` | `0.11` | Доля RAM для CrowdSec |
| `memory_share_crowdsec_bouncer` | `0.03` | Доля RAM для firewall bouncer |
| `memory_share_lk_jwt` | `0.03` | Доля RAM для службы авторизации MatrixRTC |

## Платформы

Поддерживаемые ОС: Ubuntu 24.04+, Debian 12+ (проверяется при запуске).

Архитектуры: amd64, arm64 (определяется автоматически для загрузки LiveKit, lk-jwt-service).

