---
name: dependency-upgrade
description: Plan, validate or review dependency, toolchain and CI upgrades for REX-Ray storage plugins. Use during weekly sweeps and dependency PR reviews.
---

# REX-Ray storage plugins upgrades

Compare the resolved change with the merge base. Link the upstream release or advisory, trace affected callers and check unexpected transitive, source, integrity or install-script changes before installation.

Use the toolchain in `go.mod`. Inspect `go.sum`, replacements and the selected module graph with `go list -m all` and `go mod verify`. Check each affected driver under `.docker/plugins/` for base images and bundled mount tools.

- Run `CGO_ENABLED=1 go test -race ./libstorage/drivers/storage/ebs/executor ./libstorage/drivers/storage/ebs/utils` on Linux for EBS or shared discovery changes. Check device selection with multiple candidates and no match.
- Use the linux/amd64 matrix in `.github/workflows/build-publish.yml` for the non-CGO binary and EBS, EFS and S3FS packaging. Verify the packaged `rexray version` inside each rootfs, plugin inspection and the EBS `nvme version` check.
- Report live volume behavior separately. Packaging does not demonstrate attach, mount or detach. Keep tests isolated from live volumes and registry publication.

Report the old and new versions, affected behavior, checks and observed results. Identify the smallest missing check and its risk. During read-only review, verify evidence for the reviewed revision without executing PR code.
