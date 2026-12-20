---
description: "How to run GGUF models from Hugging Face locally with Ollama and Spring AI, including automatic model pulling."
original_url: https://spring.io/blog/2024/10/22/leverage-the-power-of-45k-free-hugging-face-models-with-spring-ai-and-ollama
date:
  created: 2024-10-22
categories:
  - AI Infrastructure
tags:
  - Spring AI
  - Ollama
slug: leverage-the-power-of-45k-free-hugging-face-models-with-spring-ai-and-ollama
---
# Leverage the Power of 45k, free, Hugging Face Models with Spring AI and Ollama

> This blog post is co-authored by our great contributor [Thomas Vitale](https://www.linkedin.com/in/vitalethomas/).

__Ollama__ now supports all [GGUF](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md) models from __Hugging Face__, allowing access to over 45,000 community-created models through [Spring AI's Ollama](https://docs.spring.io/spring-ai/reference/api/chat/ollama-chat.html) integration, runnable locally.

<!-- more -->

![spring-ai-ollama-huggingface-gguf2](../../../assets/blog/contentful/20240923/spring-ai-ollama-huggingface-gguf2.svg)

We'll explore using this new feature with Spring AI. The Spring AI Ollama integration can automatically pull unavailable models for both chat completion and embedding models. This is useful when switching models or deploying to new environments.

## Setting Up Spring AI with Ollama

Install Ollama on your system: https://ollama.com/download.

__Tip__: Spring AI also supports [running Ollama via Testcontainers](https://docs.spring.io/spring-ai/reference/api/testcontainers.html) or integrating with an external Ollama service via [Kubernetes Service Bindings](https://docs.spring.io/spring-ai/reference/1.0/api/cloud-bindings.html).

Follow the [dependency management](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management) guide to add the Spring AI BOM and the Spring AI Ollama boot starter to your project's Maven `pom.xml` file or Gradle `build.gradle` files.

Maven:

```xml
<dependency>
   <groupId>org.springframework.ai</groupId>
   <artifactId>spring-ai-ollama-spring-boot-starter</artifactId>
</dependency>
```

Gradle:

```groovy
implementation 'org.springframework.ai:spring-ai-ollama-spring-boot-starter'
```

Add the following properties to your `application.properties` file:

```properties
spring.ai.ollama.chat.options.model=hf.co/bartowski/gemma-2-2b-it-GGUF
spring.ai.ollama.init.pull-model-strategy=always
```

- __spring.ai.ollama.chat.options.model__: Specifies the Hugging Face GGUF model to use using the format: `hf.co/{username}/{repository}`
- __spring.ai.ollama.init.pull-model-strategy=always__: Enables automatic model pulling at startup time. For production, you should pre-download the models to avoid delays: `ollama pull hf.co/bartowski/gemma-2-2b-it-GGUF`.

__Note__: [Auto-pulling](https://docs.spring.io/spring-ai/reference/api/chat/ollama-chat.html#auto-pulling-models) is available in Spring AI 1.0.0-SNAPSHOT and the upcoming M4 release. For M3, pre-download models (`ollama pull hf.co/{username}/{repository}`).

You can disable the embedding auto-configuration if not required: `spring.ai.ollama.embedding.enabled=false`.
Otherwise, Spring AI will pull the `mxbai-embed-large` embedding model if not available locally.

## Usage Example

Using the configured Hugging Face model with Spring AI is straightforward and not different from using any other Spring AI model provider.
Here's a simple example:

```java
@Bean
public CommandLineRunner run(ChatClient.Builder builder) {
  var chatClient = builder.build();
  return args -> {
    var response = chatClient
        .prompt("Tell me a joke")
        .call()
        .content();
    logger.info("Answer: " + response);
  };
}
```

## References

- [Spring AI Ollama Chat](https://docs.spring.io/spring-ai/reference/api/chat/ollama-chat.html)
- [Spring AI Ollama Embedding](https://docs.spring.io/spring-ai/reference/api/embeddings/ollama-embeddings.html)
- [Companion sample project](https://github.com/tzolov/spring-ai-ollama-huggingface-demo)

## Conclusion

The integration of Ollama's support for Hugging Face GGUF models with Spring AI opens up a world of possibilities for developers.

We encourage you to explore the vast collection of models on Hugging Face and experiment with different models in your Spring AI projects. Whether you're building advanced natural language understanding systems, creative writing tools, or complex analytical applications, Spring AI and Ollama provide the flexibility to easily leverage these powerful models.

Remember to stay updated with the latest developments in Spring AI and Ollama, as this field is rapidly evolving. Happy coding!

---

Originally published on [Spring.io](https://spring.io/blog/2024/10/22/leverage-the-power-of-45k-free-hugging-face-models-with-spring-ai-and-ollama) on October 22, 2024.
