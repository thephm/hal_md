# hal_md

Personal relationship management of your ego social network using plain-text Markdown files. Think of it like a Personal CRM on steroids. You'll need steroids and patience to create the Markdown files but they'll be yours forever.

This is a collection of templates with instructions and over time it will evolve. The approach relies heavily on a Personal Knowledge Management (PKM) tool like [Obsidian](https://obsidian.md/) but could work with any text editor.

## Context

Getting here has been a decades-long journey which you can read about in [The Long and Winding Road](docs/journey.md).

## Start with the end in mind

This will take a long time to build out and require some attention to detail. 

Here's the visualization of my social network in Obsidian. This is using a filter of the Markdown files that have `tags: [person]` in their frontmatter – the meta-data at the top of my note files. The colors represent which category I have the person in such as the bright green for my "A-listers" where I have the tags `person` and `alist`. Red is for `flist`, i.e., the people that I don't want to keep in touch with for various reasons.

![](media/mynetwork.png)

## Navigating your social network

You can use any text editor but preferably one that supports wikilinks, YAML frontmatter, and queries. 

1. [Obsidian](https://obsidian.md/) by fellow Canadians [Erica Xu](https://github.com/ericaxu) and [Shida Li](https://github.com/lishid)
2. [Silver Bullet](https://github.com/silverbulletmd) which is Open-Source by Dutch [Zef Hemel](https://github.com/zefhemel)

I haven't checked if [GitJournal](https://github.com/GitJournal/GitJournal) by [Vishesh Handa](https://www.linkedin.com/in/visheshhanda/) supports YAML frontmatter but it does support wikilinks so you'll still be able to navigate your notes.

As shown in the above image, Obsidian has a graph view (aka Map of Content aka MoC) which is a really fun way to visualize and navigate your social network. The local graph view is much more useful at an individual person level. 

[Visual Studio](https://visualstudio.microsoft.com/) is also handy for bulk changes.

## How it works

Simply use Obsidian and start creating files for each `Person` and optionally `Organization` and `Place` using the [Templates](#templates)  provided. Include wikilinks in the body of the file in the form of `[[name]]` to "connect" the people, places, and organizations together as you go. 

1. Create a file for a person in your network
2. Use the [Person.md](templates/Person.md) template
3. Name the file `FirstName Lastname.md`
4. Fill in as little or as much of the metadata on the person
5. List the people they're connected to under `## People` using `[[FirstName LastName]]` 
6. List their positions under `## Positions` using `Title, [[Organization Name]]` 
7. Click on each person under `## People`
8. Have a sip of your favorite drink
9. Go to Step 2

### Bonus points

For each Organization under `## Organization` fill in as little or as much information on the organization.

For each person under `## People` add [tags](docs/tags.md) like `#friend` or `#strong` to track the strength of the ties between them.

## Folders, or no Folders, it's up to you

Organize your notes as you wish. I like to have folders.

- `Attachments` - for any files, images, photos
- `Organizations` - put all the company profiles in here
- `People` - put all the people in here. Subfolder with their `slug` and then dated files for each interaction
- `Personal` - my personal notes
- `Templates` - the files from [Templates](#templates) 

For most people, I create a folder for them and a sub-folder `media` for a photo of them and any images or files we shared with each other. 

My [Helper Tools](#helper-tools) put images and files I've shared into those `media` subfolders. For people that I haven't communicated with, I stuff those in `People\others` 

![](media/obsidian_folders.png)

## Templates

These are a set of templates to track your social network. Each contain a set of metadata at the top of the files also known as YAML frontmatter. If you're not technical, don't worry as Obsidian makes it easy to edit that information.

File | For what | Notes
---|---|---
[Call.md](templates/Call.md) | A phone call | Do people still make these?
[Chat.md](templates/Chat.md) | Instant messaging chat | e.g. LinkedIn, Signal, SMS
[Organization.md](templates/Organization.md) | Schools and companies | Where a `Person` studie, volunteers, or works
[Person.md](templates/Person.md) | A person | The actual person!
[Place.md](templates/Place.md) | A physical place | Places people including you have been (e.g vacations, recommendations)
[Post.md](templates/Post.md) | Social media or blog post  | Material post by a `Person` 
[Product.md](templates/Product.md)| Product | A product worked on by a `Person` and/or `Organization`
[Video.md](templates/Video.md) |  Videos | e.g. YouTube video by `People`

## Frontmatter matters

A big part of this working well will be maintaining the frontmatter, you can sip things in over time like a new skill for a person or a new interest. You don't have to do it all at once. Just start.

In this example, you can see if you click in the skills field, Obsidian shows a list of skills other people have which makes it easy to be consistent across all people with that skill.

![](media/SpongeBob_frontmatter.png)

## What's a slug?

Each key template has a `slug` field which is a one-word or hyphenated word that uniquely identifies the Person, Place, Organization from others. It needs to be unique within each of the categories.

For example, [Organization.md](templates/Organization.md) has `people: []` in the frontmatter which could contain a comma separated list of Person slugs from individual [Person.md](templates/Person.md) files.

The [Chat.md](templates/Chat.md) template also has a `people` field to list the people that were part of the conversation. 

The [Place.md](templates/Place.md) template has a `people` field which you could use to list people that recommended the place. You won't need to put people that live or work there in this field since that information is already in their [Person.md](templates/Person.md) template.

## The Person

This is the most important template of the collectoin and there are two pages describing the file:

- [The Person's head](docs/person_frontmatter.md) describes each of the fields in the [Person.md](templates/Person.md) template.

- [The Person's body](docs/person_body.md) describes the sections of the body of the [Person.md](templates/Person.md) template.

## List of birthdays and anniversaries

With standard Obsidian (no additional plugins), create a file for each month of the year and include embedded queries to show the birthdays and anniveraries that month. The sample query files are [here](queries) and here's what they look like:

![](media/anniversary_and_birthday_query.png)

Which results in this (a bit ugly as you see the regex):

![](media/inline_query.png)

## Helper tools

I've written some Python tools to convert the exports from various messaging apps to Markdown. 

The reusable `hal_md.positions` module formats, orders, and merges source-neutral Person timelines. Source integrations remain responsible for extracting position data and can supply callbacks for organization links, title and city formatting, and source-specific filtering. `hal_md.summarization` provides shared Bio/About and position-description summarization; callers use `AI_SUMMARY_MAX_CHARS` (300 by default) to decide when to request a summary. LinkedIn crawling and LinkedIn-specific parsing remain in the separate crawler project.

The reusable [hal_md.organizations](hal_md/organizations.py) module owns organization registry loading, alias matching, compound-name splitting, canonical slugs, and optional unknown-name prompting/persistence:

```python
from pathlib import Path
from hal_md.organizations import OrganizationsConfig

organizations = OrganizationsConfig.load_optional(Path(r"C:\data\config"))
names = organizations.split("Universit\u00e9 Laval")
slug = organizations.slug_for_name(names[0]) if names else ""
```

Matching normalizes Unicode to NFC, whitespace, and case, so composed and decomposed accents match without stripping accents or changing canonical display names. `slug_for_value` also accepts registered slugs and slugified names/aliases. `parse_organization_records`, `parse_aliases`, `build_alias_index`, and `normalize_organization_key` are available to other consumers. Legacy `organization` names, `aliases:` keys, and semicolon-separated alias strings are accepted. The extraction and merge tools share these helpers while retaining their existing broader legal-suffix/slug and punctuation-insensitive matching policies.

`resolve_unknown` returns known canonical names without prompting or writing. Unknown names are saved only when explicitly passed to `resolve_unknown`; set `prompt_for_unknown = True` for interactive canonical-name selection (Enter accepts the shown name; `-` skips). New records include a lowercase, hyphen-separated `slug` derived from the canonical name and an empty `people` list. Slug collisions receive numeric suffixes starting at `-2`. During interactive selection, names that cannot produce a slug (such as a lone apostrophe) produce a warning and prompt again without saving or caching the invalid choice; non-interactive calls still raise `ValueError` without adding a record. This also applies to callers such as `linkedin_crawler` using the shared registry. Existing records are not backfilled, and bare-list registries preserve unrelated record fields when updated. Missing registries can be created; malformed or wrapped registries are not overwritten (wrapped registries remain usable for lookups). I/O errors are propagated to the caller.

`OrganizationsConfig.link_person(person_slug, organizations)` adds a person slug to known organizations matched by canonical name, alias, or slug, preserving existing people and metadata. It saves only when a link is new and never creates unknown organizations. The LinkedIn crawler calls this after writing each Person file, covering profile organizations, positions, and education. A writable registry path is required.

So far, I've created:

- [linkedin_md](https://github.com/thephm/linkedin_md) for Linkedin chats
- [signal_md](https://github.com/thephm/signal_md) for Signal messages using `signald` 
- [signal_sqlite_md](https://github.com/thephm/signal_sqlite_md) for Signal messages from it's SQLite DB 
- [sms_backup_md](https://github.com/thephm/sms_backup_md) for SMS messages
- 2024-03-10: [last_contact](tools/last_contact.py) to see when I last contacted the person
- 2024-03-10: [md_birthdays](tools/md_birthdays.py) outputs a month-by-month calendar of birthdays
- 2024-03-10: [sample](https://github.com/thephm/sample) a sample collection of famous computer science folk
- 2024-09-22: [comms](comms.py) to show the most recent communications with a person
- 2024-09-29: [embed_notes](tools/embed_notes.py) to embed dated interaction files into Person profiles
- [merge_person_files](tools/merge_person_files.py) merges selected frontmatter fields, bios, and positions from another Person-file collection into a personal vault. It modifies matched personal files in place; begin with `--dry-run` and keep the external `--state-dir` (including its backups and review decisions) backed up.
- [dedup_media](tools/dedup_media.py) interactively removes byte-identical files from every `media` folder in a vault and updates their Markdown references.
- [clean_syncthing_conflicts](tools/clean_syncthing_conflicts.py) recursively restores missing originals and removes byte-identical Syncthing conflict copies; previews changes by default.

The organization, interest, and skill tools use `C:\data\config` on Windows or `/mnt/c/data/config` on WSL for their registry files by default. Set `HAL_MD_CONFIG_DIR` to override this folder, or pass the tool's explicit config/output option. [merge_person_files](tools/merge_person_files.py) also reads its default organization registry from this folder. Generated reports, media deduplication indexes, and merge decision state remain under `C:\data\dev-output` (or `/mnt/c/data/dev-output` on WSL); they are not config files.

[merge_person_files](tools/merge_person_files.py) accepts `--config` as either a registry directory (using its `organizations.json`) or a sync settings JSON file. `--organizations-config` explicitly selects a registry file and takes precedence over a registry directory.

[merge_person_files](tools/merge_person_files.py) summarizes merged/new bios over 300 characters by default using `AI_SUMMARY_API_KEY` and the optional `AI_SUMMARY_API_BASE`, `AI_SUMMARY_MODEL`, `AI_SUMMARY_MAX_CHARS`, and `AI_SUMMARY_TIMEOUT` environment settings. Use `--do-not-summarize` to retain merged text without provider calls. Summary results are cached under `--state-dir` to keep repeated syncs stable. Even `--dry-run` may send Bio text to the configured provider; requests include `store=false`, but provider retention policies still apply. This does not summarize position descriptions.

Why? So I can get **my** conversations with people in **my** network into **my** own files that **I** can control and use directly with **my** social network data. Each of those tools rely on [message_md](https://github.com/thephm/message_md).

### Convert document-type tags to OKF frontmatter

[okf_convert](tools/okf_convert.py) finds the first tag anywhere in a note's
frontmatter tag list that matches a known document type, inserts `type` as the
first property, and removes that tag. The exception is `tool`: it maps to
`App` and remains in `tags`, including when `--map` overrides its type.
Single tags such as `tags: technology`,
multiline lists, and inline lists such as `tags: [chat, project-x]` are supported.
Modified lists use multiline style, retaining other tags; an empty list becomes
`tags:` followed by a blank `  - ` item. When `tool` is the matched tag, the
original tag field is preserved. Other frontmatter fields, the Markdown body,
line endings, and UTF-8 BOMs are preserved.

```powershell
py tools\okf_convert.py
py tools\okf_convert.py --apply
```

For WSL, specify paths in Linux form:

```bash
python tools/okf_convert.py --root /mnt/c/notes --templates /mnt/c/notes/Templates
```

In dry-run mode, skipped files are listed with their reasons except files
without frontmatter or a tags field, which are counted only. A summary shows
counts; convertible files are counted but not listed. Already-typed files are
included among the listed skips. Errors are printed to standard error. With
`--apply`, converted files are listed; add `--verbose` to also list files
skipped for unknown types or invalid UTF-8. Files without frontmatter or a tags
field are counted but not listed in either mode.

The default is a dry run over `C:\notes`, excluding `.obsidian`, `.trash`, `.git`,
and `Templates`. Types come from `C:\notes\Templates` plus the built-in mappings.
Built-in mappings include `note=Note`, `technology=Technology`, `service=Service`,
`resource=Resource`, `app=App`, `tool=App`, and `meetings=Meeting` (as well as
`meeting=Meeting`). A `service:` property is not a tag and is left unchanged.
Use `--root`, `--templates`, or repeated `--map tag=Type` options to override.
Already-typed notes and notes without a matching type tag are skipped.
Malformed inline lists, unsupported scalar tags, or non-string tag values other
than empty/null items are reported as errors with a nonzero exit status, without
changing those files.
The PyYAML dependency is included in `requirements.txt`.

Back up the vault and pause Syncthing and other writers before `--apply`.
Coordinate the vault conversion with the producer/consumer changes tracked in
[#56](https://github.com/thephm/hal_md/issues/56); supporting both tag formats alone
does not complete that cross-repository cutover.

### Clean Syncthing conflicts

Scan one or more folders, including all subfolders:

```powershell
python tools\clean_syncthing_conflicts.py "D:\Photos" "D:\Documents"
python tools\clean_syncthing_conflicts.py "D:\Photos" "D:\Documents" --apply
```

The first command is a dry run (`--dry-run` is also accepted). Pause Syncthing
and other programs writing to these folders before using `--apply`, and keep a
backup: deletions are permanent, not sent to the Recycle Bin.

Conflicts are grouped only by their original filename in the same directory.
For example, `photo.sync-conflict-20261107-221752-QRX7PZB.jpg` belongs to
`photo.jpg`. Different original names or directories are never deduplicated.

- If the original exists and all copies are byte-identical, remove the conflicts.
- If the original is missing and all conflicts are byte-identical, restore the
  first conflict in filename order and remove the others. A single conflict is
  also restored.
- If any contents differ, leave the entire group untouched and report it as
  unresolved. Matching sizes alone never justify deletion.

All file types, including empty files and extensionless files, are supported.
Overlapping input folders are scanned without processing a conflict twice.
Symlinked directories are not traversed; symlinked files in conflict groups and
filesystem errors are reported with a nonzero exit status. Unresolved groups are
reported separately in the summary. No Markdown links are rewritten.

Restoration uses a hard link followed by removal of the conflict name to preserve
file contents and modification time without overwriting an existing original.
If the filesystem does not support hard links, restoration reports an error and
leaves the conflict in place. Do not run while files are being modified: immediate
byte comparisons are repeated before deletion but cannot lock out other writers.

### Comms

This tool is meant to be used on the command line to lookup the most recent communications with a person.

By default the contents of last 3 dated message files are shown e.g. `2024-09-12.md`.

The Markdown is converted to plain text.

For this tool you need to install a few libraries:

```bash
 pip install markdown
 pip install rich
 pip install html2text
 ```

#### Command line options

- `-f` or `--folder` - The folder where each Person has a subfolder named with their slug
- `-s` or `--slug` - The slug of the person e.g. 'sponge-bob'
- `-d` or `--debug` - Debug messages
- `-n` or `--name` - The first name of the person -- NOT IMPLEMENTED
- `-x` or `--max` - The maximum number of interaction files to dump
- `-m` or `--markdown` - To display the Markdown instead of plain text
- `-t` or `--time` - Show the time e.g. SpongeBob at 23:31"
- `-c` or `--color` - Use ANSI colors, otherwise just black/white text

### Embed Notes

The `tools/embed_notes.py` script embeds all dated interaction files (e.g., `2023-02-01.md`, `2024-03-24.md`) into each Person's profile under the `## Notes` section. This creates a complete communication history timeline within each person's file.

The script also ensures that each Person file has a proper H1 title (e.g., `# John Doe`) that matches the filename, adding it if missing.

**DISCLAIMER!**: Please, **always** do test runs of this script on a copy of your files somewhere other than your main folder/vault. Only once you're confident that it is not mangling your precious files, run it on the main folder/vault.

For example, if you have these files in a person's folder:
```
spongebob-squarepants/
├── Spongebob Squarepants.md # Person profile
├── 2023-02-01.md            # Interaction file
└── 2024-03-24.md            # Interaction file
``` 

The script will update `Spongebob Squarepants.md` to include:
```markdown
# Spongebob Squarepants

## Bio
...

## Notes

- Some manual notes here

![[spongebob-squarepants/2023-02-01.md]]

![[spongebob-squarepants/2024-03-24.md]]
```

#### Command line options

- `-f` or `--folder` - The folder where each Person has a subfolder named with their slug
- `-s` or `--slug` - Only process the specified person slug(s), without scanning all contacts
- `-d` or `--debug` - Print extra info as files are processed
- `-x` or `--max` - Maximum number of people to process

Without `--slug`, all people are processed as before. To update one person or several:

```sh
python tools/embed_notes.py --folder People --slug spongebob-squarepants
python tools/embed_notes.py --folder People --slug spongebob-squarepants patrick-star
```

The option can also be repeated. Duplicate slugs are processed only once, missing person folders are reported and skipped, and `--max` limits the number of selected people processed.

### Birthday calendar

The [birthday calendar tool](tools/md_birthdays.py) prints a Markdown calendar from Person profiles:

```sh
python md_birthdays.py --folder /path/to/People
```

Run this command from `tools`, or invoke the script by its path from another directory. Keep the separate `hal_py` repository alongside `hal_md` (both under the same parent folder); the script locates its HAL modules relative to its own location, not the working directory.

Use `--upcoming N` to list birthdays in the next N days, or `--max N` to limit the number of people processed.

### Most contacted

The `tools/most_contacted.py` script goes through every file dated `YYYY-MM-DD.md` and then shows you who you communicated with the most number of days, over how long, and when was the last contact. Kind of a fun leaderboard that I shared with my siblings.

By default, the results are displayed on the command line or you can use the `-o` option to generate a CSV file and then play with it in Excel.

DISCLAIMER: this script was entirely crafted by ChatGPT based on about 40 prompts I gave it. Not sure who owns the code now but alas my duty to disclose be done.

#### Command line options

- `-m` or `--my-slug` - the short code you use for yourself e.g. `sponge-bob`
- `-n` or `--top-n` - Show the `n` people you communicate with the most number of days
- `-o` or `--output-csv` - Generate to a CSV file instead of displaying the results

### Wikilink audit

The `tools/scan_wikilinks.py` script walks a vault, indexes every file, resolves Obsidian wikilinks, and writes two reports in the vault root:

- `.wikilink_index.md` with frontmatter for the last scan time plus vault counts and a full link map
- `missing_files.md` with one clickable line per broken wikilink so you can jump from Obsidian into a Jottacloud search

#### Command line options

- `root` - The vault root to scan
- `-i` or `--include-extensions` - Only index files with these extensions, e.g. `.md,.jpg,.pdf` (default: all)
- `-o` or `--output` - Folder where the generated index and broken-link report should be written, relative to the current working directory unless you pass an absolute path
- `-x` or `--max` - Stop after scanning this many files when testing
- `--index-name` - Hidden index file name to write in the vault root
- `--missing-name` - Broken-link report file name to write in the vault root
- `--source-extensions` - Comma-separated list of file extensions to scan for wikilinks
- `-d` or `--debug` - Show one-line progress updates for the folder or file currently being scanned

### Media deduplication

The `tools/dedup_media.py` script recursively indexes files inside every folder named `media` below a vault root. It identifies byte-identical files by their byte count and SHA-256 hash, detects common media types from their file contents, and then asks which copy to keep. It does not delete any file until you select the copy to keep. Before prompting, it writes the structured `media_dedup_index.json` report to `C:\data\dev-output` on Windows or `/mnt/c/data/dev-output` in WSL by default. On a later run, choose `u` to quickly compare current paths, sizes, and modification times against the saved manifest. It reuses hashes for unchanged files and hashes only new or changed same-size candidates. It also reuses parsed Markdown references for notes whose modification times have not changed, and reads only new or changed notes. Choose `r` to discard the manifest and hash all same-size candidates again.

For each set of identical files, the script makes every displayed media filename a hyperlink that opens it in VS Code. Select an original file number to retain it in place, or enter `d` to keep none and delete all copies in that set. The prompt appears after listing the copies; the script no longer automatically generates every location/filename combination, avoiding quadratic filesystem checks for large groups. Enter `c` to provide a custom vault-relative path and descriptive filename (including combining an existing location with another copy's name); the first identical copy is moved there. The selected copy is moved when necessary and all Markdown references are updated. Enter `s` to skip the set or `q` at any prompt to quit.

Ctrl+C also stops scanning or listing without a traceback (exit status 130 outside an input prompt). Completed changes are not undone. The index is saved after scanning and before duplicate selection, not progressively: interruption during the initial scan loses that scan's unsaved work. Once the index has been saved, restart with the same output folder and choose `u` to reuse cached hashes; skipped groups and the selection position are not saved.

Use `--all-folders` to scan the entire root directory, including nested folders not named `media`. This includes all file types, not just media; dot-prefixed filenames and the tool's output index are excluded. Markdown files are not required. Selecting a copy to keep immediately permanently deletes the other copies in that set; back up important files first.

By default, `.bak` files are automatically deleted as an initial cleanup step; pass `--keep-bak` to preserve them. Empty (0-byte) files are never grouped together as duplicates, preventing unrelated empty files from being removed as copies of one another. Instead, if any empty files are detected, the tool offers to delete them all as a cleanup step before duplicate processing.

Before file-level deduplication, the script performs a folder-level deduplication pass:
- Identifies folders with identical contents (strict tree match: identical subfolder structure and file contents).
- Displays matching folder sets with file counts, total sizes, and folder timestamps.
- Prompts top-down so choosing to keep one folder and delete duplicate folders removes all duplicate files inside them, cleans up the folder tree, updates Markdown references, and eliminates those files from subsequent file-level prompts.
- If identical folders are skipped, nested matching subfolder levels are prompted next. Any remaining duplicate files are then handled in the subsequent file-level deduplication pass.

Each original copy shows its filesystem creation and last-modified dates in local time with a UTC offset. Creation time is shown as `unavailable` when the filesystem/platform does not expose it (common on Linux); Unix metadata-change time is not treated as creation time. These dates are read from the current file even when using cached hashes. They are not embedded EXIF capture dates or video metadata; byte-identical copies have identical embedded metadata. Keeping an original numbered copy retains that file in place without changing its creation or modification dates.

Preference learning and auto-resolution:
- The script detects when you repeatedly choose files from the same directory over another (e.g. consistently keeping `projects/janlabs/...` over `janlabs/...`) and prompts to remember your preference (with options for the specific folder pair or the entire directory tree).
- To remember a preference immediately without waiting for repeated selections, append `a` or `!` to your choice (e.g. `2a` or `2!`).
- Active preference rules automatically resolve subsequent duplicate groups where exactly one candidate matches the preferred folder or tree. If a duplicate set is ambiguous or contains files from other locations, it safely prompts you.
- Enter `r` or `rules` at any selection prompt to view active rules, or `cr` or `clear-rules` to clear them.
- You can also pass `--prefer <path>` on the command line (repeatable) to prioritize specific directories from the start.

If the selected kept file has no filename extension but its contents identify a supported media type, the script offers to add the appropriate extension and update Markdown references to that kept file. This rename happens only after you answer `y`.

After it finds sets of identical files, the script first indexes media filenames so it can safely resolve shorthand Obsidian links such as `![[photo.jpg]]`. It then indexes Obsidian wikilinks and ordinary Markdown links in all `.md` files below the vault root once. Each removal then updates only Markdown files known to reference that media file. It prints every changed Markdown filename as a clickable link with its source line number, showing the old target in red and the replacement in green.

```powershell
py -3 tools\dedup_media.py -f path\to\vault -o C:\data\dev-output
# Scan an arbitrary server collection:
py -3 tools\dedup_media.py -f D:\Library --all-folders -o D:\dedup-output
```

#### Command line options

- `-f` or `--folder` - The root to scan. By default, the tool indexes files only from folders named `media`, but updates references in every `.md` file below this root.
- `--all-folders` - Scan files of all types in every folder below the root instead of only `media` folders. Dot-prefixed filenames and the output index are excluded.
- `-o` or `--output` - Folder where `media_dedup_index.json` is written. Defaults to `C:\data\dev-output` on Windows and `/mnt/c/data/dev-output` in WSL.
- `--prefer` - Preferred directory path prefix (repeatable). Duplicate groups with exactly one file matching a preferred path are automatically resolved.
- `--keep-bak` - Preserve `.bak` files (by default, `.bak` files are automatically deleted as an initial cleanup step). Accepts `--no-delete-bak` as an alias.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE.md) file for details.