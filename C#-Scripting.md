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

        // This function will get called if a mouse is over the GameObject
        void OnMouseEnter()
        {

        }

        // This function will get called if a mouse isn't over the GameObject anymore
        void OnMouseExit()
        {

        }
        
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

// Mathf is contained in Vault namespace, you must have using Vault; at the top of your script file.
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
NOTE: The component names are the type names to get a component with, Example: GetComponent<CameraComponent>();
## Transform
```cs
// To get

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
## SpritesheetAnimation
```cs
// Variables
string currentAnimation;
// Example: spritesheetAnimation.currentAnimation = "walk";
```
## SpriteRenderer
```cs
// Variables
string texture; // contains the path of the texture file, you can set a new texture by setting a new path, texture = "assets/new.png"
Vector3 color; // the color of the sprite
```
## SpriteAnimation
```cs
// Variables
string currentAnimation;
// Example: spritesheetAnimation.currentAnimation = "walk";
```
## Rigidbody3D
```cs
// Functions
void AddForce(Vector3 force);
void AddTorque(Vector3 torque);
void AddForceAtPosition(Vector3 force, Vector3 pos);
void SetVelocity(Vector3 velocity);
Vector3 GetVelocity();
void SetAngularVelocity(Vector3 AngularVelocity);
Vector3 GetAngularVelocity();
void SetPosition(Vector3 pos);
// Example rigidbody3d.AddForce(new Vector3(25, 0, 0));
```
## Rigidbody2D
```cs
// Functions
void SetVelocity(float x, float y);
void SetAngularVelocity(float velocity);
void SetPosition(float x, float y);
void Force(float x, float y);
void Torque(float torque);

// Variables
Vector2 velocity;
int type;

// Example: rigidbody2d.SetVelocity(5, 0);
```
## CameraComponent
```cs
// Variables
float fov;
float near;
float far;
bool mode2D; // If the camera is rendered in 2D
Vector3 forward;
Vector3 right;
```
## BoxCollider3D
```cs
// Variables
Vector3 size // The colliders size boundaries
```

## BoxCollider2D
```cs
// Variables
float density;
float friction;
float restitution;
float restitutionThreshold;
bool trigger;
```

## Bloom
```cs
// Variables
Vector3 color; // the blooms color
```

## Audio3D
```cs
// Variables
float volume;
float pitch;
float max_distance;
bool loop;
Vector3 velocity;
string audioClip;
```

## Text3D
```cs
// Variables
string text;
float scale; // The text size/scale
float y_offset; // How far the lines should be
```

# Main API Cheatsheet
## Main
```cs
// class Main in Vault namespace
// Functions
void ExitProgram();
// Variables;
float deltaTime;

// Example: Main.ExitProgram()
// Example 2: Mathf.Lerp(transform.position.x, target.position.x, speed * Main.deltaTime);
```

## GameObject
```cs
// class GameObject in Vault namespace
string GetIDByName(string name);
string GetIDByTag(string tag);
void RemoveGameObject(string id); // NOTE: This schedules the GameObject to be removed at the end of the current frame, meaning you got to check if it's been removed the next frame !! same with Instantiate and Scene Change!
void InstantiatePrefab(string prefab_path);
void InstantiatePrefabWithProperties(string prefab_path, Vector3 position, Vector3 rotation, string parent_id) // parent_id is an optional argument, by default its NO_PARENT.

// Example: GameObject.InstantiatePrefab("assets/prefabs/cube.prefab");
// Example: GameObject.RemoveGameObject(GameObject.GetIDByName("Item"));
```

## Debug
```cs
// class Debug in Vault namespace
void Log(string text);
void Error(string text);
void Warning(string text);

// These print in the vault engines console
```

## Discord
```cs
// class Discord in Vault namespace
void Init(client_id);
void SetPresence(string details, string state, string largeImageKey, string largeImageText, string smallImageKey, string smallImageText);

