Vault Engine has multiple scripting languages to choose from. This page is mainly about Lua Scripting.

# Making a Lua Script
1. In the **Editor**, go to **Assets** and create a folder called scripts (optional)
2. Click **New File** button \
![Screenshot from 2023-02-28 14-33-01](https://user-images.githubusercontent.com/78621430/221884550-97143166-9135-4e7c-ad5f-03c6b688fd94.png)
3. Click **Lua Script** \
![Screenshot from 2023-02-28 14-33-30](https://user-images.githubusercontent.com/78621430/221884686-bbff44f6-de42-4c68-9dbf-440aa975c6a1.png)
4. Right click on the file and then rename the file to whatever you want and then (No spaces)
5. Click on the file go to **Text Editor** or use a Code Editor to edit the lua file and change everything containing **new_script** to the file name you gave it \
![Screenshot from 2023-02-28 14-35-31](https://user-images.githubusercontent.com/78621430/221885235-7fa9db12-3544-410c-8485-c8ce63c280f3.png)
![Screenshot from 2023-02-28 14-36-09](https://user-images.githubusercontent.com/78621430/221885388-a048d93b-c394-4a02-ae60-c131a3d9c289.png)

# Logging
There is three functions to use to write to the editor console, **Log**, **Warning** and **Error** \
![Screenshot from 2023-02-28 14-38-36](https://user-images.githubusercontent.com/78621430/221886656-b30ce863-aae8-40c4-8a5e-ef499236c145.png)

# Modifying Components
To modify a component using Lua, first get a component by using GetComponent() then change the values and after you are done, call function UpdateComponent(component_variable) \
![Screenshot from 2023-02-28 14-42-42](https://user-images.githubusercontent.com/78621430/221887199-1417caba-8ffb-442a-88ff-a084e9c624e0.png)

# Inputs
* IsKeyPressed(key); // get a key using Input.KEY_W
* IsKeyReleased(key); // get a key using Input.KEY_W
* IsMouseButtonPressed(key); // 0 = left click, 1 = right click
* IsMouseButtonReleased(key); // 0 = left click, 1 = right click
* GetHorizontalAxis();
* GetVerticalAxis();
* GetMouseXAxis();
* GetMouseYAxis();
* SetMouseHidden(boolean);
* SetMousePosition(x, y);

# Global Variables
* Delta Time `Timestep.DeltaTime`
* Ambient `Vault.Ambient`
* Exposure `Vault.Exposure`

# Events
![Screenshot from 2023-02-28 14-52-52](https://user-images.githubusercontent.com/78621430/221890230-c5ababfb-abff-4b32-9c8b-e32c7397473f.png)

# Audio
* PlayAudio("assets/audio.mp3", 0.5, false); // path, volume, loop, (optional) channel)
* StopMusic(channel)
* PlayMusic("assets/music.mp3", 0.5, false); // path, volume, loop
* StopMusic()

