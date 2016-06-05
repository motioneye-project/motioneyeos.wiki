### How It Works

If you use motionEye with Raspberry PI and a standard Raspberry PI CSI camera, thanks to [dozencrows](https://github.com/dozencrows/) you can achieve a slightly higher framerate by using a special version of motion called [motion mmal](https://github.com/dozencrows/motion/tree/mmal-test). Details about how this works can be found in this post: [MMAL Motion - tuning & optimizations](https://www.raspberrypi.org/forums/viewtopic.php?f=43&t=75240).

In a nutshell, this works by performing the analysis on smaller frames (e.g. 320x240) while streaming from a secondary jpeg buffer that uses a scaled-up version of the image (e.g. 1280x960, by a factor of 4).

### Limitations

 * This only works with a Raspberry PI board (any version and model).
 * You must use one single camera which is a Raspberry PI CSI camera (any version and model).
 * You'll lose the text overlay.
 * You'll lose the brightness/contrast/saturation controls.
 * Movies will be created using the small resolution.

### Configuration

1. Make sure you have one single camera connected and that it's a CSI camera.

2. Make sure you *don't* have the Fast Network Camera enabled.

3. In the settings panel, in the *Expert Settings* section, set the *Motion Binary* option to `/usr/bin/motion-mmal`. This will tell motionEye to use the special MMAL version of the motion daemon.

4. Set your camera device resolution to some low values (e.g. 320x240).

5. Add the following options to Extra Motion Options:

    * `stream_secondary on` - enables the secondary JPEG buffer
    * `mmalcam_name vc.ril.camera` - enables the use of the MMAL interface (instead of the V4L2 one)
    * `mmalcam_secondary_buffer_jpeg 20` - enables GPU-assisted JPEG encoding and sets the JPEG quality to 20
    * `mmalcam_secondary_buffer_upscale 4` - determines the scaling factor for the secondary JPEG buffer

6. Using a value of 4 for `mmalcam_secondary_buffer_upscale` will generate a stream with a resolution of 1280x960.
