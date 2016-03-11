# Raspberry Pi Motion Tracking Software


## General
Using the Raspberry Pi Noir camera, simple image tracking software was created. The Raspberry Pi 2 model board was used for this project along with a wifi dongle, wireless mouse, keyboard, and HDMI monitor. The project itself utilized the OpenCv 3.0.0 C/C++ library, the imutils C/C++ library, as well as the Python time and argparse libraries. The end program was written in the Python programming language.

## Technical Specifications
Technical specifications for the Raspberry Pi and Camera Module are shown below. All specs were obtained from sources (3) and (4)

### The Raspberry Pi 2 
![Raspberry Pi 2](https://www.element14.com/community/servlet/JiveServlet/showImage/102-42993-18-67171/RasPI+(2).jpg)
* Broadcom BCM2836 Arm7 Quad Core Processor powered Single Board Computer running at 900MHz
* 1GB RAM
* 40pin extended GPIO
* 4 x USB 2 ports
* 4 pole Stereo output and Composite video port
* Full-size HDMI
* CSI camera port for connecting the Raspberry Pi camera
* DSI display port for connecting the Raspberry Pi touch screen display
* Micro-SD port for loading your operating system and storing data
* Micro-USB power source

### Pi Noir Camera
![Pi Noir](http://www.raspberrypi-spy.co.uk/wp-content/uploads/2013/05/Raspberry-Pi-Camera-Module-Diagram.png)
* Omnivision 5647 sensor in a fixed-focus module without IR filter
* 5 megapixel
* 2592×1944 stills
* 1080p at 30 frames per second
* 720p at 60 frames per second
* 640x480p at 60/90 frames per second
* CSi interface with 150mm ribbon cable
* Weighs 2.4g (3.4g with ribbon cable)

## Cost Breakdown
* Raspberry Pi 2 $39.95
* Raspberry Pi Noir Camera board $29.95
* Total $69.90

## Challenges faced
Firstly, installing and compiling OpenCv on the Rpi was an overnight 10-12 hour process which was completed with a command line script using Make and apt-get. A virtual environment was then created so as not to cause problems with the system's Python interpreter. OpenCv, imutils, and required libraries were then added to this virtual environment's available packages. Getting the included Python IDE IDLE to then utilize these libraries was a matter of running a Python script to open IDLE under the Virtual environment rather than the system's interpreter using the command line.

The tutorial I followed to create basic motion tracking (see (1), (2), and (5) below) used OpenCV 2.4, I used the 3.0.0 developer version of the library and had to change a couple of lines of code to successfully run on my Rpi. The most troublesome line is shown below.

    (cnts, _) = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

This line was changed to...

    (_, cnts, _) = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

Although this was a very simple change, it took significant debugging time to find this error in my code. The findContours function is used to find the contours of a white object on a black background. This is a key concept in edge detection, corner detection, obstacle avoidance, and motion detection. 

## Demonstration Video
![Demo Video](<iframe width="854" height="480" src="https://www.youtube.com/embed/rhjSLo3PVNw" frameborder="0" allowfullscreen></iframe>)

## Resources
[1]A.  Rosebrock, "Accessing the Raspberry Pi Camera with OpenCV and Python - PyImageSearch", PyImageSearch, 2015. [Online]. Available: http://www.pyimagesearch.com/2015/03/30/accessing-the-raspberry-pi-camera-with-opencv-and-python/. [Accessed: 08- Mar- 2016].

[2]A.  Rosebrock, "Home surveillance and motion detection with the Raspberry Pi, Python, OpenCV, and Dropbox - PyImageSearch", PyImageSearch, 2015. [Online]. Available: http://www.pyimagesearch.com/2015/06/01/home-surveillance-and-motion-detection-with-the-raspberry-pi-python-and-opencv/. [Accessed: 08- Mar- 2016].

[3]"Pi NoIR Infrared Camera Module For Raspberry Pi", Raspberrypi-spy.co.uk, 2013. [Online]. Available: http://www.raspberrypi-spy.co.uk/2013/10/pi-noir-infrared-camera-module-for-raspberry-pi/. [Accessed: 11- Mar- 2016].

[4]"Raspberry Pi 2 Model B 1GB Technical Specificat... | element14", Element14.com, 2016. [Online]. Available: https://www.element14.com/community/docs/DOC-73827/l/raspberry-pi-2-model-b-1gb-technical-specifications. [Accessed: 11- Mar- 2016].

[5]A.  Rosebrock, "Install OpenCV and Python on your Raspberry Pi 2 and B+ - PyImageSearch", PyImageSearch, 2015. [Online]. Available: http://www.pyimagesearch.com/2015/02/23/install-opencv-and-python-on-your-raspberry-pi-2-and-b/. [Accessed: 11- Mar- 2016].

[6]"OpenCV: OpenCV modules", Docs.opencv.org, 2016. [Online]. Available: http://docs.opencv.org/3.1.0/index.html#gsc.tab=0. [Accessed: 11- Mar- 2016].

[7]"5. Advanced Recipes â€” Picamera 1.10 documentation", Picamera.readthedocs.org, 2016. [Online]. Available: http://picamera.readthedocs.org/en/release-1.10/recipes2.html. [Accessed: 11- Mar- 2016].