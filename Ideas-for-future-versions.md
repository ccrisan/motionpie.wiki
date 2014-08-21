Ideas Page
Started by Rich Shumaker - Delete this line as we add to it.
I put my name on this so you know it was started by a user and not the core programmer.
Oh and this is brainstorming, we need to determine what possible, what is not, and itemize based on importance and reality based on time.

This is brainstorming please understand it is easy to think up crazy ideas.
This software is well made and works great right now.
These ideas are to build on this awesomeness and some of the ideas will sound crazy.

1. Save Settings for camera and enable them at specific times(Ex. Day and Night Settings)
2. RPi Camera Specific stuff - Interface works for all USB cameras and Pi Camera, since the Pi has a dedicated camera with special abilities it would be cool to have those abilities.(full frame sensor usage, crop sensor, 1080P recording at 30 fps)
3. MP4 encoded files?  System uses AVI currently and I wondered if an H264 to MP4 conversion could be done or would it bog down the system.
4. Sharpness and other adjustment options on sliders
5. Email or txt message when criteria is met, movement for more than 3 times in 5 minutes(I am seeing this in a home security door open situation).
6.  Real world trigger (Ex. door bell ringer takes picture)
7.  Motion on a portion of image only.(zoned motion)
8. Linked Camera, motion on one triggers others to take pictures or videos, one does heavy Motion lifting other does heavy recording.
9. USB microphone.
10. Shutdown Button to shutdown Pi before you pull power to avoid data corruption.

From Larry104@ RasPi forum
Here are some suggestions after playing with it for a while:

Automatic Brightness: It behaves strange in low light situations (flickers between dark and bright) - if you turn it off it keeps staying in some random state (too dark or too bright). Some more control like the RPi Cam Web Interface has would be great.

Streaming: I have problems getting streaming to work with IP Cam Viewer (iphone) - Anyone tried that?
Capturing video during the night: It would be nice to have a lower framerate/longer exposure stream
A reboot option would be nice to have

Motion Detection: An easy way of defining keepout/include areas would be great

A way to turn off the Cam LED

From Bob - Retired Bob at Pi forum
For myself and only as suggestions. 

I would like to see messaging/notification facilities added, as per the guide posted by Kean Walmsley at the following link.

"http://through-the-interface.typepad.com/through_the_interface/2012/09/creating-a-motion-detecting-security-cam-with-a-raspberry-pi-part-2.html".

I think that I have got this working in Wheezy! He used Python to achieve this. So if Python were to be accessible too then "The world would be my oyster.". As they say. Exposing the full potential of the Pi. 

A shut down button would be nice too, just turning it off will surely create some corruption eventually?

Bob.

---New Post from RasPi Forum---

by Gavinmc42 » Thu Aug 21, 2014 3:32 am
Great OS.
Works fine on my old 256MB model B's with PS3 webcams.
Works with new B+ and Picamera as well.
New version just released too.

The PS3 Eye cams have 4 microphones.
It would be nice to have them trigger pics/video from our dogs barking.
Sound triggered instead of motion triggered.
GPIO -PIR or RF wireless trigger inputs would be nice too.

Looking in latest release .../programs/motioneye, code looks to be python, so GPIO trigger inputs should not be too hard?
Not sure about audio, have not done much audio on RPi.

Date and time would be nice to be editable, my standalone system has no internet connection.
Might have to also add hardware battery backed RTC.
GPS based NTP server?
---End of New Post Ideas---