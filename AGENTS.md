# Agent guidance: container-llm-d-scheduler

This repo is the temporary public home for the Redtail llm-d scheduler image.
`ai-platform-ushe` consumes an immutable image digest. See
[CHPC AI guidance](https://gitlab-core.chpc.utah.edu/redtail/chpc-ai-guidance)
for cross-repo ownership and change planning.

- Read `README.md` for the intended mirror, source provenance, and transfer
  status before changing an image reference. Keep the source artifact available
  until a supported replacement has been deployed and verified.
- A transfer must preserve and verify the resolved digest, manifest, config,
  and layers. Credentials stay outside Git and chat. An image publication or
  deployment needs its own explicit authorization.
- Run `git diff --check` for repository edits. Record the exact artifact
  comparison evidence for image work; a documentation check cannot establish
  that an OCI copy succeeded.
