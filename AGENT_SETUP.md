# Agent setup

Instructions for an AI agent installing these rules into a person's storage. Talk to the person in their language. The rule files are in Korean; do not translate or reword them while copying.

## Install

1. Ask which storage to use and confirm its root folder. List what is already at the root. Do not open `private/`.
2. If `_rules/` already holds rule files, stop and follow **Update** below.
3. Show the person what you will create, and wait for a yes:
   - the folders from section 3 of `rules/CORE_RULES.md` that do not exist yet: `inbox/`, `life/`, `projects/`, `private/`, `references/`, `_archive/`, `_rules/`
   - which files from `custom/` apply. Read each file's `applies_when` and suggest only those that match the person's storage and services.
4. Create the missing folders. Do not move, rename or edit anything that already exists.
5. Copy `rules/CORE_RULES.md` and the chosen custom files into `_rules/`, all in that one folder, byte for byte.
6. Compare the copies with the originals and report the result.
7. Offer to add the one-line pointer from section 1 of the core rules to the instructions your tool always loads, and ask the person to add it for every other agent they use. Append only; never overwrite existing instructions.
8. Tell the person how to begin: put anything in `inbox/`, then ask an agent to read `_rules/` and process the inbox.

If the storage needs a rule that no custom file covers, propose a new `custom-<topic>.md` in the format of section 6 of the core rules. Never put it in the core rules.

## Update

1. Compare each file in `_rules/` with this repository and show the differences.
2. If a copy has edits that are not here, do not overwrite it. Ask whether those edits belong in this repository first.
3. After a yes, replace the outdated copies byte for byte. Leave custom files that exist only in the person's storage alone.
4. If the core rules' major version changed, list the custom files whose `core_version` has a different major version.
