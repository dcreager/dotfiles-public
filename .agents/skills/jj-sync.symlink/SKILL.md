---
name: jj-sync
description: "Use before importing, exporting, syncing, or bringing back Jujutsu (jj) revisions or stacks between my local repository and a Delta thread's isolated checkout. Preserve change IDs and sync the requested history without creating or moving bookmarks."
---

# Sync Jujutsu revisions

Use `jj` to inspect revision identity, history, bookmarks, and the working-copy revision (`@`), even in a Git-backed checkout. A change ID identifies the same change across edits and rebases; its commit ID may change.

A jj revision does not need to live on a Git branch or a jj bookmark. Do not create a branch or bookmark to transfer a revision, display the result, or make it easy to find. Give me its change ID instead. Never use an existing bookmark as a temporary transfer target. “On top of `master`” names a parent; it is not permission to move `master`.

## Determine what to transfer

- Before writing, identify the source and destination repositories, the requested revisions, and their boundary with unrelated history. Match revisions by change ID, not by commit ID, description, or bookmark.
- **Export one new revision:** This is additive. Bring across that revision with its original change ID and the requested parent, without replacing, deleting, or rebasing revisions that are already in the destination. Leave the revision unbookmarked. If that parent is not available as expected, ask before broadening the transfer or choosing a different parent.
- **Sync a stack or bring back work based on a stack:** Transfer the full history within the requested scope, not just the tip diff. The destination should look as if the same changes had been made there: match the source's revision contents, descriptions, ordering, and parent relationships. Include changes made below the tip and history edits within scope. Do not flatten the stack or leave duplicate divergent copies of its revisions.
- **Update an existing revision:** When the same change ID exists on both sides, update that change in the destination rather than creating a new change ID or leaving it divergent. Preserve the change IDs of descendants if jj rewrites their commits. Revisions genuinely new to the destination keep their source change IDs.

## Preserve destination state

A request to sync a clearly described history edit authorizes reproducing that edit within the requested scope. For example, if I say I squashed one revision into another and ask you to sync, remove the now-redundant revision from the destination stack without asking again. A revision disappearing as an expected consequence of the sync is not, by itself, a reason to pause.

Check for independent destination changes before syncing. Ask before writing if matching the source would discard independent destination work, affect history outside the requested scope, or require guessing which revisions or history edits are in scope. Show me the specific difference or ambiguity rather than asking for generic permission to proceed.

Preserve unrelated revisions, bookmarks, and working-copy edits. Do not switch the destination checkout: if its current revision is rewritten by the requested sync, keep `@` on the same change ID. Sync is not authorization to create or move bookmarks, land a change, or publish upstream. If the available transfer method cannot preserve the required state, stop and explain the blocker.

## Verify and report

Use `jj` in the destination to verify that the intended change IDs resolve without divergence, that the transferred revision or requested stack matches the source as specified, and that unrelated state, bookmarks, and checkout identity were preserved. Report the destination change IDs; use those IDs rather than creating a bookmark to show the result.
