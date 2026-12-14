# Isolated Holdout Checks Repository

This repository sits outside the delivery harness's product build workspaces (`SIMHOURS_WORKDIR/products/`).
The independent Examiner synthesizes checks here from client molds and schemas without access to builder code, and the Release Gate evaluates product candidates against this suite before release.
