# Command
```console
pgm-get [mode] ...
```

## Install
```console
pgm-get install [program] [version]
```

> [!IMPORTANT]
> **Requires Super User**

Install a program or change program version.
If version is absent, latest stable release will be used or repository master branch head.

## Uninstall
```console
pgm-get uninstall [program]
```

> [!IMPORTANT]
> **Requires Super User**

Uninstalls the selected program removing the files from `/os/bin/[program]/*`.

## Update
```console
pgm-get update
```

Updates the local cache of manifest of all programs. Does not modify local registry or programs. Use `pgm-get upgrade` to upgrade programs.

## Upgrade
```console
pgm-get upgrade
```

> [!IMPORTANT]
> **Requires Super User**

Upgrades all programs with a version lower than the current latest stable.
Does not effect programs install with specific version, to update them install them on the latest version.

## List
```console
pgm-get list [installed]
```

List all known programs from manifest and registry.
Use argument `installed` to list only programs installed on this computer.
Lists current stable and installed versions for all installed programs, and indicates if the current version was forced.