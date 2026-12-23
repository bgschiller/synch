# Next Obsidian plugin release

## Added

## Changed

- Other files are now synchronized by default in new and unconfigured vaults. Non-hidden files that are not Markdown, images, audio, video, or PDF (such as CSVs, JSON, and plain text) are included unless the "Other files" option is turned off. Clients that already saved this setting to `false` keep it disabled.

- Removed the subscription and billing system. All accounts now have full organization sharing with no plan limits, upgrade prompts, or renewal pauses.
- Removed non-English interface translations. The plugin now ships English-only.
- Removed the cloud-specific plugin update check; update and server-compatibility prompts are now the same on self-hosted and cloud servers.
- Removed the leftover end-to-end encryption scaffolding. Encryption was already a no-op (vaults sync as plaintext); this only deletes the unused encrypt/decrypt interfaces and the obsolete `activeKeyVersion` vault field.

## Fixed
