This repository follows a similar structure to the official Chromium repo, with some additions/alterations. PX has many changes to Chromium that are either awaiting merging into the upstream repository or will not be submitted, and we have our own systems for tracking versions and separating stable/unstable changes.

## Branches
The `master` branch tracks the upstream `master` and should have no local changes made to it.

Branches should be created for each major "stable" build required. These branches might be used for deployment, and should be treated as production-ready. They should be named with the project name, to distinguish from official upstream branches, and identifying features, such as device name. For example, the PX branch for deploying to the Raspberry Pi is named [`px-rpi`](https://github.com/bbc/chromium/tree/px-rpi).

Additional branches should be created for "unstable" changes. These should be prefixed with the branch they were created from, and a description of the changes, e.g. `px-rpi-my-change`. These branches can be made locally or in a forked repository. Once the changes are stable, a pull request should be opened to merge into the stable branch.

## Tags
Tags should be created to snapshot certain important versions of the repository. Tags should contain the branch name and Chromium version, E.g. `px-rpi-88.0.4305.0`. If multiple tags are to be created for a single combination of branch/Chromium version, a description of the tag should also be included, e.g `px-rpi-88.0.4305.0-description`.