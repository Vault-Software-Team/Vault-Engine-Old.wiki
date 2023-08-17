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

# Attaching C# Scripts on a game object
1. Make a new game object and click on it
2. Add a new component called **C# Scripts** \
![image](https://github.com/Vault-Software-Team/Vault-Engine/assets/78621430/9d488825-9018-4995-8044-8207af79dab1)
3. If you followed the first step correctly, you should see scripts appear in this order: Namespace.Class, in our case, it'll be YourNamespace.YourScriptName, click on that to add the script to the GameObject \
![image](https://github.com/Vault-Software-Team/Vault-Engine/assets/78621430/6d74982c-ce12-4a2e-b52b-a4dca74d751b)
4. Play the game and you'll see some actions! Note: If the application crashes from testing a C# script, 99% of times you probably removed **SetObjectID()** from OnStart() method. REMEMBER: SetObjectID() must be called first before getting components!

# Getting Components
Getting a component, like Transform or Rigidbody2D is very easy! It is similar to other engines like Unity 
1. Declare a variable in our class \
![image](https://github.com/Vault-Software-Team/Vault-Engine/assets/78621430/54d23291-adee-40c5-9276-3361ae7633a1)
2. Note: most Vector2, Vector3 etc. need to be **set** to change the value! meaning you cannot do transform.position.x = 5; ! it must be transform.position = new Vector3(0,0,0); Heres an example for moving the GameObject: \
![image](https://github.com/Vault-Software-Team/Vault-Engine/assets/78621430/4513e7fa-41b6-4e2a-82d5-d2fd9635e3cd)

# Mathf API Cheatsheet
```cs
// Vault.Mathf
float Deg2Rad(float value);
float Rad2Deg(float value);
float Abs(float value);
float Acos(float value);
float Asin(float value);
float Atan(float value);
float Atan2(float x, float y);
float Ceil(float value);
float Clamp(float value, float min, float max);
float Cos(float value);
float Sin(float value);
float Sqrt(float value);
float Tan(float value);
float Round(float value);
float Pow(float x, float y);
float Log(float value);
float Log10(float value);
float Max(float x, float y);
float Min(float x, float y);
float Exp(float x);
float Lerp(float from, float to, float lerp_speed);

// Variables
float PI;
float zero
float Infinity
float NegativeInfinity

// Example: Mathf.Sqrt(4);
```

# Component Cheatsheet
## Transform
```cs
// Functions
void LookAt(Vector3 target_position);

// Variables
Vector3 position;
Vector3 rotation;
Vector3 scale;
Vector3 forward;
Vector3 up;
Vector3 right;
// Example: transform.position = new Vector3(1, 0, 0);
```
## Spritesheet Animation
```cs
// Variables
string currentAnimation;
// Example: spritesheetAnimation.currentAnimation = "walk";
```