This page documents a repeatable workflow to generate and refine Slicer release notes using:

* GitHub's automatically generated release notes
* Simple preprocessing scripts
* Manual curation in HackMD
* Final publication on the Slicer Forum at https://discourse.slicer.org/ in the [Release Notes](https://discourse.slicer.org/c/announcements/release-notes/18) category

The process is intended to be:

* Scriptable and diffable (using a local git repo)
* Transparent and reviewable by core developers
* Consistent across releases

---

## Prerequisites

Make sure you have:

* `git`
* `bash`
* `sed`
* [`ack`](https://beyondgrep.com/)
* `python3`
* `python-slugify` Python package (for the heading update script)
* `jq` (for extension metadata extraction)

You will also need:

- Permissions to create or edit releases in the [`Slicer/Slicer`](https://github.com/Slicer/Slicer) repository (for generating GitHub release notes)
- HackMD access for collaborative editing (or an equivalent shared editor used by the core team)
- Permissions to create and edit posts on the [Slicer Discourse](https://discourse.slicer.org/) for publishing the final release notes

---

## 1. Create a working directory

```bash
X=<major-version>
Y=<minor-version>
Z=<patch-version>

WORK_DIR=~/slicer-release-notes
mkdir -p "$WORK_DIR"

SLICER_RELEASE_NOTES="$WORK_DIR/slicer-${X}.${Y}-notes.md"
SLICER_RELEASE_NOTES_GROUPED="$WORK_DIR/slicer-${X}.${Y}-grouped-notes.md"
```

Initialize a small local git repository to track each transformation step:

```bash
cd "$WORK_DIR"

git init

touch "$SLICER_RELEASE_NOTES" "$SLICER_RELEASE_NOTES_GROUPED"
git add "$SLICER_RELEASE_NOTES" "$SLICER_RELEASE_NOTES_GROUPED"
git commit -m "Initialize empty release notes"
```

Using git here makes the process auditable and easy to refine.

---

## 2. Generate base notes from GitHub

1. Go to the Slicer tags page:

   * https://github.com/Slicer/Slicer/tags

2. Click **"Create release"** for the release tag you are generating the release notes for (e.g. `vX.Y.Z`).

3. In the release creation page:

   * Set the **"Previous tag"** to the last stable or relevant tag.
   * Click **"Generate release notes"**.
   * See GitHub documentation:
     [https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes)

3. Copy the generated content into:

   ```bash
   # Paste into this file using your editor
   $SLICER_RELEASE_NOTES

   git add "$SLICER_RELEASE_NOTES" "$SLICER_RELEASE_NOTES_GROUPED"
   git commit -m "Add GitHub-generated release notes"
   ```

At this point, `$SLICER_RELEASE_NOTES` contains the raw GitHub release notes.

---

## 3. Pre-process and group entries

Use the **Pre-processing script** (see [Pre-processing scripts](#pre-processing-scripts) below) to:

* Group entries by commit prefix (`ENH`, `PERF`, `BUG`, `DOC`, `COMP`, `STYLE`)
* Separate bot contributions (`slicerbot`, `dependabot`, `slicer-app`)
* Leave uncategorized items in a dedicated section for manual review

Run:

```bash
# Assumes the script uses $SLICER_RELEASE_NOTES and $SLICER_RELEASE_NOTES_GROUPED
# as defined above.
# After running, $SLICER_RELEASE_NOTES_GROUPED will contain grouped sections.

git add "$SLICER_RELEASE_NOTES" "$SLICER_RELEASE_NOTES_GROUPED"
git commit -m "Pre-process and group release notes"
```

---

## 4. Clean up usernames and PR references

### Remove `by @username`

To avoid noisy attributions:

```bash
sed -E -i 's/ by @[[:alnum:]_-]+//g' "$SLICER_RELEASE_NOTES_GROUPED"

git add "$SLICER_RELEASE_NOTES_GROUPED"
git commit -m "Remove contributor handles from grouped notes"
```

*(Git history and PRs already preserve authorship.)*

### Normalize PR references

Turn plain PR URLs into labeled links:

```bash
sed -E -i \
  's#in (https://github.com/Slicer/Slicer/pull/)([0-9]+)#([PR-\2](\1\2))#g' \
  "$SLICER_RELEASE_NOTES_GROUPED"

git add "$SLICER_RELEASE_NOTES_GROUPED"
git commit -m "Normalize PR references"
```

---

## 5. Collect Extension changes

Use the `ExtensionsIndex` repository to summarize **new**, **renamed**, and **removed** extensions and append this information to the grouped notes.


```bash
git clone https://github.com/Slicer/ExtensionsIndex "$WORK_DIR/ExtensionsIndex"
cd "$WORK_DIR/ExtensionsIndex"

# Set SINCE_DATE to the previous stable release date (or another cutoff)
SINCE_DATE=2025-03-02

# Append Extensions section header
printf "\n## Extensions\n\n" >> "$SLICER_RELEASE_NOTES_GROUPED"

# Generate extension changes summary and append to release notes
./collect-extension-changes.sh "$SINCE_DATE" >> "$SLICER_RELEASE_NOTES_GROUPED"

cd "$WORK_DIR"
git add "$SLICER_RELEASE_NOTES_GROUPED"
git commit -m "Append Extensions section"
```

The `collect-extension-changes.sh` script prints:

* `### Extensions added`
* `### Extensions renamed`
* `### Extensions removed`

See [Collect Extension Changes](#collect-extension-changes) for the script content and behavior.

---

## 6. Manually categorize and refine

Using `$SLICER_RELEASE_NOTES_GROUPED` as a starting point:

1. Map entries into the proposed categories (see [Release Note Categories](#release-note-categories)).
2. Rewrite bullet points for clarity and user-facing language where useful.
3. Keep technical details (e.g., PR links, module names), but avoid overloading with noise.

After organizing:

```bash
git add "$SLICER_RELEASE_NOTES" "$SLICER_RELEASE_NOTES_GROUPED"
git commit -m "Manually categorized release notes"
```

---

## 7. Collaborate in HackMD

Once the notes are structured:

1. Create a new HackMD document, similar to:

   * Example: previous Slicer release HackMD ([here](https://hackmd.io/Kq----fqRE-HiMgah6GoFQ))

2. Paste the curated content (preferably from `$SLICER_RELEASE_NOTES_GROUPED`).

3. Share the document with core developers for review and edits.

This step enables asynchronous collaboration before final publication.

---

## 8. Prepare headings for Discourse

Discourse uses specific heading IDs when generating anchor links.
Use the heading update script to convert `##` / `###` markdown headings into stable HTML headings with explicit IDs.

```bash
"$WORK_DIR"/update-changlog-headings.py "$SLICER_RELEASE_NOTES_GROUPED"
```

This will:

* Write an updated file (`*.updated` by default)
* Print a table of contents mapping titles to their anchors

Adjust the final content as needed, then:

```bash
git add "$SLICER_RELEASE_NOTES_GROUPED"*
git commit -m "Update headings for Discourse compatibility"
```

---

## 9. Publish on Discourse

Create a Discourse topic similar to:

* **Main topic**: `Slicer X.Y: Summary, Highlights, and Changelog`
* **Replies**:

  * `Changelog: X.Y.0` for the main release
  * `Changelog: X.Y.Z` for patch releases

Example structure:

* Main post:

  * Table of Content
  * Summary
  * Highlights

* Replies:

  * Detailed changelog for each version (use the processed grouped notes)

Use the Discourse-compatible headings and anchors produced earlier for clean navigation.

---

## Pre-processing scripts

### Group GitHub-generated notes by type

This script processes the GitHub-generated release notes and groups entries based on conventional commit-style prefixes:

* `ENH`: Improvements
* `PERF`: Performance
* `BUG`: Fixes
* `DOC`: Documentation
* `COMP`: Compilation
* `STYLE`: Style

It also separates entries involving bots and leaves unmatched items in an **Uncategorized** section for manual review.

```bash
notes="${SLICER_RELEASE_NOTES}"
notes_grouped="${SLICER_RELEASE_NOTES_GROUPED}"

declare -A types=(
  ["ENH"]="Improvements"
  ["PERF"]="Performance"
  ["BUG"]="Fixes"
  ["DOC"]="Documentation"
  ["COMP"]="Compilation"
  ["STYLE"]="Style"
)

(
for type in ENH PERF BUG DOC STYLE COMP; do
  echo "#------------------------------------------------------------------------------"
  echo "# ${types[${type}]}"
  echo
  ack "${type}:" "${notes}" \
    | ack -v "@(slicerbot|dependabot|slicer-app)" \
    | sed -E "s/\* ${type}: /\* /"
  echo
done

echo "#------------------------------------------------------------------------------"
echo "# Uncategorized"
echo
ack -v "(ENH|PERF|BUG|DOC|COMP|STYLE):" "${notes}" \
  | ack -v "@(slicerbot|dependabot|slicer-app)"
echo

echo "#------------------------------------------------------------------------------"
echo "# slicerbot"
echo
sed -E "s/\* (ENH|PERF|BUG|DOC|COMP|STYLE): /\* /" "${notes}" \
  | ack "@slicerbot"
echo

echo "#------------------------------------------------------------------------------"
echo "# slicer-app"
echo
sed -E "s/\* (ENH|PERF|BUG|DOC|COMP|STYLE): /\* /" "${notes}" \
  | ack "@slicer-app"
echo

echo "#------------------------------------------------------------------------------"
echo "# dependabot"
echo
ack "@dependabot" "${notes}" \
  | sed -E "s/\* (ENH|PERF|BUG|DOC|COMP|STYLE): /\* /"
echo

) > "${notes_grouped}"
```

Adjust patterns as conventions evolve (e.g., if new prefixes or bots appear).

---

## Release Note Categories

### Example: Patch release

```text
* Improvements
* Fixes
* Build-system
* Dependencies
* Documentation
```

### Example: Major/minor release

```text
* Core
  * Performance
  * Features
  * Fixes
  * Application
  * Extensions
  * DICOM
  * CLI
  * Scripting
  * Internationalization / Localization
  * Installation
  * IO
  * Rendering and display
  * Registration
  * MRML
  * UI customization
  * API updates
  * Documentation
* New Modules
* Improved Modules
* Infrastructure
  * Build system
  * Continuous integration (CI)
  * Release process
  * Platform support
  * Packaging
  * Dependencies
  * Custom Slicer application support
    * Slicer application
    * Build-system
* Extensions
  * New
  * Updated
  * Removed
```

Use these as templates; tailor per release.

---

## Scripts

### Update Changelog Headings

Create a Python virtual environment and install `python-slugify`:

```bash
python3 -m venv "$WORK_DIR/venv"
source "$WORK_DIR/venv/bin/activate"
pip install python-slugify
```

Create the script:

```bash
cat << 'EOF' > "${WORK_DIR}/update-changlog-headings.py"
#!/usr/bin/env python3

import re
import sys
from slugify import slugify


def string_to_html_id(input_string: str) -> str:
    return slugify(input_string)


def main():
    if len(sys.argv) < 2:
        print(f"Usage: {sys.argv[0]} INPUT_FILE [OUTPUT_FILE]", file=sys.stderr)
        sys.exit(1)

    input_file = sys.argv[1]
    output_file = sys.argv[2] if len(sys.argv) > 2 else f"{input_file}.updated"

    toc = []

    with open(input_file, "r", encoding="utf-8") as infile, \
         open(output_file, "w", encoding="utf-8") as outfile:
        for line in infile:
            match_h2 = re.match(r"^## (.+)$", line)
            match_h3 = re.match(r"^### (.+)$", line)

            match = None
            level = None

            if match_h2:
                match = match_h2
                level = 2
            elif match_h3:
                match = match_h3
                level = 3

            if match:
                title = match.group(1).strip()
                new_id = string_to_html_id(title.lower())
                new_line = f'<h{level} id="heading--{new_id}">{title}</h{level}>\n'
                outfile.write(new_line)

                if level == 2:
                    toc.append(f"* [{title}](#heading--{new_id})")
                elif level == 3:
                    toc.append(f"  * [{title}](#heading--{new_id})")
            else:
                outfile.write(line)

    print("\n".join(toc))


if __name__ == "__main__":
    main()
EOF

chmod +x "${WORK_DIR}/update-changlog-headings.py"
```

---

### Collect Extension Changes

This script is intended to be run from a local clone of `ExtensionsIndex`.

```bash
cat << 'EOF' > collect-extension-changes.sh
#!/usr/bin/env bash

# Usage:
#   ./collect-extension-changes.sh [SINCE]
#
# Default: since 2025-03-02
# Set SINCE to the previous stable release date (or relevant cutoff).

SINCE="${1:-2025-03-02}"

declare -A ADDED_PATHS
declare -A REMOVED_PATHS
declare -A RENAMED_MAP    # old_name -> new_name

while IFS=$'\t' read -r status path1 path2; do
  case "${status}" in
    A*)
      [[ "${path1}" == *.json ]] || continue
      [[ "${path1}" == */* ]] && continue
      name="$(basename "${path1}" .json)"
      ADDED_PATHS["$name"]="${path1}"
      ;;
    D*)
      [[ "${path1}" == *.json ]] || continue
      [[ "${path1}" == */* ]] && continue
      name="$(basename "${path1}" .json)"
      REMOVED_PATHS["$name"]="${path1}"
      ;;
    R*)
      [[ "${path1}" == *.json && "${path2}" == *.json ]] || continue
      [[ "${path1}" == */* || "${path2}" == */* ]] && continue

      old_name="$(basename "${path1}" .json)"
      new_name="$(basename "${path2}" .json)"

      RENAMED_MAP["$old_name"]="$new_name"

      unset ADDED_PATHS["$old_name"]
      unset REMOVED_PATHS["$old_name"]
      unset ADDED_PATHS["$new_name"]
      unset REMOVED_PATHS["$new_name"]
      ;;
  esac
done < <(
  git log --after="${SINCE}" \
    --name-status --diff-filter=ADR --pretty=format: \
  | sed '/^$/d'
)

echo "### Extensions added"
if ((${#ADDED_PATHS[@]} == 0)); then
  echo "* None"
else
  for name in "${!ADDED_PATHS[@]}"; do
    json="${ADDED_PATHS[$name]}"

    url=""
    category=""
    tier=""

    if [[ -f "${json}" ]]; then
      url="$(jq -r '.scm_url // .scmurl // empty' "${json}")"
      category="$(jq -r '.category // empty' "${json}")"
      tier="$(jq -r '.tier // empty' "${json}")"
    fi

    echo "* ${name}"
    [[ -n "${url}" ]]       && echo "  - URL: ${url}"
    [[ -n "${category}" ]] && echo "  - Category: ${category}"
    [[ -n "${tier}" ]]     && echo "  - Tier: ${tier}"
  done
fi

echo
echo "### Extensions renamed"
if ((${#RENAMED_MAP[@]} == 0)); then
  echo "* None"
else
  for old_name in "${!RENAMED_MAP[@]}"; do
    new_name="${RENAMED_MAP[$old_name]}"
    echo "* ${old_name} -> ${new_name}"
  done
fi

echo
echo "### Extensions removed"
if ((${#REMOVED_PATHS[@]} == 0)); then
  echo "* None"
else
  for name in "${!REMOVED_PATHS[@]}"; do
    echo "* ${name}"
  done
fi
EOF

chmod +x collect-extension-changes.sh
```