IMGUI Dx9 Hook

This project serves as a base project for any 32bit application running dx9.
- Utilising IMGUI and Min Hook
- Manually Map using any mapping tool.
- VK_INSERT opens and closes the menu.
- VK_END Panic unloads the menu.

## toolset for Visual Studio 2026
Visual Studio 2026 ne fournit plus le toolset v143 (VS 2022) par défaut, et son toolset principal n'est pas v180 mais v145. Le paramètre v180 que je t'ai fait essayer n'existe donc pas sous ce nom.

### Changer le toolset dans le fichier projet
Modifier directement le fichier ```.vcxproj``` pour remplacer v143 par v145. Lance cette commande dans PowerShell :
```bash
(Get-Content "base-projet\IMGUI Dx9 Hook.vcxproj") -replace 'v143', 'v145' | Set-Content "base-projet\IMGUI Dx9 Hook.vcxproj"
```
