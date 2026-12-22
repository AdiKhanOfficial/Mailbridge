# Mailbridge data handling

Mailbridge connects from your computer to the IMAP servers you select. The destination provider receives the messages and attachments you copy. Only use accounts and archives you are authorized to manage.

## On this PC

- Settings can include account names, email addresses, hostnames, ports and theme. Version 4.0.5 removes passwords from app preferences when those preferences are loaded. This does not securely erase old disk records or backups.
- While a transfer is active, credentials are used in memory. For IMAP delivery, a resumable checkpoint can contain the transfer configuration including passwords. Mailbridge uses Electron safeStorage for this file when encryption is available. Folder names, counts and source account details can be cached separately in plain text.
- Use **Clear all data** when finished to clear saved connection settings, progress and folder cache. This action does not remove exported archives or messages already copied to the destination. Revoke temporary app passwords after use.
- MBOX files are readable local archives. Use a private, protected folder. Avoid shared folders and public uploads. A copy may differ from the originally delivered message.

The developer link opens GitHub in the default browser. For support, share only redacted information. Review your email provider's privacy terms for how it handles mail and connection records.
