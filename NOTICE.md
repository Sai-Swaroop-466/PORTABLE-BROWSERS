# Notices

This repository contains build scripts and a small launcher written by the repository owner,
for personal use. It is **not affiliated with, endorsed by or sponsored by** Mozilla, the Zen
Browser project, Vivaldi Technologies AS, The Browser Company / Atlassian, or Google.

All product names, logos and trademarks ("Zen", "Vivaldi", "Dia", "Firefox", "Chromium" and others)
belong to their respective owners and are used here only to say which software a script works with.

## What this repository does and does not contain
- Scripts and a launcher (Go) written for this repository.
- Build workflows that download each browser from its **official** source and repackage it in a
  portable folder layout. Browser files are not modified, except that the build adds a version label,
  update-disabling settings and, for Vivaldi, a portable-mode helper library.

## Zen Browser
Zen Browser is open source under the Mozilla Public License 2.0 (see the LICENSE file in
https://github.com/zen-browser/desktop). Its source code is available there. Zen's own files are
not changed; this repository only adds a launcher, a policy file and a version label.

## Vivaldi
Vivaldi is proprietary software of Vivaldi Technologies AS and is subject to Vivaldi's own terms
(https://vivaldi.com). Nothing in this repository grants any right to use or redistribute Vivaldi.
You are responsible for following Vivaldi's terms.

## Third-party helper library
`version.dll` (portable-mode helper used with the Vivaldi build) is the work of its original author
(iDeb.Net) and remains their property.

## Dia
Dia is proprietary software of The Browser Company of New York, an Atlassian company. It is not
included in this repository.

## No warranty
Everything is provided "as is", without warranty of any kind. If you are a rights holder and want
anything removed, open an issue in this repository and it will be taken down promptly.
