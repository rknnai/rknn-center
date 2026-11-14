# RKNN Center 0.2.7

[中文](release-0-2-7.cn.md)

## New features

- Rename the application to RKNN Center and the CLI to `rknn-center`.
- Add Chinese and English UI selection, queued notifications, and a grouped local/remote host selector with platform and connected-device summaries.
- Discover and connect to remote Gateways through ADB, switch GUI targets, and select CLI targets with `-s`. Access remote applications through automatically managed port forwarding.
- Add separate Gateway boot and Desktop login startup switches. ARM64 enables Gateway startup by default; Desktop startup remains off.
- Add device terminal windows with interactive input, clipboard shortcuts and saved logs.
- Add Hugging Face model catalogs and downloads, automatic and manual source selection, incremental catalog caching, and cross-source local model matching.
- Support multiple RKLLM3 API services with independent configuration, ports and device allocation. Stopped services can be renamed.
- Add reasoning format and reasoning effort settings, and select API service instances for llama.cpp model controls.
- Export diagnostic logs for the current startup or a selected time range.

## Improvements and fixes

- Unify close confirmation for background tasks and services, with stopping details and an option to keep services running. Fix local Gateway close handling while viewing a remote host.
- Improve model download cancellation, pause/resume and interrupted-download cleanup. Preserve running downloads when switching catalog sources, and clarify rate-limit errors.
- Improve model compatibility filtering and display multi-device requirements.
- Show unexpected API service exits and isolate device allocation between service instances.
- Run the installed Linux Gateway as a root system service while keeping Desktop under the current user. Handle legacy user services and SDK locks during installation.
- Improve old-product replacement and startup registration cleanup. Preserve existing storage settings and user data, and use the new directory names for new installations and path resets.
- Fix directory picker cancellation and path preparation, sanitize terminal logs, and improve diagnostic log readability and repeated-error reporting.
