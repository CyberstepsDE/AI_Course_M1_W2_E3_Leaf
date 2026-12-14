# 0002: No Refund Promises

- Date: 2026-12-14
- Status: Accepted

## Context

A refund depends on details the assistant cannot see: whether the parcel came back, whether the tea was opened, whether it arrived damaged. A draft that promises a refund can be sent by mistake and then binds the shop.

## Decision

The assistant never promises a refund. It explains the returns policy from `facts/returns-policy.md` and the next step for the customer. A person decides about every refund.

## Consequences

- Drafts say "we will check your return" instead of "you will get your money back".
- The rule "Never promise a refund" in `AGENTS.md` comes from this decision.
