# ReserveNow — reservation platform backend

Spring Boot backend for a resource-based booking system: resources, appointment types, schedules, bookings, online payments and automatic notifications. It is the second generation of a booking product I built and evolved on my own.

## Product lineage

| Version | Repositories | Notes |
|---|---|---|
| v1 | [`turnero-backend`](https://github.com/mkokol-cc/turnero-backend), [`turnero-frontend`](https://github.com/mkokol-cc/turnero-frontend), [`turnero-user-backend`](https://github.com/mkokol-cc/turnero-user-backend), [`turnero-user-frontend`](https://github.com/mkokol-cc/turnero-user-frontend) | Admin and end-user apps. Angular 9 + Spring Boot, MercadoPago checkout. |
| **v2** | **`ReserveNow`** (this repo) + `FrontReserveNow` (private) | Adds WhatsApp/email notifications, scheduled jobs, WebSocket support and per-resource payment accounts. |
| v3 | [`DW-Reservas`](https://github.com/mkokol-cc/DW-Reservas) | Front-end rewrite on Angular 17. |

## Features present in the code

- Booking domain: `Reserva`, `Reservante`, `Recurso`, `TipoTurno`, `AsignacionRecursoTipoTurno`, `Estado`, with REST controllers for each.
- Authentication with Spring Security and JWT.
- **MercadoPago** (`com.mercadopago:sdk-java`): preference creation and payment lookup; each resource owner can use their own access token (`Usuario.tokenMP`).
- **WhatsApp Cloud API** (Graph API v17.0 through `java.net.http`) and **email** (`spring-boot-starter-mail`) notifications on booking events.
- **Scheduled jobs** (`@Scheduled`, four tasks) in `ProcedimientosAutomaticosService`, enabled with `@EnableScheduling`.
- WebSocket configuration for pushing updates.

These are read from the source; I have not run the integrations end to end, and no production use is claimed.

## Stack

Java 17, Spring Boot 2.6.6, Spring Web, Spring Data JPA, Spring Security, JJWT, PostgreSQL, Spring Mail, Thymeleaf, Lombok. Maven wrapper included.

## Code layout

```
com.sistema
├── controladores, modelo, repositorios, servicios   # original domain layer
├── nuevo, servicios_v2                              # newer service/controller layer
├── anterior                                         # legacy classes kept during the rewrite
├── notificaciones                                   # WhatsApp + email
├── automatico                                       # scheduled jobs
├── websocket, configuraciones                       # real-time and security config
└── modelo.pagosMP                                   # MercadoPago integration
```

## Run locally

Requirements: JDK 17, PostgreSQL.

```bash
createdb "reserveNowV-23.12.8"        # name from application.properties
./mvnw spring-boot:run                # http://localhost:8080
```

Datasource, SMTP and payment/WhatsApp credentials must be supplied through your own configuration; none should be committed.

## Known limitations

- The Maven artifact is still named `sistema-examenes-backend` (inherited from the project template it started from).
- Old and new service layers coexist (`anterior` / `nuevo` / `servicios_v2`); the rewrite is incomplete.
- Integration credentials are hardcoded in source in this version and must be moved to environment variables (see the security notes shipped with this review).
- Tests: 8 test files, mostly scaffolding. No CI.
- `spring.main.allow-circular-references=true` and `ddl-auto=update` are enabled.
