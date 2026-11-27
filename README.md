# md2xwiki

Compile Markdown to native `xwiki/2.1` and publish it to explicit XWiki
destinations. Use the CLI locally or run the container from GitHub Actions.

## Markdown page names

Every page file needs YAML front matter:

```markdown
---
pageName: "a. Artifacts"
---
# Artifacts

This is the page content.
```

The complete header is metadata and is **never published**. For tree publishing,
`pageName` is the exact raw XWiki space name, including spaces and literal dots.
The filename and folder name do not determine the destination.

A file containing only its header, with an empty/whitespace body, preserves the
existing page's content, syntax and title. If that page is missing, it is created
empty. Do not omit the file: a header-only file supplies the page's name even
when there is no replacement content.
Its owned attachments are retained too, even with pruning enabled.

Existing titles are preserved when replacing a body. Newly created pages use
`pageName` as their title. Objects, ACLs, comments, translations and parent
metadata are never included in page PUT bodies.

## Tree hierarchy

Each node folder must contain `index.yaml`:

```yaml
pageText: Overview.md
children:
  - Artifacts.md
  - Prototype
```

`pageText` points to the Markdown file for that node. `children` is a list of
Markdown leaf files and/or folders. Each listed folder has its own mandatory
`index.yaml`, with the same format. Only declared pages are published; unlisted
files/folders are not discovered automatically. Paths are relative to the
index's folder, cannot escape the source tree, and cannot use symlinks.

For example:

```text
3-evaluation/
  index.yaml               # pageText: Overview.md; children: [Artifacts.md, Prototype]
  Overview.md              # pageName: "3. Evaluation"
  Artifacts.md             # pageName: "a. Artifacts"
  Prototype/
    index.yaml             # pageText: Overview.md; children: [AT-01.md]
    Overview.md            # pageName: "a. Prototype"; header only to preserve its body
    AT-01.md               # pageName: "a.1.Artifact AT-01"
```

These pages map beneath `/view/3.%20Evaluation/`, not beneath `/Main/`.
If the Foundation root is the wiki's Main page, put `pageName: Main` in that
root's Markdown header. That is a source-data choice, not a code special case.

## Push a tree or file

Install locally:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -e ".[test]"
```

Publish a tree beneath a project root:

```bash
.venv/bin/md2xwiki push-tree \
  --root path/to/self-contained-tree \
  --project-root https://wiki.example.org/xwiki/wiki/docs/view
```

Publish one file to an exact page URL:

```bash
.venv/bin/md2xwiki push-file \
  --file path/to/standalone.md \
  --destination 'https://wiki.example.org/xwiki/wiki/docs/view/3.%20Evaluation/a.%20Prototype/a.1.Artifact%20AT-01/'
```

For `push-file`, the destination URL is authoritative even if the source filename
or `pageName` differs; the header still supplies the initial title. Both commands
create missing pages and use the same compiler, guarded sync and read-back logic.
Targets are nested/nonterminal `WebHome` documents; a final `/WebHome` in the
destination URL is optional.
They accept `--dry-run`, `--output`, `--deployment-id` and explicit `--overwrite`.
Only `push-tree` accepts `--prune`. Normal file publishing cannot delete children.

Default deployment IDs are stable per operation/destination. Tree and standalone
file deployments use different IDs; a root already owned by a different
deployment is a conflict, not silently reassigned. To intentionally share
ownership, pass the same `--deployment-id`; file pushes still retain tree children.

For configured publishing, `xwiki.toml` selects source roots and their shared
project URL. Roots can link to one another when compiled together.

```toml
[xwiki]
project_root = "https://wiki.example.org/xwiki/wiki/docs/view"
source = "docs/xwiki"
layout = "yaml"
deployment_id = "example-docs"

[[roots]]
source = "handbook"
```

This configuration reads `docs/xwiki/handbook/index.yaml` relative to the
TOML file. Use a stable deployment ID for repeated publishing.

Older `layout = "markdown"` configurations remain readable for compatibility,
but new trees use `layout = "yaml"`.

## Prepare a temporary smoke test

The sample fixture lives in `tests/fixtures/smoke`. Copy it into a separate
run directory using a disposable page named `test` on the target wiki.

```bash
.venv/bin/md2xwiki prepare-test --output build/smoke \
  --fixture tests/fixtures/smoke \
  --destination https://wiki.example.org/xwiki/wiki/docs/view/test/
