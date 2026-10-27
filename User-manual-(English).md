# iBiblia 1.1.0 - User manual

iBiblia prepares annotated Bible modules for [theWord](https://www.theword.net/). Its central workflow associates **Syntagms** in a source text with Syntagms in a destination text, then uses those **Associations** to export Strong's numbers, morphology, interlinear text and concordances. A Syntagm is a selectable unit of verse text; a Verse Pair contains the linked source and destination verses.

This guide covers **iBiblia 1.1.0 for Windows 10/11 x64**. See [Installation and updating](Installation-and-updating-(English)) before installing or opening an existing project. [Português](Manual-de-utilização-(Português)) is also available.

## Main window

![iBiblia 1.1.0 main window](images/1.1.0/en/main-window.png)

The workspace contains a toolbar, a book/chapter/verse navigation tree, source and destination texts, up to two reference texts, verse comments, status filters and the chapter view. The state header shows the current reference, status, Association coverage, Syntagm Selection, suggestion engine and saved/modified state. Enable the contextual guide for help with the next workflow step.

The chapter panel can show source, destination, reference and interlinear text, or **Translation memory**. Resize panels with their splitters; use **Reset layout** if a panel becomes difficult to find.

## Creating a project

![New project wizard](images/1.1.0/en/new-project.png)

Choose **Project -> New...** (`Ctrl+N`). The wizard guides you through:

1. **Scenario**: choose **Translation association project** when you already have source and destination texts, or **Translation project** to write the destination inside iBiblia. Only the source text is required for a translation project.
2. **Project**: choose the name, `.bib` project file and scope: Old Testament, New Testament or Whole Bible.
3. **Texts**: select the source, destination and optional reference modules; check the previews.
4. **Dictionaries**: optionally select Strong's and morphology dictionaries for each text.
5. **Tokenizer**: select how the project divides text into Syntagms.
6. **Status**: keep the defaults or customize status labels, colors and order.
7. **Review**: resolve the reported problems before creating the project.

Association projects start with **Not associated**, **Associating**, **Needs review** and **Associated!** Translation projects start with **Awaiting translation**, **Translating**, **Ready for review**, **Has pending issues** and **Reviewed**. These catalogs can be customized later.

### Supported modules

Bible imports use unlocked theWord `.ont`, `.nt` or `.ot` files. UTF-8 is the supported encoding; iBiblia asks before importing a legacy or malformed encoding. Convert such a module to UTF-8 first when possible. Encrypted `.ontx`, `.ntx` and `.otx` modules are not supported. Choose a scope compatible with the module. iBiblia supports integration with theWord 7.

Dictionary modules must be unencrypted, uncompressed `.dct.twm` files containing RTF. An invalid dictionary selection must be corrected or cleared before finishing the wizard. Verse rules can be selected during import; review the preview and imported text after applying them.

## Associating texts

Click a source Syntagm to select it. Use `Ctrl+click` to add or remove Syntagms from the selection. Hold `Shift` and select the equivalent destination Syntagm to create the Association. Use `Ctrl+Shift+click` when selecting several destination Syntagms or adjusting an existing Association.

For a quick one-to-one Association, select a source Syntagm with the left mouse button, then right-click its destination equivalent. iBiblia associates them and selects the next unassociated source Syntagm.

Unassociated Syntagms appear gray; associated Syntagms appear black. Clicking an associated Syntagm highlights its linked Syntagms. Added words marked with theWord italics appear in brackets in Association mode.

- **Save** (`Ctrl+S`) saves project changes.
- **Rollback current verse** (`F5`) reloads the current verse from the saved project.
- **Clear associations in current verse** (`F2`) removes Associations from the current verse only.

Read the confirmation before a clearing or replacement operation: actions in project properties can affect an entire text, while the current-verse commands affect one verse.

## Writing and formatting verse text

![Visual verse editor](images/1.1.0/en/visual-editor.png)

Double-click an empty area of a text panel to edit its verse. Changes affect the `.bib` project, not the imported module. Choose the default verse mode in preferences if you mainly translate rather than associate.

The **Visual** editor lets you select text and apply added-word italics, words of Jesus, Old Testament quotations, underline, strike-through, superscript/subscript, HTML bold/italic/underline, font color and relative font size. Use the title menu to format a selection as a title, change its level or remove the title wrapper. Undo/redo and Unicode copy/paste are available.

`Enter` inserts a paragraph marker; `Shift+Enter` inserts a soft line break. These are saved as theWord markup. Do not insert literal newlines into the raw verse record. Mixed Hebrew, Greek and translated text use bidirectional rendering and Unicode-aware selection.

Use **Save** or `Ctrl+S` to apply and close the edit. **Cancel** or `Esc` discards changes in the active editor. Save the project afterward if auto-save is disabled. When navigating away from an edited verse, check any save/validation message before proceeding.

### Raw editing and existing Associations

Switch to **Raw** when you need theWord markup directly. It includes tag coloring and completion. Unknown or protected objects may be available only in Raw mode; avoid changing markup you do not understand. To split one word into separately associable parts, insert `|` at its split points.

When text changes, iBiblia preserves unaffected Associations where it can identify the original Syntagms. If the edit removes associated members, it asks before applying the change. Review the resulting Verse Pair, especially after changing words, splitting Syntagms, replacing source/destination text or changing the tokenizer. Formatting-only changes retain Associations. Raw edits to Strong's and morphology data are available for deliberate correction; review their effect before exporting.

## Translator notes and verse comments

![Rich translator note editor](images/1.1.0/en/translator-note.png)

Use the translator-note command in the visual editor to insert a note at the caret. Open an existing note to edit its body or marker, or delete it. The note editor supports visual formatting and a raw view. Automatic markers are numbered in context; custom markers can be entered when needed. Hover over a note marker to preview its contents in editing or Association mode.

Verse comments are separate from notes embedded in the verse. They can also be exported as translator notes when the export option is enabled. Review both the verse and its comments in the preview to avoid unintended duplication.

## Translation memory

![Translation memory and occurrences](images/1.1.0/en/translation-memory.png)

Open the **Memory** tab in the chapter panel to compare wording already used in the project. Entries group source forms, lemmas and Strong's numbers with their recorded translation alternatives and occurrence counts. The current translation is identified in the list. Sort in verse order or show the least frequent entries first, and select a source Syntagm to focus its entry.

Open an alternative's occurrence count to see the verses where that Association was used, with the exact associated translation highlighted. Follow a verse reference to navigate, use the back link to return to the list, or load more occurrences. Hover over a count for a short preview; adjust its font size with `Ctrl+mouse wheel`.

The memory is built from project Associations. Review suggestions instead of assuming that the most frequent wording is appropriate in every context. Rebuild the Association memory from Maintenance if requested by the application or when investigating an inconsistency.

## Navigation, statuses and review

![Custom status filters](images/1.1.0/en/status-filters.png)

Use the navigation tree or **Previous/Next** (`PgUp`/`PgDn`). Navigation history provides Back/Forward commands. Click verse references in the chapter view or memory occurrences to open them.

Each verse has a status from the project's catalog. Edit labels, colors and display order in **Project properties**. The first nine visible statuses can be selected with keys `1` to `9` when the verse editor is not consuming text input. **Review by status** filters the tree to selected statuses; **All** restores the full view. Statuses describe your review decisions and do not replace checking the Associations themselves.

## Statistical and AI suggestions

The Association-engine menu selects **Statistical** or **AI-assisted (experimental)**. Statistical suggestions use Associations recorded in this project. `F3` suggests Associations for the current verse. Automatic suggestions on navigation can be enabled for unassociated verses.

AI requires an internet connection and your own supported provider API key. Requests send the relevant verse texts, instructions and selected examples to that provider; provider usage charges may apply. Review the selected scope and settings before starting. Do not share project backups or diagnostic logs that contain private text or credentials.

### Machine defaults and project settings

![AI configuration](images/1.1.0/en/ai-configuration.png)

Open **AI configuration** from **Tools**. **Machine defaults** stores defaults for this Windows user, and can be configured without an open project. **This project** can inherit each common value or override it. The **Association** and **Translation** tabs add flow-specific instructions, examples and optional connection overrides. Save the project to persist project changes; machine defaults are saved when you confirm the dialog.

Windows API keys are held in the current user's Credential Manager. The project stores references rather than portable secrets. Copying a project to another user or computer may require re-entering the key. See [Installation and updating](Installation-and-updating-(English)#settings-and-api-keys).

Set the model, parallel-call limit and retry settings before a large batch. The Translation flow can translate empty destinations, deliberately overwrite existing translations when enabled, optionally return Associations with the new text, and mark added words. Confirm those options before processing reviewed content.

`iBiblia.models.json` beside the executable lets you add models for the existing OpenAI, DeepSeek and Google providers. It does not add a new provider. If it is missing or invalid, the built-in catalog is used.

### Batch review and examples

![Saved AI examples](images/1.1.0/en/ai-examples.png)

Right-click a book, chapter or verse and choose an AI flow. The processing window shows progress, estimated time, token usage when available, errors and result previews. Compare suggestions with current text, accept/reject individual results, retry failures and select how AI comments should be combined with existing comments. **Only accepted batch results are applied.**

Cancelling stops the batch from accepting further results. An HTTP request already in progress may need to finish or time out before the window can close. Completed results remain available for review.

Use **Use verse as example** to save a reviewed verse for the Association or Translation flow, then manage examples in AI configuration. Association examples require existing Associations; translation examples require destination text. Examples are included in requests to the selected provider.

## Project properties, saving and copies

**Project properties** (`Ctrl+P`) controls the name, source/destination/reference texts, descriptions, fonts, dictionaries, tokenizer and status catalog. Review the pending changes before applying. Replacing source or destination text may migrate or remove Associations; reference-text changes do not clear source/destination Associations.

**Save As** creates a `.bib` copy including current project changes and opens the copy when successful. Use it for another edition or an independent working copy. Keep backups separately. Local export-destination history is tied to the absolute project path, so a copy at another path has its own history. Save As does not transfer API secrets to another computer.

## Dictionaries and theWord synchronization

Configure dictionaries in project properties. The popup trigger can be mouse hover, `Alt` or `Ctrl`; adjust it in preferences. `Ctrl+mouse wheel` changes popup zoom.

On Windows, synchronization can keep theWord on iBiblia's current reference, or make iBiblia follow theWord. Clicking a Syntagm can also synchronize Strong's, morphology and lemma lookup. Configure the direction you need and verify it on the current reference.

## Exporting modules and concordances

![Project export](images/1.1.0/en/project-export.png)

Open **Export project** (`Ctrl+E`) and choose:

- **Tagged destination text**: destination text with Strong's numbers and optional morphology from the source. Options can include comments as notes, added words and reused/unused Strong's indicators.
- **Interlinear source text**: source text with destination glosses, retaining source tagging. Interlinear rules can adapt output for theWord or MySword.
- **Strong's concordance**: a theWord `.dct.twm` dictionary. Group by inflected forms for an analytical concordance; turn grouping off for a synthetic concordance.

![Concordance export](images/1.1.0/en/concordance.png)

Concordance settings include context and occurrence presentation. Preview the selected options and inspect the generated result in the receiving application. Local destination history is remembered separately for theWord tagged text, interlinear and both concordance types.

Exports are prepared before publication. A module open in theWord can be updated when Windows permits writing; conflicting locks still produce an error. Reload the module in theWord when needed to refresh its display. If the application reports a retained `.export-backup-...` file, keep it until you have checked the destination and recovered any interrupted export. See the result and warning report even when export succeeds.

## Patches and maintenance

**Export patch** creates an `.ibpatch` for selected verses, including texts, Associations, comments and statuses. **Apply patch** previews a patch for a compatible project. Map statuses if the catalogs differ, and select the intended verses before applying. An empty explicit selection applies no verses.

Maintenance includes database compaction, Association-memory rebuilding and optional Windows `.bib` file registration. Registration may replace another application's use of that extension; it is not required to open a project from iBiblia.

## Preferences and shortcuts

Preferences include English/Portuguese interface language, icon family, default verse mode, dictionary popup behavior and other local display/workflow choices. These apply across projects on this computer.

| Shortcut | Action |
| --- | --- |
| `Ctrl+N` / `Ctrl+O` | New / open project |
| `Ctrl+S` | Save project; inside the editor, apply the edit |
| `Ctrl+F4` | Close project |
| `Ctrl+P` / `Ctrl+E` | Project properties / export |
| `PgUp` / `PgDn` | Previous / next verse |
| `F2` / `F3` / `F5` | Clear current Associations / suggest / rollback current verse |
| `F8` | Show or hide Strong's/morphology tags |
| `Esc` | Cancel the active verse edit |
| `F1` | Keyboard shortcut reference |

Open the in-app shortcut reference for the full list and editor-specific commands.
