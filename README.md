# container-llm-d-scheduler

Temporary public home for the Redtail llm-d scheduler image while the current
Kubernetes version prevents use of the supported community image.

## Intended mirror

| Field | Value |
| --- | --- |
| Public image | `ghcr.io/chpc-uofu/container-llm-d-scheduler@sha256:11fe91c0797a6e5c177223881394e4cd2c73dd679af89f3132989f09787c90a8` |
| Tag | `v0.7.1-redtail-rebuild` |
| Original private image | `gitlab-core.chpc.utah.edu:5050/redtail/adam-vllm/llm-d-scheduler@sha256:11fe91c0797a6e5c177223881394e4cd2c73dd679af89f3132989f09787c90a8` |
| Upstream source | [`llm-d/llm-d-router`](https://github.com/llm-d/llm-d-router), `v0.7.1` / `2d2799ff0d719a409870bfb2164018556243f74c` |
| Transfer status | Pending exact OCI copy and digest verification |

Once published, production consumers must reference the immutable digest, not the tag. The
source image's OCI labels must remain unchanged during transfer; altering them
would produce a different artifact digest.

This is a stop-gap. After Kubernetes is upgraded, Redtail will move back to a
supported community llm-d image and this package will be retired. Keep the
original private image available until that replacement has been deployed and
verified.

## Maintainer procedure

Before publishing, authenticate separately to the private GitLab registry with
a read-only credential and to GHCR with a `packages:write` credential. Copy the
source artifact without rebuilding it, verify that its manifest, config, layers,
platform, and resolved digest match the values above, then make the GitHub
Container Registry package public and link it to this repository. Do not store
credentials in this repository.
