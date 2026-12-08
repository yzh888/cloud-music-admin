# Cloud Music — Admin Backend

Admin backend for a music streaming app: songs, playlists, categories, videos, comments and likes, with role-based menus for administrators. Built with Spring Boot, MyBatis-Plus, MySQL and Redis.

## Features

- **Content management**: songs, song types, playlists and their tracks, playlist categories, videos
- **User activity**: song and video comments, song likes, user playlists
- **Admin accounts and RBAC**: admins, roles and role-based menus (`SysAdmin`, `SysRole`, `SysMenu`, `RoleAdmin`, `RoleMenu`)
- **Login security**: image captcha (Kaptcha), JWT tokens checked by interceptors, login filter
- **Excel import / export** of song and playlist data with Apache POI and a custom `@ExcelVoAttribute` annotation
- **File upload** endpoint
- **Request logging** with an AOP aspect, global exception handling and a unified response wrapper
- **Redis** for caching; MyBatis-Plus pagination and code generator

## Tech Stack

| Layer | Technologies |
|---|---|
| Framework | Spring Boot 2.2, Spring Web, Spring AOP |
| Data | MyBatis-Plus, MySQL, HikariCP, Redis |
| Security | JWT (java-jwt), Kaptcha captcha |
| Other | Apache POI (Excel), FreeMarker (code generator), Lombok, Hutool, Fastjson |

## Project Structure

```
src/main/java/com/soft1851/cloud/music/admin/
├── controller/    songs, playlists, types, videos, comments, likes, admins, roles, menus, captcha, files
├── domain/        entity, dto, vo
├── mapper/        MyBatis-Plus mappers
├── config/        captcha, CORS, MyBatis-Plus, Redis, web config, code generator
├── interceptor/   login and token interceptors
├── aspect/        WebLogAspect (request logging)
├── handler/       global exception and response handlers
└── annotation/    @ExcelVoAttribute for Excel export
```

## Running Locally

1. Create a MySQL database and start Redis. Connection settings are read from environment variables
   (defaults in `src/main/resources/application.yml` point to localhost):

   | Variable | Default |
|---|---|
   | `DB_URL` | `jdbc:mysql://localhost:3306/db_yzh?...` |
   | `DB_USERNAME` | `root` |
| `DB_PASSWORD` | empty |
   | `REDIS_HOST` | `localhost` |
| `REDIS_PASSWORD` | empty |

2. Start the app:

```bash
./mvnw spring-boot:run
```

The API listens on `http://localhost:8080`.
