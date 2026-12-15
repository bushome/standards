# Building from source

Each repository's README is the authority for building that repository. This page shows how the
repositories fit together when you build more than one of them, and which folder names some of them
depend on.

## Requirements

- Visual Studio 2026 with the **Desktop development with C++** workload (v145 toolset) and its bundled vcpkg
- Git
- Windows x64

## Recommended workspace layout

Clone everything you need side by side in one folder:

```
<workspace>\
  Directory.Build.props   optional: lets the in-house plugins share the API checkouts below
  AsaApi\                 git clone https://github.com/bushome/AsaApi.git AsaApi
  ARK-Server-API\         git clone https://github.com/bushome/AseApi-Aquatica.git ARK-Server-API
  ASA-Plugins\            git clone https://github.com/bushome/ASA-Plugins.git
  ASE-Plugins\            git clone https://github.com/bushome/ASE-Plugins.git
  PlayerLogin\            any in-house plugin, e.g. git clone https://github.com/bushome/PlayerLogin.git
  SpawnControl\           ...
```

Only clone what you need. The ASA side needs `AsaApi`; the ASE side needs `ARK-Server-API`.

### Folder names that matter

| Folder | Required name | Why |
|---|---|---|
| AsaApi fork | `AsaApi` | ASA-Plugins finds it at `..\AsaApi` from its own folder. |
| AseApi fork | `ARK-Server-API` | ASE-Plugins finds it at `..\ARK-Server-API`. The name comes from the original project; clone the fork into that folder name. |

**Pre-Aquatica ASE servers** (Steam `preaquatica` branch): clone `https://github.com/bushome/AseApi.git`
into `ARK-Server-API` instead of AseApi-Aquatica. Everything else stays the same.

ASE-Plugins' `.gitmodules` lists an `ARK-Server-API` submodule. It isn't used by these paths; the sibling
folder is.

## Sharing one API checkout with the in-house plugins (optional)

The in-house plugin repos (PlayerLogin, SpawnControl, ServerComms and the rest) build against their own
`ASA\extern\AsaApi` and `ASE\extern\AseApi` submodules by default, so a single clone with
`--recurse-submodules` builds on its own. If you build several of them, you can point them all at the API
checkouts above instead, and skip the submodules.

Each project reads two MSBuild properties, `AsaApiDir` and `AseApiDir`, and falls back to its submodule
when they aren't set. MSBuild automatically imports the nearest `Directory.Build.props` above a project,
so one file at the workspace root sets them for every project below it:

```xml
<!-- <workspace>\Directory.Build.props -->
<Project>
  <PropertyGroup>
    <AsaApiDir>$(MSBuildThisFileDirectory)AsaApi\</AsaApiDir>
    <AseApiDir>$(MSBuildThisFileDirectory)ARK-Server-API\</AseApiDir>
  </PropertyGroup>
</Project>
```

- Leave out a line if you don't build that side.
- With the file in place, the in-house plugins don't need their submodules checked out.
- If a project can't find the API headers or library, its build stops early with a message saying which
  folder it looked in and how to fix it.
- Keep the checkouts at the API version you mean to build against. Struct layouts can change between API
  versions.

## Build order

**ASA**

1. `AsaApi\AsaApi.sln`, **Release | x64**. This produces `AsaApi\out_lib\AsaApi.lib` and, through vcpkg,
   the packages that ASA-Plugins includes from `AsaApi\AsaApi\vcpkg_installed`. ASA-Plugins needs this
   build; the in-house plugins can use the `AsaApi.lib` from an AsaApi release zip instead.
2. `ASA-Plugins\Permissions\Permissions.sln`, **Ark | x64**. ArkShop links the `Permissions.lib` it produces.
3. `ASA-Plugins\ArkShop\ArkShop.sln`, **Release | x64**.
4. Any in-house plugin: `<Plugin>\ASA\<Plugin>.sln`, **Release | x64**.

**ASE**

1. Nothing to build for the API: both AseApi lines carry `out_lib\ArkApi.lib`.
2. `ASE-Plugins\Permissions\Permissions.sln`, **Ark | x64**, then `ASE-Plugins\ArkShop\ArkShop.sln`,
   **Release | x64**.
3. Any in-house plugin: `<Plugin>\ASE\<Plugin>.sln`, **Release | x64**.

The first build of each project downloads its vcpkg packages, which takes a while. Later builds don't.

## Output

- In-house plugins assemble the complete plugin folder in `ASA\out\<Plugin>\` or `ASE\out\<Plugin>\`: the
  DLL, its PDB, `config.json`, `config.commented.json`, `PluginInfo.json` and the third-party notices. Copy
  that folder to `ShooterGame\Binaries\Win64\ArkApi\Plugins\` on the server.
- Ready-built zips for every project are on each repository's Releases page.
