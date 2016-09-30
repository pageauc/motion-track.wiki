### Easy Setup

Requires a Raspberry Pi computer with a RPI camera module installed, configured and tested to verify it is working. I used a RPI model B2 but a B+ , 3 or earlier will work OK. A quad core processor will greatly improve performance due to threading

For Easy speed2 install onto raspbian RPI.

    curl -L https://raw.github.com/pageauc/motion-track/master/speed-track-2/install.sh | bash

From a computer logged into the RPI via ssh(Putty) session use mouse to highlight command above, right click, copy.
Then select ssh(Putty) window, mouse right click, paste. The command should download and execute the github install.sh script for speed2 object(vehicle) speed tracker.

#### or

From logged in RPI SSH session or console terminal perform the following.

    wget https://raw.github.com/pageauc/motion-track/master/speed-track-2/install.sh
    chmod +x install.sh
    ./install.sh
    ./speed2.py
    Run install.sh again to upgrade to latest version of speed2 code.

IMPORTANT - Review settings in config.py file and edit variables with nano as required. You will need to perform a calibration to set the correct value for IMG_VIEW_FT variable based on the distance from camera to objects being measured for speed.
See video and Readme.md for more details.