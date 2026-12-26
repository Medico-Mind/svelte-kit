---
'@medicomind/svelte-adapter-hono': major
---

Support Hono 5. The adapter now requires `hono@^5` and `@hono/node-server@^2.1.4` (the first version that accepts Hono 5) as peer dependencies; Hono 4 is no longer supported.

- Adapter options, `runtimeConfig`, environment variables and the emitted `app`/`handler` exports are unchanged.
- If you embed the generated app in your own Hono server, upgrade that server to Hono 5 as well — see the [Hono migration guide](https://github.com/honojs/hono/blob/main/docs/MIGRATION.md).
