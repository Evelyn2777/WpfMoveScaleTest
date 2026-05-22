# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

This is a WPF (Windows Presentation Foundation) .NET 8.0 desktop application — a drag-to-move and scroll-to-zoom demo control (`MoveScaleHost`). It is a single-project solution with no test projects, no backend services, and no databases.

### Platform Limitation

**WPF is Windows-only.** The `net8.0-windows` target framework and `<UseWPF>true</UseWPF>` mean the application cannot be executed on Linux. However, cross-compilation (build + restore) works on Linux with the `EnableWindowsTargeting` property.

### Build & Lint Commands

All commands require `DOTNET_ROOT=$HOME/.dotnet` and `PATH=$DOTNET_ROOT:$PATH` to be set (added to `~/.bashrc` during setup).

| Task | Command |
|------|---------|
| Restore | `dotnet restore -p:EnableWindowsTargeting=true` |
| Build | `dotnet build -p:EnableWindowsTargeting=true` |
| Build (strict) | `dotnet build -p:EnableWindowsTargeting=true -warnaserror` |
| Format check | `dotnet format MoveScaleTest/MoveScaleTest.csproj --verify-no-changes --no-restore` |

### Key Notes

- There are **no test projects** in this solution. Validation is done via successful build compilation.
- The single NuGet dependency is `EleCho.WpfSuite.Helpers` v0.9.0.1.
- `dotnet run` will fail on Linux with exit code 150 (missing `Microsoft.WindowsDesktop.App` runtime). This is expected.
- The `--no-restore` flag on `dotnet format` avoids the `EnableWindowsTargeting` issue since format doesn't support MSBuild properties directly.
