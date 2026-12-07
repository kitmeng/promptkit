# Privacy Policy for prompt.kit

Last updated: 7 December 2026.

prompt.kit is a browser extension maintained by Kit Meng for saving, organising, and inserting reusable prompts. This policy covers the library, insertion, backup, tutorial, recovery, and optional GitHub sync features. The V12 update uses separate library and sync storage from older releases. Where practices differ, this policy identifies the version.

## Information stored on your device

prompt.kit stores your prompts, descriptions, categories, shortcuts, library preferences, tutorial progress, and recovery copies in your browser profile. It also stores prompt-use counts and last-used times. Prompts may contain personal information you choose to save.

prompt.kit does not operate a developer-hosted service to receive your library. It does not include advertising, third-party analytics, or remote crash reporting. V12 JSON backups and optional GitHub sync retain supported prompt metadata, including use counts and last-used times. These records are part of your library, not reports sent to the maintainer. Older sync formats exclude some of this metadata.

The V12 starter prompts are bundled with the extension. Loading them does not contact an AI service or generate content remotely. The tutorial uses a temporary practice library separate from your saved prompts. A tutorial example enters the website's writing field only when you choose to insert it. It is not sent as a message by the extension.

When the store version upgrades an older installation, it copies the existing local prompt library into V12 if no V12 library exists. The original local library stays unchanged. Existing libraries, including empty ones, do not receive starter prompts. The separate unpacked V12 local test does not perform this copy or inspect older libraries. The upgrade does not copy GitHub credentials or read the older remote backup. If the copy cannot be completed, the extension keeps the original and offers an explicit download of that local library as a JSON backup.

## Website access and insertion

prompt.kit runs on websites to recognise shortcuts in supported text fields and insert a selected prompt. It processes editable text locally for these features. Supported fields include text and search inputs, text areas, and rich-text editors. Password-type inputs are excluded; do not save passwords or other secrets in prompts.

Surrounding website text and browsing history are not included in GitHub sync uploads. When you insert a prompt into a website, that website can access the inserted text and handles it under its own policies. prompt.kit does not control what the receiving website does with that text.

## Optional GitHub sync

You can use the local library without connecting GitHub. If you enable sync, prompt.kit communicates with GitHub to authenticate you, identify repositories available to the app, and read and write the library in the repository you select. GitHub receives network information such as your IP address when the extension makes these requests.

The V12 synced library contains saved prompts, supported metadata, categories, and category settings. V12 stores this file at `prompt-kit/v12-library.json` in your selected private repository. Sync is manual. The extension keeps a local sync baseline and recovery information to compare versions and verify uploads. The V12 driver does not read or write the older `prompt-kit/library.json` file used by previous releases.

V12 stores GitHub access tokens, refresh tokens, and connection state in the extension's local browser storage, so the connection can survive browser restarts. Temporary device codes and review state use session storage. Tokens and connection credentials are excluded from library exports and sync files. Tokens are sent to GitHub as needed for authentication and API access. The older v0.10.1 build keeps its connection credentials in session storage, which clears when the browser session ends.

The GitHub App, `promptkit-app`, can read and write repository contents in repositories you authorise. Select only repositories you intend to use for sync. Repository access is governed by your GitHub settings.

V12 offers writable private repositories for sync. A private repository restricts access according to GitHub permissions. If you or another person later makes that repository public, its contents and accessible Git history can become public. Older releases also allow public repositories. Sync is not end-to-end encrypted. GitHub processes information under its [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Sharing and use

prompt.kit uses data to provide the library, insertion, import/export, tutorial, recovery, and optional sync features. The maintainer does not sell extension user data, use it for advertising, or use it to determine creditworthiness. If you enable sync, your library is transferred to GitHub. Exported files are stored wherever you choose to save or share them. V12 Import adds valid prompts to your current library rather than replacing it.

## Retention and deletion

Local data remains in the browser profile until you change or remove it. You can edit and delete prompts, delete all prompts while keeping categories, and export your library. Recovery copies, sync baselines, and earlier exports can remain after a prompt is removed from the active library. Older formats can also retain deletion records.

The original local library retained during a store upgrade is also a separate copy. Deleting prompts from V12 does not erase that original copy. Browser extension-data controls can remove retained local extension data.

Disconnecting sync removes the extension’s saved connection state and credentials on that device. It does not delete your local library, exported files, or GitHub repository and commit history. You can revoke the app’s authorisation in [GitHub settings](https://github.com/settings/applications), manage installation access in [installation settings](https://github.com/settings/installations), and remove extension data using your browser’s extension controls.

Deleting a prompt from the active library does not erase earlier GitHub commits or copies other people have made. To remove remotely stored information, manage the repository and its history on GitHub, following GitHub’s deletion documentation. GitHub’s retention practices are governed by its policies.

## This policy website

This policy is published in the public prompt.kit repository on GitHub. GitHub may process visitor information under its privacy statement. This policy page does not add analytics or advertising scripts.

## Changes

This page will be updated when prompt.kit’s data practices change. The date above identifies the latest revision.

## Contact

For privacy questions, contact Kit Meng at [kidm3ng@gmail.com](mailto:kidm3ng@gmail.com).
