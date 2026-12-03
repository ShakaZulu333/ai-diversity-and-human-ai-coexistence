# Download Safety Guide

This guide explains how the project prepares downloadable material and how readers can reduce risk when obtaining files from a public repository.

## An important limitation

Files hosted on GitHub are not automatically certified as harmless. GitHub provides repository security features, but those features do not amount to a malware scan or safety guarantee for every PDF, ODT, image, archive, or other file.

The project is primarily a research and documentation repository. A document is not the same as an executable program, but document formats can still contain links, embedded objects, attachments, scripts, or other active content. Treat unexpected or unfamiliar content cautiously.

## What readers should do

1. **Use the official repository.** Navigate to this project through its canonical GitHub address: https://github.com/ShakaZulu333/ai-diversity-and-human-ai-coexistence. Be cautious of look-alike pages, unsolicited mirrors, and links sent by strangers.
2. **Check the file and its context.** Confirm that the filename, format, description, and location match what you intended to obtain. Do not open an unexpected executable or script merely because it appears beside a research document.
3. **Keep software updated.** Use an up-to-date operating system, browser, PDF reader, and office suite. Keep the device's built-in security protections enabled.
4. **Be cautious with documents.** Do not enable macros, scripts, external content, or embedded attachments just to read a research document. Be wary of unexpected requests to sign in, install software, or grant permissions.
5. **Inspect archives before extracting.** Check archive contents first. Do not run files or installers found inside an archive unless you deliberately expected them and have independently assessed them.
6. **Scan files when appropriate.** Use a reputable, up-to-date security scanner available on your device. A clean scan reduces some risks but does not prove that a file is safe.
7. **Verify checksums when provided.** Compare the downloaded file's SHA-256 hash with the value published by the project for that exact release or file. A matching checksum helps establish that the file matches the published copy; it does not prove that the published copy itself is harmless.

## What the project will do before publishing downloads

The project aims to:
- Review files and filenames before publication.
- Prefer ordinary, readable document formats for research publications.
- Avoid distributing executables, installers, macros, or scripts unless there is a clear research need and the contents have been reviewed and explicitly described.
- Inspect archive contents and avoid bundling unrelated or unexplained files.
- Review documents for unexpected links, embedded objects, attachments, macros, scripts, and metadata where the available tools permit.
- Check that material does not expose credentials, private contact details, private conversation links, or unnecessary personal information.
- Provide SHA-256 checksums for suitable release bundles or downloadable files when practical.
- Preserve version history and identify the source location of official project files.
- Review outside contributions before merging or publishing them.

These are publication practices, not a guarantee that every file is free of malicious content. A review can miss things, and newly discovered vulnerabilities can affect previously safe software.

## Understanding SHA-256 checksums

A SHA-256 checksum is a fingerprint calculated from a file's contents. If even a small part of the file changes, its checksum will normally change.

On Linux, a reader can calculate a file's checksum with:

```bash
sha256sum "filename.pdf"
```

On Windows PowerShell:

```powershell
Get-FileHash .\filename.pdf -Algorithm SHA256
```

Compare the resulting value with the checksum published by the project for the same file and version. Do not compare against a checksum from an unrelated version or an untrusted third-party page.

A checksum is an integrity check, not a malware detector. If an attacker changes both a file and the checksum published alongside it, the comparison alone will not reveal that the published release was compromised. For higher assurance, obtain the checksum from a separately trusted release record or verify a digital signature when one is provided.

## If something looks suspicious

Do not open or run the file. If you suspect that a file in this repository is malicious or has been altered, report the concern using the private process in [SECURITY.md](SECURITY.md). Do not post exploit details, private information, or a potentially harmful file publicly.

## Scope and ongoing improvement

This guide applies to current research documents and future downloadable materials. The project will revise it as its publication practices and the types of files it distributes evolve.
