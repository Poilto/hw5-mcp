# Аудитории клубов

Сервер читает [расписание](starter/schedule.json) при запуске. Инструмент `ping` возвращает `pong`, а `lookup_club_room` ищет аудиторию по точному идентификатору клуба.

[Отчёт с примерами запросов](report.md) · [Условие задания](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/main/2026/amcs/year_1/hw_5)

## Локальный запуск и тесты

Выполнить из корня проекта в macOS или Linux с Python 3.14.

```bash
cd starter
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python server.py
```

В другом терминале можно проверить готовность командой `curl http://127.0.0.1:8000/healthz`. Для проверки MCP выполнить команды curl из разделов 4 и 6 отчёта в одном сеансе, начиная с объявления переменных. Итоговый сервер сразу показывает оба инструмента.

## Запуск в Docker

Остановить локальный сервер сочетанием Ctrl+C, чтобы освободить порт 8000. В каталоге `starter` при работающем Docker выполнить команды ниже.

```bash
docker build -t hw5-club-mcp:latest .
docker run --rm -d --name hw5-club-mcp -p 127.0.0.1:8000:8000 hw5-club-mcp:latest
docker ps --filter name=hw5-club-mcp
```

Адрес MCP в обоих случаях — `http://127.0.0.1:8000/mcp`. После проверки остановить контейнер командой `docker stop hw5-club-mcp`.
