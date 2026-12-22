# ДЗ 5. Поиск аудитории клуба через MCP

**Уровень — 8 баллов.** Проверка на Mac с Python 3.14 и Docker Desktop.

## 4. Проверка связи на localhost

На этом этапе у сервера зарегистрирован только `ping`. Для проверки восстановили стартовый вариант. В папке [starter](starter/) уже есть поиск.

Чтобы не повторять адрес и заголовки в каждой команде curl, их удобно сохранить в переменные терминала.

```bash
url='http://127.0.0.1:8000/mcp'
content='Content-Type: application/json'
accept='Accept: application/json, text/event-stream'
version='MCP-Protocol-Version: 2025-11-25'
```

Для HTTP 200 в отчёте оставлены строка статуса, дата и JSON с отступами.

### 1. Согласование версии

```bash
curl -siS "$url" -H "$content" -H "$accept" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5-curl","version":"1.0"}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 22 Dec 2026 19:52:25 GMT
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {"listChanged": false},
      "resources": {"listChanged": false, "subscribe": false},
      "tools": {"listChanged": false}
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {"name": "Клубное расписание", "version": "0.1.0"}
  }
}
```

Сервер подтвердил версию `2025-11-25`. Дальше она передаётся в заголовке `MCP-Protocol-Version`.

### 2. Уведомление о готовности

```bash
curl -siS "$url" -H "$content" -H "$accept" -H "$version" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
date: Tue, 22 Dec 2026 19:52:25 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Уведомление отправлено без `id`. Статус 202 означает, что сервер его принял. По `content-length: 0` видно, что тело ответа пустое.

### 3. Список инструментов

```bash
curl -siS "$url" -H "$content" -H "$accept" -H "$version" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```http
HTTP/1.1 200 OK
date: Tue, 22 Dec 2026 19:52:25 GMT
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {"title": "Result", "type": "string"}
          },
          "required": ["result"],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

У `ping` в `inputSchema` объект `properties` пуст и нет поля `required`. Поэтому для вызова достаточно передать `"arguments": {}`. Обязательное поле `result` относится к выходным данным.

### 4. Вызов ping

```bash
curl -siS "$url" -H "$content" -H "$accept" -H "$version" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 22 Dec 2026 19:52:25 GMT
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {"text": "pong", "type": "text"}
    ],
    "isError": false,
    "structuredContent": {"result": "pong"}
  }
}
```

## 6. Поиск по идентификатору

В [tools.py](starter/tools.py) функция `lookup_club_room` перебирает записи из [schedule.json](starter/schedule.json). При первом точном совпадении `club_id` она возвращает `room`. Строка «Клуб не найден» возвращается после цикла, когда проверены все записи.

### Тесты из каталога starter

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### Проверка регистрации

Тесты вызывают функции напрямую. Они пройдут, даже если забыть строку `mcp.tool()(lookup_club_room)` в [server.py](starter/server.py). После перезапуска сервера и повторной инициализации `tools/list` вернул оба инструмента.

```http
HTTP/1.1 200 OK
date: Tue, 22 Dec 2026 19:52:26 GMT
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {"title": "Result", "type": "string"}
          },
          "required": ["result"],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {"title": "Club Id", "type": "string"}
          },
          "required": ["club_id"],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {"title": "Result", "type": "string"}
          },
          "required": ["result"],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

У нового инструмента в `required` указан `club_id`, а в `properties` задан его тип `string`.

### Поиск с разным регистром

```bash
curl -siS "$url" -H "$content" -H "$accept" -H "$version" \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 22 Dec 2026 19:52:26 GMT
```

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {"text": "Б-204", "type": "text"}
    ],
    "isError": false,
    "structuredContent": {"result": "Б-204"}
  }
}
```

```bash
curl -siS "$url" -H "$content" -H "$accept" -H "$version" \
  -d '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 22 Dec 2026 19:52:26 GMT
```

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "content": [
      {"text": "Клуб не найден", "type": "text"}
    ],
    "isError": false,
    "structuredContent": {"result": "Клуб не найден"}
  }
}
```

Поиск учитывает регистр. В расписании есть только `orbit`, поэтому для `ORBIT` функция вернула «Клуб не найден». Это штатный результат поиска, и в обоих ответах `isError` равен `false`.

## 8. Запуск в Docker на Mac

Сборка и запуск выполнены из каталога `starter`. Вывод ниже взят из одного сеанса Docker Desktop, который прошёл до повторной локальной проверки.

### Сборка образа

```bash
docker build -t hw5-club-mcp:latest .
```

```text
#8 [4/5] RUN python -m pip install --no-cache-dir -r requirements.txt
#8 CACHED
#9 [5/5] COPY server.py tools.py schedule.json ./
#9 CACHED
#10 naming to docker.io/library/hw5-club-mcp:latest done
#10 DONE 0.2s
```

В [Dockerfile](starter/Dockerfile) установка пакетов идёт до копирования исходников. Если изменить только `tools.py`, Docker возьмёт зависимости из кэша. При повторной сборке отметка `CACHED` есть у обоих шагов.

### Запуск и проверка порта

```bash
docker run --rm -d --name hw5-club-mcp -p 127.0.0.1:8000:8000 hw5-club-mcp:latest
```

```text
04cf52c33e28b85a28e61132f75752c8ab811dba31b00be0c1a882a2517f290d
```

```bash
docker ps --filter id=04cf52c33e28b85a28e61132f75752c8ab811dba31b00be0c1a882a2517f290d
```

```text
CONTAINER ID   IMAGE                 COMMAND                  CREATED         STATUS        PORTS                      NAMES
04cf52c33e28   hw5-club-mcp:latest   "python server.py --…"   2 seconds ago   Up 1 second   127.0.0.1:8000->8000/tcp   hw5-club-mcp
```

Внутри контейнера Uvicorn слушает `0.0.0.0:8000`, чтобы принимать соединения через сетевой интерфейс контейнера. На Mac порт опубликован только на `127.0.0.1`. Запись `127.0.0.1:8000->8000/tcp` в выводе `docker ps` показывает, куда Docker направляет запросы с Mac.

### Запросы к контейнеру

После остановки локального процесса и запуска контейнера клиент заново выполнил инициализацию. Список инструментов и вызов для `orbit` получены по тому же адресу.

```bash
curl --silent --show-error --include --max-time 10 \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc": "2.0", "method": "tools/list", "id": 2}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Tue, 22 Dec 2026 19:42:02 GMT
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {"title": "Result", "type": "string"}
          },
          "required": ["result"],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {"title": "Club Id", "type": "string"}
          },
          "required": ["club_id"],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {"title": "Result", "type": "string"}
          },
          "required": ["result"],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

```bash
curl --silent --show-error --include --max-time 10 \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc": "2.0", "method": "tools/call", "id": 4, "params": {"name": "lookup_club_room", "arguments": {"club_id": "orbit"}}}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Tue, 22 Dec 2026 19:42:02 GMT
```

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {"text": "Б-204", "type": "text"}
    ],
    "isError": false,
    "structuredContent": {"result": "Б-204"}
  }
}
```

В контейнере доступны оба инструмента. Для `orbit` сервер вернул ту же аудиторию Б-204, что и при локальном запуске.

---

Код, команды curl и текст отчёта подготовлены с помощью Codex. Для проверки использованы тесты курса и запросы к работающему серверу.
