# $497 AI UGC Agent — Done-For-You

Master workspace for Kayo Services' **$497 AI UGC Agent — Done-For-You** offer. The ArrivalOS template stays here unchanged. Each buyer's branded copy is generated into its own folder.

## Folder layout

- `ai-ugc-agent-source/` — master template, copied from [arrivalos-ugc-backend](https://github.com/oneadilise-cmyk/arrivalos-ugc-backend). Leave this folder as-is.
- `Clients/` — one directory per client. A finished setup lives at `Clients/<client-slug>/`.
- `.cursor/rules/client-setup.mdc` — the client setup rule. Invoke it in Agent with `@client-setup`.

## Set up a client

When a client submits their intake form:

1. Open Cursor Agent in this repo.
2. Reference `@client-setup`.
3. Paste their answers into the **CLIENT INTAKE DATA** block in the rule.
4. Run the agent.

Output lands in `Clients/<client-slug>/`.

## Access codes

Put the generated `ACCESS_CODES` string in that deployment's Vercel environment variables. `ACCESS_CODES` never go in `index.html`.
