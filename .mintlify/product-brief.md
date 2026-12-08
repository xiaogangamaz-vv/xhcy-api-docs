# Product brief

## Description

XHCY AI（星火产业 / xhcyai）is a commercial model API. Callers use one production base URL, `https://ai.xhcyai.org/v1`, and select a public model ID. The docs site is a separate portal from the commercial app. The host is `https://docs.xhcyai.org`. The site slogan used for SEO is 一站式企业接口聚合模型站. The English line on the commercial homepage is "One gateway to every kind of intelligence."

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
- Customer protocol shapes come from the commercial repo's `web/default/src/helpers/protocols.js` and the public routes in `router/relay.go`. `docs/API.md` in that repo is an admin document and is not the customer contract.
- Image generation is synchronous unless the body sets `async` to true. Poll `GET /v1/images/tasks/{task_id}`.
- Video is async at `POST /v1/video/generations` (singular `video`). Gemini is `POST /v1beta/models/{model}:generateContent` on the site origin.
- Catalog speech models `speech-2.8-hd` and `speech-2.8-turbo` use `/v1/t2a_v2`, not `/v1/audio/speech`. Recognition ID `Speech-to-Text` uses `/v1/speech_to_text`.
- API keys are created in the console at `https://ai.xhcyai.org`. Send `Authorization: Bearer` or `x-api-key`. No support email or social accounts were provided, so the footer only links to that host.
- Logos and the favicon are still the scaffold marks. Replace the files, keep the paths.
- One OpenAPI file feeds both languages. English guides match the Chinese pages section for section.
- Do not document prices, vendor or channel names, or the commercial site path `/docs`.
- Fields the public protocol page does not name stay as TODO comments. Do not invent them.
