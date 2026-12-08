# A0 — phone-first BYOK chat website with comparison, files, voice, projects, OpenBao, and MCP tools

This repository is being rebuilt from spec; the previous contents are in archive/ and files return only once their declared construction is verified.

**Live URL (this VM): https://35.212.252.101.nip.io** — authenticated, responsive HTTPS website; owner sign-in only. See [docs/release.md](docs/release.md) for the deployed identities, [docs/acceptance.md](docs/acceptance.md) for A01–A24 results, and [operations/README.md](operations/README.md) for operator instructions.

The original [specification](docs/a0-replacement-spec.md) and [Deep Code handoff](docs/deep-code-vm-handoff.md) own the product contracts; the implementation is committed in this repository under `apps/`, `packages/`, `operations/`, and `tests/`.

Status: **VM deployment exists; phone acceptance has reported failures** (2026-11-03). The owner reported broken navigation, lost active-chat state, attachment uncertainty, and silent voice controls; the screenshot also exposed invalid OpenAI assistant-history encoding. The [mobile repair record](docs/mobile-chat-repair.md) distinguishes repaired source, isolated browser tests and outstanding deployment/phone checks. Other deployment and integration work remains tracked in [docs/build-status.md](docs/build-status.md).

Mobile repair usage, once deployed: **Menu → History** reopens saved chats. **Answers → Carousel / Side by side / Stacked** changes both saved and live comparisons. File chips show uploading, ready or failed; a successful send clears only the submitted files. The microphone shows dictation/error status; each answer's speaker reads that answer, **Stop reading** cancels playback, and the top speaker toggles automatic reading. Draft recovery is scoped to the signed-in owner and browser tab; sign-out clears it. A completed upload survives reload by its server file reference; an interrupted upload asks for file selection again.

Retry checks saved history before dispatch and clears acknowledged content while
keeping newer edits/files. Composition becomes available after initial draft
recovery. A lost stream clears Working/Stop controls; reopen history to inspect
saved results. Sign-out removes recovery before the page unloads.

Isolated regression checks (no production credentials or provider calls):

```sh
npm ci --ignore-scripts
npx playwright install --with-deps chromium
npm run test:offline
npm run test:browser
```

The [GitHub token refresh through OpenBao](operations/README.md#github-token-refresh-through-openbao)
repair adds private token entry, scoped vault storage and DeepCode launcher
retrieval. Its live installation and credential entry are tracked separately
from source verification in [the build record](docs/build-status.md).

Vault/recovery/bridge checks:

```sh
python3 -m unittest discover -s tests/reliability -p 'test_*.py'
node --test tests/reliability/bridge.test.js
# Use skill-lib PR #137 at 46ba3e680c21434dd03e79c0cbf900881829701e:
python3 tests/reliability/check_launcher_compat.py ../skill-launcher
```

[Current source and acceptance gates](docs/build-status.md) and
[proposed merge/deployment/rollback operations](docs/pr122-operations.md) record
the recovery correction. Merge and deployment require explicit owner approval.

The separate `npm test` command targets production acceptance and requires its
documented environment; it is not the isolated regression command above.

The old A0 implementation is deprecated at the owner's request and retained under archive/ for historical inspection and reproducibility. Its retirement does not prohibit building the fresh successor defined by the new specification. This repository remains active.

## DeepSeek GUI handoff

Give DeepSeek [the updated GUI handoff](docs/handoffs/deepseek-gui/START-HERE.md) to repair and complete the ChatGPT-style phone interface. It includes the November 10 audit, fourteen findings with the two context-integrity failures first, portable reproduction witnesses, and the full G01–G15 contract, including a source-backed inspector for the GUI’s own MSDMD. Recheck current source/deployment, preserve working mobile repairs, and close each finding with behavioral evidence.

The [owner's F01/F02 repair directive](docs/handoffs/deepseek-gui/CONTEXT-INTEGRITY-REPAIR.md) requires verifying the latest source before further edits: main already reports audit repairs. Preserve correct behavior and intentional context edits, prove conversation isolation, and show the proposed deployment/restart operation to Erin for separate approval before production changes.

## Builder and VM handoff

Give the builder [the Deep Code handoff](docs/deep-code-vm-handoff.md). Read [AGENTS.md](AGENTS.md) and [the spec](docs/a0-replacement-spec.md); the [source work graph](docs/work-graphs/a0-replacement-spec.json) records the inspected inputs. The assignment continues through a working VM deployment and acceptance, with exact external blockers recorded honestly.

For a new checkout on the VM:

~~~sh
git clone https://github.com/The-Interdependency/a0.git a0
cd a0
git rev-parse HEAD
less docs/deep-code-vm-handoff.md
~~~

Use an existing clean checkout's normal fetch/fast-forward workflow if already cloned; preserve unrelated work. Record the checked-out commit before building. These commands retrieve documentation and do not start an application.

GPT generated; context, prompt Erin Spencer.

## Preserved source

The existing archival change moved the complete previous source tree under [archive/](archive/) without changing its contents. This notice leaves that tree intact.

| Evidence | Exact identity |
| --- | --- |
| Source commit before relocation | `f68304130f66b5afb73dde3352f24d8096bf21b9` |
| Preserved source / archive tree | `573843696f7090e5164488f782e38eaccc5b64bd` |
| Archival relocation commit | `1ff51f3161b04dc7f9cf9921e7ed1a07d6747e47` |
| Preserved tracked files | 909 |

The canonical deterministic export contains 909 tracked files. Its SHA-256 is `8a38e4f147da4ed89f8490b02ef635a9447d70d5b5574fec78f09663203c1706`.

Replit is a separate source/runtime boundary. Its source must be retained and reconciled independently; this notice does not establish Replit parity or hosted shutdown.

## Historical usage

Read [the historical README](archive/README.md) as historical documentation. Preserve the licenses and notices within each source tree. For exact historical analysis, check out the source commit above into an isolated worktree; do not use the old deployment or startup instructions against a live environment.

Verify preservation from a fetched clone:

```sh
git rev-parse f68304130f66b5afb73dde3352f24d8096bf21b9^{tree}
git rev-parse HEAD:archive
```

Both results must equal the preserved tree identity above. Existing commit-pinned references remain historical source references; current-branch consumers must use the preserved path or an explicitly chosen historical commit.

## Retirement boundary

A source archive, GitHub's read-only repository archive flag, and hosted runtime shutdown are separate states. This documentation records source preservation and deprecation only. Database contents, runtime uploads, private checkpoints, credentials, and hosted configuration are outside the tracked-source preservation claim. Keep independent research repositories, shared hosts, and their dependencies intact.

**hmmm:** Replacement implementation and deployment acceptance remain unfinished. Provider-level legacy runtime/data-retention receipts remain separate from this source handoff; repository read-only archival is not a requirement for the active successor workspace.
