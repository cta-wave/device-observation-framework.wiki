This page describes recording instructions for audio only §8 tests and combined audio and video §9 tests.

## Camera requirements
* Audio and video shall be captured jointly. 
    * Video recording shall be set to around 120fps and 1080p Full HD.
    * Audio recording shall be set to 48kHz and 16-bit.
* Video capture instructions should be followed carefully (see [How-to-take-clear-recordings.pptx](https://dash-large-files.akamaized.net/WAVE/assets/How-to-take-clear-recordings-v3.pptx)).
* Audio capture instructions should be followed carefully which is presented below.

## How to take clear audio recordings
* Ensure the volume is adjusted so that the sound recording is clear. Sound that is too faint may cause the test to fail. It depends on the device, but usually a volume level of 50% or higher is sufficient.
* The camera should be tested upfront that it can capture audio and video in sync - see [How-to-calibrate-your-camera-for-in-sync-recording](https://github.com/cta-wave/device-observation-framework/wiki/How-to-calibrate-your-camera-for-in-sync-recording).

## How to record audio from DUT

### DUT has an audio output:

#### Use 3.5mm audio cable to connect DUT to camera audio-in.
This is the recommended recording method and is generally the most reliable.

![audio-cable](https://github.com/cta-wave/device-observation-framework/assets/59022223/3337abf5-88af-4dd5-94e7-6598dee1ead7)

### DUT has NO audio output: 

#### Speaker and Microphone (over-the-air) Recording
This is the most suitable method when the Device Under Test (DUT) has no audio output. Please ensure that testing is conducted in a quiet environment with minimal interruptions. Ensure that the camera is placed within a reasonable distance so that any sound travel offset is negligible. Ensure the volume level is appropriate and adjust it if necessary.

#### HDMI (e)ARC Capture 
HDMI ARC capture may be used. However, due to greater audio and video capture offsets and replicating the same setup on a PC for calibration is challenging, as most PCs do not natively support HDMI ARC.

For recording via HDMI (e)ARC, the HDMI ARC Audio TV Adapter is required. Connect the DUT to the adapter with an HDMI cable, then the adapter to the camera by 3.5mm audio cable.

![audio-adapter](https://github.com/cta-wave/device-observation-framework/assets/59022223/06a7c17a-846c-4dd5-a289-9885157f5a6a)

* The DUT should be configured to ensure that:

    * The digital audio out is uncompressed stereo (not bitstream).
    * The digital audio out is configured to be in sync with video (normally the default).
    * The correct audio output is selected (ARC and S/PDIF outputs can be mutually exclusive on some devices).
    * If using ARC, both ARC and HDMI CEC functionality should be enabled, as CEC is required to initiate ARC.

   

