# Submit Your First Recipe: Beginner Checklist and Validation Troubleshooting

This guide explains what a Local AI Registry recipe contains, how recipes are tested, and how to check a contribution before opening a pull request.

You do not need a GPU to read the documentation, inspect the repository, or prepare a documentation contribution. A recipe marked as **tested**, however, must come from a real lab run that passes all six gates. A dry-run preview is not a test and does not create a recipe.

## 1. Understand what a recipe is

A recipe describes how to run a particular model on a particular GPU setup. It records:

- the model ID;
- the model weights, pinned to an exact revision;
- an engine profile pinned to its image digest (or the applicable host/build pin);
- settings that differ from the engine profile's defaults;
- the GPU card ID; and
- proof describing the validation run.

**Do not write a recipe by hand or invent proof.** The lab generates a recipe after a successful run. The design documentation explains the registry's source files and the role of each component: [Design](design.md).

## 2. Understand the three evidence types

The registry distinguishes these proof types:

| Type | Meaning |
| --- | --- |
| Tested | The registry lab ran the launch and passed all six gates. |
| Reported | A publisher reported a launch and its results. The registry records the source, but its own lab has not run the six gates for that proof. |
| Legacy | The recipe passed the older load-and-chat acceptance. It still needs a full six-gate run to become a current tested recipe. |

A reported launch can be imported with the repository's reported-import process. A legacy recipe can be converted by running the lab again. Neither should be described as a current six-gate lab pass until that run succeeds. See [Getting more data](data.md).

## 3. Know the six lab gates

A current tested recipe must pass all six gates:

1. **Load:** the server starts and lists the model.
2. **Chat:** the model answers a normal question and finishes its response.
3. **Reasoning:** the reasoning output is returned separately and the model answers a reasoning test.
4. **Tools:** the model calls a test tool with the expected information and uses the tool result in its reply.
5. **Context:** the model recalls a code planted near the end of a long prompt.
6. **Speed:** the model reaches at least 15 tokens per second during the measured decode window.

The lab keeps the full run evidence under `lab/runs/`. The recipe stores a compact proof record.

## 4. First-recipe checklist

Before starting a run, work through this checklist:

- [ ] Read the repository [README](../README.md), [design documentation](design.md), and [data documentation](data.md).
- [ ] Choose the model and identify its exact weights revision.
- [ ] Choose a supported engine profile from `registry/engines/`.
- [ ] Check the profile's `defaults` before choosing any `--set` values.
- [ ] Choose the target GPU card and confirm its ID exists under `registry/cards/`.
- [ ] Check that the chosen engine and weights format are supported for that card. The data guide explains the current format policy; new recipes must not use GGUF.
- [ ] Decide where the run will happen: a supported rented provider or an owner's running endpoint.
- [ ] Check the expected rental price before starting a rented run.
- [ ] Run a dry-run preview and inspect the resolved recipe and launch configuration.
- [ ] Run the actual lab gates when producing a tested recipe.
- [ ] Include the generated recipe and the required evidence in the proposed changes.
- [ ] Run the repository checks and review the complete diff before opening a pull request.

### Preview first: `--dry-run`

The repository documents this preview command:

```sh
python3 lab/lab.py try \
  nvidia/Qwen3.8-27B-NVFP4@482ca0f3832238542f8f5295dde86b5f22711d80 \
  --model qwen3.8-27b \
  --engine vllm \
  --card rtx-pro-6000-blackwell-96gb \
  --set ctx=262144 \
  --dry-run
```

This resolves and prints the proposed recipe and launch configuration. It does **not** start a model, run the six gates, create proof, or write a tested recipe.

Only after reviewing the preview should a contributor consider an actual run. A rented run can incur a charge. The data guide estimates approximately 10–40 minutes on a machine costing about $0.30–$2.50 per hour. Check the provider's current price and expected total before starting; do not assume the example values are a quote.

For an owner's machine, the documented form is:

```sh
python3 lab/lab.py try <repo>@<commit> --model <id> --engine <profile> \
  --card <card-id> --on endpoint --endpoint http://<host>:8000 --gpu "<GPU name>"
```

The endpoint must already be serving the selected model. The same six gates are run against it. Do not expose an unauthenticated model endpoint to the public internet just to run this check.

## 5. Common validation errors and fixes

Run `python3 lab/lab.py check` from the repository root to validate the recipe files. The checker reports the file path followed by the failed rule. The messages below are taken from the current checker and command-line validation in `lab/lab.py`.

