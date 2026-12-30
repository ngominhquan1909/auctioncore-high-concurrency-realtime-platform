# auctioncore
A high-concurrency real-time auction platform built with Java, Spring Boot, PostgreSQL, Redis, and WebSocket.

Spring Boot 3.4 · Java 21 · PostgreSQL 16 · Redis 7 · RabbitMQ 3.13

src/
├── main/
│   ├── java/com/auction/
│   │   ├── AuctionApplication.java          ← Entry point
│   │   ├── config/
│   │   │   ├── SecurityConfig.java          ← JWT filter chain, CORS
│   │   │   ├── RabbitMQConfig.java          ← Exchanges, queues, DLX
│   │   │   ├── RedisConfig.java             ← RedisTemplate, CacheManager
│   │   │   └── WebSocketConfig.java         ← STOMP skeleton
│   │   └── security/
│   │       ├── JwtTokenProvider.java        ← Token generation + validation
│   │       └── JwtAuthFilter.java           ← Per-request Bearer token filter
│   └── resources/
│       ├── application.yml                  ← Base config (all profiles)
│       ├── application-dev.yml              ← Dev overrides (verbose logging)
│       ├── application-prod.yml             ← Prod overrides (no SQL logging)
│       └── db/migration/
│           ├── V001__create_users_and_auth.sql
│           ├── V002__create_items_and_auctions.sql
│           ├── V003__create_bids_and_orders.sql
│           └── V004__create_outbox_and_reservations.sql
└── test/
    └── java/com/auction/
        ├── BaseIntegrationTest.java         ← Testcontainers base (Postgres + Redis + Rabbit)
        ├── InfrastructureHealthTest.java    
        └── JwtSecretMissingTest.java       