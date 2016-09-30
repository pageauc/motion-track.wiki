### Run Speed2 in Foreground

From an ssh console or windows gui desktop terminal session run the following command

    ./speed2.py

I you want to view the opencv windows from gui desktop edit config.py setting below.

    gui_window_on = True

### Run speed2 in background  
To run speed2 as a background task you need to turn off the opencv gui window
setting.  Edit the config.py file using nano editor and set

    gui_window_on = False

To run speed2.py in background or on boot from /etc/rc.local then

    ./speed2.sh

### Run speed2 on Boot

Edit the /etc/rc.local file using nano editor per command below

    sudo nano /etc/rc.local

Then add line below before the exit line then ctrl-x y to save and reboot to test

    /home/pi/speed2/speed2.sh
    exit 0 

Note you may need to change the sleep delay time if rc.local does not run script successfully at boot, since services may need more time to start.

### Run with Python3

To Run using python3 perform the following (Note you must have opencv for python3 already installed) NOTE: operation under python3 is not very good compared to python2 IMO. I recommend you run under python2

    sudo apt-get install -y python3-pip  
    sudo pip-3.2 install -y Pillow
    python3 ./speed2.py

if you get opengl error then install support library per following command then reboot.

    sudo apt-get install libgl1-mesa-dri 
 
also on raspberry pi 3's activate opengl support using

   sudo raspi-config,

From 9 Advanced Options select AA GL Driver then enable driver and reboot

You can also use git clone to copy the files to your RPI.

    cd ~
    git clone https://github.com/pageauc/motion-track.git

The speed-track-2 files will be in the motion-track/speed-track-2 subfolder. You can then move them to another location if you wish.

Note A default images folder will be created to store jpg speed photos. There is an image_path variable in the config.py file. Use nano editor to change path and/or other variables as desired.

Use the calibrate option and follow instructions below to calculate an accurate value for IMAGE_VIEW_FT variable in the speed_settings.py