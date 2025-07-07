# Welcome to the KH Switcher wiki!

<img src="https://github.com/aaroned/KH-Video-Switcher/blob/master/Support/Readme%20Images/KHSwitcherHero.jpeg" alt="KH Switcher" max-width="800">

***

⚠️ Warning: Under Construction ⚠️<br>
This wiki is currently a work in progress. Content may be incomplete, outdated, or subject to change. Please check back later for updates, and feel free to reach out if you have any questions or need assistance!

***

Contents:
1. [How Does KH Switcher Work](#How-does-it-work)
[Configure KH Switcher](#Configure-KH-Switcher)
[Configuring OBS](#Configuring-OBS)
[Connecting KH Switcher Media to OBS](#Connecting-KH-Switcher-Media-to-OBS)
[Creating Scenes](#Creating-Scenes)
[Using a PTZ Camera](#Using-a-PTZ-Camera)

# How Does KH Switcher Work

KH switcher can be explained simply as controller for OBS (Open Broadcaster Software) and a way of switching between programs used during a congregation meeting. Using OBS scenes, KH switcher makes it easy to switch between camera angles and media to create a quality stream sent to remote meeting participants. It also makes it simple to control what program is being displayed on the monitors inside the Kingdom Hall. 

There are three key parts to the setup that work together:

1. OBS
2. KH Switcher running in server mode

   <img src="https://github.com/aaroned/KH-Video-Switcher/blob/master/Support/Readme%20Images/ServerExample.png" alt="KH Switcher when running in server mode." width="auto" max-height="125">

   _KH Switcher when running in server mode._
    
3. KH Switcher running in client mode

   <img src="https://github.com/aaroned/KH-Video-Switcher/blob/master/Support/Readme%20Images/ClientExample.png" alt="KH Switcher when running in client mode." width="auto" max-height="125">

   _Example of what KH Switcher may look like when running in client mode._
    

As depicted in the diagram below the server version of the program talks directly to OBS while the client version speaks through the server. This setup enables the programs to operate in a variety of ways and even gives flexibility for the programs to be operated from different computers. The program KH Switcher can be configured to run as either a server or client by changing the configuration file however using the install wizard allows you to choose which components of KH Switcher you wish to install. 


<img src="https://github.com/aaroned/KH-Video-Switcher/blob/master/Support/Readme%20Images/ServerClientDiagram.png" alt="Server and Client Diagram" max-width="800">

For example, a congregation may have two individual computers, one acting as the main media computer, and another that a brother operates to be a zoom attendant. In this situation OBS and KH Switcher (Sever) is installed on the media computer as this is where the camera and audio are connected and zoom is hosted. The brother operating this computer has three buttons and is in charge of selecting what is shown on the Kingdom Hall monitors (JW Library, Only M, Zoom). 

The zoom attendant computer has the KH Switcher (Client) installed as he is in charge of what those on zoom see. The client version is fully customisable but generally has buttons to change between displaying media, the podium, and other preset camera shots. These commands are sent over the local network to the media computer.

Both versions of this program can also be installed and operated from the same computer. The key is really to understanding why the program is split in two as this enables you to make best use of it in your congregation’s circumstances. 


>💡 TIP: Because of the clients reliance on the server, and the servers reliance on OBS, the programs have to be started in the corrected order for things to connect properly. Therefore to avoid errors always open the programs in this order: (1st) OBS, (2nd)Server, (3rd)Client. This is true weather they are installed on the same computer or across multiple computers.


Now that we understand the basics of of the two versions of KH Switcher and how they work in conjunction with OBS, we will give them a more friendly name to know them by. KH Switcher (Server) is commonly installed on the media computer so will therefore be referred to as KH Switcher Media in the remainder of this documentation. Likewise, KH Switcher (Client) chooses what is sent to Zoom and therefore we will refer to it as KH Switcher Zoom.

# Configuring KH Switcher

The primary way of installing KH Switcher is using the installation file and following the setup wizard. To get started visit the [Releases](https://github.com/aaroned/KH-Video-Switcher/releases/tag/Release) page to download the latest .exe file.  

Once downloaded open the file with administrator privileges and follow the prompts. The installer by default will install both KH Switcher Media and KH Switcher Zoom but you may change this option during the installation depending on your needs. 

During the installation a batch file will run automatically to open the local network port 7004 needed for communication between KH Switcher Media and KH Switcher Zoom.

Once installed you should have a new desktop shortcut for each KH Switcher component installed. In there default configuration they will not operate out of the box because the OBS web-socket details need to be configured. The next section will cover this. 

# Configuring OBS

OBS, or Open Broadcaster Software, is a free and open-source software for video recording and live streaming. It allows users to capture and mix video and audio from multiple sources, making it a popular choice for content creators and live event producers.

As we have already discussed, KH Switcher is like a remote control for OBS. It talks to OBS and switches between different camera views or video sources that we set up. OBS then sends the video feed to Zoom using a tool built into OBS called a Virtual Camera. This Virtual Camera appears in Zoom as webcam and is how we will send everything, videos and camera shots, to Zoom. 

<img src="https://obsproject.com/assets/images/features-new/hero.png" alt="Default OBS Layout" width="400">

The layout of OBS can be customised, but by default, it shows the output front and centre with scenes and sources listed below.

# Connecting KH Switcher Media to OBS
To begin we need to establish communication between OBS and KH Switcher Media. OBS version 30 or later comes included with WebSocket version 5.0 pre installed. To enable this feature click on the "Tools" menu item at the top of OBS and select "WebSocket Server Settings". Click the top checkbox to enable the server and make note of the server password by clicking the "Show Connection Info" button. 

KH Switcher Media now needs to be configured to use the correct server password. To do this find the configuration file in the installation directory. (By default this is C:/Program Files (x86)/KH Switcher/ KH Switcher Media/)

Change the "OBSPassword" variable to the server password given in your OBS WebSocket settings. Save the file and open KH Switcher Media to confirm connection. If successful connection info will be shown in the WebSocket Server Settings section of OBS. 

>💡 TIP: If you are having trouble saving the configuration file try first opening the Notepad program as windows administrator. Click File and the Open and navigate to the correct file you wish to edit. 

That's it! KH Switcher should now be connected to OBS. 

### Using KH Switcher Across Two Computers
If you wish to install OBS, KH Switcher Media, and KH Switcher Zoom across multiple computers, you will need to make further configuration changes. For example, if KH Switcher Zoom is installed on a seperate computer, edit the "ServerURL" variable in the configuration file of KH Switcher Zoom. Simply replace "localhost" with the IP address of the computer that has the KH Switcher Media (Server) running. 

```
Example:

<add key="ServerURL" value="http://localhost:7004/" /> would become <add key="ServerURL" value="http://192.168.0.5:7004/" /> 
```


> ⚠️ Important: Ensure that the computer you are connecting to has a static IP address. Best practice is to assign both computers and any PTZ cameras a static IP in your routers settings. 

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
    

>💡 TIP: These scenes can but customised and seperate scenes should be created for all presets that you wish to use. It would be wise however to keep this list as simple as possible to avoid confusion and mistakes.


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

>💡 TIP: When setting presets its often better to have a slightly wider shot to accomodate the tallest and shortest participants rather than multiple presets that are zoomed in close.


<img src="https://m.media-amazon.com/images/I/5110V6h15xL.jpg" alt="PTZ Camera" width="300" height="auto">

Add a browser source by following the instructions [here](https://www.notion.so/KH-Switcher-5fea556b656e46c0a48992fc7702e412?pvs=21). In the URL box paste the following address with the appropriate details replaced. 

```html
http://[cameraip]/cgi-bin/ptzctrl.cgi?ptzcmd&poscall&[position number]
```

>⚠️ Remember to tick the "Refresh browser when scene becomes active" toggle as this will mean the preset is called for each time the scene is selected

>⚠️ Remember to set a static ip address for the camera in the router config so that the ip address remains the same


A full list of all the possible commands is found in the PTZ Optics documentation below:

[PTZOptics HTTP-CGI Commands.pdf](https://ptzoptics.com/wp-content/uploads/2020/11/PTZOptics-HTTP-CGI-Commands-Rev-1_4-8-20.pdf)

### Resources

To control the camera and change settings the legacy version of the PTZOptics software can sometimes be preffered. This software is linked below to make it easier to find on the official website.

[PTZOptics PTZ Controller](https://ptzoptics.com/app-download/)