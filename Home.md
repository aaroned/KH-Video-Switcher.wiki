# Welcome to the KH Switcher Wiki!

<img src="https://github.com/aaroned/KH-Video-Switcher/blob/master/Support/Readme%20Images/hero-v3.png" alt="KH Switcher" width="800">

---

> [!warning]
> This wiki is a work in progress. Some sections may be incomplete or change over time. Feel free to reach out if you have any questions or need assistance!

# What is KH Switcher?

**KH Switcher** is a simple control program that works with **OBS (Open Broadcaster Software)** to manage what is shown:
- On the **Kingdom Hall monitors**, and
- To those connected via **Zoom**.

Think of KH Switcher as a **remote control for OBS**. This combination makes it easy to switch between **camera angles**, control a **PTZ camera** and share **media**, all while giving operators clear and simple controls.

# How Everything Works Together

There are three key parts:
1. **OBS** - Does the video mixing and sends mix to Zoom
2. **KH Switcher Media (Server)** - Connects to OBS

   <img src="https://github.com/aaroned/KH-Video-Switcher/blob/master/Support/Readme%20Images/kh-media-v3.png" alt="KH Switcher when running in server mode." height="200">

   _KH Switcher when running in server mode._
    
3. **KH Switcher Zoom (Client)** – Sends commands to KH Switcher Media

   <img src="https://github.com/aaroned/KH-Video-Switcher/blob/master/Support/Readme%20Images/kh-zoom-v3.png" alt="KH Switcher when running in client mode." height="200">

   _Example of what KH Switcher may look like when running in client mode._
    

As depicted in the diagram below, commands from KH Switcher Zoom (Client) travel over the local network to KH Switcher Media (Server), which then tells OBS what to do. 

```mermaid
flowchart LR
A("OBS") <---> B("KH Switcher Media (Sever)") <--> C("KH Switcher Zoom (Client)")
```

# Why Are There Two Versions of KH Switcher?
Splitting KH Switcher into **Media** and **Zoom** allows flexibility:
- One computer can control hall displays
- Another computer can control Zoom output
- Or both can run on the same computer

## Two Computer Setup Example
- **Media Computer**
    - Runs OBS
    - Runs KH Switcher Media
    - Connected to cameras, audio, and hall displays
- **Zoom Attendant Computer**
    - Runs KH Switcher Zoom
    - Chooses what Zoom participants see 

Both versions of this program can also be installed and operated from the same computer. The key is really to understanding why the program is split in two as this enables you to make best use of it in your congregation’s circumstances. 


> [!important]
> ****Startup Order (v3.0.0.0+):**** As of v3, you can open KH Switcher in any order — the client will automatically connect once the server and OBS are running. No manual sequencing needed.<br>****If you're on an older version****, start programs in this order: 1. OBS → 2. KH Switcher Media → 3. KH Switcher Zoom. Upgrade to the latest release to remove this requirement.


# Friendly Names Used in This Wiki

To keep things simple:
- **KH Switcher Media** = Server (controls OBS)
- **KH Switcher Zoom** = Client (controls Zoom output)

These names are used throughout the rest of this documentation.

# Installing KH Switcher

## Download
Download the latest installer from the **Releases** page:

https://github.com/aaroned/KH-Video-Switcher/releases

## Installation Steps

1. Right‑click the installer and choose **Run as Administrator**
2. Follow the setup wizard
3. Choose whether to install:
    - KH Switcher Media
    - KH Switcher Zoom
    - Or both

During installation, Windows Firewall will automatically be configured to allow communication on **port 7004**.

After installation, desktop shortcuts will be created for each component.

>[!important]
>KH Switcher will not work yet. OBS must be configured first.


# Configuring OBS

OBS, or Open Broadcaster Software, is a free and open-source software for video recording and live streaming. It allows users to capture and mix video and audio from multiple sources, making it a popular choice for content creators and live event producers.

As we have already discussed, KH Switcher is like a remote control for OBS. It talks to OBS and switches between different camera views or video sources that we set up. OBS then sends the video feed to Zoom using a tool built into OBS called a Virtual Camera. This Virtual Camera appears in Zoom as webcam and is how we will send everything, videos and camera shots, to Zoom. 

<img src="https://obsproject.com/assets/images/features-new/hero.png" alt="Default OBS Layout" width="400">

