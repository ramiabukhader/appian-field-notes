# Appian Field Notes

Patterns, decisions and hard-won answers from building on Appian — the things the documentation
tells you *how* to do but not *when*, or what it costs you later.

Written by someone who builds Appian applications in a banking environment, so a second thread runs
through these notes: the domain judgment that decides whether a technically correct build is
actually the right one.

## Why this exists

Appian's own documentation is good at reference and poor at judgment. It will tell you that a record
type can be sourced from a view; it will not tell you when that decision starts hurting, or which
of four correct-looking process designs survives real volume.

These notes are the second kind of knowledge. They assume you already know the platform.

## What's here

**Data and record design** — record types, sourcing decisions, relationships, and the modelling
choices that are cheap to make and expensive to reverse.

**Process design under real volume** — patterns that hold when the queue is long, and the ones that
quietly stop scaling.

**Integrations** — connecting Appian to systems that were not designed to be connected to, error
handling that survives the other side being down, and where retries belong.

**Expression rules worth stealing** — small, reusable, tested.

**AI in Appian work** — where it genuinely accelerates delivery, and where it produces confident
nonsense.

**Banking domain notes** — described generically: how compliance, AML and money-movement processes
actually behave, and what that means for the systems modelling them. This is the part that is hard
to learn from documentation of any kind.

## Ground rules

Everything here is built from scratch in a personal environment, from public documentation. Nothing
in this repository comes from any employer's implementation — no process names, data models,
screenshots, code, or configuration, sanitized or otherwise. Platform expertise is portable;
someone else's build is not.

Where a note reflects an opinion rather than a documented behaviour, it says so.

## Versions

Written against Appian 24.3 and later. Platform behaviour changes; notes carry the version they
were verified against.

## Status

Early. Notes are added as they are written, not as placeholders — an empty section here means the
note does not exist yet, not that it is missing.
