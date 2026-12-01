## What
One or two sentences: what changed and why.

## Ticket
FOJP-NNNN, or `no-ticket` and the reason.

## Shippable today?
Yes, or why not.

## How
Key decisions a reviewer would otherwise reverse-engineer from the diff.

## Env vars & network
- New or renamed env keys the code reads (`process.env.X`, config entries), and for each environment (dev, testing, staging, prod) where the value lives: service secret, SSM path, or build arg. `None` if none.
- New outbound calls: another GO-OUT service, a database, cache or queue, or another AWS account. Name the network path (VPC, peering, security group) that lets it through in every environment. `None` if none.

## Risk
Blast radius if this is wrong. What breaks, and how we would notice.

## Testing
What was run and the result. Manual steps if any.

## Rollback
How to undo it. Migration order if relevant.

## Secret scan
Files and added lines read: clean.

## Screenshots / logs
None, or paste them.

## Checklist
- [ ] Cut from the right base and rebased on it
- [ ] Shippable to production today
- [ ] Nothing user-reachable added ahead of the feature being complete
- [ ] Tests added or updated, or the reason is in Testing above
- [ ] No secrets or customer data in the diff
- [ ] Every new env key exists in every environment, and every new connection has a network path
- [ ] Migration is backward compatible, or there is no migration
- [ ] Docs updated, or nothing to update
