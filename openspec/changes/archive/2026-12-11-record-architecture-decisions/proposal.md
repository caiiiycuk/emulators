# Proposal

## Why

The architectural decisions of the project are not recorded: no `adr/` directory exists, and the README has one line. The `adr` schema checks new changes only against recorded ADRs, so no accepted decision constrains them now.

## What Changes

- Create the `adr/` directory and record 11 accepted architectural decisions in it, one file `adr/NNNN-<title>.md` per decision, in the format of the `adr` schema.
- Record only long-term commitments: a boundary, a contract, a technology, a pattern. Do not record implementation details, bug fixes or the test procedure.
- Support each decision with code, the build or `CHANGELOG.md`. The ADR date is the record date, not the date of the decision.
- Write ADRs in English: an accepted ADR is immutable, and a translation at archive time would break this rule.
- Exclude `adr/` from the npm package through `.npmignore`, as `openspec/` and `talks/` are already excluded.
- Do not change code, behavior or the public API. The change has no capabilities: `skip_specs: true`.

## Capabilities

### New

None.

### Modified

None.

## Decisions for the user

- Language of the `adr/` files: English (recommended) or Russian. A Russian ADR stays Russian permanently, because an accepted ADR cannot be edited.

## Out of scope

New decisions and revision of existing decisions. Behavior requirements (`openspec/specs`). The internal architecture of the `native/dosbox` and `native/dosbox-x` submodules. The test strategy and CI. Decisions of the active change `add-sockdrive3-hook`.
