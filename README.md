# BitHarbor updates

This repository only holds BitHarbor's release files. The BitHarbor app checks
[Releases](../../releases) for a newer version, downloads it in the background
and offers **Restart to update**.

New versions are published by pushing a `publish/<version>` branch (see
`.github/workflows/publish.yml`); the workflow turns it into a release and
removes the branch.
