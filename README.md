# Operations Management Portal — Engineering Reflection

As a Full-Stack Engineer at Shanghai Fanci, I worked on the internal portal staff used to manage member accounts and distribute documents. The company keeps the commercial application’s source code private. This reflection covers how I designed and verified archive imports around account matching, duplicate files and conflicts that needed staff review.

**Related system:** [Website & Membership Platform](https://github.com/Young501/website-membership-reflection) · [Engineering work log](TICKETS.md) — [OPS-04](TICKETS.md#ops-04), [OPS-05](TICKETS.md#ops-05), [OPS-06](TICKETS.md#ops-06), [OPS-09](TICKETS.md#ops-09), [OPS-10](TICKETS.md#ops-10).

## My role

I built staff workflows for account administration, password resets, private file assignment and searchable document management. I also worked on batch intake, defined handling for ambiguous account matches and file conflicts, and checked an actual monthly import through the member-facing download path.

**Stack:** Next.js, TypeScript, Prisma, PostgreSQL and private file storage.

## The system boundary

```mermaid
flowchart TD
    O[Staff operator] --> P[Staff application]
    P --> V[Preview and classify]
    V -->|Ambiguous| H[Human review]
    H -->|Confirmed mapping| V
    V -->|Eligible group| C[Confirm and recheck]
    C --> W[Write metadata and files]
    W --> D[(Shared metadata)]
    W --> F[(Private storage)]
    M[Member] --> A[Member application and access check]
    A --> D
    A --> F
```

Staff and members use distinct application sessions. The two apps share metadata and storage so a successful assignment does not require a separate synchronisation process.

## Decisions that mattered

### 1. Automate clear matches; hold ambiguous ones

A company may change its name while an existing member already owns years of documents. Automatically assigning by a similar name would be convenient but could expose files to the wrong account.

I separated clear matches from exceptions and proposed placing unresolved groups and conflicts at the top of the review. Operators could work through the smaller decision queue while retaining access to the complete preview. For a renamed company, the confirmed association updated the existing account rather than starting a new history.

The trade-off was additional operator time for ambiguous cases. I considered this preferable to silently guessing ownership. The monthly import record supports this decision: unresolved groups were held for confirmation, then imported without discarding earlier attachments.

### 2. A preview is not a write guarantee

The application reclassifies files at confirmation, because the destination may have changed after an operator opened a preview. It distinguishes equivalent content from same-destination conflicts and serialises writes for the same member. A receipt supports retry handling when the result of a write is uncertain. Physical files and database references also have different failure modes; the deletion workflow stages files for possible restoration if the database operation fails.

I would not claim that this makes the workflow exactly-once or fully atomic. The implementation record supports these mechanisms, but overlapping production confirmations and failure injection were not independently verified.

A simplified example of the desired behaviour:

| Input or event | Expected outcome |
|---|---|
| Same content already present | Skip the duplicate |
| Same destination, different content | Ask for a conflict decision; preserve existing content |
| Account match unresolved | Hold for operator review |
| Retry after an uncertain result | Check recorded outcome before taking further action |

This is an illustrative behaviour table, not a copied test report.

### 3. Verify delivery as a member, not only as an operator

A success count in the staff portal cannot prove that a recipient can download the intended document. During the recorded monthly import I checked the member-side view and actual downloads, including existing files. This was the useful end-to-end check.

## Outcome and evidence

The recorded monthly workflow completed after staff confirmed the ambiguous mappings. Earlier attachments were preserved and duplicates skipped. Member-side downloads were checked. More detailed concurrency safeguards are documented as implementation work rather than production-tested guarantees. Operational volume and customer details are not published.

## Reflection

The shared database and local storage made sense for the two applications, but they couple deployment and recovery. If document volume or the number of application instances grew substantially, I would first evaluate private object storage and an explicit import state model. That would make retries and incomplete operations easier to reconcile without assuming a database transaction also covers the file store.

I would also carry confirmed account-mapping decisions, conflicts and the scope of an import into an operator-readable receipt. This is not just a log: it would help someone decide whether a later run is a duplicate or a new business event. I would verify the design with overlapping confirmations and a deliberately lost response before claiming stronger delivery guarantees.