| Message or failed rule | What it means | How to fix it |
| --- | --- | --- |
| `not a JSON recipe` | The file cannot be parsed as JSON. | Check commas, quotes, braces, brackets, and trailing commas. |
| `fields [...]` | The recipe has missing or unexpected top-level fields. | Use exactly `model`, `weights`, `engine`, `set`, `card`, and `proof`. |
| `set is not an object` | `set` is not a JSON object. | Use an object, for example `{}` when no settings differ from the profile defaults. |
| `the recipe has no proof` | `proof` is missing, empty, or not a list. | Use proof produced by the appropriate lab or import process; do not invent it. |
| `weights not pinned` | The weights reference is not in the required pinned form. | Use `<owner>/<repo>@<40-character-lowercase-hex-revision>` or the supported `baked-into-image` value. |
| `unknown card <id>` | The card ID cannot be found. | Check the exact card ID and spelling under `registry/cards/`. |
| `path is not recipes/<vendor>/<card>/` | The recipe is in the wrong directory for its card and vendor. | Put it under `registry/recipes/<vendor>/<card>/`. |
| `file name should be ...` | The file name does not match the name derived from the recipe and launch. | Use the expected name printed by the checker. |
| `the proof is not an object` | The first proof entry is not a JSON object. | Check that the first item in `proof` is an object. |
| `the proof's gates are not a string` | The proof's `gates` field has the wrong type. | Store the gate names as a space-separated string. |
| `latest proof lacks a gate` | The proof does not list every gate required for its evidence type. | For a current tested proof, include all six gates from a real passing run. Reported and legacy proofs have their own explicit rules. |
| `expected a key=value setting` | A `--set` argument is missing `=`. | Use `--set key=value`, such as `--set ctx=262144`. |
| `<key> is not a setting of <profile>` | The setting is not defined in the selected profile's defaults. | Inspect `registry/engines/<profile>.json` and use a supported setting. |
| `weights must be <repo>@<40-hex revision>` | The command's weights argument is not pinned to a full revision. | Supply the repository and full 40-character lowercase hexadecimal revision. |
| `<N> KV tokens on <N> GB: a setup over 8 GB needs at least 131072 (raise ctx or seqs)` | The setup has fewer than 131,072 KV tokens even though it uses more than 8 GB of GPU memory. | Increase `ctx` or `seqs` after checking the engine profile and available GPU memory. The checker reports the actual token and memory values. |
| `<N> bytes` | The recipe file's actual size is shown, and it exceeds the 1,024-byte maximum. | Keep the recipe JSON compact. Full run evidence belongs in `lab/runs/`, not in the recipe file. |

Some validation rules depend on the proof type. For example, a reported proof must name its source, while a legacy proof is checked against the older load-and-chat requirement. Do not copy an error message into a guide or issue comment unless it matches the current source.

## 6. Know where files belong

The main paths are:

- `registry/cards/` — GPU card definitions.
- `registry/engines/` — engine profiles and their defaults.
- `registry/launches/` — frozen launch configurations.
- `registry/recipes/` — generated recipe files.
- `lab/runs/` — full lab run evidence.
- `docs/` — project documentation.

A recipe is generated by `lab/lab.py try` after a passing run. A reported launch follows the separate `lab/import_reported.py` process described in [Getting more data](data.md). Do not manually create a JSON file and claim that it is a tested recipe.

## 7. Run the repository checks

From the repository root, run:

```sh
make check
```

This runs the lab unit tests, recipe validation, catalog and hardware checks, plugin export and release checks, and SDK tests. It does not rent a GPU or run new model acceptance gates.

The repository also provides:

```sh
make check-submission
```

This is a broader check of a proposed commit. It expects a clean checkout and a valid base reference (by default `origin/main`), then runs the bundle, app, change and image-trust checks, and the website build. Follow the Makefile and CI instructions if this check is needed for the contribution.

If a check fails, read the first relevant error, identify the file or rule it names, fix that specific problem, and rerun the check. Do not hide a failure or claim a check passed if it was not run.

## 8. Open a pull request

When the agreed change is ready:

1. Fork the repository.
2. Create a separate branch from the upstream `main` branch.
3. Make only the changes required for the agreed issue.
4. Review the complete diff and check that no unrelated files changed.
5. Run the checks available in your environment and record which ones passed.
6. Commit the changes to your fork.
7. Open a pull request against `sybil-solutions/local-ai-registry`'s `main` branch.
8. Explain what the contribution adds and list the checks you actually ran.

Do not claim that GPU acceptance was run if you only ran a dry-run or documentation checks.

## Final checklist

- [ ] I understand the difference between tested, reported, and legacy evidence.
- [ ] I did not confuse `--dry-run` with a passing lab run.
- [ ] I used a real pinned model revision, supported engine profile, and valid card ID.
- [ ] I did not invent or manually claim proof.
- [ ] I checked the validation rules and internal links against the repository.
- [ ] I ran the checks I could run and reported their results honestly.
- [ ] I reviewed the full pull request diff and kept it within the agreed scope.
