# Public documentation setup and review

This repository publishes the Netspelunker organization profile and a conceptual architecture diagram. Review and publication are local documentation tasks: there is no runtime service to start, no container to build, and no private system to contact.

## Prerequisites

- Git with the `switch` command.
- Python 3 with the standard library. The checks use `re`, `sys`, `pathlib`, `urllib.parse`, and `xml.etree.ElementTree` only.
- A Markdown preview, such as VS Code, and a browser for the SVG.
- A GitHub account that can push a branch and open a pull request against the public repository.

Do not configure credentials, private repository access, or environment-specific values for these steps. The workflow uses `permissions: contents: read` and no repository secrets.

## 1. Prepare the checkout

### Prerequisites

Git is installed and the public repository is reachable.

### Commands

```bash
git clone https://github.com/netspelunker/.github
cd .github
git switch -c docs/public-profile-refresh
git status
```

### Expected output

The clone completes, `cd` succeeds, and `git switch` reports the new branch. `git status` shows a clean working tree on `docs/public-profile-refresh`.

### Failure symptoms

- The clone reports that the repository does not exist or asks for credentials: confirm the URL and that the repository is public. Stop rather than supplying private credentials.
- The destination directory already exists: reuse that checkout only after confirming its remote and working-tree state, or clone into a different parent directory.
- The branch already exists: choose another descriptive branch name.
- `git status` shows unrelated changes: stop and preserve them. Do not discard another contributor's work.

### Stop conditions and rollback

Stop if the checkout is not clean or the repository cannot be reached anonymously. Remove only the new local checkout if you created it for this review; do not delete an existing working tree.

## 2. Preview the public surface

### Prerequisites

The checkout is on the review branch.

### Commands

1. Open `profile/README.md` in a Markdown preview. In VS Code, open the file and press `Ctrl+Shift+V`, or use **Markdown: Open Preview to the Side**.
2. Open `profile/assets/architecture.svg` directly in a browser. From a desktop file manager, open the file with the browser; no local web server is needed.
3. Confirm that the preview renders the diagram from `assets/architecture.svg` and that the diagram labels match the SVG text.

`python3 -m http.server` is not needed and should not be used for this review.

### Expected output

The profile renders as a normal document with the architecture image visible. The SVG opens as a standalone image with eight labeled responsibilities and directional arrows. No link requests a private resource.

### Failure symptoms

- A broken image indicates a wrong relative path or a missing SVG. Check that `profile/assets/architecture.svg` exists and that the profile image target is `assets/architecture.svg`.
- Raw Markdown syntax appears in the preview: the preview is not in Markdown mode, or the file extension is wrong.
- The SVG shows XML errors: run the SVG check in step 3 before editing further.

### Stop conditions and rollback

Stop if the diagram is unreadable, if a label exposes operational detail, or if the preview requires network access. Discard local documentation edits with ordinary editor undo; do not reset the branch.

## 3. Run the public checks locally

### Prerequisites

Run every command from the repository root. The commands are read-only and use only the Python standard library.

### Commands

The workflow runs these three programs in order. They are reproduced here so the same checks can be run without GitHub Actions. If a check changes, update the workflow and this document in the same pull request.

#### Markdown relative links

````bash
python3 - <<'PY'
import re
import sys
from pathlib import Path
from urllib.parse import unquote

ROOT = Path.cwd().resolve()
INLINE = re.compile(r"!?\[[^\]\n]*\]\(\s*(<[^>\n]*>|[^)\s]+)")
REFERENCE = re.compile(r"^\s{0,3}\[[^\]\n]+\]:\s*(<[^>\n]*>|\S+)")
HTML_ATTR = re.compile(r"<(?:a|img)\b[^>]*?\b(?:href|src)\s*=\s*([\"'])(.*?)\1", re.I)
CODESPAN = re.compile(r"`[^`\n]*`")

failures = []
checked = 0
files = 0

def targets(text):
    fenced = False
    fence = ""
    for number, line in enumerate(text.splitlines(), 1):
        stripped = line.lstrip()
        if fenced:
            if stripped.startswith(fence):
                fenced = False
            continue
        if stripped.startswith("```") or stripped.startswith("~~~"):
            fenced = True
            fence = stripped[:3]
            continue
        line = CODESPAN.sub("", line)
        for match in INLINE.finditer(line):
            yield number, match.group(1)
        match = REFERENCE.match(line)
        if match:
            yield number, match.group(1)
        for match in HTML_ATTR.finditer(line):
            yield number, match.group(2)

