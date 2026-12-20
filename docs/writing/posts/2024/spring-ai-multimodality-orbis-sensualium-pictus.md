---
description: "How the Spring AI Message API combines text with images and other media for multimodal language models."
original_url: https://spring.io/blog/2024/04/19/spring-ai-multimodality-orbis-sensualium-pictus
date:
  created: 2024-04-19
categories:
  - AI Infrastructure
tags:
  - Spring AI
  - Multimodality
slug: spring-ai-multimodality-orbis-sensualium-pictus
---
# Spring AI - Multimodality - Orbis Sensualium Pictus

*__UPDATE__ 20.07.2024 : Update Message API hierarchy diagram and update the model names supporting multimodality*

*__UPDATE__ 02.06.2024 : Add an additional code snippet showing how to use the new ChatClient API.*

Humans process knowledge, simultaneously across multiple modes of data inputs. The way we learn, our experiences are all multimodal. We don't have just vision, just audio and just text.

<!-- more -->

These foundational principles of learning were articulated by the father of modern education John Amos Comenius, in his work, "Orbis Sensualium Pictus", dating back to 1658.<br>

![orbis-sensualium-pictus2](../../../assets/blog/contentful/20240923/orbis-sensualium-pictus2.jpg)

> "All things that are naturally connected ought to be taught in combination"

Contrary to those principles, in the past, our approach to Machine Learning was often focused on specialised models tailored to process a single modality. For instance, we developed audio models for tasks like text-to-speech or speech-to-text, and computer vision models for tasks such as object detection and classification.

However, a new wave of multimodal large language models starts to emerge. Examples include OpenAI's GPT-4o, Google's Vertex AI Gemini Pro 1.5, Anthropic's Claude3, and open source offerings LLaVA and BakLLaVA are able to accept multiple inputs, including text images, audio and video and generate text responses by integrating these inputs.

The multimodal large language model (LLM) features __enable the models to process and generate text in conjunction with other modalities such as images, audio, or video.__

## Spring AI - Multimodality

Multimodality refers to a model’s ability to simultaneously understand and process information from various sources, including text, images, audio, and other data formats.

The Spring AI Message API provides all necessary abstractions to support multimodal LLMs.

![spring-ai-message-api](../../../assets/blog/spring-ai/spring-ai-message-api.jpg)

The UserMessage’s __content__ field is used as primarily text inputs, while the, optional, __media__ field allows adding one or more additional content of different modalities such as images, audio and video. The MimeType specifies the modality type.
Depending on the used LLMs the Media's data field can be either encoded raw media content or an URI to the content.

*__Note:__  The media field is currently applicable only for user input messages, e.g. `UserMessage`.*

### Example

Lets for example take the following picture (*multimodal.test.png*) as an input and ask the LLM to explain what it sees in the picture.

![multimodal.test](../../../assets/blog/contentful/20240923/multimodal.test.png)

For most multimodal LLMs, the Spring AI code would look something like this:

    byte[] imageData = new ClassPathResource("/multimodal.test.png").getContentAsByteArray();

    var userMessage = new UserMessage(
        "Explain what do you see in this picture?", // text content
        List.of(new Media(MimeTypeUtils.IMAGE_PNG, imageData))); // image content

    ChatResponse response = chatModel.call(new Prompt(List.of(userMessage)));

or with the new fluent [ChatClient API](https://docs.spring.io/spring-ai/reference/api/chatclient.html):

    String response = ChatClient.create(chatModel).prompt()
        .user(u -> u.text("Explain what do you see on this picture?")
                .media(MimeTypeUtils.IMAGE_PNG, new  ClassPathResource("/multimodal.test.png")))
        .call()
        .content();

and produce a response like:

> This is an image of a fruit bowl with a simple design. The bowl is made of metal with curved wire edges that create an open structure, allowing the fruit to be visible from all angles. Inside the bowl, there are two yellow bananas resting on top of what appears to be a red apple. The bananas are slightly overripe, as indicated by the brown spots on their peels. The bowl has a metal ring at the top, likely to serve as a handle for carrying. The bowl is placed on a flat surface with a neutral-colored background that provides a clear view of the fruit inside.

Latest (1.0.0-SANPSHOT and 1.0.0-M1) versions of Spring AI provides multimodal support for the following Chat Clients:

* [Open AI - (GPT-4o)](https://docs.spring.io/spring-ai/reference/1.0/api/chat/openai-chat.html#_multimodal)
* [Ollama - (LLaVa and Baklava models)](https://docs.spring.io/spring-ai/reference/1.0/api/chat/ollama-chat.html#_multimodal)
* [Vertex AI Gemini - (gemini-pro-1.5 model)](https://docs.spring.io/spring-ai/reference/1.0/api/chat/vertexai-gemini-chat.html#_multimodal)
* [Anthropic Claude 3](https://docs.spring.io/spring-ai/reference/1.0/api/chat/anthropic-chat.html#_multimodal)
* [AWS Bedrock Anthropic Claude 3](https://github.com/spring-projects/spring-ai/blob/v1.0.0-M2/spring-ai-docs/src/main/antora/modules/ROOT/pages/api/chat/bedrock/bedrock-anthropic3.adoc)

### Next steps

Next, the Spring AI will rework the Document API to add multimodality support similar to the Message API.

Currently the AWS Bedrock [Titan EmbeddingClient](https://docs.spring.io/spring-ai/reference/1.0/api/embeddings/bedrock-titan-embedding.html) supports image embeddings.
It would be required to integrate additional multimodal Embedding services to allow encoding, storing and searching of multimodal content in the Vector Stores.

## Conclusion

Traditionally, machine learning focused on specialised models for singular modalities. However, with innovations like OpenAI's GPT-4 Vision and Google's Vertex AI Gemini, a new era has dawned.

As we embrace this era of multimodal AI, the vision of interconnected learning envisioned by Comenius becomes a reality.

Spring AI's Message API facilitates the integration of multimodal LLMs, enabling developers to create innovative solutions. By leveraging these models, applications can comprehend and respond to data in various forms, unlocking new possibilities for AI-driven experiences.

---

Originally published on [Spring.io](https://spring.io/blog/2024/04/19/spring-ai-multimodality-orbis-sensualium-pictus) on April 19, 2024.
