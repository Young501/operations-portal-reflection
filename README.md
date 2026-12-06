# Operations Management Portal — Engineering Reflection

As a Full-Stack Engineer at Shanghai Fanci, I worked on the internal portal staff used to manage member accounts and distribute documents. The company keeps the commercial application’s source code private. This reflection covers how I designed and verified archive imports around account matching, duplicate files and conflicts that needed staff review.

[Engineering tickets](TICKETS.md)

## My Contributions

- Built the separate staff workflow for member administration, password reset with session revocation, individual uploads, batch assignment and searchable file management.
- Defined account matching and exception handling for bulk intake. The archive import supports review by company, explicit file conflict decisions and receipt-backed checks around retries.
- Verified a monthly import through the member download experience, checking that older files remained available and that duplicate content was skipped.

## Overview

The operations portal was a staff-facing application for managing member accounts and distributing files. Operators prepared and assigned resources, and the member website served them to the correct accounts.

## Business Challenge

Staff received batches of files for multiple companies. Repeating an import could create duplicates. Company names could also change between deliveries, so blindly matching a folder to a similar account could send the wrong material to a client. Operators needed a routine for moving quickly through clear matches and stopping on records that required human confirmation.

## Tech Stack

Next.js, TypeScript, Prisma, shared PostgreSQL metadata, private file storage and a separate staff session.

## System Architecture

```mermaid
flowchart LR
    O[Staff operator] --> P[Operations portal] --> V[Validate and match member]
    V --> R[Review ambiguous matches]
    R --> V
    V --> D[Shared member and file metadata]
    V --> S[Private file storage]
    D --> M[Member website]
    S --> M
```

## Engineering Decisions

The staff and member apps shared a database and a storage layer. Once staff assigned a file, the member view could retrieve the same record without a separate data synchronisation job. The apps still had distinct sessions and permissions, and both had to be verified when the shared schema or storage changed. During import review I proposed putting unresolved matches and file conflicts first, with counts and an expandable list for clear matches. This gave staff a short review queue while preserving the detail for spot checks.

## Technical Challenges

There were two different intake paths. The simpler upload matched normalised filenames to account names. The monthly archive process also had to deal with company folders and historical files. When two folder names differed from the corresponding member records, those files were held while the user confirmed the company changes. The account update preserved existing attachments, and the remaining files were then imported and checked from the member side.

Import confirmation checks existing content again instead of relying on the preview alone. Serialising writes for the same member and checking the import receipt help the application handle retries and uncertain database outcomes.

## Outcomes

**Completed a monthly import.** Staff could review company matches and conflicts. Confirmed company-name changes kept files associated with the existing member account, preserving older attachments and skipping duplicates.

**Verified through the member workflow.** Checks included actual member-side downloads as well as import records. Operational volumes remain under disclosure review.

## Reflection

- **Make review decisions traceable across runs.** I would record automatic matches, human confirmations and deferred conflicts in the import receipt. A later operator could see which account association was confirmed and which exceptions need a new decision.
- **Test overlapping confirmations and retries.** I would have two staff sessions preview different batches for the same member, then confirm in sequence. I would also simulate a lost response after a successful write and compare the retry receipt, member records and actual downloads.
