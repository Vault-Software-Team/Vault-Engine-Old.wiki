# Compiling your first script
1. [Download **dotnet 6.0** or higher](https://dotnet.microsoft.com/en-us/download) and set the PATH
2. Open Vault Engine
3. Go to Files and click **Create C# Project** \
![image](https://github.com/Vault-Software-Team/Vault-Engine/assets/78621430/7a23c49b-e003-4c44-842d-6ff3f0f38700)
4. Reopen Vault Engine
5. Create a new C# file in ProjectDir/cs-assembly (it wont work if it's in assets folder, must be in cs-assembly)
6. Paste the following:
```cs
using System;
using Vault;

namespace YourNamespace
{
    public class YourScriptName : Entity
    {
        // OnStart gets called once
        void OnStart()
        {
            SetObjectID(); // DO NOT Remove this line! This line basically sets up the entire script!
        }

        // OnUpdate gets called every frame
        void OnUpdate()
        {

        }

        // OnGUI Gets called in GUI Space, you can use ImGui API to make simple debugging GUIs, only testable in a game build
        void OnGUI()
        {

        }
    }
}
```
7. Go back to Vault Engine & Click **Compile C# Assemblies** \
![image](https://github.com/Vault-Software-Team/Vault-Engine/assets/78621430/a10b41cf-558a-4531-9ed6-c4d8e899cfee)
- The compiler information is displayed in the console of Vault Engine
9. After it finished compiling, Click **Reload C# Assemblies** \
![image](https://github.com/Vault-Software-Team/Vault-Engine/assets/78621430/e475ddab-f5c7-4ea9-9ad8-00d55cdfaeb0)
10. Done! You have successfully compiled your first C# Script! 
