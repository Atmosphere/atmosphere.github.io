---
title: "Spring AI"
description: "AgentRuntime backed by Spring AI ChatClient"
---

# Spring AI Adapter

`AgentRuntime` implementation backed by Spring AI `ChatClient`. When this JAR is on the classpath, `@AiEndpoint` automatically uses Spring AI for streaming.

## Maven Coordinates

```xml
<dependency>
    <groupId>org.atmosphere</groupId>
    <artifactId>atmosphere-spring-ai</artifactId>
    <version>${project.version}</version>
</dependency>
```

The adapter is built and tested against Spring AI 2.1.0 on `main` (4.0.81-SNAPSHOT); 4.0.80 used Spring AI 2.0.0.

## How It Works

Drop the dependency alongside `atmosphere-ai` and the framework auto-detects it via `ServiceLoader`:

```java
@AiEndpoint(path = "/ai/chat", systemPrompt = "You are a helpful assistant")
public class MyChat {

    @Prompt
    public void onPrompt(String message, StreamingSession session) {
        session.stream(message);  // uses Spring AI ChatClient automatically
    }
}
```

No code changes needed -- the `SpringAiAgentRuntime` implementation has priority 100, which takes precedence over the built-in client (priority 0).

## Direct Usage

For full control, use `SpringAiStreamingAdapter` directly:

```java
var session = StreamingSessions.start(resource);
springAiAdapter.stream(chatClient, prompt, session);
```

With advisors:

```java
springAiAdapter.stream(chatClient, prompt, session, myAdvisor);
```

With a customizer:

```java
springAiAdapter.stream(chatClient, prompt, session, spec -> {
    spec.system("Custom system prompt");
});
```

## Spring Boot Auto-Configuration

`AtmosphereSpringAiAutoConfiguration` provides:

- `SpringAiStreamingAdapter` bean
- `SpringAiAgentRuntime` bridge bean (connects Spring-managed `ChatClient` to the SPI)

The `ChatClient` bean must be configured separately via Spring AI's own starter.

## Decision Models

Spring AI 2.1 adds `org.springframework.ai.decision`: typed yes/no, choice and score questions answered with probabilities. When the application context holds one Spring AI `DecisionModel` bean (or several, one of them `@Primary`), `AtmosphereSpringAiAutoConfiguration` wraps it in `SpringAiDecisionModel` and registers it with Atmosphere's [`DecisionModelResolver`](/docs/reference/decision-models/#discovery--decisionmodelresolver) for that application, once every bean exists. The governance tiers' `LLM_CLASSIFIER` and intent routing then ask it instead of the `RuntimeDecisionModel` fallback.

- **Priority 200**, above the TypeSafe adapter's 100: a model the application defined as a bean outranks one its classpath brought.
- **Ownership.** The registration ends when the context closes; the bean stays the context's, and nothing in Atmosphere closes it. With several decision model beans and none `@Primary`, nothing is registered and an INFO line says so.
- **Bounds.** `decide` returns within the request's timeout: the call runs on a virtual thread interrupted at the deadline (`TIMEOUT`), at most 8 calls are in flight (`CAPACITY` when no slot frees before the deadline), and a call that throws is `ERROR`. `isAvailable()` is `true` for a registered bean — Spring AI has no probe that does not make a billed call — so a backend that is down shows up as `ERROR` answers.

The mapping:

| Atmosphere `Question` | Spring AI question | Answer |
|---|---|---|
| `Noul` (`whenTrue`/`whenFalse`) | `YesNoQuestion` (`whenYes`/`whenNo`) | `p(yes)` → `probabilityTrue`, value `p >= 0.5`, confidence `\|2p - 1\|` |
| `Choice` (key → description) | `ChoiceQuestion` (same keys and descriptions) | the provider's probabilities and confidence, unchanged |
| `Score` (level texts, lowest first) | `ScoreQuestion`, level `i` labelled `"i"` | the per-level probability list → level → probability |

Every confidence is tagged `PROVIDER_DISTRIBUTION`. A provider that returns no distribution leaves the probability map empty, and no confidence leaves it unknown: neither is inferred. A `RefusalAnswer` fails its question (`ERROR`, with the provider's reason).

:::caution[On as soon as a decision model bean exists]
Spring AI 2.1's OpenAI model starter creates a decision model bean unless `spring.ai.model.decision` names another provider (`OpenAiDecisionAutoConfiguration` matches when the property is missing). An application that adds such a starter next to `atmosphere-spring-ai` therefore moves its safety questions from the LLM-chat fallback to that provider's decisions API, and a provider without one (an OpenAI-compatible local server, say) then fails those questions as `ERROR`. To keep the fallback, define no Spring AI decision model bean; with the starters, set `spring.ai.model.decision=none`, a value no starter matches.
:::

The consumers that resolve a model on every check (the scope and moderation `LLM_CLASSIFIER` tiers built without an explicit model, and intent routing) ask the registered model from the next check on. The `LLM_CLASSIFIER` injection tier builds its classifier once: it asks the registered model only when it is built after the registration.

Not in a release yet: the adapter is on `main` (4.0.81-SNAPSHOT), which compiles and tests against Spring AI 2.1.0.

## Samples

- [Spring Boot AI Chat](https://github.com/Atmosphere/atmosphere/tree/main/samples/spring-boot-ai-chat) -- drop `atmosphere-spring-ai` on the classpath and the same `@AiEndpoint` code switches to Spring AI

## Native structured output

When an `@AiEndpoint` declares `responseAs = SomeRecord.class`, this runtime enforces the schema at the **provider** level on the OpenAI-backed path via `OpenAiChatOptions.outputSchema(…)` (Spring AI 2.0 and later, which map it to a strict `json_schema` response format) — the model cannot emit non-conforming JSON. Non-OpenAI chat models ignore the OpenAI-specific option and fall through to the prompt-injection path. This is the `NATIVE_STRUCTURED_OUTPUT` capability; activation is governed by `NativeStructuredOutputMode` (AUTO default), which falls back gracefully if the provider rejects the schema.

## See Also

- [AI Reference](../../reference/ai/) -- `AgentRuntime` SPI, `@AiEndpoint`, filters, routing
- [Decision Models](/docs/reference/decision-models/) -- the `DecisionModel` SPI and its consumers
- [LangChain4j Adapter](langchain4j/)
- [Google ADK Adapter](adk/)
- [Embabel Adapter](embabel/)
