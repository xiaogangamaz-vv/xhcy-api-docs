# Product brief

## Description

XHCY AI（星火产业 / xhcyai）is a commercial model API. Callers use one production base URL, `https://ai.xhcyai.org/v1`, and select a public model ID. The docs site is a separate portal from the commercial app. The planned host is `docs.xhcyai.org`. The site slogan used for SEO is 一站式企业接口聚合模型站.

## Primary audience

Two readers share one site. People who do not write code paste the base URL, an API key, and a model ID into a third-party client. Developers point their own code at the official base URL and need copyable samples, streaming notes, error handling, and async task flows for image and video.

## Jobs to be done

- Find the base URL, create an API key in the console, and pick a public model ID from the model plaza.
- Send a first chat completion with curl, Python, or Node.
- Follow image and video tasks from create, to poll, to result, to failure.
- Open the generated API reference for an operation without using an interactive try-it playground.

## Motivation

Readers should not have to guess the host, mix this portal up with the commercial site, or look for prices inside the docs. Pricing and the model catalog stay on `https://ai.xhcyai.org`.

## Assumptions

- Voice uses 你, short sentences, and second person. Change this if the brand standard is 您.
- Chat, Messages, and generateContent sketches follow those public protocol shapes because the quickstart tells developers to swap the base URL. They are scaffold contracts in `openapi/openapi.json`, not a claim that every field is final.
- Image and video are async (create, then poll). Status names in the spec are scaffold values.
- Audio speech and transcription are synchronous in the scaffold. Long-audio async behavior is intentionally TODO.
- API keys are Bearer tokens created in the console at `https://ai.xhcyai.org`. No support email or social accounts were provided, so the footer only links to that host.
- Logos and the favicon are placeholders drawn for this scaffold. Replace the files, keep the paths.
- One OpenAPI file feeds both languages. English guide pages are short mirrors, not a second spec.
