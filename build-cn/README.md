# XIVCombo — CN build

Fork of [MKhayle/XivComboPlugin](https://github.com/MKhayle/XivComboPlugin) (GPL-3.0) with a fix for the
Chinese (蓝卫月 / DalamudCN) client, plus an offline build project.

## The bug

`ConfigWindow.GetSkillName` / `GetStatusName` used to compute the excel language like this:

```csharp
Language language = (Language)Service.ClientState.ClientLanguage + 1;
```

On the CN client `ClientState.ClientLanguage` is `-1` (a value the Lumina `Language` enum does not
define), so the `conv.u2 / +1 / conv.u2` sequence the compiler emits wraps around to
`Language.None`. The tooltip also does a hardcoded `GetSheet<Action>(Language.English)` lookup, which
the CN client cannot satisfy because it ships no English excel block.

Both paths fail inside Lumina: for an unsupported language it falls back to `Language.None`
internally and creating that sheet throws

```
Lumina.Excel.Exceptions.UnsupportedLanguageException: Specified excel language is not supported for the sheet.
Actual value was None.
```

which made the `/pcombo` window fail to draw on every frame.

## The fix

* `GetSheet<T>()` is called without an explicit language, so Lumina resolves
  `ExcelModule.Language` itself — the same path `GetSkillIcon()` always used successfully.
* The English reference name is looked up best-effort in `TryGetEnglishSkillName`; when the client
  has no English excel data the lookup is skipped and the tooltip shows the localized name only.

## Building

Upstream builds with `Sdk="Dalamud.NET.Sdk/15.0.0"`, which resolves from the goatcorp GitHub
Packages feed and needs credentials. `build-cn/` compiles the same sources against the Dalamud
assemblies already installed by the launcher:

```powershell
dotnet build build-cn/XIVComboCN.csproj -c Release
# Dalamud lives somewhere else? point at it explicitly:
# dotnet build build-cn/XIVComboCN.csproj -c Release -p:DalamudLibPath="C:\path\to\Hooks\dev\"
```

The output is `XIVComboV20261128.dll` (assembly name matches the plugin `InternalName`), which is
packaged for the plugin repository as

```
XIVComboV20261128.dll
XIVComboV20261128.pdb
XIVComboV20261128.json
```

## Notes

* `InternalName` is `XIVComboV20261128` instead of `XIVCombo` so that Dalamud can install it from a
  third-party repository; Dalamud refuses to let a third-party repo replace a plugin that is already
  installed from the official repo. Disable the official XIVCombo before using this one — both hook
  the same hotbar icons.
* Keep the internal name stable. Changing it makes Dalamud treat the build as a different plugin, so
  users lose their enabled-combo settings.
