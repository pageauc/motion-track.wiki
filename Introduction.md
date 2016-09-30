### A Raspberry Pi Object (Vehicle) Speed Camera

For Easy speed2 install onto raspbian RPI.

    curl -L https://raw.github.com/pageauc/motion-track/master/speed-track-2/install.sh | bash

From a computer logged into the RPI via ssh(Putty) session use mouse to highlight command above, right click, copy.
Then select ssh(Putty) window, mouse right click, paste. The command should download and execute the github install.sh script for speed2 object(vehicle) speed tracker. Note a raspbian apt-get update and upgrade will be performed as part of install so it may take some time if these are not up-to-date

### Links

speed-track [YouTube video here](https://youtu.be/eRi50BbJUro)  
speed2 [RPI forum post here](https://www.raspberrypi.org/forums/viewtopic.php?p=1004150#p1004150)  
motion-track [YouTube video here](https://youtu.be/09JS7twPBsQ)  
YouTube [Channel here](https://www.youtube.com/user/pageaucp)  
GitHub [Repo here](https://github.com/pageauc)  

### Release History

ver 2.03 16-May-2016 - Enhanced streaming speed by using threading
Program Description

### Description
This is a raspberry pi computer openCV2 object speed camera demo program. It is written in python and uses openCV2 to detect and track object motion. The results are recorded on speed photos and data in a CSV file that can be imported to a spreadsheet or other program for additiona processing.
The program will detect motion in the field of view and use opencv to calculate the largest contour and return its x,y coordinate. Motion detection is restricted between y_upper and y_lower variables (road area). If a track is longer than track_len_trig variable then average speed will be calculated (based on IMAGE_VIEW_FT variable) and a speed photo will be taken and saved in an images folder. If log_data_to_file=True then a speed2.csv file will be created/updated with event data stored in CSV (Comma Separated Values) format. This can be imported into a spreadsheet.

### Credits

Some of this code is based on a YouTube tutorial by Kyle Hounslow using C here https://www.youtube.com/watch?v=X6rPdRZzgjg

Thanks to Adrian Rosebrock jrosebr1 at http://www.pyimagesearch.com for the PiVideoStream Class code available on github at https://github.com/jrosebr1/imutils/blob/master/imutils/video/pivideostream.py