for md in sorted(ROOT.rglob("*.md")):
    if ".git" in md.parts:
        continue
    files += 1
    text = md.read_text(encoding="utf-8")
    for number, raw in targets(text):
        target = raw.strip()
        if target.startswith("<") and target.endswith(">"):
            target = target[1:-1].strip()
        if not target or target.startswith("#") or target.startswith("//"):
            continue
        if re.match(r"^[A-Za-z][A-Za-z0-9+.-]*:", target):
            continue
        path_part = unquote(target.split("#", 1)[0].split("?", 1)[0])
        if not path_part:
            continue
        checked += 1
        base = ROOT if path_part.startswith("/") else md.parent
        candidate = (base / path_part.lstrip("/")).resolve()
        try:
            candidate.relative_to(ROOT)
        except ValueError:
            failures.append(f"{md.relative_to(ROOT)}:{number}: target leaves the repository: {raw}")
            continue
        if not candidate.exists():
            failures.append(f"{md.relative_to(ROOT)}:{number}: missing target: {raw}")

if files == 0:
    print("Markdown relative links: FAIL (no Markdown files found)")
    sys.exit(1)
if failures:
    print("\n".join(failures))
    print(f"Markdown relative links: FAIL ({len(failures)} of {checked} targets)")
    sys.exit(1)
print(f"Markdown relative links: OK ({checked} targets in {files} files)")
PY
````

#### SVG safety

```bash
python3 - <<'PY'
import re
import sys
import xml.etree.ElementTree as ET
from pathlib import Path

ROOT = Path.cwd().resolve()
URL_IN_VALUE = re.compile(r"url\(\s*(['\"]?)([^)'\"]+)\1\s*\)", re.I)
failures = []
files = 0

for svg in sorted(ROOT.rglob("*.svg")):
    if ".git" in svg.parts:
        continue
    files += 1
    name = svg.relative_to(ROOT)
    try:
        root = ET.parse(svg).getroot()
    except ET.ParseError as error:
        failures.append(f"{name}: not well-formed XML: {error}")
        continue
    for element in root.iter():
        tag = str(element.tag).rsplit("}", 1)[-1].lower()
        if tag == "script":
            failures.append(f"{name}: script element is not allowed")
        for attr, value in element.attrib.items():
            local = attr.rsplit("}", 1)[-1].lower()
            if local.startswith("on"):
                failures.append(f"{name}: event-handler attribute {local} is not allowed")
            if local == "href" and not value.strip().startswith("#"):
                failures.append(f"{name}: external href is not allowed")
            for match in URL_IN_VALUE.finditer(value):
                reference = match.group(2).strip()
                if not reference.startswith("#"):
                    failures.append(f"{name}: external url() reference is not allowed")
        if tag == "style":
            body = "".join(element.itertext())
            if "@import" in body.lower():
                failures.append(f"{name}: CSS @import is not allowed")
            for match in URL_IN_VALUE.finditer(body):
                reference = match.group(2).strip()
                if not reference.startswith("#"):
                    failures.append(f"{name}: external CSS url() reference is not allowed")

if files == 0:
    print("SVG safety: FAIL (no SVG files found)")
    sys.exit(1)
if failures:
    print("\n".join(failures))
    print(f"SVG safety: FAIL ({len(failures)} issue(s) in {files} files)")
    sys.exit(1)
print(f"SVG safety: OK ({files} files)")
PY
```

#### Disclosure scan

