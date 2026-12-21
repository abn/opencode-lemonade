---
type: Reference
title: Lemonade server API contract
description: The /v1/models response shape the plugin depends on.
status: active
---

# Lemonade server API contract

The plugin reads the model catalog from `GET {host}/v1/models`, the canonical
path. The server also serves the same catalog under the `/api/v1` prefix as a
compatibility alias.

## Query parameters

| Parameter  | Type    | Meaning                                                                              |
| :--------- | :------ | :----------------------------------------------------------------------------------- |
| `show_all` | boolean | Return the full catalog including models without local weights. Defaults to `false`. |

The plugin sends `show_all=true` only when `downloaded_only` is `false`.
Otherwise it relies on the server default of downloaded-only models.

## Response

The response is OpenAI-compatible: `{ "object": "list", "data": [ ... ] }`.
Fields the plugin consumes:

| Field                     | Type       | Used for                                                                                                  |
| :------------------------ | :--------- | :-------------------------------------------------------------------------------------------------------- |
| `id`                      | `string`   | Model id; the key under `provider.<id>.models`.                                                           |
| `name`                    | `string`   | Display name fallback. Not currently sent by the server.                                                  |
| `labels`                  | `string[]` | Capability and modality labels (`vision`, `vlm`, `tool-calling`, `reasoning`, `embedding`, `tts`, `stt`). |
| `recipe`                  | `string`   | `"cloud"` for cloud-routed models.                                                                        |
| `downloaded`              | `boolean`  | Whether local weights are on disk.                                                                        |
| `cloud_provider`          | `string`   | Cloud provider id on cloud entries.                                                                       |
| `context_length`          | `number`   | Resolved context window.                                                                                  |
| `max_output_tokens`       | `number`   | Maximum output tokens, provided by Lemonade since lemonade-sdk/lemonade PR 3568.                          |
| `recipe_options.ctx_size` | `number`   | Saved per-model context size; `-1` means automatic.                                                       |

## Resolution chains

- Context: positive `recipe_options.ctx_size`, then `context_length` (used
  when `ctx_size` is `-1` or unset), then `32768`, clamped by
  `max_context_limit` when set.
- Output: `max_output_tokens`, then `default_output_limit` (`8192`).
- Name: `name`, then `id`.

## Model entry mapping

Each catalog entry becomes a v2 `Model.Info` entry on the provider:

| v2 model field                 | Source                                          |
| :----------------------------- | :---------------------------------------------- |
| `name`                         | name resolution chain                           |
| `limit.context`                | context resolution chain                        |
| `limit.output`                 | output resolution chain                         |
| `capabilities.input`           | `["text", "image"]` for vision, else `["text"]` |
| `capabilities.output`          | `["text"]`                                      |
| `capabilities.tools`           | `tool-calling` label                            |
| `compatibility.reasoningField` | `"reasoning_content"` for the `reasoning` label |

The `modelID` field and any other v2 model field can be set through `models` /
`overrides`; see the [options reference](options.md).

## Tracking

The upstream reference is `lemonade/docs/api/lemonade.md` in the Lemonade
repository. The list endpoint and `max_output_tokens` are documented here until
they land upstream.
