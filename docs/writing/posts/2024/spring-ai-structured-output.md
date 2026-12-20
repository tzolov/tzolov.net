---
description: "How Spring AI output converters turn a model's text response into Java objects, lists and maps."
original_url: https://spring.io/blog/2024/05/09/spring-ai-structured-output
date:
  created: 2024-05-09
categories:
  - Structured Output
tags:
  - Spring AI
  - JSON Schema
slug: spring-ai-structured-output
---
# Spring AI - Structured Output

*__UPDATE: (04.06.2024)__  Adde snippets for using structured output with the new, fluent [ChatClient API](https://docs.spring.io/spring-ai/reference/api/chatclient.html#_chatclient_responses) .*

*__UPDATE: (17.05.2024)__  [Generic Types](#bean-output-converter-generic-types) support for BeanOutputConverter added.*

> Science works with chunks and bits and pieces of things with the continuity presumed, and Art works only with the continuities of things with the chunks and bits and pieces presumed. - Robert M. Pirsig

The ability of LLMs to produce structured outputs is important for downstream applications that rely on reliably parsing output values.
Developers want to quickly turn results from an AI model into data types, such as JSON, XML or Java Classes, that can be passed to other functions and methods in their applications.

<!-- more -->

The Spring AI `Structured Output Converters` help to convert the LLM output into a structured format.
As shown in the following diagram, this approach operates around the LLM text completion endpoint:

![structured-output-architecture](../../../assets/blog/contentful/20240923/structured-output-architecture.jpg)

Generating structured outputs from Large Language Models (LLMs) using generic completion APIs requires careful handling of inputs and outputs. The structured output converter plays a crucial role both before and after the LLM call, ensuring that the desired output structure is achieved.

Prior to the LLM call, the converter appends format instructions to the prompt, providing explicit guidance to the models on generating the desired output structure. These instructions act as a blueprint, shaping the model's response to conform to the specified format.

Subsequent to the LLM call, the converter takes the model's output text and transforms it into instances of the structured type. This conversion process involves parsing the raw text output and mapping it to the corresponding structured data representation, such as JSON, XML, or domain-specific data structures.

Note that the AI Model is not guaranteed to return the structured output as requested.
It may not understand the prompt or may not be able to generate the structured output as requested.

---
__TIP:__ If you're not keen on delving into the details of the API, feel free to skip the next paragraph and jump straight to the [Using Converters](#using-converters) section.

---

## 1. Structured Output API

The `StructuredOutputConverter` interface is defined as:

    public interface StructuredOutputConverter<T> extends Converter<String, T>, FormatProvider {
    }

Parametrised with the target structured type `T`, it combines the Spring [Converter<String, T>](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/convert/converter/Converter.html) interface and the `FormatProvider` interface:

    public interface FormatProvider {
        String getFormat();
    }

The diagram below illustrates the data flow through the structured output API components.

![structured-output-api](../../../assets/blog/contentful/20240923/structured-output-api.jpg)

The `FormatProvider` provides text instructions for the AI Model to format the generated text output so that it can be parsed into the target type `T` by the `Converter`.
An example format could like this:

```
  Your response should be in JSON format.
  The data structure for the JSON should match this Java class: java.util.HashMap
  Do not include any explanations, only provide a RFC8259 compliant JSON response following this format without deviation.
```

The format instructions are most often appended to the end of the user input using the [PromptTemplate](https://docs.spring.io/spring-ai/reference/1.0/api/prompt.html#_prompttemplate) like this:

    StructuredOutputConverter outputConverter = ...
    String userInputTemplate = """
        ... user text input ....
        {format}
        """; // user input with a "format" placeholder.
    Prompt prompt = new Prompt(
       new PromptTemplate(
          userInputTemplate,
          Map.of(..., "format", outputConverter.getFormat()) // replace the "format" placeholder with the converter's format.
       ).createMessage());

The `Converter<String, T>` is responsible for converting the model output text into instances of the target `T` type.

### Available Output Converters

Currently, Spring AI provides `AbstractConversionServiceOutputConverter`, `AbstractMessageOutputConverter`, `BeanOutputConverter`, `MapOutputConverter` and `ListOutputConverter` implementations:

![structured-output-hierarchy4](../../../assets/blog/contentful/20240923/structured-output-hierarchy4.jpg)

* `AbstractConversionServiceOutputConverter<T>` - Offers a pre-configured [GenericConversionService](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/convert/support/GenericConversionService.html) for transforming LLM output into the desired format. No default `FormatProvider` implementation is provided.
* `AbstractMessageOutputConverter<T>` - Supplies a pre-configured [MessageConverter](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jms/support/converter/MessageConverter.html) for converting LLM output into the desired format. No default `FormatProvider` implementation is provided.
* [BeanOutputConverter](#bean-output-converter) - Configured with a designated Java class (e.g., Bean) or a [ParameterizedTypeReference](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/ParameterizedTypeReference.html), this converter employs a `FormatProvider` implementation that directs the AI Model to produce a JSON response compliant with a `DRAFT_2020_12`, `JSON Schema` derived from the specified Java class. Subsequently, it utilizes an `ObjectMapper` to deserialize the JSON output into a Java object instance of the target class.
* [MapOutputConverter](#map-output-converter) Extends the functionality of `AbstractMessageOutputConverter` with a `FormatProvider` implementation that guides the AI Model to generate an RFC8259 compliant JSON response. Additionally, it incorporates a converter implementation that utilizes the provided `MessageConverter` to translate the JSON payload into a `java.util.Map<String, Object>` instance.
* [ListOutputConverter](#list-output-converter) Extends the  `AbstractConversionServiceOutputConverter` and includes a `FormatProvider` implementation tailored for comma-delimited list output. The converter implementation employs the provided `ConversionService` to transform the model text output into a `java.util.List`.

## <a name="using-converters">2. Using Converters</a>

The subsequent sections offer detailed guidance on utilizing the available converters to produce structured outputs.
The source code is available in the [spring-ai-structured-output-demo](https://github.com/tzolov/spring-ai-structured-output-demo) repository.

### <a name="bean-output-converter">Bean Output Converter</a>

Following example shows how to use `BeanOutputConverter` to generate the filmography for an actor.

The target record representing actor's filmography:

    record ActorsFilms(String actor, List<String> movies) {
    }

Here is how to leverage the BeanOutputConverter using the new, fluent ChatClient API:

    ActorsFilms actorsFilms = ChatClient.create(chatModel).prompt()
        .user(u -> u.text("Generate the filmography of 5 movies for {actor}.")
                .param("actor", "Tom Hanks"))
        .call()
        .entity(ActorsFilms.class);

or using the low-level, ChatModel API directly:

    String userInputTemplate = """
       Generate the filmography of 5 movies for {actor}.
       {format}
       """;
    BeanOutputConverter<ActorsFilms> beanOutputConverter = new BeanOutputConverter<>(ActorsFilms.class);
    String format = beanOutputConverter.getFormat();
    String actor = "Tom Hanks";
    Prompt prompt = new Prompt(
       new PromptTemplate(userInputTemplate, Map.of("actor", actor, "format", format)).createMessage());
    Generation generation = chatClient.call(prompt).getResult();
    ActorsFilms actorsFilms = beanOutputConverter.convert(generation.getOutput().getContent());

##### <a name="bean-output-converter-generic-types">Support Generic Bean Types</a>

Use the `ParameterizedTypeReference` constructor to specify a more complex target class structure. For example, to represent a list of actors and their filmographies:

    List<ActorsFilms> actorsFilms = ChatClient.create(chatModel).prompt()
        .user("Generate the filmography of 5 movies for Tom Hanks and Bill Murray.")
        .call()
        .entity(new ParameterizedTypeReference<List<ActorsFilms>>() {
        });

or using the low-level, ChatModel API directly:

    BeanOutputConverter<List<ActorsFilms>> outputConverter = new BeanOutputConverter<>(
    new ParameterizedTypeReference<List<ActorsFilms>>() { });
    String format = outputConverter.getFormat();
    String template = """
    Generate the filmography of 5 movies for Tom Hanks and Bill Murray.
    {format}
    """;
    Prompt prompt = new Prompt(new PromptTemplate(template, Map.of("format", format)).createMessage());
    Generation generation = chatClient.call(prompt).getResult();
    List<ActorsFilms> actorsFilms = outputConverter.convert(generation.getOutput().getContent());

### <a name="map-output-converter">Map Output Converter</a>

Following sniped shows how to use `MapOutputConverter` to generate a list of numbers.

    Map<String, Object> result = ChatClient.create(chatModel).prompt()
        .user(u -> u.text("Provide me a List of {subject}")
                        .param("subject", "an array of numbers from 1 to 9 under they key name 'numbers'"))
        .call()
        .entity(new ParameterizedTypeReference<Map<String, Object>>() {
        });

or using the low-level, ChatModel API directly:

    MapOutputConverter mapOutputConverter = new MapOutputConverter();
    String format = mapOutputConverter.getFormat();
    String userInputTemplate = """
       Provide me a List of {subject}
       {format}
       """;
    PromptTemplate promptTemplate = new PromptTemplate(userInputTemplate,
       Map.of("subject", "an array of numbers from 1 to 9 under they key name 'numbers'", "format", format));
    Prompt prompt = new Prompt(promptTemplate.createMessage());
    Generation generation = chatClient.call(prompt).getResult();
    Map<String, Object> result = mapOutputConverter.convert(generation.getOutput().getContent());

### <a name="list-output-converter">List Output Converter</a>

Following snippet shows how to use `ListOutputConverter` to generate a list of ice cream flavours.

    List<String> flavors = ChatClient.create(chatModel).prompt()
                .user(u -> u.text("List five {subject}")
                .param("subject", "ice cream flavors"))
                .call()
                .entity(new ListOutputConverter(new DefaultConversionService()));

or using the low-level, ChatModel API directly:

    ListOutputConverter listOutputConverter = new ListOutputConverter(new DefaultConversionService());
    String format = listOutputConverter.getFormat();
    String userInputTemplate = """
       List five {subject}
       {format}
       """;
    PromptTemplate promptTemplate = new PromptTemplate(userInputTemplate,
         Map.of("subject", "ice cream flavors", "format", format));
    Prompt prompt = new Prompt(promptTemplate.createMessage());
    Generation generation = this.chatClient.call(prompt).getResult();
    List<String> list = listOutputConverter.convert(generation.getOutput().getContent());

## 3. References

* For further information please consult the Spring AI [Structured Output Converter](https://docs.spring.io/spring-ai/reference/1.0/api/structured-output-converter.html) documentation.
* For code examples check the [spring-ai-structured-output-demo](https://github.com/tzolov/spring-ai-structured-output-demo) GitHub repository.
* [AI Models](https://docs.spring.io/spring-ai/reference/1.0/api/structured-output-converter.html#_supported_ai_models) supported by the Structured Output API.
* [Models](https://docs.spring.io/spring-ai/reference/1.0/api/structured-output-converter.html#_build_in_json_mode) with build-in JSON mode support.

## 4. Conclusions

The ability of LLMs to produce structured outputs enables the developers for seamless integration with downstream applications. The `Structured Output Converters` facilitate this process, ensuring reliable parsing of model outputs into structured formats like JSON or Java Classes.

This post provides practical usage examples of converters like `BeanOutputConverter`, `MapOutputConverter`, and `ListOutputConverter`, showcasing the generation structured outputs for diverse data types.

In summary, Spring AI's Structured Output Converters offer a robust solution for developers seeking to harness the power of LLMs while ensuring compatibility and reliability in their applications through structured output formats.

---

Originally published on [Spring.io](https://spring.io/blog/2024/05/09/spring-ai-structured-output) on May 09, 2024.
