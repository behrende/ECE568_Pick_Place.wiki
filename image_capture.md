# Capturing Images from 2D Camera

Assumes RPi as CV computer.

## Cheap, Basic RPi CSI Camera

[Arducam 5 MP B0033 camera](https://www.arducam.com/product/arducam-ov5647-standard-raspberry-pi-camera-b0033/)

Example photo: ![arducam pens image](arducam_pens.jpg "Arducam 5MP")

Uses CSI bus and `libcamera-still`:

    libcamera-still --immediate -o image.jpg

Without the `--immediate` flag, the command includes a preview that takes several seconds.
With the flag, it takes about one second.

## USB cameras on RPi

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