// Discord.Init("CLIENT_ID"); must be called in OnStart();
// Discord.SetPresence can be called in OnUpdate();
```

## Audio (2D Audio, kinda obselete STILL USABLE)
```cs
// class Audio in Vault namespace
void Play(string file, float volume, bool loop, int channel = -1);
void Music(string file, float volume, bool loop);
```

## Input
```cs
// class Input in Vault namespace
int KEY_SPACE = 32;
int KEY_APOSTROPHE = 39;  /* ' */
int KEY_COMMA = 44;  /* , */
int KEY_MINUS = 45;  /* - */
int KEY_PERIOD = 46;  /* . */
int KEY_SLASH = 47;  /* / */
int KEY_0 = 48;
int KEY_1 = 49;
int KEY_2 = 50;
int KEY_3 = 51;
int KEY_4 = 52;
int KEY_5 = 53;
int KEY_6 = 54;
int KEY_7 = 55;
int KEY_8 = 56;
int KEY_9 = 57;
int KEY_SEMICOLON = 59;  /* ; */
int KEY_EQUAL = 61;  /* = */
int KEY_A = 65;
int KEY_B = 66;
int KEY_C = 67;
int KEY_D = 68;
int KEY_E = 69;
int KEY_F = 70;
int KEY_G = 71;
int KEY_H = 72;
int KEY_I = 73;
int KEY_J = 74;
int KEY_K = 75;
int KEY_L = 76;
int KEY_M = 77;
int KEY_N = 78;
int KEY_O = 79;
int KEY_P = 80;
int KEY_Q = 81;
int KEY_R = 82;
int KEY_S = 83;
int KEY_T = 84;
int KEY_U = 85;
int KEY_V = 86;
int KEY_W = 87;
int KEY_X = 88;
int KEY_Y = 89;
int KEY_Z = 90;
int KEY_LEFT_BRACKET = 91;  /* [ */
int KEY_BACKSLASH = 92;  /* \ */
int KEY_RIGHT_BRACKET = 93;  /* ] */
int KEY_GRAVE_ACCENT = 96;  /* ` */
int KEY_WORLD_1 = 61; /* non-US #1 */
int KEY_WORLD_2 = 62; /* non-US #2 */

/* Function keys */
int KEY_ESCAPE = 256;
int KEY_ENTER = 257;
int KEY_TAB = 258;
int KEY_BACKSPACE = 259;
int KEY_INSERT = 260;
int KEY_DELETE = 261;
int KEY_RIGHT = 262;
int KEY_LEFT = 263;
int KEY_DOWN = 264;
int KEY_UP = 265;
int KEY_PAGE_UP = 266;
int KEY_PAGE_DOWN = 267;
int KEY_HOME = 268;
int KEY_END = 269;
int KEY_CAPS_LOCK = 280;
int KEY_SCROLL_LOCK = 281;
int KEY_NUM_LOCK = 282;
int KEY_PRINT_SCREEN = 283;
int KEY_PAUSE = 284;
int KEY_F1 = 290;
int KEY_F2 = 291;
int KEY_F3 = 292;
int KEY_F4 = 293;
int KEY_F5 = 294;
int KEY_F6 = 295;
int KEY_F7 = 296;
int KEY_F8 = 297;
int KEY_F9 = 298;
int KEY_F10 = 299;
int KEY_F11 = 300;
int KEY_F12 = 301;
int KEY_F13 = 302;
int KEY_F14 = 303;
int KEY_F15 = 304;
int KEY_F16 = 305;
int KEY_F17 = 306;
int KEY_F18 = 307;
int KEY_F19 = 308;
int KEY_F20 = 309;
int KEY_F21 = 310;
int KEY_F22 = 311;
int KEY_F23 = 312;
int KEY_F24 = 313;
int KEY_F25 = 314;
int KEY_KP_0 = 320;
int KEY_KP_1 = 321;
int KEY_KP_2 = 322;
int KEY_KP_3 = 323;
int KEY_KP_4 = 324;
int KEY_KP_5 = 325;
int KEY_KP_6 = 326;
int KEY_KP_7 = 327;
int KEY_KP_8 = 328;
int KEY_KP_9 = 329;
int KEY_KP_DECIMAL = 330;
int KEY_KP_DIVIDE = 331;
int KEY_KP_MULTIPLY = 332;
int KEY_KP_SUBTRACT = 333;
int KEY_KP_ADD = 334;
int KEY_KP_ENTER = 335;
int KEY_KP_EQUAL = 336;
int KEY_LEFT_SHIFT = 340;
int KEY_LEFT_CONTROL = 341;
int KEY_LEFT_ALT = 342;
int KEY_LEFT_SUPER = 343;
int KEY_RIGHT_SHIFT = 344;
int KEY_RIGHT_CONTROL = 345;
int KEY_RIGHT_ALT = 346;
int KEY_RIGHT_SUPER = 347;
int KEY_MENU = 348;

