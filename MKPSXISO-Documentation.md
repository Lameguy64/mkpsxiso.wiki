# Overview

This guide documents how to build PlayStation CD images with `mkpsxiso`, including:

- CLI usage and options.
- XML structure and attributes.
- Data track, mixed/XA/STR files, CDDA tracks, DA link files.
- Ordering (`order`) behavior.
- Common errors and validation rules.

## 1. 🛠️ What `mkpsxiso` Does

`mkpsxiso` builds PS1-style disc images from an XML project file:

- Single-track data image (`.iso` or `.bin`).
- Mixed-mode image (`.bin` + `.cue`) with data + audio tracks.
- Optional Sony license sector injection.
- Optional LBA reports (`-lba`, `-lbahead`).

Related tool: `dumpsxiso` can extract a disc and generate a compatible XML to rebuild it.

## 2. ⚡ Quick Start

1. Create an XML file (see examples below).
2. Put source files where the XML expects them.
3. Run:

```bash
mkpsxiso project.xml
```

If `image_name` is not set in XML, output defaults to `<xml-stem>.bin` (IE: the XML name which in this example would be 'project').

## 3. ⌨️ Command-Line Reference

Usage:

```text
mkpsxiso [options <file>] <xmlfile>
```

Options:

- `-h`, `--help`
  - Show help text.
- `-q`, `--quiet`
  - Suppress normal progress output (warnings/errors still shown).
- `-w`, `--warns`
  - Suppress warnings.
- `-l`, `--label <text>`
  - Override XML volume ID (`<identifiers volume="...">`).
- `-o`, `--output <file>`
  - Override XML `image_name`.
- `-c`, `--cuefile <file>`
  - Override XML `cue_sheet`.
- `-L`, `--license <file>`
  - Override XML `<license file="...">`.
- `-y`
  - Always overwrite existing output files.
- `-lba <file>`
  - Write human-readable LBA listing.
  - If you pass an `.xml` path or omit actual path value, output defaults to `<xml-stem>_LBA.txt`.
- `-lbahead <file>`
  - Write C header with LBA symbols.
  - If you pass an `.xml` path or omit actual path value, output defaults to `<xml-stem>_LBA.h`.
- `-rebuildxml <file>`
  - Rewrites XML to current schema style and exits (no ISO generation).
  - Also converts legacy DA file syntax (`type="da"` + `source`) into `trackid` + generated audio `<track>`.
- `-noisogen`
  - Do not write ISO/BIN sectors. Useful with `-lba` / `-lbahead`.
- `-noxa`
  - Disable CD-XA extended attributes in descriptor/filesystem (plain ISO9660 style metadata).

Notes:

- If XML has multiple `<iso_project>` entries, `-o`, `-c`, and `-L` are rejected.
- Only one XML input file is accepted per command.

## 4. 🧾 XML Project Structure

Top-level element:

```xml
<iso_project image_name="GAME.BIN" cue_sheet="GAME.CUE" no_xa="0">
  ...
</iso_project>
```

You may include multiple `<iso_project>` elements in one XML file for multi-disc workflows.

### 4.1 `<iso_project>` attributes

- `image_name` (optional)
  - Output image filename.
- `cue_sheet` (optional but required for audio tracks / DA files)
  - Output CUE filename for mixed-mode builds.
- `no_xa` (optional boolean/integer)
  - Same effect as `-noxa` for that project.

### 4.2 `<track>`

Each project must contain at least one `<track>`.

Supported track types:

- `type="data"`
  - Must be the first track.
  - Only one data track allowed.
- `type="audio"`
  - CDDA track.

Data-track attributes:

- `xa_edc` (default `true`)
  - Controls form2 EDC generation behavior.
- `new_type` (default `false`)
  - Enables newer Sony mastering layout behavior.
- `ps2` (default `false`)
  - PS2-specific data track mode behavior.

Audio-track attributes:

- `source` (required)
  - Audio file path.
- `trackid` (optional)
  - Identifier used by DA files (`<file type="da" trackid="..">`).

Audio-track child:

- `<pregap duration="MM:SS:FF"/>` (optional)
  - Default pregap is 2 seconds (150 sectors).

## 5. 💾 Data Track Children

Inside the data track:

- `<identifiers .../>` (optional)
- `<license file="..."/>` (optional)
- `<default_attributes .../>` (optional)
- `<directory_tree>...</directory_tree>` (required)

### 5.1 `<identifiers>`

Common attributes:

