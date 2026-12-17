---
title: "Durable Sessions"
description: "Session persistence across restarts"
---

# Durable Sessions

Sessions survive server restarts. On reconnection, the client sends its session token and the server restores room memberships, broadcaster subscriptions, and metadata.

## Maven Coordinates

```xml
<dependency>
    <groupId>org.atmosphere</groupId>
    <artifactId>atmosphere-durable-sessions</artifactId>
    <version>${project.version}</version>
</dependency>
```

Maven 3.5+ no longer resolves `<version>LATEST</version>` for regular dependencies; pin an explicit version. A `<properties>` placeholder keeps cross-module upgrades to a single line.

## Quick Start

```properties
atmosphere.durable-sessions.enabled=true
```

The `DurableSessionInterceptor` handles the full lifecycle:

1. Client connects without a token -- a new session is created and the token is returned in the `X-Atmosphere-Session-Token` response header (and, to a WebSocket client that asks, in band -- see [Token delivery](#token-delivery))
2. Client reconnects with the token -- broadcaster/room memberships are restored, the resource ID is updated
3. On disconnect -- current state is saved, unless the client left on purpose (see [Leaving ends the session](#leaving-ends-the-session))
4. Expired sessions are cleaned up on a background thread (default: 24 hour TTL, `atmosphere.durable-sessions.session-ttl` on Spring Boot)

## Token delivery

The server sends the session token as the `X-Atmosphere-Session-Token` response header. A WebSocket client cannot read the upgrade response's headers, so one that sends `X-Atmosphere-Session-Token-Inband=true` (header or query parameter; atmosphere.js does on every WebSocket connect) also gets one `X-Atmosphere-Session-Token=<token>` frame once its connection is suspended. A client that does not ask never gets it. The client re-sends the token as `X-Atmosphere-Session-Token` (header or query parameter) when it reconnects; the restored session re-joins its rooms and broadcasters once the new connection is suspended.

A session whose token the server no longer knows (expired, or another store) is replaced by a new one: the response carries the new token, which the client keeps in place of the one it sent. The state of the connections still open when the framework stops is saved before they are closed.

The token is a **bearer credential** for the session's rooms and broadcasters. atmosphere.js keeps it in the tab's `sessionStorage`, so a reload rejoins the session, and forgets it when the application closes the subscription (`Subscription.close()`) or calls `clearSessionToken(url)` (a sign-out); a reconnect, a reload and `Subscription.abandon()` keep it. See [atmosphere.js — Durable Session Tokens](/docs/clients/javascript/#durable-session-tokens).

## Leaving ends the session

A client that leaves on purpose also ends the session on the server: a WebSocket closed with `1000`, or an HTTP transport's close message without the going-away reason (what `Subscription.close()` sends), removes the stored session, so its token no longer rejoins anything. A page that is reloaded or left (`1001`, a going-away close message), a lost connection and a server stop keep the session for its TTL.

In-band delivery and these close semantics shipped in 4.0.78.

## SessionStore Implementations

Three `SessionStore` implementations ship with Atmosphere:

| Implementation | Module | Use Case |
|---------------|--------|----------|
| `InMemorySessionStore` | `atmosphere-durable-sessions` | Development and testing |
| `SqliteSessionStore` | `atmosphere-durable-sessions-sqlite` | Single-node production |
| `RedisSessionStore` | `atmosphere-durable-sessions-redis` | Clustered production |

### InMemory

Sessions are stored in a `ConcurrentHashMap`. Lost on restart -- suitable for development only.

### SQLite

```xml
<dependency>
    <groupId>org.atmosphere</groupId>
    <artifactId>atmosphere-durable-sessions-sqlite</artifactId>
    <version>${project.version}</version>
</dependency>
```

Sessions are persisted to a local SQLite database. Suitable for single-node deployments.

### Redis

```xml
<dependency>
    <groupId>org.atmosphere</groupId>
    <artifactId>atmosphere-durable-sessions-redis</artifactId>
    <version>${project.version}</version>
</dependency>
```

Sessions are stored in Redis. Suitable for clustered deployments where any node can restore a session.

## DurableSession Record

```java
public record DurableSession(
    String token,                    // unique session token
    String resourceId,               // AtmosphereResource UUID
    Set<String> rooms,               // room memberships
    Set<String> broadcasters,        // broadcaster subscriptions
    Map<String, String> metadata,    // custom key-value pairs
    Instant createdAt,               // session creation time
    Instant lastSeen                 // last activity time
) { }
```

## Custom SessionStore

Implement the `SessionStore` SPI for custom storage:

```java
public interface SessionStore {
    void save(DurableSession session);
    Optional<DurableSession> restore(String token);
    void remove(String token);
    void touch(String token);
    List<DurableSession> removeExpired(Duration ttl);
    default void close() { }
}
```

## Samples

- [Spring Boot Durable Sessions](https://github.com/Atmosphere/atmosphere/tree/main/samples/spring-boot-durable-sessions) -- session persistence example

## See Also

- [Core Runtime](core.md)
- [Redis Clustering](/docs/infrastructure/redis/)
