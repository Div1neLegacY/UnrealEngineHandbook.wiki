## 1) .uproject files are not resolving to correct engine version and not allowing creation of solution build files
* This is rare, but possible, even after fixing the file association, the directory where you have unreal engine downloaded/installed may not be recognized as an Unreal Engine installation. So if you're experiencing this issue, then copy the "UnrealVersionSelector" application at "C:\Program Files (x86)\Epic Games\Launcher\Engine\Binaries\Win64", go to %UNREAL_ENGINE_INSTALLATION%\Engine\Binaries\Win64, paste the file there, run the app, and select "Yes" to the prompt. Note that by default on Windows, the engine directory for launcher builds will usually be C:\Program Files\Epic Games\UE_{version-number}\Engine\Binaries\Win64

## 2) Hot Reload crashes editor occasionally (usually on BP re-loading)
![image](https://github.com/user-attachments/assets/a907b739-e304-4975-acb7-7ff96c562e0e)