- `system`
- `application`
- `volume`
- `volume_set`
- `publisher`
- `data_preparer`
- `copyright`
- `creation_date`
- `modification_date`
- `id_file`

Defaults:

- If `system` is missing: defaults to `PLAYSTATION`.
- If `application` is missing: defaults to `PLAYSTATION`.

`id_file` behavior:

- If present, values from that external XML `<identifiers>` node override in-place values.
- Path is used directly as provided (not auto-joined with project XML directory).

### 5.2 `<license>`

`<license file="licensea.dat"/>`

- `file` is optional overall but if present it must exist.
- The expected Sony license sector file size is **28,032 bytes** (12 sectors × 2,336 bytes, Mode 2 Form 2 user-data payload — sectors 12-15 of the 16-sector license region are generated internally). Other sizes will generate a warning.
- **Warning is size-only — there is no content check.** A wrong-format file at the correct size passes silently; a file smaller than 28,032 bytes is silently skipped (no license written, disc won't boot or may have a missing TMD (PlayStation logo)), while a file larger than 28,032 has its first 28,032 bytes written verbatim (misaligned if the format is wrong).
- Legacy Psy-Q/CDGEN `LICENSEA.DAT` and `LICENSEE.DAT` were distributed as 28,224 bytes (12 × 2,352 raw sectors); truncate to the first 28,032 bytes to convert. `LICENSEJ.DAT` from the 1994 Psy-Q release is already 28,032 bytes or better yet just use the Japanese license (LICENSEJ.DAT) since this is the correct size and will work on (almost) all PlayStation consoles (this is usually the standard for homebrew titles).
- `-L` overrides XML.

### 5.3 `<default_attributes>`

Applies default per-entry attributes to descendants unless overridden:

- `gmt_offs`
- `hidden`
- `xa_attrib`
- `xa_perm`
- `xa_gid`
- `xa_uid`
- `order`
- `offs`

Defaults are inherited down directory recursion.

## 6. 🌳 `<directory_tree>` Entries

Supported child elements:

- `<file .../>`
- `<dir ...> ... </dir>`
- `<dummy .../>`

### 6.1 `<file>`

Attributes:

- `name` (optional if `source` present)
- `source` (optional if `name` present)
- `type` (optional, default `data`)
  - `data`: normal file
  - `mixed`, `xa`, `str`: XA stream-style file handling (`xa` and `str` are aliases)
  - `da`: DA link file mapped to an audio track via `trackid`
- `trackid` (required for `type="da"`)
- `hidden`
- `order`
- `offs`
- plus XA permission/ownership/timezone fields from default attributes

Path behavior:

- Relative `source` paths are resolved relative to the XML file directory.
- If only `name` is given, source defaults to `<xml-dir>/<name>`.
- If only `source` is given, filesystem name defaults to basename of source.

Validation rules:

- File ID allows only alnum + `_` + one `.`.
- Names are normalized to uppercase.
- If no dot is present, a dot is appended.
- >31 chars is an error.
- >12 chars is warning.
- Full ISO path length >255 chars is an error.

### 6.2 `<dir>`

Attributes:

- `name` (optional if `source` provided)
- `source` (optional)
- `hidden`
- `order`
- `offs`
- plus other entry attributes

Rules:

- If `name` missing and `source` exists, directory name becomes `basename(source)`.
- Name chars must be alnum or `_`; normalized to uppercase.
- >31 chars is error; >8 chars warning.
- Directory depth over 8 levels is error.

Important:

- `source` on `<dir>` is used for metadata checks (such as timestamp source), but child `<file source="...">` still resolves relative to XML directory unless explicitly set.

### 6.3 `<dummy>`

Invisible filler sectors (not listed in directory records):

- `sectors` (required)
- `type` (submode byte, default-like use is `0` form1 or `32` form2)
- `offs` (optional forced LBA)
- `ecc_addr` (optional bool)

Use to preserve original disc layout and alignment gaps.

## 7. 🧩 File Ordering and 📍 LBA Behavior

Two different concepts:

- Directory record order (`order` attribute).
- Physical LBA placement (file write order / forced offsets).

`order`:

- Applies per directory.
- Lower value appears earlier in that directory record.
- Equal values preserve insertion order (stable sort).
- `order` does not directly set LBA.

LBA:

- Determined by tree calculation and entry sizes.
- `offs` can force starting LBA for an entry.
- `dummy` entries consume sectors and affect following LBAs.

## 8. 🎵 Audio and 🔗 DA Files

### 8.1 Audio tracks (`<track type="audio">`)

Supported sources are decoded in Red Book target format (44.1kHz, stereo, s16):

- `.wav`
- `.flac`
- `.mp3`
- `.pcm` / `.raw`

Lossy/non-redbook input is converted; warnings are emitted when relevant.

### 8.2 DA files (`<file type="da">`)

DA files are references to audio tracks by `trackid`, not standalone data files in the data area.

Requirements:

- Must have a valid matching `<track type="audio" trackid="...">`.
- CUE output must be enabled (XML `cue_sheet` or `-c`).

Recommendation:

- Place DA files near the end of `<directory_tree>` to avoid layout surprises.

## 9. 🧪 Minimal XML Example (Data-only)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<iso_project image_name="GAME.BIN">
  <track type="data" xa_edc="true" new_type="false">
    <identifiers system="PLAYSTATION" application="PLAYSTATION" volume="MYGAME"/>
    <directory_tree>
      <file name="SYSTEM.CNF" source="MYDIR/SYSTEM.CNF" order="0"/>
      <file name="MAIN.EXE" source="MYDIR2/MAIN.EXE" order="1"/>
      <dir name="DATA">
        <file source="MYDIR/FILE1.BIN"/>
      </dir>
    </directory_tree>
  </track>
</iso_project>
```

Build:

```bash
mkpsxiso project.xml
```

## 10. 💿 Mixed-Mode Example (Data + Audio + DA file)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<iso_project image_name="GAME.BIN" cue_sheet="GAME.CUE">
  <track type="data" new_type="true">
    <directory_tree>
      <file name="SYSTEM.CNF" source="SYSTEM.CNF" type="data"/>
      <file name="BGMINTRO.DA" type="da" trackid="02"/>
      <dummy sectors="16" type="0"/>
    </directory_tree>
  </track>

  <track type="audio" trackid="02" source="audio/intro.flac"/>
  <track type="audio" source="audio/extra.wav">
    <pregap duration="00:03:00"/>
  </track>
</iso_project>
```

Build with overrides:

```bash
mkpsxiso -o OUT.BIN -c OUT.CUE -lba OUT_LBA.txt project.xml
```

## 11. 🔁 Useful Workflows

### 11.1 Rebuild legacy XML format only

```bash
mkpsxiso -rebuildxml rebuilt.xml old_project.xml
```

### 11.2 Generate LBA artifacts without image output

```bash
mkpsxiso -noisogen -lba layout.txt -lbahead layout.h project.xml
```

### 11.3 Quiet CI build that suppresses warnings

```bash
mkpsxiso -q -w project.xml
```

## 12. 🧯 Common Errors and Fixes

- `Only the first track can be set as a data track`
  - Ensure exactly one `type="data"` and it is first.
- `DA audio file(s) specified but no CUE sheet specified`
  - Add `cue_sheet` in XML or pass `-c`.
- `Missing name and source attributes`
  - `<file>` must provide at least one.
- `Duplicate file entry`
  - Same file identifier already exists in that directory.
- `... is a WAV or is not properly ripped`
  - `type="mixed"/"xa"/"str"` source looks like RIFF WAV, not XA/STR raw sector data.
- `... is not a multiple of 2336 or 2048 bytes`
  - XA/mixed source has invalid sector alignment.
- `Directory hierarchy depth exceeds 8 levels`
  - Flatten directory structure.

## 13. ✅ Practical Recommendations

- Keep XML paths explicit and consistent; avoid relying on implicit defaults in large projects.
- Use `-lba` on every release build and diff outputs to detect unintended layout changes.
- For reverse-engineering rebuilds, start from `dumpsxiso` output and change incrementally.
- Test generated images on target emulators/hardware, especially with deep or unusual directory trees.

## 14. 🧾 Attribute Summary

### 14.1 Global / project

- `<iso_project image_name cue_sheet no_xa>`

### 14.2 Track

- `<track type xa_edc new_type ps2 source trackid>`
- `<pregap duration>`

### 14.3 Data-track metadata

- `<identifiers system application volume volume_set publisher data_preparer copyright creation_date modification_date id_file>`
- `<license file>`
- `<default_attributes gmt_offs hidden xa_attrib xa_perm xa_gid xa_uid order offs>`

### 14.4 Directory tree entries

- `<file name source type trackid hidden order offs gmt_offs xa_attrib xa_perm xa_gid xa_uid>`
- `<dir name source hidden order offs gmt_offs xa_attrib xa_perm xa_gid xa_uid>`
- `<dummy sectors type offs ecc_addr>`