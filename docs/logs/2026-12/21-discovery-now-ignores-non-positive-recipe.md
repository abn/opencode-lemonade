---
type: Log Entry
title: "Discovery now ignores non-positive recipe_options.ctx_size values (such as -1 for automatic sizing) and falls back to context_length."
description: "Discovery now ignores non-positive recipe_options.ctx_size values (such as -1 for automatic sizing) and falls back to context_length."
tags: [log, update]
kind: Update
status: stable
---

Discovery now ignores non-positive `recipe_options.ctx_size` values (such as `-1` for automatic sizing) and falls back to `context_length`.
