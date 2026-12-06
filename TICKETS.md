# Engineering tickets / Operations Management Portal

[Project reflection](README.md)

**Reading guide:** Merged means a change was integrated into source history; Implemented describes recorded implementation work; Feature branch or Development iteration indicates work whose final integration is not established here; Technical review and Research do not imply implementation. Verified locally, Verified workflow and Deployment checks recorded indicate the specific checks described, not a comprehensive assurance of production behaviour.

**Acceptance vs evidence:** Acceptance criteria are illustrative scenarios unless the evidence section specifically reports a completed check. Example data is fictional; source code, private issue links and internal records are excluded.

**Record type:** Retrospective engineering work log. IDs were assigned for this portfolio; they are not original issue-tracker IDs. The entries cover features, fixes, reviews and research, not a count of independently shipped tickets.

The operations portal publishes member resources. The member website independently authenticates the recipient and serves their files.

## Start here — selected engineering decisions

- [OPS-04 — Keep file management recoverable during deletion](#ops-04)
- [OPS-05 — Hold unresolved companies during monthly archive import](#ops-05)
- [OPS-06 — Verify an import from the member’s download path](#ops-06)
- [OPS-09 — Preview an archive group before confirming its member assignment](#ops-09)
- [OPS-10 — Distinguish duplicate and conflicting files during concurrent import](#ops-10)

---

<a name="ops-01"></a>

## OPS-01 · Operate member administration under a dedicated staff session

**Implemented**

**Problem**

Staff needed to create, update and find member accounts through an internal application with its own access checks.

**My contribution / approach**

I implemented member management in the separate staff site, with search and account-management actions over the shared member records. Staff sessions and permissions stayed separate from the member site even though both apps used the same data.

**Acceptance criteria**

- A permitted operator can add a synthetic member, search by account or company name and update the record.
- A member session alone cannot open the staff area or perform its staff-only operations.
- Account updates remain visible through the existing member record and do not create a duplicate account.

**Evidence and scope**

The staff application documentation records the boundary and member management workflow. The public draft omits internal screens and account naming details.

<a name="ops-02"></a>

## OPS-02 · Assign a single validated upload to the selected account

**Implemented · Verified locally**

**Problem**

A staff user needed to publish one resource to a specific member, with file validation and ownership applied before the resource became discoverable.

**My contribution / approach**

I connected the staff upload from the member record to server-side assignment. The staff application validated the upload, stored it privately and connected ownership metadata to the selected account. It used the original name for display and a separate stored identity.

**Acceptance criteria**

- A valid synthetic upload becomes an attachment of the chosen member and can be downloaded from the member site.
- An unsupported or invalid file is rejected without a visible attachment record.
- A different member sees neither the new listing nor a successful download.

**Evidence and scope**

The staff portal notes and local testing describe the upload and isolated member download paths.

<a name="ops-03"></a>

## OPS-03 · Classify a bulk upload and report outcomes per item

**Implemented**

**Problem**

The smaller batch flow used predictable filenames, but a single bad match should not obscure what happened to other files.

**My contribution / approach**

I used an exact match after applying the agreed filename convention and returned an outcome per file. This gave clear matches a direct path and exposed files that required correction instead of guessing an owner.

**Acceptance criteria**

- A batch containing an exact match and an unknown account processes the matched file and identifies the unmatched one.
- A similar-looking name never silently receives another member’s file.
- The operator can correct and resubmit one held file without repeating the successful assignment.

**Evidence and scope**

The staff portal notes document the exact-match intake and its per-file outcomes. The larger monthly archive flow used a separate intake process.

<a name="ops-04"></a>

## OPS-04 · Keep file management recoverable during deletion

**Implemented**

**Problem**

Operators needed to remove an incorrect attachment or member. A database failure after deleting the physical file could leave an active record pointing to missing content.

**My contribution / approach**

I added staff file management and explicit text confirmation for destructive actions. The account deletion documented in the portal staged physical files before removing database references and restored staged files on database failure.

**Acceptance criteria**

- Entering an incorrect confirmation value leaves the synthetic member and files intact.
- A successful approved removal leaves no active member attachment pointing to the removed file.
- Trigger a controlled database failure after staging and check that the original file is restored.

**Evidence and scope**

The admin documentation describes confirmation and recovery behaviour. The controlled failure is an acceptance replay.

<a name="ops-05"></a>

## OPS-05 · Hold unresolved companies during monthly archive import

**Verified workflow**

**Problem**

The monthly archive had existing files, repeat deliveries and folders with company names that no longer matched current member records.

**My contribution / approach**

I staged the import, separated clear matches from unresolved companies and reviewed duplicate content. I used the user’s confirmation before assigning renamed companies, then updated the existing member records so prior attachments remained with the same members.

**Acceptance criteria**

- A synthetic monthly batch can contain one established company, a repeated file and a renamed company. Clear additions proceed and duplicates are identified.
- A renamed company remains held until staff confirm the mapping. No held file is made visible early.
- Resuming the held portion preserves the existing member’s history and adds only the confirmed materials.

**Evidence and scope**

The recorded monthly import included held groups, confirmed account mapping and the completed follow-up intake. Customer details and internal figures are omitted.

<a name="ops-06"></a>

## OPS-06 · Verify an import from the member’s download path

**Verified workflow**

**Problem**

An import completion count proves file intake but does not prove the correct member can retrieve the file.

**My contribution / approach**

I checked the imported files from the member view as well as checking that prior attachments remained present. The historical run included actual download checks for affected members and investigated an apparent filename discrepancy caused by verification tooling.

**Acceptance criteria**

- Select synthetic member accounts with new and historical attachments and verify both remain visible after import.
- Download a representative file through the normal member route and compare its content with the input.
- Distinguish display or encoding differences in the verification output from differences in the stored filename or file contents.

**Evidence and scope**

Member-side verification was recorded for the later monthly import. No exact employment or maintenance dates are asserted here.

<a name="ops-07"></a>

## OPS-07 · Reset a member’s password and revoke prior sessions

**Implemented**

**Problem**

Staff needed to recover access for a member while preventing already-issued sessions from surviving the credential reset.

**My contribution / approach**

I added the staff-only reset action with a temporary password, persisted a new hash and removed existing sessions belonging to that member. The staff response presents the temporary value only as part of the immediate handoff.

**Acceptance criteria**

- Reset credentials for synthetic Member A and confirm the old credential and its active sessions no longer work.
- Use the new temporary credential to sign in as Member A.
- Member B retains their own active session and a member-only session cannot perform the reset action.

**Evidence and scope**

The staff application’s reset action and account-management documentation confirm the workflow.

<a name="ops-08"></a>

## OPS-08 · Give staff a searchable view of members and assigned files

**Implemented**

**Problem**

An operator receiving a missing-file enquiry first had to locate the member, then inspect what had been assigned. A direct upload path alone could not support verification afterward.

**My contribution / approach**

I added staff dashboard totals and dedicated searchable member and document lists. The document view let staff find records by file, company or account, inspect the association and use an authenticated staff download to check the file.

**Acceptance criteria**

- A synthetic attachment is discoverable by its filename and its assigned company or account.
- The member detail and document list show the same association after a staff upload.
- Staff can verify the file using their own session. A member session cannot use the staff download view.

**Evidence and scope**

The staff application notes and local dashboard, file list and download implementations substantiate the workflow.

<a name="ops-09"></a>

## OPS-09 · Preview an archive group before confirming its member assignment

**Implemented**

**Problem**

Operational archive imports can contain a known member, several suggestions or a genuinely new company. A batch preview must help staff decide before data is assigned.

**My contribution / approach**

I worked on the staged review and confirmation of archive groups in the operations app. A group preview resolves the chosen account and reports item-level outcomes. Import rechecks that decision and records additions and duplicates for the selected group.

**Acceptance criteria**

- Preview a synthetic archive group against the selected member without writing a file.
- If a different legitimate member is selected, rerun review and confirm the group is evaluated in that account’s context.
- Confirm one reviewed group and verify only its eligible files are added. Repeating it identifies equivalent files.

**Evidence and scope**

The local operations baseline contains the archive review and import workflow and test cases. Later live import records independently show staff-confirmed mapping for held companies.

<a name="ops-10"></a>

## OPS-10 · Distinguish duplicate and conflicting files during concurrent import

**Implemented**

**Problem**

A confirmed group can be retried, overlap with another operator’s upload or contain a changed file with the same destination name. A stale preview by itself cannot safely determine what to write.

**My contribution / approach**

I worked on the import confirmation path that reclassifies existing files by content and destination, exposes skip or keep-both decisions for conflicts, and serialises writes for the same member. The workflow records a receipt and handles tentative file cleanup conservatively when database commit status is uncertain.

**Acceptance criteria**

- Repeat a synthetic import and verify an identical file is classified as duplicate.
- Submit a same-destination file with different contents and verify the selected conflict decision while retaining the existing file.
- In a synthetic retry after interruption, check the saved receipt and resulting metadata agree with the stored files.

**Evidence and scope**

The local operations baseline and its import tests document the review, member-level serialisation and receipt-aware cleanup. Production concurrency has not been replayed for this case.
