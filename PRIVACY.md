# Privacy Policy — Colab Studio Drive

_Last updated: 2026-12-07_

This application ("Colab Studio Drive") is a personal, single-user tool operated
by the owner of the Google account that authorises it. It is not offered as a
service to third parties.

## What it accesses

- Only the Google Drive account of the owner who grants consent.
- Only the folders used by the owner's own workflow: `ComfyUI-models`,
  `ComfyUI-input`, and `ComfyUI-output` (read and write), plus the authorisation
  to list the Drive root so those folders can be located.

## What it does with the data

- Files are read to load model weights and to verify uploaded reference media.
- Files are written only to store generated videos and their verification
  receipts in the owner's own Drive.
- No data is collected, transmitted to third-party servers, shared, sold, or
  used for advertising, profiling, or analytics.

## Storage and retention

- Credentials are stored locally on the owner's machine with owner-only file
  permissions. Access tokens are short-lived and refreshed automatically.
- Media stays in the owner's Google Drive under the owner's control.

## Revoking access

Access can be revoked at any time at
<https://myaccount.google.com/permissions>. Deleting the local credential file
also ends all use of the application.

## Contact

Open an issue in this repository: <https://github.com/zackzmai/colab-studio-drive>
