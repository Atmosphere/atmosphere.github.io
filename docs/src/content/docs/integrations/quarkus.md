---
title: "Quarkus"
description: "Build-time processing for Quarkus 3.39.5+ and Quarkus 4"
---

# Quarkus Integration

A Quarkus extension that integrates Atmosphere with Quarkus 3.39.5+. Provides build-time annotation scanning via Jandex, Arc CDI integration, and build-time reflection registration for GraalVM Native Image.

Two lines ship, like the Spring Boot starters: `atmosphere-quarkus-extension` targets Quarkus 3 (built and tested against 3.39.5) and `atmosphere-quarkus4-extension` targets Quarkus 4 (built and tested against 4.0.1). Pick the one that matches your application's Quarkus; the two never go on one classpath. The Java packages, the `quarkus.atmosphere.*` configuration keys and the behaviour are the same; the [Quarkus 4 README](https://github.com/Atmosphere/atmosphere/blob/main/modules/quarkus4-extension/README.md) lists what differs.

CI builds `samples/quarkus-chat` (Quarkus 3) into a native binary and drives it over long-polling, WebSocket and SSE, then checks that `ServiceLoader` finds an `AgentRuntime` provider in the image. The AI stack (`@AiEndpoint`, `@Agent`) and the Quarkus 4 line are **not** covered by any native lane -- see [GraalVM Native Image](#graalvm-native-image) for the full scope.

## Maven Coordinates

For Quarkus 4, use `atmosphere-quarkus4-extension` in place of `atmosphere-quarkus-extension` below (its deployment artifact is `atmosphere-quarkus4-extension-deployment`).

```xml
<dependency>
    <groupId>org.atmosphere</groupId>
    <artifactId>atmosphere-quarkus-extension</artifactId>
    <version>${project.version}</version>
</dependency>
```

The deployment artifact (`atmosphere-quarkus-extension-deployment`) is resolved automatically by Quarkus.

## Quick Start

### application.properties

```properties
quarkus.atmosphere.packages=com.example.chat
```

### Chat.java

```java
@ManagedService(path = "/atmosphere/chat")
public class Chat {

    @Inject
    private BroadcasterFactory factory;

    @Inject
    private AtmosphereResource r;

    @Ready
    public void onReady() { }

    @Disconnect
    public void onDisconnect() { }

    @Message(encoders = {JacksonEncoder.class}, decoders = {JacksonDecoder.class})
    public Message onMessage(Message message) {
        return message;
    }
}
```

The extension auto-registers the Atmosphere servlet -- no `web.xml` or manual servlet registration needed. The same `@ManagedService` handler works across WAR, Spring Boot, and Quarkus -- only packaging and configuration differ.

## Configuration Properties

All properties are under the `quarkus.atmosphere.*` prefix:

| Property | Default | Description |
|----------|---------|-------------|
| `quarkus.atmosphere.packages` | (none) | Comma-separated packages to scan |
| `quarkus.atmosphere.servlet-path` | `/atmosphere/*` | Servlet URL mapping |
| `quarkus.atmosphere.session-support` | `false` | Enable HTTP session support |
| `quarkus.atmosphere.websocket-support` | (enabled) | `false` turns the WebSocket transport off: no JSR-356 endpoint in servlet mode, the upgrade is refused (`501`) in `vertx` mode, and clients fall back to SSE, streaming or long-polling (read since 4.0.72; earlier releases ignored it) |
| `quarkus.atmosphere.broadcaster-class` | (default) | Custom `Broadcaster` implementation |
| `quarkus.atmosphere.broadcaster-cache-class` | (default) | Custom `BroadcasterCache` implementation |
| `quarkus.atmosphere.load-on-startup` | `1` | Servlet load-on-startup order -- **must be > 0** |
| `quarkus.atmosphere.heartbeat-interval` | (default) | Heartbeat interval (Duration string, e.g. `30s`) |
| `quarkus.atmosphere.init-params` | (none) | Map of raw `ApplicationConfig` init params |
| `quarkus.atmosphere.container` | `servlet` | `servlet` (Undertow) or `vertx` (Vert.x route, virtual threads) — see [Container modes](#container-modes) |
| `quarkus.atmosphere.vertx.max-body-size` | `10M` | `container=vertx`: largest request body accepted; larger bodies get `413` |
| `quarkus.atmosphere.vertx.drain-timeout` | `30s` | `container=vertx`: how long a write waits for a full write queue to drain before the slow client is disconnected |

> **Note:** `load-on-startup` must be > 0. Quarkus skips servlet initialization when this value is <= 0, unlike the standard Servlet spec where >= 0 means "load on startup." See `modules/quarkus-extension/runtime/src/main/java/org/atmosphere/quarkus/runtime/AtmosphereConfig.java` for the full config schema.

### Durable runs

`quarkus.atmosphere.durable-runs.enabled=true` turns on the effect journal that resumes an agent run after a crash or a reconnect; the `quarkus.atmosphere.durable-runs.*` keys are fixed at build time except `encryption-key`, read at run time. See [Durable Agent Runs](/docs/reference/durable-runs/).

### `AgentDirectory`

On both lines, servlet or Vert.x container, `@Inject AgentDirectory` gives the application's directory of agents callable from Java in-process. Its producer waits for the framework to start, as a WebSocket endpoint does, so a bean created before Atmosphere starts should inject `Instance<AgentDirectory>` and resolve it later. On `main`, not in 4.0.80. See [In-process calls](/docs/reference/ai/#in-process-calls-agentdirectory).

### Parked runs

With durable runs on over the bundled SQLite journal (`quarkus.atmosphere.durable-runs.enabled=true`, `atmosphere-checkpoint` on the classpath), both Quarkus lines also start durable timers beside the journal and install the application's park timers, so a `HumanDesk` question that outlives its turn parks the run instead of holding a thread. `quarkus.atmosphere.ai.human.max-parked-runs` (read at run time) bounds the parked runs: 256 when unset, `0` turns parking off for new questions. See [Human Input (HumanDesk)](/docs/reference/human-input/#parked-runs).

## Container modes

`quarkus.atmosphere.container` picks how the `servlet-path` mapping is served:

| | `servlet` (default) | `vertx` |
|---|---|---|
| Request path | Undertow servlet on the Vert.x router | Vert.x route; no servlet in the request path |
| HTTP suspend (long-polling, SSE) | Servlet 3.0 async, no thread held | One parked virtual thread per suspended connection |
| WebSocket | JSR-356 endpoints | Vert.x WebSocket; whole messages delivered in order per connection |
| Backpressure | container | Writes wait for Vert.x to drain (bounded by `vertx.drain-timeout`); a WebSocket whose handler falls behind is paused |
| Security | `quarkus.http.auth.permission` + servlet principal | `quarkus.http.auth.permission` rejects before Atmosphere runs; the `SecurityIdentity` principal becomes the Atmosphere request's user principal |

```properties
quarkus.atmosphere.container=vertx
```

Both modes get the same framework configuration. The extension's tests run long-polling, SSE,
WebSocket, caller identity, disconnect cancellation, the body limit, and the MCP OAuth
resource-server gate in `vertx` mode.

Current limits of `vertx` mode:

- Only the Atmosphere endpoint moves to Vert.x. The Console info, checkpoint and admin endpoints are
  still servlets, so `quarkus-undertow` stays on the classpath.
- `session-support` is ignored (no servlet `HttpSession`); a warning is logged at startup.
- Native image is not yet verified in `vertx` mode; CI builds the default `servlet` mode.

## Running

```bash
mvn quarkus:dev                          # dev mode with live reload
mvn clean package && java -jar target/quarkus-app/quarkus-run.jar  # JVM
mvn clean package -Pnative               # native image
```

## GraalVM Native Image

```bash
cd samples/quarkus-chat && ../../mvnw clean package -Pnative
./target/atmosphere-quarkus-chat-*-runner
```

Requires GraalVM JDK 21+ or Mandrel. Use `-Dquarkus.native.container-build=true` to build without a local GraalVM installation.

Atmosphere resolves much of its own machinery by name -- broadcaster caches, interceptors, annotation processors, encoders -- so ahead-of-time compilation drops classes that nothing statically references. The extension registers those classes at build time from three sources: the Jandex index (annotated classes, plus any class named inside `@Message(encoders/decoders)` or `@Ready(encoders)`), a short list of Quarkus-specific runtime classes, and the `NativeImageMetadataProvider` SPI described below. The same SPI also names the interfaces Atmosphere looks up with `ServiceLoader`, so their providers reach the image (see [ServiceLoader providers](#serviceloader-providers)).

### What CI proves

Job `quarkus-native` in [`native-image-ci.yml`](https://github.com/Atmosphere/atmosphere/blob/main/.github/workflows/native-image-ci.yml) builds `samples/quarkus-chat` into a native binary (Mandrel, container build), starts it, and drives a single request:

```bash
curl "http://localhost:8080/atmosphere/chat?X-Atmosphere-tracking-id=0&X-Atmosphere-Framework=2.3&X-Atmosphere-Transport=long-polling&X-Cache-Date=0"
```

The job fails unless the application log then contains `connected (broadcaster:`, a line only `Chat.onReady()` writes. Passing establishes, under a real native image: `@ManagedService` discovery from the Jandex index, handler registration, `Broadcaster` construction (and therefore its by-name-loaded cache class), `@Inject` of `AtmosphereResource` and a `@Named` `Broadcaster`, and `@Ready` firing -- over **long-polling**. The job then drives `scripts/native/NativeTransportProbe.java` against the binary: two WebSocket clients cross the Vert.x handshake bridge and prove broadcaster fan-out plus the `JacksonEncoder` / `JacksonDecoder` `@Message` round-trip, and an SSE subscriber receives a message sent over a WebSocket.

Last, it calls `GET /api/admin/runtimes` and fails unless the log shows `AgentRuntime discovered:` and never `No AgentRuntime on classpath`. That check covers the `AgentRuntime` lookup on Quarkus 3; the other `ServiceLoader` interfaces go through the same build step, but no native request drives them. A sibling job asserts the long-polling path, the same probe and the room protocol on the Spring Boot 4 starter with `samples/spring-boot-chat`.

### What CI does not prove

No native lane covers anything below. None of it should be described as native-verified until one does:

- **Transport negotiation and fallback** -- the probe pins each transport explicitly; negotiation is an atmosphere.js client behaviour.
- **Rooms / `@RoomService`, presence.** `quarkus-chat` does not enable the room protocol; the room checks run only on the Spring Boot lane.
- **`@Disconnect` and `@Heartbeat`.**
- **The AI stack.** `samples/quarkus-ai-chat` has no native job and is not in the workflow's path filters; every `@AiEndpoint` statement on this page is JVM-mode evidence only. The `AgentRuntime` lookup above is the one AI path a native request drives.
- **The Quarkus 4 line.** CI builds only the Quarkus 3 sample natively.
- **Injection beyond what the sample uses.**

> **Note:** Failures in this area are quiet rather than loud. A missing broadcaster-cache hint makes `createBroadcaster` throw `ClassNotFoundException`, which `ManagedServiceProcessor` catches and logs before carrying on -- the process starts, serves static content and answers a health probe, and the annotated endpoint simply never exists. A native coverage claim therefore has to name the request that was driven and the assertion that was made; "it booted" is not one.

### What the extension registers

`AtmosphereProcessor.registerReflection` feeds the image from three inputs:

- the Jandex-discovered annotated classes;
- four Quarkus-specific runtime classes (`QuarkusAtmosphereObjectFactory`, `QuarkusAtmosphereServlet`, `QuarkusJSR356AsyncSupport`, `LazyAtmosphereConfigurator`);
- `NativeImageMetadata.collect()` -- the merged `reflectiveTypes()` and `resourcePatterns()` of every `NativeImageMetadataProvider` on the build classpath, emitted as `ReflectiveClassBuildItem`s and `NativeImageResourceBuildItem`s, with the counts and provider names logged at INFO.

Sibling build steps complete the picture: `registerPoolReflection` reads `AtmosphereReflectiveTypes.poolTypes()` behind a `commons-pool2` presence check, `registerEncoderDecoderClasses` walks the Jandex index for `@Message(encoders/decoders)` and `@Ready(encoders)` so classes named only inside an annotation survive the image, and `registerServiceProviders` registers the `ServiceLoader` providers described next.

### ServiceLoader providers

Quarkus turns off GraalVM's own `ServiceLoader` registration (`quarkus.native.auto-service-loader-registration` is `false` by default) and registers only what an extension asks for. A provider left out is found on the JVM and silently absent in the native image -- the AI registry, for instance, falls back to its built-in runtime instead of failing.

`NativeImageMetadataProvider.serviceInterfaces()` names the interfaces a module looks up with `ServiceLoader`. `registerServiceProviders` then registers, for each of them, every provider listed in `META-INF/services/<interface>` anywhere on the application's classpath, and logs the result at INFO (`Atmosphere ServiceLoader providers registered for native image: ...`). Atmosphere's modules declare their interfaces this way, so an application's own provider of an Atmosphere interface (a `CoordinationJournal`, an `AgentRuntime`) is registered without a `NativeImageMetadataProvider` of its own. Both Quarkus lines run this build step; it is native-verified on Quarkus 3 only, through the `AgentRuntime` check above.

### Contributing your own reflective types

Implement `org.atmosphere.nativeimage.NativeImageMetadataProvider` to declare a class your application loads by name -- a custom `BroadcasterCache`, for instance -- next to the code that loads it, rather than needing an entry in a central list:

```java
package com.example.chat;

import java.util.Collection;
import java.util.List;
import org.atmosphere.nativeimage.NativeImageMetadataProvider;

public final class ExampleMetadataProvider implements NativeImageMetadataProvider {

    @Override
    public String name() {
        return "example-app";
    }

    @Override
    public Collection<String> reflectiveTypes() {
        return List.of("com.example.chat.CustomBroadcasterCache");
    }

    @Override
    public Collection<String> resourcePatterns() {
        return List.of("META-INF/services/com.example.chat.Plugin");
    }
}
```

Register it in `src/main/resources/META-INF/services/org.atmosphere.nativeimage.NativeImageMetadataProvider`:

```
com.example.chat.ExampleMetadataProvider
```

`isAvailable()` (default `true`) lets a provider covering an optional dependency exclude itself when that dependency is absent; `priority()` only orders the emitted output. Collection is a **union**, so no provider can suppress another's types.

A provider that looks up its own interface with `ServiceLoader` also overrides `serviceInterfaces()` to name it. `atmosphere-runtime` ships `CoreNativeImageMetadataProvider` and `PoolNativeImageMetadataProvider`; `atmosphere-ai`, `atmosphere-checkpoint`, `atmosphere-coordinator`, `atmosphere-sandbox` and `atmosphere-verifier` each ship one of their own. The providers of `atmosphere-runtime` generate `META-INF/native-image/org.atmosphere/atmosphere-runtime/reachability-metadata.json` inside `atmosphere-runtime`, which GraalVM reads on its own -- that file is what a plain-servlet or embedded deployment relies on, with no integration module and no configuration. The Quarkus build step exists because Quarkus consumes build items rather than that file.

Quarkus does **not** consume the `META-INF/atmosphere/annotated-classes.txt` index that `atmosphere-runtime`'s annotation processor writes. That index serves runtimes which would otherwise scan the classpath at runtime -- something a native image makes impossible -- and Jandex already indexes annotations at build time here.

## `@AiEndpoint` annotation surfaces (new in 4.0.36)

The `@AiEndpoint` annotation works identically across Spring Boot and Quarkus — both frameworks use the same `AiEndpointProcessor` to read the annotation's `promptCache` and `retry` attributes. In Quarkus what happens at build time is *discovery*: `AtmosphereProcessor.scanAnnotations` reads `@AiEndpoint` out of the Jandex index, and the extension wires the Atmosphere **servlet** into the Undertow deployment. `AiEndpointProcessor` itself is an Atmosphere runtime annotation processor -- it reads `promptCache` and `retry` and registers the handler at servlet init, not during the Quarkus build. JVM mode only: no native lane covers `@AiEndpoint` ([What CI does not prove](#what-ci-does-not-prove)).

```java
@AiEndpoint(
    path = "/ai/chat",
    systemPrompt = "You are a helpful assistant",
    promptCache = CacheHint.CachePolicy.CONSERVATIVE,
    retry = @Retry(maxRetries = 3, initialDelayMs = 1000)
)
public class AiChat {

    @Prompt
    public void onPrompt(String message, StreamingSession session) {
        session.stream(message);
    }
}
```

See [Spring Boot → `@AiEndpoint` annotation surfaces](spring-boot/#aiendpoint-annotation-surfaces-new-in-4036) for the full attribute reference. The only Quarkus-specific consideration:

- **`load-on-startup`** must be > 0 for the endpoint to register at boot time (Quarkus's `UndertowDeploymentRecorder` skips on `<= 0`, unlike the Servlet spec).

**Runtime coverage:** every framework adapter declares `PER_REQUEST_RETRY` honestly — they all inherit `AbstractAgentRuntime.executeWithOuterRetry` (introduced in 4.0.43, commit `374631e7`). Each adapter stacks this on top of its own native retry layer (Spring Retry, LC4j `RetryUtils`, ADK `HttpClient`, Koog `CallRetryPolicy`, SK `OpenAIAsyncClient`). See the [per-runtime capability matrix](../../tutorial/11-ai-adapters/#per-runtime-capability-matrix).

## Samples

- [Quarkus Chat](https://github.com/Atmosphere/atmosphere/tree/main/samples/quarkus-chat) -- real-time chat with WebSocket and long-polling fallback. Also the sample the native lane builds, where only the long-polling path is driven ([GraalVM Native Image](#graalvm-native-image))
- [Quarkus AI Chat](https://github.com/Atmosphere/atmosphere/tree/main/samples/quarkus-ai-chat) -- five `@AiEndpoint` demos (basic streaming, retry, multi-modal, prompt caching, structured output) on Quarkus + Quarkus LangChain4j bridge, port `18810`. JVM mode only -- no native job builds this sample, and it is not in the native workflow's path filters

## See Also

- [Core Runtime](../reference/core/)
- [Spring Boot Integration](spring-boot/)
- [Module README](https://github.com/Atmosphere/atmosphere/tree/main/modules/quarkus-extension)
