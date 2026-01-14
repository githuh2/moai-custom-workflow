# 3-sync.md Archive Patch

This document contains the Step 2.5 patch for adding SPEC archive functionality to MoAI-ADK's 3-sync command.

## Where to Add

Add this section after **Step 2.4: Update SPEC Status to Completed** in `.claude/commands/moai/3-sync.md`.

## Patch Content

Add the following after the line `Integration: Status updates are included in the Git commit from Phase 3 with detailed commit message.`:

```markdown
---

### Step 2.5: Archive Completed SPECs (Optional)

[SOFT] Archive completed SPECs based on project configuration.

WHY: Archiving separates completed work from active development, improving project organization.
IMPACT: Skipping archive keeps SPECs in active directory but does not affect functionality.

Configuration Reference: `.moai/config/sections/spec-workflow.yaml`

Archive Workflow:

1. [SOFT] Load Archive Configuration:

   Requirement: Read archive settings from spec-workflow.yaml
   Actions:
   - Read: `spec_workflow.archive.enabled` value
   - IF enabled is false: Skip archive step entirely
   - IF enabled is true: Continue to archive process
   - Read: `spec_workflow.archive.path` value (default: .moai/specs/archive)
   - Read: `spec_workflow.archive.ask_on_complete` value
   - Read: `spec_workflow.archive.auto_move` value
     WHY: Configuration allows project-specific archive behavior

2. [SOFT] Identify Completed SPECs:

   Requirement: Find SPECs that have been marked as completed in this sync
   Actions:
   - Check SPEC status from Step 2.4 results
   - Filter SPECs with status changed to "completed"
   - Create list of archive candidates
     WHY: Only completed SPECs should be archived

3. [SOFT] Handle Archive Decision:

   IF auto_move is true:
   - Move completed SPECs to archive path automatically
   - Log each move operation

   IF ask_on_complete is true AND auto_move is false:
   - Use AskUserQuestion for each completed SPEC:

   ```python
   AskUserQuestion({
       "questions": [{
           "question": f"SPEC {SPEC_ID} has been completed. Move to archive?",
           "header": "SPEC Archive",
           "multiSelect": false,
           "options": [
               {
                   "label": "Yes, archive",
                   "description": f"Move to {archive_path}/{SPEC_ID}/"
               },
               {
                   "label": "No, keep in place",
                   "description": "Keep SPEC in active specs directory"
               }
           ]
       }]
   })
   ```

   IF ask_on_complete is false AND auto_move is false:
   - Skip archive step (keep SPECs in current location)

4. [SOFT] Execute Archive Move:

   Requirement: Move approved SPECs to archive directory
   Actions:
   - Create archive directory if not exists: `mkdir -p {archive_path}`
   - Move SPEC folder: `mv .moai/specs/{SPEC_ID} {archive_path}/{SPEC_ID}`
   - Verify move completed successfully
   - Log archive action for commit message
     WHY: Proper move operation maintains SPEC integrity

5. [SOFT] Update Archive Summary:

   Requirement: Include archive actions in sync report
   Actions:
   - Count archived SPECs
   - List archived SPEC IDs
   - Include in Phase 3 commit message
     WHY: Tracking archive actions maintains project history

Result: Completed SPECs archived according to configuration. Ready for Git operations.
```

## Essential Files Update

Also add this line to the **Essential Files** section:

```markdown
@.moai/config/sections/spec-workflow.yaml
```

## Verification

After applying the patch, verify:

1. Run `/moai:3-sync status` to check configuration is loaded
2. Complete a SPEC and run `/moai:3-sync` to test archive prompt