```bash
python3 - <<'PY'
import re
import sys
from pathlib import Path

ROOT = Path.cwd().resolve()

rules = [
    (
        "private IPv4 address",
        re.compile(
            r"(?<![\d.])(?:10\.\d{1,3}\.\d{1,3}\.\d{1,3}"
            r"|172\.(?:1[6-9]|2\d|3[01])\.\d{1,3}\.\d{1,3}"
            r"|192\.168\.\d{1,3}\.\d{1,3}"
            r"|100\.(?:6[4-9]|[7-9]\d|1[01]\d|12[0-7])\.\d{1,3}\.\d{1,3})"
            r"(?![\d.])"
        ),
    ),
    ("Kubernetes API port", re.compile(":" + "6443" + r"(?!\d)")),
    ("application service port", re.compile(":" + "8123" + r"(?!\d)")),
    (
        "private DNS suffix",
        re.compile(
            r"\." + r"(?:" + "internal" + "|" + "lan" + "|" + "home" + r"\." + "arpa" + r")(?![\w-])",
            re.I,
        ),
    ),
    ("proposed tenant identifier", re.compile(r"(?<![\w-])" + "b" + "qb" + r"(?![\w-])", re.I)),
    ("private product name", re.compile(r"(?<![\w-])" + "tw" + "enty" + r"(?![\w-])", re.I)),
    ("tenant namespace prefix", re.compile(r"(?<![\w-])" + "ten" + "ant" + "-", re.I)),
    (
        "private key header",
        re.compile("-" * 5 + "BEGIN " + r"[A-Z0-9 ]*PRIVATE KEY(?: BLOCK)?" + "-" * 5),
    ),
    (
        "private repository URL",
        re.compile(
            r"github\.com/" + "netspelunker/" + r"(?!\.github(?:[/#?\s)\]\"',;:]|$))[A-Za-z0-9_.-]+",
            re.I,
        ),
    ),
]

vendor_terms = ["net" + "bird", "infis" + "ical", "opn" + "sense", "prox" + "mox", "ta" + "los"]
hostname = re.compile(
    r"\b(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+(?:[a-z]{2,63})\b"
    r"|\b[a-z][a-z0-9]*(?:-[a-z0-9]+)+\b",
    re.I,
)
file_extensions = (".md", ".yml", ".yaml", ".svg", ".json", ".py", ".txt")

def vendor_hostname(line):
    low = line.lower()
    if not any(term in low for term in vendor_terms):
        return False
    for match in hostname.finditer(line):
        if not match.group(0).lower().endswith(file_extensions):
            return True
    return False

failures = []
files = 0
for path in sorted(ROOT.rglob("*")):
    if not path.is_file() or ".git" in path.parts:
        continue
    files += 1
    try:
        text = path.read_text(encoding="utf-8")
    except UnicodeDecodeError:
        failures.append(f"{path.relative_to(ROOT)}: file is not UTF-8 text")
        continue
    for number, line in enumerate(text.splitlines(), 1):
        for label, pattern in rules:
            if pattern.search(line):
                failures.append(f"{path.relative_to(ROOT)}:{number}: {label}")
        if vendor_hostname(line):
            failures.append(f"{path.relative_to(ROOT)}:{number}: private access vendor beside a hostname")

if failures:
    print("\n".join(failures))
    print(f"Disclosure scan: FAIL ({len(failures)} issue(s) in {files} files)")
    sys.exit(1)
print(f"Disclosure scan: OK ({files} files)")
PY
```

### Expected output

Each command exits with status `0` and prints a success line:

```text
Markdown relative links: OK (a target count in a file count)
SVG safety: OK (1 files)
Disclosure scan: OK (a file count)
```

The counts depend on the current tree. The SVG count is `1` while this repository contains one diagram.

### Failure symptoms

- A Markdown failure prints `path:line: missing target: ...` or `target leaves the repository: ...` and exits `1`.
- An SVG failure prints the file and the reason: malformed XML, a script element, an event-handler attribute, an external `href`, or an external `url()` reference. It exits `1`.
- A disclosure failure prints `path:line: category` without reproducing the matching text, then exits `1`.
- A missing Python interpreter prints `python3: command not found`. Install Python 3 and rerun.

### Stop conditions and rollback

Stop on any nonzero exit. Do not bypass a check, remove a file to silence it, or change the workflow to accept the finding. Fix the source or the diagram. If a check is wrong, change the check and the matching local copy in the same pull request. Rollback is a normal edit to the branch; no generated state exists.

## 4. Review the disclosure checklist

### Prerequisites

The complete diff is available and the three automated checks pass.

### Commands

1. Run `git diff main...HEAD` and read every changed line, including prose, code, comments, and SVG text.
2. Apply the same disclosure rules as the canonical private documentation policy. The public copy of the checklist is:

- credentials, secrets, or tokens;
- sensitive usernames;
- private domains;
- IP addresses or private network ranges when unnecessary;
- ports;
- hostnames;
- exact management paths;
- secret backends;
- recovery credentials;
- tunnel identifiers;
- cloud account identifiers;
- deployment targets;
- sensitive version information;
- detailed attack surface;
- internal workflow secrets;
- private repository URLs presented as if they were public resources.

3. Inspect the rendered diff as well as the automated result. The workflow recognizes specific patterns; it does not replace a careful review for operational detail expressed in ordinary prose.

