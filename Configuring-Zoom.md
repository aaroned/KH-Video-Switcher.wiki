# Configuring Zoom 

## Video
To correctly use KH Switcher, configure Zoom to use the **OBS Virtual Camera** as the video source. 

In Zoom settings, select OBS Virtual Camera under the Camera options. This allows Zoom to receive the composed video output from OBS, including scenes, and media, instead of a physical webcam.

<img src="https://github.com/aaroned/KH-Video-Switcher/blob/master/Support/Readme%20Images/OBS_Virtual_Cam.png" width="700">

>[!note]
 If you see a screen like this after selecting OBS Virtual Cam, it means either OBS is not running or the virtual camera inside OBS has not been started. The virtual camera is automatically started when KH Switcher is opened.

## Audio
Audio is not controlled by KH Switcher. Instead the audio should come directly from your sound system (mixer) and be selected as the input in the Zoom settings. 

### Why can I hear the speakers but not the music?
Zoom’s background noise removal is designed to suppress constant sounds like music, which can cause audio played over Zoom to be heavily reduced or cut out. To prevent this, the Background Noise Suppression setting must be set to **Low**. Low is sufficient in most cases and preserves music and media audio. 

If you're are still having trouble with hearing music over Zoom, try enabling "Original audio for musicians". 

>[!note]
If you are hearing unwanted noise over zoom, ensure your sound system is properly installed and tuned before using KH Switcher