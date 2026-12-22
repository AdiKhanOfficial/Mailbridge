# Mailbridge 4.0.5

Public release candidate for Windows x64. Choose **Setup** for installation or **portable** to run without installing. Verify the download against **SHA256SUMS.txt** before opening it.

- IMAP connections require TLS and a trusted server certificate. Use a matching mail hostname.
- Passwords are excluded from saved form preferences. Enter them again for a new session.
- Updated MBOX parsing to handle the first separator, stream boundaries and quoted From lines. Exports wait for the file to finish writing.
- Failed message transfers and mismatched counts now surface an error. Interrupted MBOX exports must be restarted with a new file.

## Testing limits

The migration checks used synthetic messages and simulated IMAP accounts. This is not a provider certification. Large archives may need significant RAM. Test a small folder, retain the source and verify attachments before switching providers. Both Windows executables are unsigned.
