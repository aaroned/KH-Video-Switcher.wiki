# Welcome to the KH Switcher wiki!

<img src="https://github.com/aaroned/KH-Video-Switcher/blob/Installer/Support/Readme%20Images/KHSwitcherHero.jpeg" alt="KH Switcher" max width="800">

To get started find a topic below:

* [How Does KH Switcher Work](#How-does-it-work)
* [Configure KH Switcher](#Configure-KH-Switcher)
* [Configuring OBS](#Configuring-OBS)
* [Creating Scenes](#Creating-Scenes)
* [Using a PTZ Camera](#Using-a-PTZ-Camera)

# How Does KH Switcher Work

KH switcher can be explained simply as an interface to control a piece of software commonly called OBS (Open Broadcaster Software) and a way of switching between programs commonly used during a congregation meeting.

There are three key parts to the setup that work together:

1. OBS
2. KH Switcher running in server mode

   <img src="https://github.com/aaroned/KH-Video-Switcher/blob/Installer/Support/Readme%20Images/ServerExample.png" alt="KH Switcher when running in server mode." width="auto" max height="125">

   _KH Switcher when running in server mode._
    
3. KH Switcher running in client mode

   <img src="https://github.com/aaroned/KH-Video-Switcher/blob/Installer/Support/Readme%20Images/ClientExample.png" alt="KH Switcher when running in client mode." width="auto" max height="125">

   _Example of what KH Switcher may look like when running in client mode._
    

The program KH Switcher can be setup to run as either a server or client by changing the configuration file. As depicted in the diagram below the server version of the program talks directly to OBS while the client version speaks through the server. This setup enables the programs to operate in a variety of ways and even gives flexibility for the programs to be operated from different computers. 


<img src="https://github.com/aaroned/KH-Video-Switcher/blob/Installer/Support/Readme%20Images/ServerClientDiagram.png" alt="Server and Client Diagram" max width="800">

For example, a congregation may have two individual computers, one acting as the main media computer, and another that a brother operates to be a zoom attendant. In this situation OBS and KH Switcher (Sever) is installed on the media computer as this is where the camera and audio are connected and zoom is hosted. The brother operating this computer has three buttons and is in charge of selecting what is shown on the Kingdom Hall monitors (JW Library, Only M, Zoom). 

The zoom attendant computer has the KH Switcher (Client) installed as he is in charge of what those on zoom see. The client version is fully customisable but generally has buttons to change between displaying media, the podium, and other preset camera shots. These commands are sent over the local network to the media computer.

Both versions of this program can also be installed and operated from the same computer. The key is really to understanding why the program is split in two as this enables you to make best use of it in your congregation’s circumstances. 


>💡 TIP: Because of the clients reliance on the server, and the servers reliance on OBS, the programs have to be started in the corrected order for things to connect properly. Therefore to avoid errors always open the programs in this order: (1st) OBS, (2nd)Server, (3rd)Client. This is true weather they are installed on the same computer or across multiple computers.


Now that we understand the basics of of the two versions of KH Switcher and how they work in conjunction with OBS, we will give them a more friendly name to know them by. KH Switcher (Server) is commonly installed on the media computer so will therefore be referred to as KH Switcher Media in the remainder of this documentation. Likewise, KH Switcher (Client) chooses what is sent to Zoom and therefore we will refer to it as KH Switcher Zoom.

# Configuring KH Switcher

Write installation and configuration instructions here. 

# Configuring OBS

OBS, or Open Broadcaster Software, is a free and open-source software for video recording and live streaming. It allows users to capture and mix video and audio from multiple sources, making it a popular choice for content creators and live event producers.

As we have already discussed, KH Switcher is like a remote control for OBS. It talks to OBS and switches between different camera views or video sources that we set up. OBS then sends the video feed to Zoom using a tool built into OBS called a Virtual Camera. This Virtual Camera appears in Zoom as webcam and is how we will send everything, videos and camera shots, to Zoom. 

<img src="https://obsproject.com/assets/images/features-new/hero.png" alt="Default OBS Layout" max width="800">

The layout of OBS can be customised, but by default, it shows the output front and centre with scenes and sources listed below.

For our purposes we want to create a set of scenes with different camera shots and also a scene to show what media is being played on the hall monitors. Scenes are essentially collections of sources that can be switched between during a live stream or recording. Sources are the individual elements that make up a scene, such as video capture devices or display captures. OBS allows users to mix and match sources to create unique scenes that can be switched between seamlessly during a live stream or recording.

# Creating Scenes

To create a scene in OBS, follow these steps:

1. Open OBS and click the "+" button in the "Scenes" box to create a new scene.
2. Name the new scene.
3. Click the "+" button in the "Sources" box to add a new source to the scene.
4. Choose the type of source you want to add, such as a display capture or a video capture device.
5. Configure the source settings as needed.
6. Repeat steps 3-5 to add additional sources to the scene.

As an example here is a list of some scenes that we might create for a typical installation:

![Screenshot 2023-06-08 at 3.47.03 pm.png](https://github.com/aaroned/KH-Video-Switcher/blob/Installer/Support/Readme%20Images/ScenesOBS.png)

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
    

>
💡 TIP: These scenes can but customised and seperate scenes should be created for all presets that you wish to use. It would be wise however to keep this list as simple as possible to avoid confusion and mistakes.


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

[Stinger90 Quick.mov](https://github.com/aaroned/KH-Video-Switcher/raw/refs/heads/Installer/Support/Stinger%20Files/Stinger90%20Quick.mov)

[Stinger120 Quick.mov](https://github.com/aaroned/KH-Video-Switcher/raw/refs/heads/Installer/Support/Stinger%20Files/Stinger120%20Quick.mov)

# Using a PTZ Camera

When we change scene in OBS the desire is for the camera to automatically move to the right camera position. To achieve this we first need to save all of our presets we will require.

>💡 TIP: When setting presets its often better to have a slightly wider shot to accomodate the tallest and shortest participants rather than multiple presets that are zoomed in close.


<img src="https://m.media-amazon.com/images/I/5110V6h15xL.jpg" alt="PTZ Camera" width="300" height="auto">

Add a browser source by following the instructions [here](https://www.notion.so/KH-Switcher-5fea556b656e46c0a48992fc7702e412?pvs=21). In the URL box paste the following address with the appropriate details replaced. 

```html
http://[camera ip]/cgi-bin/ptzctrl.cgi?ptzcmd&poscall&[position number]
```

<aside>
⚠️ Remember to tick the "Refresh browser when scene becomes active" toggle as this will mean the preset is called for each time the scene is selected

</aside>

<aside>
⚠️ Remember to set a static ip address for the camera in the router config so that the ip address remains the same

</aside>

A full list of all the possible commands is found in the PTZ Optics documentation below:

[PTZOptics HTTP-CGI Commands.pdf](https://github.com/aaroned/KH-Video-Switcher/blob/Installer/Support/Readme%20Images/PTZOptics_HTTP-CGI_Commands.pdf)

# Installing KH Switcher

Unlike most programs that we install and follow a setup wizard, KH Switcher must be be manually installed. The following instructions will guide you through this step.

We want to prepare the location for the program to be installed. This can be theoretically anywhere but best practise would be to install it to a common place along side our other programs. There are two options:

```html
C:Program Files\[Create Folders Here]
```

```html
C:Users\[Account Name]\AppData\local\[Create Folders Here]
```

In the directory that we choose to install the program in we need to create two folders and give them a name to identify them. For example we might call one folder “KH Switcher Media” and the other “KH Switcher Zoom”.

Once created the installation files should be copy and pasted into each of these folders. The files should be the same in each folder, we will edit the configuration file to setup the individual instances of the program. 

<aside>
⚠️ Remember to do this

</aside>

### Resources

To control the camera and change setting the legacy version of the PTZoptics software can sometimes be preffered. This software is linked below to save the hassle of downloading from the official website.

[PTZOptics PTZ Controller 1.4.1.zip](https://drive.google.com/file/d/1Z8zJehvnmy6YQnZf75dSYxhnu0vpn9un/view?usp=sharing)