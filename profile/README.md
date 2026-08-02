<div align="center">

# Mutex Studio

**M**ultipurpose **U**nified **T**ext **E**ditor for e**X**perts

*It's a text editor.*

</div>

---

A **mutex** locks a shared resource so that exactly one thread may touch it at a time.

This is that, but the shared resource is your codebase and the thread is you.

---

## What it is

A text editor.

## What it also happens to be

A lean, cross-platform code execution environment that runs natively on **macOS**, **Windows**, **Linux**, **iPadOS** and **Android tablets** — from one shared core, in one small binary, without shipping an entire web browser just to draw a cursor.

But mostly it's a text editor.

## Principles

**Anti-bloat is a constraint, not a marketing line.**
If a dependency drags in a browser engine, a runtime we don't control, or 400 MB of "convenience," it doesn't ship.

**One core, five platforms.**
The engine — buffers, syntax, language servers, execution — is UI-agnostic and platform-agnostic by construction. Shells are thin. Nothing important lives in the shell.

**Tablets are computers.**
Touch and pen are first-class input, not a degraded fallback mode with a floating keyboard bolted on. If it isn't genuinely good on an iPad, it isn't done.

**Heavy workloads, quiet interface.**
The UI stays out of the way. The architecture underneath does not.

**Lean by construction, not by cleanup.**
Performance work that happens after shipping is called a rewrite.

## Status

Early. Architecture and foundations in progress — the interesting decisions are being made right now, in public.

Watch the org if that sounds fun. Or don't.

It's a text editor.

---

<div align="center">
<sub>Mutex Studio · locked, exclusive, yours for the duration of the critical section</sub>
</div>
