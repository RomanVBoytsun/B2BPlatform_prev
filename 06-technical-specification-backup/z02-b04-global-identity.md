# Z02-B04 — Global identity consistency (proposal, OPEN)

FR-009/014, ADR-127/130/148. Existing workforce-identity-link-draft.sql has a partial unique current Account index and unique issuer/subject, but only within one database. It cannot enforce global uniqueness across B3. No new Person–User cardinality.

![Global identity authority](../03-architecture/images/workforce-global-identity.svg)

## Placement alternatives
Reject per-tenant uniqueness alone and email-based Keycloak matching. Use the approved authoritative global Workforce identity partition in a dedicated service-owned platform database under ADR-127; not shared business storage, not a new service, not a shared writable Central Owner schema. Person identifiers, User, confirmed links, AccountReference, identity operation and affiliation slot belong here; Employee/Employment/Position and contact details remain in B3. Global references are opaque IDs, no cross-DB FK; existing local Person FK requires redesign or explicitly nonauthoritative reference projection. No invitation secrets or personnel details globally. Identity references are still personal data and require restricted access. No automatic migration or merge.

## Unresolved
Canonical Person proof/duplicate resolution process, exact Keycloak correlation and out-of-band change control, global slot DDL and migration from local draft, affiliation loss race and recovery evidence. Unique IDs alone cannot prove one real human has one Person. B04 remains OPEN.

## Verification NOT RUN
B04-T01 concurrent same Person across tenants; T02 BLOCKED; T03 terminal history/new grounds; T04 ambiguous identity; T05 lost create response; T06 late external creation; T07 duplicate issuer/subject; T08 concurrent User affiliation; T09 termination and stale session; T10 external block; T11 global outage; T12 stale restore. AC-09/14 and WFL-05–09. No normative ADR/DDL/OpenAPI change.

## Open technical issues

Canonical identity proof, Keycloak reconciliation, migration and technical verification remain open.


Физическое размещение окончательно согласовано: выделенная service-owned БД Workforce в существующем кластере. Условие approval в исходном предложении выполнено; остальные технические вопросы сохраняются.
