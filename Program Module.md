```lua
_G.pgmGet
```

# Overview

## Functions
| Function | Decryption |
| --- | --- |
| [`setCompleter()`](#setCompleter) | Set the CLI completer
| [`init(osFsOpen)`](#init) | Initialize the module (OS only) |
| [`savePgmList()`](#savePgmList) | Save the current list of installed programs to file |
| [`updateManifest(warnOld)`](#updateManifest) | Update program manifest from remote |
| [`getPgmData(program)`](#getPgmData) | Get program data from installed program list |
| [`getManifestPgmData(program)`](#getManifestPgmData) | Get program data from manifest |
| [`fixVersionString(version)`](#fixVersionString) | Fixes a version string to include trailing zeros for whole numbers |
| [`install(program, version, toShell)`](#install) | Install a program from remote |
| [`upgrade(toShell)`](#upgrade) | Upgrade all programs if possible |
| [`uninstall(program, toShell)`](#uninstall) | Uninstall a program, and remove it from local registry |

## Variables

These should not be changed by outside programs, but may be referenced

| Variable | Type | Starting Value | Description |
| --- | --- | --- | ---|
| `manifestFilePath` | `string` | `"/os/pgm-get-manifest.json"` | Local path to manifest file |
| `pgmFilePath` | `string` | `"/os/pgms.json"` | Local path to program list file |
| `binPath` | `string` | `"/os/bin/"` | Local program installation path |
| `binModPath` | `string` | `"os.bin."` | Local program installation module path (for require) |
| `remoteURL` | `string` | `"https://peter.crall.family/minecraft/cc/pgm-get/"` | Remote repository URL |
| `gitURL` | `string` | `"https://raw.githubusercontent.com/peterOS-pgm-get/"` | Git repository URL |
| `log` | `Logger` | `pos.Logger('/home/.pgmLog/pgm-get.log')` | Logger |
| `warnOld` | `boolean` | `true` | Warn on old program detected |
| `manifest` | `ProgramData[]` | `{}` | List of all known programs |
| `_manifest` | `table<string: ProgramData>` | `{}` | Table of all known programs, indexed by program name |
| `programs` | `ProgramData[]` | `{}` | List of all installed programs |
| `_programs` | `table<string: ProgramData>` | `{}` | Table of all installed programs, indexed by program name |

## Classes

| Class | Description |
| --- | --- |
| [`ProgramData`](#ProgramData) | Container for program data in manifest and local registry. |

# Detail

## Functions

### `setCompleter`

```lua
pgmGet.setCompleter() -> nil
```

Update the CLI completer function.

---

### `init`

```lua
pgmGet.init(osFsOpen: function) -> boolean
```

Initialize pgm-get.

#### Parameters
- `osFsOpen`: `function` - OS level `fs.open` to use for writing to manifest file

#### Returns
- `boolean` `success`

---

### `savePgmList`
```lua
pgmGet.savePgmList() -> boolean
```

Save the current list of installed programs to file.

#### Returns
- `boolean` `success`

---

### `updateManifest`
```lua
pgmGet.updateManifest(warnOld: nil|boolean) -> boolean
```

Update program manifest from remote.

#### Parameters
- `warnOld`: `nil|boolean` - If warnings should be printed to shell for out of date programs, defaults to `false`

#### Returns
- `boolean` `success`

---

### `getPgmData`
```lua
pgmGet.getPgmData(program: stream) -> ProgramData|nil
```
Get program data from installed program list.
Returns nil if the program is not installed.

#### Parameters
- `program`: `string` - Program name

#### Returns
- `ProgramData|nil` `data` - Program data, including version, files, options and more OR `nil` if program not installed

---

### `getManifestPgmData`
```lua
pgmGet.getManifestPgmData(program: stream) -> ProgramData|nil
```
Get program data from manifest
Returns nil if it an invalid program name.

#### Parameters
- `program`: `string` - Program name

#### Returns
- `ProgramData|nil` `data` - Program data, including version, files, options and more OR `nil` if program not installed

---

### `fixVersionString`
```lua
pgmGet.fixVersionString(version: number) -> string
```
Fixes a version string to include trailing zeros for whole numbers.

#### Parameters
- `version`: `number` - Version number

#### Returns
- `string` `version` - Version as proper version string

---

### `install`
```lua
pgmGet.install(program: string, version: nil|string|number, toShell: nil|boolean) -> boolean, nil|string
```

Install a program from remote.

> [!IMPORTANT]
> **Requires Super User**

#### Parameters
- `program`: `string` - Program name
- `version`: `nil|string|number` - Program version (use `nil` or `'latest'` to install latest without forcing version)
- `toShell`: `nil|boolean` - If status should be printed to the shell (defaults to `false`)

#### Returns
- `boolean` `success` - If the program was installed
- `nil|string` `error` - Description of error encountered, if any

---

### `upgrade`
```lua
pgmGet.upgrade(toShell: nil|boolean) -> boolean, nil|string
```

Upgrade all programs if possible.

#### Parameters
- `toShell`: `nil|boolean` - If status should be printed to shell, defaults to `false`

#### Returns
- `boolean` `success` - If upgrade did not encounter any errors
- `nil|string` `error` - Description of error encountered, if any

---

### `uninstall`
```lua
pgmGet.uninstall(program: string, toShell: nil|boolean) -> boolean, nil|string
```

Uninstall a program, and remove it from local registry.

> [!IMPORTANT]
> **Requires Super User**

#### Parameters
- `program`: `string` - Program name
- `toShell`: `nil|boolean` - If status should be printed to shell, defaults to `false`

#### Returns
- `boolean` `success` - If the program was uninstalled
- `nil|string` `error` - Description of error encountered, if any

---

# Classes

## `ProgramData`

Container for program data in manifest and local registry.

| Field | Type | Description |
| --- | --- | --- |
| `program` | `string` | **(Remote Manifest only)** Program name |
| `name` | `string` | **(Local Registry only)** Program name |
| `version` | `number` | Version number |
| `files` | `string[]` | List of files for program |
| `url` | `nil\|string` | Alternate remote repository base URL |
| `git` | `nil\|boolean` | If the program is on the standard GitHub repository |
| `exec` | `nil\|string` | CLI script |
| `cmpt` | `nil\|string` | CLI completer file |
| `startup` | `nil\|string\|string[]` | Startup files(s) |
| `isLocal` | `nil\|boolean` | **(Local Registry only)** If the program is not from a remote source |