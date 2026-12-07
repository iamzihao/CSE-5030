---
name: coffer-enclave-coding
description: Generate or review enclave-side code for the Coffer v2 codebase while keeping host-side launcher logic separate from enclave-side payload logic. Use when working on `user_mode/src/enclave_app/*`, adapting `eapp_write.c`, checking enclave-compatible APIs, or explaining how to launch an enclave program with `/prog/host/test_eapp`.
---

# Coffer Enclave Coding

## Overview

Generate enclave-side code for Coffer with minimal, verifiable changes.
Keep the boundary between host app logic and enclave app logic explicit at all times.

## Workflow

1. Locate the target under `user_mode/src/enclave_app/` and check whether an existing example already matches the requested behavior.
2. Reuse the simplest working example first, especially `user_mode/src/enclave_app/eapp_write.c`.
3. Check available headers, syscall wrappers, and emodule interfaces before writing new code.
4. Keep host-side launch logic in `user_mode/src/host_app/` and enclave-side payload logic in `user_mode/src/enclave_app/`.
5. When verification is needed, remind the user that the default launch path is `/prog/host/test_eapp`.

## Rules

- Prefer existing examples such as `user_mode/src/enclave_app/eapp_write.c`.
- Do not assume a full Linux userspace inside the enclave.
- Check headers, syscall wrappers, and emodule interfaces before generating code.
- Distinguish `host app` responsibilities from `enclave app` responsibilities.
- When launch steps are needed, use `/prog/host/test_eapp`.
- Prefer minimal edits that are easy to rebuild and verify.

## Scope Boundaries

- Enclave app:
  - payload entry logic
  - enclave-safe output or syscall usage
  - code under `user_mode/src/enclave_app/`
- Host app:
  - payload loading
  - enclave create and enter flow
  - code under `user_mode/src/host_app/`

## Quick References

- Enclave example: `user_mode/src/enclave_app/eapp_write.c`
- Host launcher: `user_mode/src/host_app/test_eapp.c`
- Host utility wrapper: `user_mode/src/host_app/util/host_util.c`
- Launch path inside guest: `/prog/host/test_eapp /prog/enclave/<payload>`

## Example Requests

- "Modify `eapp_write.c` so the enclave prints student information."
- "Explain whether a new function belongs in the host launcher or the enclave payload."
- "Check whether a C library call is safe to use inside a Coffer enclave."
