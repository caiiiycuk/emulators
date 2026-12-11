# Tasks

## 1. ADR review

- [x] 1.1 The user confirmed the decision and the reasons in each file `adr/0001`–`adr/0011`, verified by: each remark is fixed in the file before the first commit of `adr/`

## 2. Delivery

- [x] 2.1 `adr/` is excluded from the npm package through `.npmignore`, verified by: the output of `npm pack --dry-run` contains no `adr/` paths
- [x] 2.2 The change passes the OpenSpec check, verified by: `openspec validate record-architecture-decisions` completes without errors
