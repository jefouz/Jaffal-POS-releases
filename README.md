# Jaffal-POS — releases

Installers for **Jaffal-POS**, a point-of-sale application for Lebanese shops.

Every published release here carries two files, and a till needs both:

- `Jaffal-POS-Setup-<version>.exe` — the Windows installer
- `latest.yml` — what an installed till reads to notice a newer build exists

Nothing else lives in this repository. The source code is private; only built
artefacts are published here.

---

## Downloading this is harmless, and deliberately so

A copy of Jaffal-POS that has not been activated opens, reads, reports, exports
and backs up — and refuses to start a new sale. Selling requires an activation
key, which binds that installation to one machine and is issued per till.

So the installers do not need hiding, which is why they are here in the open
rather than behind a credential built into the application.

---

## Do not delete old releases

A shop that takes a bad update rolls back by downloading the installer from the
release it came from. Removing an old release, or its `.exe`, removes the only
route back for every till still on that version.
