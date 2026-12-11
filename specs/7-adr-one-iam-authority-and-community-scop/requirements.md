# Requirements

- REQ-1 (ubiquitous): The ADR shall record the identity context as the single authority for roles, role grants and permissions.
- REQ-2 (ubiquitous): The ADR shall define a role grant as the triple (user sub, community id, role), where a null community id means a platform grant.
- REQ-3 (ubiquitous): The ADR shall compare the option of an autheo projection fed by integration events with the option of autheo calling identity at token issue, and record the chosen option with its reasons.
- REQ-4 (ubiquitous): The ADR shall state that the permission claims of a token are the union of the permissions of the role grants in the active community and the platform grants.
- REQ-5 (ubiquitous): The ADR shall state the fate of the autheo RoleName, the identity Role, the static RolePermissions map and the tool-lib MembershipType.
- REQ-6 (ubiquitous): The ADR shall explain how community-scoped grants remove the root cause of V3-7.
- REQ-7 (ubiquitous): The domain-driven-design.md document shall link to the ADR from sections 3, 7, 8, 10.2 and 12.
