# How does it work?

KH switcher can be explained simply as an interface to control a piece of software commonly called OBS (Open Broadcaster Software) and a way of switching between programs commonly used during a congregation meeting.

There are three key parts to the setup that work together:

1. OBS
2. KH Switcher running in server mode
    
    ![KH Switcher when running in server mode.]()
    
    KH Switcher when running in server mode.
    
3. KH Switcher running in client mode
    
    ![Example of what KH Switcher may look like when running in client mode.]()
    
    Example of what KH Switcher may look like when running in client mode.
    

The program KH Switcher can be setup to run as either a server or client by changing the configuration file. As depicted in the diagram below the server version of the program talks directly to OBS while the client version speaks through the server. This setup enables the programs to operate in a variety of ways and even gives flexibility for the programs to be operated from different computers. 

![Server and Client Diagram]()

For example, a congregation may have two individual computers, one acting as the main media computer, and another that a brother operates to be a zoom attendant. In this situation OBS and KH Switcher (Sever) is installed on the media computer as this is where the camera and audio are connected and zoom is hosted. The brother operating this computer has three buttons and is in charge of selecting what is shown on the Kingdom Hall monitors (JW Library, Only M, Zoom). 

The zoom attendant computer has the KH Switcher (Client) installed as he is in charge of what those on zoom see. The client version is fully customisable but generally has buttons to change between displaying media, the podium, and other preset camera shots. These commands are sent over the local network to the media computer.

Both versions of this program can also be installed and operated from the same computer. The key is really to understanding why the program is split in two as this enables you to make best use of it in your congregation’s circumstances. 


>💡 TIP: Because of the clients reliance on the server, and the servers reliance on OBS, the programs have to be started in the corrected order for things to connect properly. Therefore to avoid errors always open the programs in this order: (1st) OBS, (2nd)Server, (3rd)Client. This is true weather they are installed on the same computer or across multiple computers.


Now that we understand the basics of of the two versions of KH Switcher and how they work in conjunction with OBS, we will give them a more friendly name to know them by. KH Switcher (Server) is commonly installed on the media computer so will therefore be referred to as KH Switcher Media in the remainder of this documentation. Likewise, KH Switcher (Client) chooses what is sent to Zoom and therefore we will refer to it as KH Switcher Zoom.