# Отчет по ДЗ 5

Я нарешал на **<8>**

## 4. Готовый инструмент на localhost

- `initialize`: curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"terminal-client","version":"1.0"}}}'
  Сервер ответил 200 OK и согласовал версию 2025-11-25.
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
- `notifications/initialized`: curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
  Ответ 202 Accepted с пустым телом.
HTTP/1.1 202 Accepted
content-length: 0
- `tools/list`: curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
Ответ 200 OK.
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {"properties": {}, "type": "object", "title": "pingArguments"},
        "name": "ping",
        "outputSchema": {
          "properties": {"result": {"title": "Result", "type": "string"}},
          "required": ["result"],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
У ping поле properties внутри inputSchema пустое, поэтому при вызове я передал пустой объект arguments: {}

- `tools/call`: curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
Ответ 200 OK. Инструмент вернул pong без ошибокк.
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [{"text": "pong", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "pong"}
  }
}
## 6. Поиск аудитории на localhost
.venv/bin/python -m unittest discover -s tests -v

test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

Ran 4 tests in 0.000s

OK

После регистрации функции tools/list вернул 200 OK и показал два инструмента — ping и lookup_club_room. В inputSchema инструмента lookup_club_room указан обязательный строковый аргумент club_id.

Вызов для orbit

curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'

{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [{"text": "Б-204", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "Б-204"}
  }
}
Вызов для ORBIT
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'

{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "content": [{"text": "Клуб не найден", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "Клуб не найден"}
  }
}

Оба запроса вернули 200 OK. Разные ответы для orbit и ORBIT подтверждают, что поиск учитывает регистр. isError false в обоих ответах показывает, что неизвестный идентификатор обработан штатно.

## 8. Контейнер на ВМ
Запустил сервер в Docker Desktop на своём Mac. Из папки starter выполнил:

docker build -t mcp-hw5 .
docker run -d --name mcp-hw5 -p 127.0.0.1:8000:8000 mcp-hw5
docker ps

В выводе docker ps контейнер mcp-hw5 имел ID 26cca81f3a5b, статус Up и привязку порта 127.0.0.1:8000->8000/tcp.

В том же сеансе отправил запросы на http://127.0.0.1:8000/mcp.
tools/list вернул HTTP 200 OK и показал ping и lookup_club_room. У lookup_club_room один обязательный строковый аргумент club_id.

tools/call с именем lookup_club_room и аргументами {"club_id":"orbit"} вернул HTTP 200 OK:

{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [{"text": "Б-204", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "Б-204"}
  }
}

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