int KEY_LAST = 348;

// controller keys
int KEY_CONTROLLER_A = 0;
int KEY_CONTROLLER_B = 1;
int KEY_CONTROLLER_Y = 3;
int KEY_CONTROLLER_X = 2;
int KEY_CONTROLLER_L1 = 4;
int KEY_CONTROLLER_R1 = 5;
// start, select
int KEY_CONTROLLER_START = 7;
int KEY_CONTROLLER_SELECT = 6;
// L3, R3
int KEY_CONTROLLER_L3 = 9;
int KEY_CONTROLLER_R3 = 10;
// up, down, left, right
int KEY_CONTROLLER_UP = 11;
int KEY_CONTROLLER_DOWN = 13;
int KEY_CONTROLLER_LEFT = 14;
int KEY_CONTROLLER_RIGHT = 12;

// Functions
bool IsKeyPressed(int key);
bool IsKeyReleased(int key);
bool IsMouseButtonPressed(int button);
bool IsMouseButtonReleased(int button);
int GetHorizontalAxis();
int GetVerticalAxis();
int GetMouseXAxis();
int GetMouseYAxis();
void SetMouseHidden(bool hidden);
void SetMousePosition(float x, float y);

// Example: if(Input.IsKeyPressed(Input.KEY_W) { /* do something here */ }
```

## Scene (still work-in-progress might crash)
```cs
string LoadScene(string scene_file_path);
// Example: Scene.LoadScene("assets/level2.vault");
```

## SaveFile namespace
```cs
bool SaveVariable(string save_file_path, string variable_name, string value)
OR
bool SaveVariable<T>(string save_file_path, string variable_name, T value)
// Example: SaveFile.SaveVariable<Vector3>("assets/data.save", "position", transform.position);
// Example: SaveFile.SaveVariable("assets/data.save", "position", "some data here");
bool DeleteVariable(string save_file_path, string variable_name);
T? GetVariable<T>(string save_file_path, string variable_name);
// Example: SaveFile.GetVariable<int>("assets/data.save", "coins");
```

## Format namespace
```cs
string ToString(float value);
string ToString(double value);
// Example: Debug.Log("Value: " + Format.ToString(myFloatOrDoubleValue));
```

# ImGui
Since ImGui is still a work-in-progress, you can read the source file in cs-assembly/API/ImGui/imgui.cs

# Example script
```cs
using System;
using Vault;

namespace TextChanging
{
    public class ChangeText : Entity
    {
        Text3D text3D;

        bool pressed = false;
        bool is_happy = false;

        void OnStart()
        {
            // We set the entity data
            SetObjectID();

            // We get the Text3D component that the GameObject has
            text3D = GetComponent<Text3D>();
        }

        void OnUpdate()
        {
            // We check if we pressed the space key, if we did set is happy to the opposite of its current value
            if (Input.IsKeyPressed(Input.KEY_SPACE) && !pressed)
            {
                is_happy = !is_happy;
                pressed = true;
            }
            else if (Input.IsKeyReleased(Input.KEY_SPACE) && pressed)
            {
                // If the key was released then make the pressed go away
                pressed = false;
            }

            text3D.text = is_happy ? "I'm happy!" : "I'm sad!";
        }

        void OnMouseEnter(){}
        void OnMouseExit(){}
        void OnGUI(){}
    }
}
```