The layout of OBS can be customised, but by default, it shows the output front and centre with scenes and sources listed below.

# Connecting KH Switcher Media to OBS

First, we need to establish communication between OBS and KH Switcher Media. OBS version 30 or later includes WebSocket v5.0 pre-installed. To enable it, click **Tools** in the OBS menu bar and select **WebSocket Server Settings**. Check the top checkbox to enable the server, then click **Show Connection Info** and make note of the server password.

**In KH Switcher Media (v3.0.0.0+)**, open **File → Settings → OBS Connection** and enter the server password. You can test the connection to confirm it’s working and then click **Save**.

<details>
<summary>⚙️ Older versions — manual config file editing</summary>

Locate the configuration file in the installation directory (default: `C:/Program Files (x86)/KH Switcher/KH Switcher Media/`) and update the following two variables in the `<appSettings>` section:

- **`OBSPassword`** — set this to the password shown in OBS's WebSocket Server Settings.
- **`OBSURL`** — if OBS is running on a different computer, replace `127.0.0.1` with that computer's IP address. Leave it unchanged if OBS is on the same machine.

```xml
<!-- Before -->
<add key="OBSURL" value="ws://127.0.0.1:4455" />
<add key="OBSPassword" value="" />

<!-- After (example) -->
<add key="OBSURL" value="ws://192.168.0.5:4455" />
<add key="OBSPassword" value="yourPasswordHere" />
```

> 💡 **Tip:** If you can't save the file, open Notepad as Windows Administrator, then use **File → Open** to navigate to and edit the config file.

</details>

That's it! KH Switcher should now be connected to OBS.

---

### Using KH Switcher Across Two Computers

If KH Switcher Zoom is installed on a separate computer, you'll need to point it at the machine running KH Switcher Media (the server).

**In KH Switcher Zoom (v3.0.0.0+)**, open **File → Settings → Server Connection** and replace `localhost` with the IP address of the server computer. You can test the connection to confirm it’s working and then click **Save**.

<details>
<summary>⚙️ Older versions — manual config file editing</summary>

In the KH Switcher Zoom configuration file, update the `ServerURL` variable:

```xml
<!-- Before -->
<add key="ServerURL" value="http://localhost:7004/" />

<!-- After -->
<add key="ServerURL" value="http://192.168.0.5:7004/" />
```

</details>

> [!important]
> Ensure the server computer has a **static IP address**. Best practice is to assign static IPs to both computers and any PTZ cameras via your router's settings.

# Creating Scenes

For our purposes we want to create a set of scenes with different camera shots and also a scene to show what media is being played on the hall monitors. Scenes are essentially collections of sources that can be switched between during a live stream or recording. Sources are the individual elements that make up a scene, such as video capture devices or display captures. OBS allows users to mix and match sources to create unique scenes that can be switched between seamlessly during a live stream or recording.

To create a scene in OBS, follow these steps:

1. Open OBS and click the "+" button in the "Scenes" box to create a new scene.
2. Name the new scene.
3. Click the "+" button in the "Sources" box to add a new source to the scene.
4. Choose the type of source you want to add, such as a display capture or a video capture device.
5. Configure the source settings as needed.
6. Repeat steps 3-5 to add additional sources to the scene.

As an example here is a list of some scenes that we might create for a typical installation:

<img src="https://github.com/aaroned/KH-Video-Switcher/blob/master/Support/Readme%20Images/ScenesOBS.png" alt="OBS Scenes">

- Media
    
    This scene will capture the display of what is being sent to the auditorium monitors. Then whenever an image or video is displayed, by selecting the “Media” scene we can send that same source to those tied in on zoom.
    
- Podium
    
    This scene will include the camera as the main source and also a “Browser” source to call the camera preset.
    
- WTR
    
    This scene will include the camera as the main source and also a “Browser” source to call the camera preset.
    
- Table
    
    This scene will include the camera as the main source and also a “Browser” source to call the camera preset.
    
- FTB
    
    For the “FTB”, or Fade to Black, scene we simply want an empty scene which by default has a black background. This is used to switch to in-between parts while the microphone is being adjusted if desired. 
    

> [!tip]
> These scenes can but customised and seperate scenes should be created for all presets that you wish to use. It would be wise however to keep this list as simple as possible to avoid confusion and mistakes.


## Add Sources

### How to add a Display Capture

To add a display capture source in OBS, follow these steps:

1. First, open OBS and make sure you have an existing scene to work with. If not, you can create a new scene by clicking the "+" button in the "Scenes" box.
2. Next, click the "+" button in the "Sources" box to add a new source to the scene. This will bring up a list of available sources that you can choose from.
3. In this case, you want to choose "Display Capture" from the list of available sources. This will allow you to capture a specific display on your computer screen.
4. Once you have selected "Display Capture," you can name the source if desired. This can be helpful if you have multiple sources in your scene, as it will help you keep track of them.
5. You can now configure the source settings as needed, such as choosing which display to capture. You can also adjust the resolution and frame rate of the capture, as well as any other settings that might be relevant.
6. Finally, click "OK" to add the source to the scene. Once the source is added, you can resize and position it as needed within the scene.

### How to add a Camera Source

To set a camera as a source in OBS, follow these steps:

1. Open OBS and click the "+" button in the "Sources" box to add a new source.
2. Select "Video Capture Device" from the list of available sources.
3. Give the source a name if desired.
4. Choose the camera you want to use from the dropdown menu.
5. Configure the settings for the camera as needed, such as resolution and frame rate.
6. Click "OK" to add the camera as a source in OBS.

Once the camera is added as a source, it can be included in a scene and switched between during a live stream or recording.

### How to add a Browser Source

To recall the PTZ presets we need to add a unique url to each scene. To add this preset url, follow these steps:

1. Open OBS and click the "+" button in the "Sources" box to add a new source.
2. Select "Browser..." from the list of available sources.
3. In the dialog box, enter a name for the browser source (e.g., "PTZ Preset- Podium #1").
4. Enter the URL address of the PTZ camera preset.
5. Scroll down and check the "Refresh browser when scene becomes active" toggle to enable automatic refreshing.
6. Click "OK" or "Apply" to add the browser source to the scene.

>💡 For more information on creating the URL’s that control the presets please see the section “Calling Presets”



## Scene Transitions

To mask the movement of the PTZ camera and give a clean fade between shots, we want to use a scene transition called a stinger.  

1. Open OBS and click the  ‘+” button in the “Scene Transition” area and select “Stinger”.
2. Upload the video file to the stinger configuration page and set the transition time to 500ms.
3. Click "OK" to add the stinger to the list of available transitions and ensure that it his select from the dropdown in the “Scene Transition” area.

[Stinger90 Quick.mov](https://github.com/aaroned/KH-Video-Switcher/raw/refs/heads/master/Support/Stinger%20Files/Stinger90%20Quick.mov)

[Stinger120 Quick.mov](https://github.com/aaroned/KH-Video-Switcher/raw/refs/heads/master/Support/Stinger%20Files/Stinger120%20Quick.mov)

# Using a PTZ Camera

When we change scene in OBS the desire is for the camera to automatically move to the right camera position. To achieve this we first need to save all of our presets we will require.

> [!tip]
> When setting presets its often better to have a slightly wider shot to accomodate the tallest and shortest participants rather than multiple presets that are zoomed in close.


<img src="https://m.media-amazon.com/images/I/5110V6h15xL.jpg" alt="PTZ Camera" width="300" height="auto">

Add a browser source by following the instructions [here](https://www.notion.so/KH-Switcher-5fea556b656e46c0a48992fc7702e412?pvs=21). In the URL box paste the following address with the appropriate details replaced. 

```html
http://[cameraip]/cgi-bin/ptzctrl.cgi?ptzcmd&poscall&[position number]
```

> [!important]
> Remember to tick the "Refresh browser when scene becomes active" toggle as this will mean the preset is called for each time the scene is selected

> [!important]
> Remember to set a static ip address for the camera in the router config so that the ip address remains the same


A full list of all the possible commands is found in the PTZ Optics documentation below:

[PTZOptics HTTP-CGI Commands.pdf](https://ptzoptics.com/wp-content/uploads/2020/11/PTZOptics-HTTP-CGI-Commands-Rev-1_4-8-20.pdf)

### Resources

To control the camera and change settings the legacy version of the PTZOptics software can sometimes be preffered. This software is linked below to make it easier to find on the official website.

[PTZOptics PTZ Controller](https://ptzoptics.com/app-download/)

# Advanced Notes

KH Switcher can be configured to run as either a server or client by changing the configuration file however using the install wizard allows you to choose which components of KH Switcher you wish to install. 