### Expected output

No changed line contains any item from the checklist. The public profile remains understandable to a reader who has no access to private repositories.

### Failure symptoms

- A changed line names a private host, address, port, tenant, repository, credential, or recovery path: remove or generalize it before publication.
- A public statement depends on a private document to make sense: rewrite the public statement to stand on its own.
- The automated scan passes but the prose still describes an operational path: treat the manual finding as authoritative and stop.

### Stop conditions and rollback

Stop if any checklist item is present and cannot be removed without changing the intended public message. Revise the branch, rerun the three checks, and repeat this review. Do not merge with a known disclosure.

## 5. Publish through a reviewed pull request

### Prerequisites

The working tree contains only the intended public documentation changes, all three checks pass, and the disclosure review is complete.

### Commands

```bash
git diff --check
git status --short
git add README.md SECURITY.md docs/setup.md .github/workflows/validate.yml profile/README.md profile/assets/architecture.svg
git diff --cached
git commit -m "docs: refresh public profile and checks"
git push -u origin docs/public-profile-refresh
```

Open a pull request against `main`. Use a merge commit when merging so the revert target is a single, explicit merge commit. Do not push directly to `main` and do not merge before the required review and the `Validate public documentation` workflow passes.

### Expected output

The branch is pushed, the pull request shows the six changed paths, and the public workflow reports the three checks as successful. The merge commit appears on `main`.

### Failure symptoms

- `git diff --check` reports whitespace errors: fix them and rerun.
- The push is rejected because the branch is behind or protected: fetch and rebase the branch on the current `main`, rerun the checks, and push again.
- A required check fails after the pull request is opened: fix the source on the same branch. Do not merge.
- The pull request includes an unexpected file: stop and remove it from the commit before merging.

### Stop conditions and rollback

Stop if review approval is missing, a required check fails, or the diff contains private operational detail. Close the pull request or push a corrective commit to the same branch. Do not force-push `main`.

## 6. Verify the public organization view

### Prerequisites

The pull request is merged to `main` and the merge commit SHA is recorded from the pull request page or from `git log` on `main`.

### Commands

1. Open a private or incognito browser window so no GitHub session is active.
2. Visit https://github.com/netspelunker.
3. Confirm the organization profile shows the updated heading and description.
4. Confirm the architecture image loads and the eight responsibility labels are readable.
5. Follow the public links in the profile and repository README. Confirm none requests a private resource or returns an authorization error.

### Expected output

The signed-out page shows the merged profile, the diagram renders from the public repository, and every public relative link resolves. The page exposes no host, address, port, tenant identifier, private repository URL, or recovery procedure.

### Failure symptoms

- The previous profile still appears: confirm the merge landed on the default branch, reload, and check the repository's public default branch. GitHub may briefly serve cached organization content.
- The image is broken: confirm `profile/assets/architecture.svg` is present on `main` and that the profile target is `assets/architecture.svg`.
- A link requires sign-in: remove it from the public text or replace it with a public repository-relative target. Do not publish a private link in place of it.

### Stop conditions and rollback

If private content is visible, revert immediately using the procedure below. Do not attempt to edit the rendered page or delete repository history.

## 7. Roll back a published change

### Prerequisites

The merge commit SHA from step 6 is available, the local `main` is clean, and the revert will be published through a reviewed pull request.

### Commands

```bash
git switch main
git pull --ff-only
git switch -c revert/public-profile-refresh
git revert -m 1 <merge-commit-sha>
git push -u origin revert/public-profile-refresh
```

Replace `<merge-commit-sha>` with the merge commit recorded in step 6. Open a pull request from `revert/public-profile-refresh` to `main`, run the three checks, and merge it with a merge commit.

### Expected output

The revert commit reverses the documentation change. The follow-up pull request shows only the reverted paths, the public checks pass, and the signed-out organization view returns to the previous public content.

### Failure symptoms

- `git revert` reports a conflict: stop and resolve it with a reviewer. Do not force the revert or reset the branch.
- `git pull --ff-only` fails: the local `main` has diverged. Stop and reconcile it through a normal review; do not rewrite `main`.
- The revert pull request contains unrelated files: discard the branch and restart from a clean `main`.

### Stop conditions and rollback of the rollback

Stop if the revert cannot be represented as a normal reviewed commit or if private content remains visible. To restore the reverted documentation, revert the revert commit through another reviewed pull request. Never use `git reset --hard` or a force push against `main`.
