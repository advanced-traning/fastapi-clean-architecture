
```
fastapi-clean-architecture/
│
├── app/                                 # корень приложения
│   ├── __init__.py
│   ├── main.py                          # точка входа: инициализация FastAPI, DI, middleware
│   │
│   ├── domain/                          # ← ЯДРО (core / domain / business)
│   │   ├── __init__.py
│   │   │
│   │   ├── entities/                    # ← бизнес-сущности (чистые объекты)
│   │   │   ├── __init__.py
│   │   │   └── user.py                  # Содержит данные + минимальную логику, которая гарантирует инварианты (например, email должен быть валидным). Не знает про ORM, JSON, HTTP.
│   │   │
│   │   └── ports/                       # ← ПОРТЫ (interfaces / contracts/ gateways / outbound contracts)
│   │       ├── __init__.py
│   │       ├── user_repository.py       # Protocol / ABC: save(), get_by_id() интерфейс (обычно Protocol или ABC), описывающий, что может делать репозиторий: save(), get_by_id() и т.п. Определяет контракт для внешнего мира, но сам ничего не реализует.
│   │       ├── event_publisher.py       # Protocol: publish(event) абстракции для внешних систем, которые могут вызываться из сценариев
│   │       └── external_service.py      # Protocol: call_payment_api(...) абстракции для внешних систем, которые могут вызываться из сценариев
│   │
│   ├── application/                     # ← USE CASES (use_cases / app_services) сценарии
│   │   ├── __init__.py
│   │   ├── user_service.py              # register_user(), update_email() — бизнес-логика
│   │   └── dtos/                        # DTO для входа/выхода use case'ов
│   │       ├── __init__.py
│   │       └── user_dto.py               # чистые структуры данных для входа/выхода юз-кейсов. Часто это Pydantic-модели. Это граница между use-case и адаптерами.
│   │
│   ├── infrastructure/                  # ← АДАПТЕРЫ (adapters / external / drivers) реализация внешних деталей
│   │   ├── __init__.py
│   │   │
│   │   ├── database/                    # ← ORM, сессии, модели БД
│   │   │   ├── __init__.py
│   │   │   ├── session.py               # async engine + sessionmaker
│   │   │   │
│   │   │   ├── postgres/                # ← реализация под PostgreSQL
│   │   │   │   ├── models/              # SQLAlchemy-модели (UserORM)
│   │   │   │   │   └── user.py
│   │   │   │   └── repositories/
│   │   │   │       └── user_repository.py  # реализует domain.ports.UserRepository
│   │   │   │
│   │   │   └── mysql/                   # ← реализация под MySQL (альтернатива)
│   │   │       ├── models/user.py
│   │   │       └── repositories/user_repository.py
│   │   │
│   │   └── transport/                              # ← ЕДИНЫЙ КОРНЕВОЙ УЗЕЛ ДЛЯ ВСЕХ ТРАНСПОРТОВ
│   │       │                                       # (alternatives: messaging/, comms/, channels/, external_io/)
│   │       │
│   │       ├── inbound/                            # ← ВХОДЯЩИЕ АДАПТЕРЫ (driving adapters)
│   │       │   │
│   │       │   ├── http/                           # (rest/, web/, api/, fastapi/)
│   │       │   │   ├── api/
│   │       │   │   │   └── v1/
│   │       │   │   │       └── users.py
│   │       │   │   └── dependencies.py
│   │       │   │
│   │       │   ├── grpc/                           # (if gRPC server needed)
│   │       │   │   └── user_service.py
│   │       │   │
│   │       │   └── websocket/                      # (ws/, realtime/)
│   │       │       └── chat_handler.py
│   │       │
│   │       └── outbound/                           # ← ИСХОДЯЩИЕ АДАПТЕРЫ (driven adapters)
│   │           │
│   │           ├── http/                           # (external_http/, clients/, http_clients/)
│   │           │   └── payment_gateway.py          # реализует domain.ports.PaymentGateway
│   │           │
│   │           ├── grpc/                           # (external_grpc/, grpc_clients/)
│   │           │   └── fraud_check_client.py
│   │           │
│   │           ├── messaging/                      # (event_brokers/, queues/, async_transports/)
│   │           │   │
│   │           │   ├── kafka/                      # (kafka_adapter/, event_stream/)
│   │           │   │   ├── producer.py
│   │           │   │   └── event_publisher.py      # реализует domain.ports.EventPublisher
│   │           │   │
│   │           │   ├── rabbitmq/                   # (rmq/, amqp/)
│   │           │   │   └── event_publisher.py
│   │           │   │
│   │           │   └── sqs/                        # (aws_sqs/, cloud_queues/)
│   │           │       └── event_publisher.py
│   │           │
│   │           └── email/                          # (notifications/, smtp/, messaging_sync/)
│   │               ├── smtp/                       # (mail/, email_smtp/)
│   │               │   └── notification_service.py # реализует domain.ports.NotificationService
│   │               └── sendgrid/                   # (email_api/, transactional_email/)
│   │                   └── notification_service.py
│   │
│   └── config/                          # ← настройки (settings / env)
│       ├── __init__.py
│       └── settings.py                  # DATABASE_URL, MESSAGE_BROKER=KAFKA|RMQ и т.д.
│
├── alembic/                             # миграции (если Alembic)
├── tests/                               # зеркальная структура: unit, integration
├── requirements.txt                     # или pyproject.toml + uv.lock
├── Dockerfile
└── README.md

```