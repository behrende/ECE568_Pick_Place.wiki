# Capturing Images from 2D Camera

## Mono Camera

### Cheap, Basic RPi CSI Camera

[Arducam 5 MP B0033 camera](https://www.arducam.com/product/arducam-ov5647-standard-raspberry-pi-camera-b0033/)

Example photo: ![arducam pens image](./arducam_pens.jpg "Arducam 5MP")

Uses CSI bus and `libcamera-still`:

    libcamera-still --immediate -o image.jpg

Without the `--immediate` flag, the command includes a preview that takes several seconds.
With the flag, it takes about one second.

RPi cameras supported by libcamera require [picacamera2](https://docs.arducam.com/Raspberry-Pi-Camera/Native-camera/PiCamera2-User-Guide/#raspberry-pi-compute-module-34) for Python control.

### USB cameras on RPi

This guide describes using `fswebcam` and `ffmpeg` to take pictures.
[Working with USB cameras on your Raspberry Pi](https://raspberrypi-guide.github.io/electronics/using-usb-webcams)

To control USB webcams with Python, use OpenCV:
    import cv2

    cam = cv2.VideoCapture(0)

    while True:
        ret, image = cam.read()
        cv2.imshow('Imagetest',image)
        k = cv2.waitKey(1)
        if k != -1:
            break
    cv2.imwrite('/home/pi/testimage.jpg', image)
    cam.release()
    cv2.destroyAllWindows()

To setup a second camera with OpenCV, just use `cam = cv2.VideoCapture(1)`.

## Stereo Camera

### Depth Map from Stereo images

Stereo cameras can be used to generate depth maps by observing the disparity between two images:

    Depth = (Baseline * Focal Length) / Disparity

OpenCV has depth map generation routines:

    import numpy as np
    import cv2 as cv
    from matplotlib import pyplot as plt
    
    imgL = cv.imread('tsukuba_l.png', cv.IMREAD_GRAYSCALE)
    imgR = cv.imread('tsukuba_r.png', cv.IMREAD_GRAYSCALE)
    
    stereo = cv.StereoBM.create(numDisparities=16, blockSize=15)
    disparity = stereo.compute(imgL,imgR)
    plt.imshow(disparity,'gray')
    plt.show()

### [IMX219-83 Stereo Camera](https://www.waveshare.com/wiki/IMX219-83_Stereo_Camera#rpicam-detect)

Sold by same site as robot arm, and used for depth / stereo vision applications.
This one happens to have accelerometer, gyroscope, and magnetometer, which we probably wouldn't use.

$56 on Amazon [link](https://www.amazon.com/IMX219-83-Stereo-Camera-Compatible-Applications/dp/B088RFT412/?_encoding=UTF8&pd_rd_w=Qbs03&content-id=amzn1.sym.255b3518-6e7f-495c-8611-30a58648072e%3Aamzn1.symc.a68f4ca3-28dc-4388-a2cf-24672c480d8f&pf_rd_p=255b3518-6e7f-495c-8611-30a58648072e&pf_rd_r=RKYT94QHARFHWS2SBSPY&pd_rd_wg=qHtf5&pd_rd_r=1d06c212-68cd-4512-b01c-d5e9da1681fd&ref_=pd_hp_d_atf_ci_mcx_mr_ca_hp_atf_d).

Seems like most users use Jetson Nano ($225), but this is compatible with RPi 5 (needs 2 CSI ports).
The RPi 5 is $80 on [Digikey](https://www.digikey.com/en/products/detail/raspberry-pi/SC1112/21658257?gclsrc=aw.ds&&utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_Medium%20ROAS%20Categories&utm_term=&utm_content=&utm_id=go_cmp-20223376311_adg-_ad-__dev-c_ext-_prd-21658257_sig-Cj0KCQjwytS-BhCKARIsAMGJyzq51R9okYttFSyp-PQHimewplQRPGWi834rUeVwfPFmDvhCedQeSxIaAiiuEALw_wcB&gad_source=1&gclid=Cj0KCQjwytS-BhCKARIsAMGJyzq51R9okYttFSyp-PQHimewplQRPGWi834rUeVwfPFmDvhCedQeSxIaAiiuEALw_wcB&gclsrc=aw.ds).
On the RPi, can output pictures with [rpicam-apps](https://www.raspberrypi.com/documentation/computers/camera_software.html#rpicam-apps).

### StereoPi (v1 or [v2](https://www.crowdsupply.com/stereopi/stereopi-v2))

Crowdsourced stereo camera module designed with RPi in mind.

Not sure about availability / lead times.

That said, even if we don't go this route, this site has lots of blogs and videos describing examples of their stereo camera usage:

* [depth map generation using stereopi](https://stereopi.com/blog/opencv-and-depth-map-stereopi-tutorial)
* [a simple depth map using Raspberry Pi](https://stereopi.com/blog/ros-simple-depth-map-using-raspberry-pi)
* [Building a depth map from video, Python](https://www.youtube.com/watch?v=s5P5Ju_8NiA&ab_channel=EugeneP%28Realizator%29)

