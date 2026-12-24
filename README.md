# Momo portable agent export

This archive recreates Momo’s behavior and reference material without credentials.

## Contents
- `config/agent.yaml`: identity, language, channels, runtime needs, starter prompts, and file map.
- `config/system-instructions.md`: portable system-instruction specification.
- `config/tool-requirements.yaml`: required app/tool capabilities and safety defaults.
- `knowledge/`: all attached knowledge files from the source agent.
- `skills/business-cofounder/`: complete attached skill package, including its platform metadata.
- `NOT_EXPORTED.md`: platform-specific or unavailable state that requires manual setup.
- `MANIFEST.sha256`: integrity hashes.

## Recreation
1. Create a new agent/assistant on the destination platform named **Momo**.
2. Use `config/system-instructions.md` as its system/developer instruction set.
3. Upload every file in `knowledge/` and preserve the filenames.
4. Install or adapt `skills/business-cofounder/SKILL.md`; use `agents/openai.yaml` only where compatible.
5. Configure the starter prompts from `config/agent.yaml`.
6. Add equivalent tools listed in `config/tool-requirements.yaml`. Use least privilege. Require confirmation for consequential writes unless the owner intentionally chooses otherwise.
7. Enable web search and durable file-based memory if supported.
8. Connect accounts manually. Never place credentials in prompts or files.
9. Run acceptance tests: orientation; daily operating review; strategy comparison; resume-build request; missing-access behavior; approval-gated external write; and evidence classification.

## Portability notes
App action names, approval controls, Memory, file citations, and skill formats differ by platform. Preserve behavior and safety boundaries even when exact implementation differs.
