# Code signing

**Now: the installer and the programs of AIO have no Windows code signature.** Windows and the browser therefore warn about them
([what you see and what to do](setup/install.md#1-install)). The phone app is signed, as Android demands, with a key that only the maintainer has.

## What protects you today

- Take the files only from the [releases of this repository](https://github.com/OneJunyoung/all-in-one-ide/releases). Each page shows the SHA-256 of both files.
- Every release has a list of all its files with their hashes, signed with a key of this project (Ed25519). The public half is part of the program. The installer and every update check that signature and every file, and stop when anything is different.
  So an AIO that is installed takes nothing from anybody else, not even from somebody who took over the GitHub account. This check is not a protection for the very
  first download: a wrong installer could leave it out. There you rely on GitHub and on the address.
- The key is kept by the maintainer alone, encrypted, and not on GitHub. No automatic build has it.

## What is planned

Nothing with a date. The free signing for open source projects is not open to AIO, because its source is not public; a paid certificate is possible later, and this page will say so.
Until then nobody should offer you a "signed AIO".

## Who does what

One maintainer, [OneJunyoung](https://github.com/OneJunyoung), writes, reviews, approves and publishes the releases.

What AIO sends to others: [Privacy](../PRIVACY.md).
