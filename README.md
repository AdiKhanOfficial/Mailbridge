<p align="center"><img src="images/mailbridge.png" width="110" alt="Mailbridge logo"></p>
<h1 align="center">Mailbridge</h1>
<p align="center"><strong>Your mail. Your move.</strong></p>
<p align="center">A desktop wizard for IMAP email migration, MBOX backup and mailbox restoration.</p>
<p align="center">
<a href="https://github.com/AdiKhanOfficial/Mailbridge/releases/tag/v4.0.5"><img alt="Release" src="https://img.shields.io/badge/release-v4.0.5-2563eb?style=for-the-badge"></a>
<img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-0078D4?style=for-the-badge">
<img alt="Freeware" src="https://img.shields.io/badge/license-Freeware-16a34a?style=for-the-badge">
</p>
<p align="center"><a href="https://github.com/AdiKhanOfficial/Mailbridge/releases/download/v4.0.5/Mailbridge-4.0.5-Setup-x64.exe"><strong>Download Installer</strong></a> · <a href="https://github.com/AdiKhanOfficial/Mailbridge/releases/download/v4.0.5/Mailbridge-4.0.5-portable-x64.exe"><strong>Download Portable</strong></a> · <a href="https://github.com/AdiKhanOfficial/Mailbridge/releases/tag/v4.0.5">Release notes</a></p>
<p align="center">Developed by <a href="https://github.com/AdiKhanOfficial">Adil Khan</a> · <a href="https://adikhanofficial.com">Website</a> · Public release candidate</p>

---

![Mailbridge welcome screen in dark mode](images/dark.png)

## What you can do

| IMAP migration | MBOX backup | Archive restoration |
| :--- | :--- | :--- |
| Copy selected folders between compatible email accounts. | Export mail to a local MBOX archive. | Import trusted MBOX archives into a destination mailbox. |

- Guided source, destination and folder mapping workflow.
- TLS connections with trusted server certificate validation.
- Light and dark themes, transfer logs and background tray operation.

## Download and get started

| File | Best for |
| --- | --- |
| `Mailbridge-4.0.5-Setup-x64.exe` | Install Mailbridge and create shortcuts. |
| `Mailbridge-4.0.5-portable-x64.exe` | Run without installing. Local app settings and transfer state may still be stored on the PC. |

**Important:** Both builds are unsigned. Compare your download with the matching entry in `SHA256SUMS.txt`. In PowerShell, run `Get-FileHash .\Mailbridge-4.0.5-Setup-x64.exe -Algorithm SHA256` or substitute the portable filename. Check the origin of the download before opening it.

<a id="migration-examples"></a>

## Six practical migration use cases

| From | To | When to use it |
| --- | --- | --- |
| cPanel | cPanel | Change hosting providers while keeping the same email address. Enter each server’s own IMAP hostname so both connections do not point to the same host. |
| Gmail | cPanel | Copy selected Gmail mail into a new business mailbox. Start with one label and avoid copying the same messages again from All Mail. |
| cPanel | Gmail | Keep older business mail in Gmail. Map a test folder to a dedicated label such as “Previous hosting” and check the result before expanding the transfer. |
| Gmail | Gmail | Consolidate selected mail from two accounts you control, when both permit IMAP app passwords. |
| IMAP mailbox | MBOX | Make a local archive of selected mail before closing a hosting account. Protect the file as you would your inbox. |
| MBOX | cPanel or Gmail | Restore an archive you trust into a separate review folder. An imported copy does not establish what the sender originally sent. |

These are example workflows. Live Gmail and cPanel transfers have not been verified for this build. Mailbridge copies email through IMAP. Hosting settings, DNS, contacts and calendars are outside the transfer.

### Before you start

1. Create the destination mailbox and check its storage quota. For cPanel, use the secure incoming server shown under **Email Accounts → Connect Devices**. Use the mailbox login, not the hosting administrator’s password. See [cPanel mail settings](https://docs.cpanel.net/cpanel/email/set-up-mail-client/).
2. For Gmail, use `imap.gmail.com` on port `993` with TLS. This build uses password-based IMAP and has no Google OAuth sign-in. Use a [Google app password](https://support.google.com/accounts/answer/185833) only where permitted. It requires 2-Step Verification. If your account requires OAuth or blocks IMAP, this build cannot connect.
3. Test a small folder first. Compare several messages, dates and attachments in both accounts. Check the migration log for skipped items. Keep the source and an untouched backup until you have verified the result.

## Run a transfer

1. Choose **Create a migration**. Select an email account or an MBOX file as the source.
2. Select the destination. Choose an existing IMAP folder for an archive import. For a local export, select a new file path.
3. Review folder mappings and start the transfer. If a task is running, choose the tray option to keep it working in the background. Quitting interrupts it.
4. Review the destination and the log. Restart interrupted MBOX exports to a fresh file. A single MBOX file does not preserve the complete folder hierarchy.

<details>
<summary>Light theme and developer information</summary>

![Mailbridge light theme](images/light.png)

![About Mailbridge](images/about.png)

</details>

## Can I use a mailbox screenshot as proof?

A mailbox can contain imported archive copies. Importing a copy does not change what the sender originally sent. For important requests, check **More → Show original** in Gmail on a computer, review the sender’s domain and confirm independently using a known contact. For a payment, check the receiving account directly. See [Google's guide to full headers](https://support.google.com/mail/answer/29436).

## Privacy and support

Read the [data handling notes](PRIVACY.md) before starting. For support, report the app version, Windows version, transfer direction and redacted error. Never post mailbox passwords, app passwords, MBOX archives, private messages or unredacted logs.

[Release notes](CHANGELOG.md) · [Freeware terms](LICENSE.txt) · [Developer](https://github.com/AdiKhanOfficial)
