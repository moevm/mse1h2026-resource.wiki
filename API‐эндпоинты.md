Базовый префикс API: `/api/v1`

### Health

- `GET /health` — проверка состояния backend.

### Agents (`/api/v1/agents`)

- `POST /register` — регистрация агента.
- `GET /` — список зарегистрированных агентов.

### Applications (`/api/v1/apps`)

- `POST /register` — регистрация приложения.
- `GET /` — список приложений.
- `GET /{app_id}` — детали приложения и связанные агенты.

### Ingest (`/api/v1/ingest`)

- `POST /topology` — приём пакета топологии (nodes/edges).

### Graph (`/api/v1/graph`)

- `GET /full` — полный граф (с лимитом).
- `POST /subgraph` — подграф от узла по глубине.
- `POST /path` — кратчайший путь между узлами.
- `POST /impact` — impact/blast-radius анализ.
- `GET /stats` — агрегированная статистика графа.
- `GET /analytics` — аналитика (PageRank, communities и т.д.).
- `GET /layout` — граф с предрасчитанными координатами.

### Export (`/api/v1/export`)

- `POST /download` — экспорт графа в выбранный формат.
- `GET /formats` — список доступных форматов экспорта.

### Traversal (`/api/v1/traversal`)

- `GET /presets` — список предустановленных traversal-правил.
- `POST /execute` — выполнение traversal-правила.

### Receiver (`/api/v1/receiver`)

- `POST /raw` — приём raw telemetry данных.
- `GET /raw` — список сохранённых raw чанков.
- `GET /raw/{chunk_id}` — получить конкретный raw chunk.
- `DELETE /raw/{chunk_id}` — удалить raw chunk.

### Mapper (`/api/v1/mapper`)

- `POST /` — создать mapping-конфигурацию.
- `GET /` — список mapping-конфигураций.
- `POST /recreate-edges` — пересоздать рёбра по auto-edge rules.
- `GET /active/{source_type}` — получить активный mapping для source type.
- `GET /{mapping_id}` — получить mapping по id.
- `PUT /{mapping_id}` — обновить mapping.
- `DELETE /{mapping_id}` — удалить mapping.
- `POST /{mapping_id}/activate` — активировать mapping.
- `POST /{mapping_id}/deactivate` — деактивировать mapping.
- `POST /{mapping_id}/deactivate-and-clear` — деактивировать mapping и очистить графовые данные source type.
- `POST /{mapping_id}/replay` — переиграть mapping на исторических данных.
- `POST /preview` — preview mapping без записи в граф.
- `POST /apply` — применить mapping и записать в граф.
- `POST /preview-raw` — preview mapping для произвольного raw JSON (`mapping_id` передаётся query-параметром).

### Edge Presets (`/api/v1/edge-presets`)

- `GET` — список edge presets.
- `GET /{preset_id}` — получить edge preset по id.
- `POST` — создать edge preset.
- `PUT /{preset_id}` — обновить edge preset.
- `DELETE /{preset_id}` — удалить edge preset.

### Mocker (`/api/v1/mocker`)

- `POST /run-full` — запуск `python -m mocker.run --full --url http://localhost:8000`.
- `POST /create-mappings` — запуск `python -m mocker.create_mappings --url http://localhost:8000`.