```

The command prints the generated run directory. Use its `xwiki.toml` with
`pipeline` and keep its output for retries and cleanup. The pipeline writes
to the selected `test` page. Coordinate with others who may be using the page.

```bash
run=$(cat build/smoke/latest-test.txt)
.venv/bin/md2xwiki pipeline --config "$run/xwiki.toml" --output "$run/output"
.venv/bin/md2xwiki cleanup --config "$run/xwiki.toml" --output "$run/output"
```

Cleanup uses the same deployment ID and deletes an unchanged page created by
that run when it has no unrelated attachments, descendants, or annotations.
A pre-existing page is backed up before replacement and remains in place.
Previously generated UUID destinations under `Main` still load.

## Authentication and permissions

Supply `XWIKI_USERNAME` and `XWIKI_PASSWORD` only as runtime environment variables
or secure prompts, never build arguments, source files or command-line passwords.
The account needs view/edit/create/attachment rights at the supplied destination;
cleanup and pruning also need delete rights.

The probe discovers public server metadata separately, then verifies the
`xwiki-user` header on the **target wiki's** REST endpoint. The old server-root
check could see an unrelated Main-wiki/Guest context. Guest requests have no
`xwiki-user` header. The new error distinguishes missing authentication from
a real but unexpected user and shows the returned reference for mismatches.
Missing authentication still aborts before publishing writes.

If the reported authenticated reference genuinely belongs to your service
account but differs from its login identifier, set `XWIKI_EXPECTED_USER` to that
exact reference. This cannot turn Guest into an authenticated user.
`md2xwiki probe --config PATH` is read-only and prints the verified identity.
TLS verification stays enabled; no work proxy/mirror/CA settings are configured.

## Container and GitHub Actions

Build the image from this repository with `docker build -t md2xwiki:local .`.
The image runs the same CLI with `md2xwiki` as its entrypoint. For example, from a
documentation repository with a `xwiki.toml` configuration:

```bash
mkdir -p build/xwiki
docker run --rm --user "$(id -u):$(id -g)" \
  --mount "type=bind,source=$PWD,target=/workspace,readonly" \
  --mount "type=bind,source=$PWD/build/xwiki,target=/output" \
  md2xwiki:local build --config /workspace/xwiki.toml --output /output
```

Pull requests run the tests and check the title and commit messages against
Conventional Commits. Require `test` and `release / Conventional Commits` in
the `main` branch ruleset to enforce both checks before merging.

After tests pass on `main`, the shared release workflow calculates the next
version from the commits since the last release. A breaking change bumps major,
`feat` bumps minor, and `fix` or `perf` bumps patch. Each new release publishes
a multi-architecture image to `ghcr.io/<owner>/<repository>` with matching
version and `latest` tags, then creates the GitHub release and Git tag. For
example, Git tag `v1.2.3` corresponds to image tag `1.2.3`. Set the package
visibility or grant the intended repositories read access before consuming the
image.
[Shared release workflow](https://github.com/axillusion/build-tools#semantic-release-semantic-releaseyml)

Call [the reusable XWiki workflow](https://github.com/axillusion/build-tools)
from the repository that holds the Markdown and TOML. Pass the released image
tag or digest. The workflow handles runner setup, credentials, and optional
OpenVPN. Wiki credentials are used only at runtime.

Coordinate writers to the same wiki roots through a GitHub Actions concurrency
group and with anyone publishing locally. XWiki REST has no multi-page
transaction. Retain compilation, backups, and summaries for recovery.

## Safety and supported syntax

Page reads and ownership hashes use REST `rawTitle`, not the rendered `title`.
Rendered titles can contain HTML entities or be derived from a heading when the
stored title is empty. Sending them back as titles causes double escaping and
read-back failures. Raw titles and content are compared exactly; no HTML
unescaping or relaxed content verification is applied.

If an older image failed after saving an escaped title, retain the failure
artifacts and run the updated image with the same configuration/deployment ID.
The pending write is recovered only when the stored page matches its journaled
hash. This prevents another escape layer but does not undo an already-stored
literal `&amp;` title; review the original title in the backup/wiki history
before correcting it. Header-only pages retain empty raw titles, and their
ownership baselines are refreshed without rewriting page content.

All selected pages, links, headers and hierarchy are validated before publishing.
Relative Markdown links use the complete declared source-to-destination map;
directory links resolve to their YAML node. Heading fragments have explicit
GitHub-style anchors. Local images/files become path-hashed attachments; remote
images remain remote. HTTP/HTTPS/mailto links are allowed; unsafe schemes fail.

CommonMark formatting, reference links, tables, nested lists, blockquotes and code
are supported. Bare `<br>`, `<br/>` and `<br />` tags (case-insensitive) become
native XWiki line breaks, including inside table cells; consecutive tags retain
consecutive breaks. This applies to `push-file`, `push-tree` and configured
publishing alike. They are not passed through as HTML. Tags with attributes,
other HTML, and Mermaid/math extensions remain explicit errors. Line-break tags
in code or escaped Markdown remain literal. Literal XWiki-looking text is
escaped; macro-looking code uses safe verbatim blocks.

Reserved per-root manifests retain ownership hashes and pending operations.
Adopted existing content is backed up before replacement. Drift on replaceable
managed content fails unless deliberately overridden; header-only pages never
replace human content. Corrupt/out-of-scope/foreign manifests fail closed.
Interrupted operations reconcile by read-back, with local bootstrap journals
before creating roots. Unchanged reruns do not mutate resources or ownership.
Pruning touches only unchanged, owned removed resources, never roots or pages
with unrelated descendants/attachments/objects/comments/translations.

```bash
.venv/bin/python -m pytest
.venv/bin/md2xwiki build --config xwiki.toml --output build/xwiki
.venv/bin/md2xwiki check --config xwiki.toml
.venv/bin/md2xwiki sync --config xwiki.toml --dry-run
```
