# Monthly Wyoming LLC Bot skills update

**Schedule:** monthly, on the 1st at 9:00 am in the owner's time zone. Read-only toward outside parties.

1. Fetch `https://raw.githubusercontent.com/Vibe-Marketer/wyoming-llc-bot/main/manifest.json` (the Wyoming LLC Bot skills repository raw base URL recorded at install).
2. Compare the manifest `version` and each file's `sha256` with the values saved locally at install or the last update.
3. If nothing changed, send nothing and stop.
4. For each skill with a changed, added, or removed file:
   - Download the skill's files from `https://raw.githubusercontent.com/Vibe-Marketer/wyoming-llc-bot/main/<path>`.
   - Verify each file's sha256 and byte size. If verification fails, keep the existing local copy and note the failure.
   - Replace the local skill under the same slug with the full, unchanged content, including helper files.
5. If the manifest adds a new skill slug, install it the same way. If a slug disappeared from the manifest, don't delete it; ask the owner.
6. **Never delete skills the user created** or any skill not listed in the manifest.
7. Save the new version and sha256 values locally.
8. Report to the owner **only what changed**: which skills were updated, added, or failed verification, and the old and new repo version. If nothing changed, stay silent.
9. Never file, pay, sign, or send messages to anyone other than the owner.
