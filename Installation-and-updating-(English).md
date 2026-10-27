# iBiblia 1.1.0 - Installation and updating

iBiblia 1.1.0 is being prepared as a portable application for **Windows 10/11 x64**. The release remains a draft until public publication. Public downloads will appear on [GitHub Releases](https://github.com/rubiot/ibiblia/releases). [Português](Instalação-e-atualização-(Português)) · [User manual](User-manual-(English))

## Install

1. Download the Windows x64 ZIP for version 1.1.0 from the release page.
2. Extract the complete ZIP into a folder where your Windows user can write, such as a dedicated folder in Documents. Do not run the application from inside the ZIP.
3. Keep `iBiblia.exe` together with all supplied DLLs, model catalog, certificate bundle, language files and notices. Moving the executable alone can prevent startup or AI connections.
4. Run `iBiblia.exe`. Choose the interface language and other preferences, then open a `.bib` project or create one.

No installer is required. A theWord installation is useful for previewing exported modules and synchronization; you can associate and edit text in iBiblia without keeping theWord open. AI is optional and experimental, and requires internet access plus your own supported-provider API key. Standard editing, Association memory and exports do not require an AI key.

Registering `.bib` files with iBiblia is optional. The extension may already belong to another program, so read the registration prompt before replacing its association.

## Update from an earlier version

1. Save your work and close iBiblia. Make a backup of the closed `.bib` project and keep the previous application folder. If you need a copy while working, use **Save As** first.
2. Extract 1.1.0 into a **new folder**, keeping the old folder available. Use the complete new package rather than mixing old and new DLLs.
3. To retain local display/workflow preferences, copy your old `iBiblia.ini` beside the new executable. If you customized `iBiblia.models.json`, keep a backup and merge your model entries into the new catalog.
4. Open a project copy in the new version. Check representative source/destination verses, Associations, notes and statuses, then export to a new destination and inspect it in the receiving application.
5. Continue with your working project after this check. Keep the untouched backup if you may need to return to the older application.

The project format remains `.bib`. New settings and metadata can be written when a project is saved; API credentials stored by older versions may be migrated to local secure storage. Do not assume that an older version understands every setting or edit made by 1.1.0. For rollback, use your preserved project backup and previous application folder.

A project copied to a different absolute path has separate local export-destination history. Check the destination before the first export from that copy.

## Settings and API keys

| Data | Location or behavior |
| --- | --- |
| Bible texts, Associations, notes, comments and statuses | The `.bib` project |
| Interface layout, local preferences and export-destination history | `iBiblia.ini` beside the executable |
| Editable model list | `iBiblia.models.json` beside the executable |
| Machine-default LLM settings | `%LOCALAPPDATA%\iBiblia\llm.ini` (with a fallback to `%APPDATA%`) |
| API secrets on Windows | The current user's Windows Credential Manager |

Machine defaults apply to the current user; project and flow settings can override them. Keys are referenced by projects rather than carried as portable plaintext secrets. A copied project can reuse an available reference under the same user, but a different computer/user may need the key configured again. Saving or copying a project does not export its local secrets.

Keep older project backups private: migrating the current file does not remove secrets from pre-existing backups. The application does not automatically delete older credential-store entries when a key is replaced.

## Formats and compatibility

- Bible imports: unlocked theWord `.ont`, `.nt`, `.ot`, using UTF-8. Legacy or malformed encodings prompt for confirmation; conversion to UTF-8 before import is preferable. Encrypted `.ontx`, `.ntx`, `.otx` files are unsupported.
- Scope: Old Testament, New Testament or Whole Bible, compatible with the imported module.
- Dictionaries: unencrypted, uncompressed theWord `.dct.twm` with RTF content.
- Exports: theWord tagged/interlinear modules, Strong's concordances and supported MySword output options.
- theWord 7 integration is included. Check imported formatting and generated output for your modules; the program does not interpret every possible theWord extension.

Visual Hebrew/Greek text needs a font containing the relevant characters. Choose appropriate verse fonts in project properties if letters are missing.

## Troubleshooting

**Missing DLL or startup error:** extract a fresh complete ZIP into a clean writable folder. Do not obtain replacement DLLs from unrelated download sites. Read the package's third-party notices for its bundled components.

**AI key unavailable:** open AI configuration and configure the key for the current user/provider. Confirm whether the project inherits machine defaults or uses its own override.

**AI connection or certificate error:** check connectivity, Windows date/time and your proxy or security software configuration. Keep the supplied TLS libraries and certificate bundle with the application; do not disable certificate verification.

**Export destination locked:** close the conflicting writer, or export to another file. Modules open in theWord can be updated when write access is allowed; reload the module there if its display is cached. Keep any `.export-backup-...` file mentioned in an error until you have verified or recovered the output.

**Verse edit did not apply:** use **Save**/`Ctrl+S`; **Cancel**/`Esc` discards the active edit. Resolve any validation or Association-impact confirmation shown by the editor.

For help, report the application version, Windows version, reproduction steps and the visible error through [GitHub Issues](https://github.com/rubiot/ibiblia/issues). Use a small non-private example and omit API keys.

The bundled TLS runtime uses `libssl-3-x64.dll`, `libcrypto-3-x64.dll` and the supplied `cacert.pem`. It verifies the server certificate and hostname against that bundle. Windows/private corporate certificate stores are not used implicitly; a TLS-intercepting proxy with a private CA can therefore be rejected.
