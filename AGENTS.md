# Contributor guidance

Before changing observable behavior, propose the contract delta and concrete positive and negative
acceptance examples in the same PR before implementation. Identify affected owners and versions or
revisions, then verify the examples and synchronize this repository's specification and guidance in
that PR. The [agent template contract](docs/agent-template-contract.md) is the local reference.
Its proposed documentation-impact mapping identifies source paths and the contract to review;
mapping findings are advisory and require human review.

For internal refactors, explain why observable behavior is unchanged and cite regression evidence.
Record checks actually run, untested cases, open decisions, and overlapping work. Treat this
documentation process as advisory; do not remove or weaken existing checks. Tests and implementation
are evidence, not owner approval.
