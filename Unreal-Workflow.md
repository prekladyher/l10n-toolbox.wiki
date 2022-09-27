## General Info

Unreal Engine loads its asset archives (PAK files) from `<Game>/Content/Paks` directory. Localization is usualy done via [`TextLocalizationResource`](https://github.com/EpicGames/UnrealEngine/blob/release/Engine/Source/Runtime/Core/Private/Internationalization/TextLocalizationResource.cpp) assets that are being stored in files with `.locres` suffix.

PAK files are loaded in alphabetical order. Individual assets are identified by their mount path. When a new archive is added to the game its assets overwrite assets from previously loaded archives. This means that you can easily create a new archive named like `zzLanguage.pak` with localizatioon assets (locres, fonts, ...). This additional archive needs to be encrypted with the default encryption key if the game uses asset encryption.

If you need to overwrite assets from a patch archive (archives named `name_[number]_P.pak`), you have to add the patch extension as well (e.g. `zzLanguage_0_P.pak`) as those files are loaded after the main files.


## Creating PAK

PAK files are created with `UnrealPak.exe` tool. This tool is part of Unreal Engine distribution. Be aware that the tool resolves all paths relative to its location so all project paths have to be absolute.

When creating PAK file, you need to provide the following:

* response file - definition of individual files with their mount point
* encryption configuration file - encryption key configuration file (if the archive has to be encrypted)

Sample response file:

```
"D:\work\F1Manager22\Content\Localization\Volta\en\Volta.locres" "../../../F1Manager22/Content/Localization/Volta/en/Volta.locres"
```

Sample encryption config:

```json
{
  "$types": {
    "UnrealBuildTool.EncryptionAndSigning+CryptoSettings, UnrealBuildTool, Version=4.0.0.0, Culture=neutral, PublicKeyToken=null": "1",
    "UnrealBuildTool.EncryptionAndSigning+EncryptionKey, UnrealBuildTool, Version=4.0.0.0, Culture=neutral, PublicKeyToken=null": "2"
  },
  "$type": "1",
  "EncryptionKey": {
    "$type": "2",
    "Name": null,
    "Guid": null,
    "Key": "Q6XOwkTomj4QnhTt54dWnnnJzey7CYV8b+8IDxSJjvk="
  },
  "SigningKey": null,
  "bEnablePakSigning": false,
  "bEnablePakIndexEncryption": true,
  "bEnablePakIniEncryption": true,
  "bEnablePakUAssetEncryption": false,
  "bEnablePakFullAssetEncryption": false,
  "bDataCryptoRequired": true,
  "SecondaryEncryptionKeys": []
}
```

Sample command to create encrypted PAK:

```
D:\apps\UE_4.27\Engine\Binaries\Win64\UnrealPak.exe D:\work\zz-WindowsNoEditor.pak -Create=D:/work/response.txt -cryptokeys=N:/work/crypto.json -encrypt -encryptindex
```

## Useful Links

* https://github.com/panzi/u4pak/blob/master/u4pak.py (only for unencrypted archives)
* https://github.com/jashking/UnrealPakViewer (great PAK browser)
* https://github.com/allcoolthingsatoneplace/UnrealPakTool (standalone UnrealPak when you don't want to install UE)
* https://github.com/devinacker/UnrealKey (tool fo extracting AES keys from running games)
