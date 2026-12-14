# Smackerel — Strategy on One Page

**Updated:** 2026-12-14 · Plan of record: [`Direction.md`](Direction.md) · Principles: [`Product-Principles.md`](Product-Principles.md) · Previous strategy: [`archive/Strategy_2026-08-02.md`](archive/Strategy_2026-08-02.md)

## What it is

Smackerel is the **structured backend for the owner's agents**. It holds what they observe and author, runs the deterministic parts of their apps, and decides what may leave the box.

| Layer | Job |
| --- | --- |
| Corpus | Observed data (immutable, untrusted) and authored, typed records with history |
| App runtime | Functions, schema-bound extractors, triggers, run log |
| Authority | Grants, side-effect classes, approval queue, egress, audit |
| Effects and channels | Telegram, calendar, Drive, vault export, waking an agent |
| Surfaces | Screens rendered by Ozhiva; Telegram cards and Markdown until then |

## Why it can win

Indexed notes are a commodity. The defensible part is the combination: passive ingestion the agents cannot do themselves, typed state, logic that runs without a model, and authority the model cannot talk its way past, all on hardware the owner controls.

## Commitments

Agents are free to author; the runtime holds authority. Deterministic work never needs a model. Every derived value traces to code version and data snapshot. Export, relocate and delete stay unconditional.

## How we will know it worked

1. Card rewards runs as an app and the bespoke code is deleted.
2. The agent jobs behind the ported scenarios get shorter.
3. A past answer can be explained and replayed.
4. No outbound effect happens without a policy or an approval.
