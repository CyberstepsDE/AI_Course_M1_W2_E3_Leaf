# 0001: A Person Sends Every Reply

- Date: 2026-12-14
- Status: Accepted

## Context

The assistant writes fast and sounds sure of itself, also when it is wrong. A wrong answer sent to a customer costs us trust and sometimes money. The team has two people who answer emails.

## Decision

The assistant writes drafts only. A person on the team reads every draft, changes it if needed and sends it. The assistant never sends anything itself.

## Consequences

- Every reply takes a minute of a person's time, but no unchecked answer reaches a customer.
- Drafts end with a "Check:" line, so the person can see which file each fact came from.
