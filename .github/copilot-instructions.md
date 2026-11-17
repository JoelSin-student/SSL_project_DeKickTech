
# Coding and Editing Guidelines

## Before modifying code

- Inspect the current contents of every file you intend to modify.
- Identify the exact locations that need changing.
- Understand existing implementation patterns before proposing modifications.
- Do not assume that previously inspected file contents are still current.

## Applying changes

- Prefer small, targeted edits over large file rewrites.
- Minimize the number of files modified.
- Preserve existing code, formatting, naming conventions and architecture.
- Avoid replacing entire files when only a few lines need modification.
- Do not modify unrelated code.

## Patch reliability

- Ensure proposed changes match the current file contents.
- If an edit or patch fails, do not blindly retry the same operation.
- Reinspect the affected file and identify why the previous edit failed.
- Choose the simplest reliable editing method.
- Avoid repeatedly attempting different patch formats without diagnosing the failure.

## Verification

- Run relevant tests after modifying code.
- Check for syntax errors and unintended changes.
- Report modified files and verification results.
- If an operation fails, explain the reason instead of repeatedly retrying.
