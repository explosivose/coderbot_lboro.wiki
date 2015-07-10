The camera and streaming implementation for Coderbot is a little complicated. This page notes the important aspects that we may want to modify or understand at a later date.  The following files are important:

### `./viz/camera.py`
This file contains a wrapper class `Camera` that interfaces with the camera using the [`picamera`](https://picamera.readthedocs.org/en/release-1.10/) package. If you want change any low-level camera features like flipping the image, changing the framerate, resolution or image encoding, it's all done via the `picamera` package. The `Camera` wrapper class mainly provides higher level functions like image-capture and start-stop recording. 

### `./viz/streamer.py`
This files provides a HTTP request handler class for sending jpg data. The jpg data to be streamed is set on the function `JpegStreamer.set_image(image)` which is called elsewhere. 

### `./camera.py`
This file instantiates `Camera` and `JpegStreamer` from the other two files. Note the `get_instance` (singleton) method which is referred to in the rest of the coderbot project. 

The `Camera` class in this file sends image data from the camera to the streamer at `self.save_image(self._camera.get_image_jpeg())`. The parameters for streaming (i.e. network port) and camera (i.e. resolution) are defined during initialisation (`__init__()`). 

Note that `save_image()` is not the function that saves to a file (instead it passes data to streamer). The function that saves photos is `photo_take()`. 