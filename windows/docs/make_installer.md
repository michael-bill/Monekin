# Package a Windows installer

Build the Windows release from the repository root.

```powershell
flutter build windows --release
```

Open [exe-builder.iss](../exe-builder.iss) in Inno Setup and compile it. The script packages the x64 build and writes `Monekin.exe` to `.releases/Monekin` next to the repository directory. Set the publisher, project URLs, and installer ID in the script before distributing a build from your fork.
