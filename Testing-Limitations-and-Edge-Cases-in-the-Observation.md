This page outlines the limitations of the device observation framework and highlights certain edge cases that may affect debugging. Since test observations rely on analysing a video recording of the device's display (i.e., an image of an image), there are inherent limitations and edge cases that should be considered when interpreting observation results.

## Camera Recording gap

There is an inherent capture gap of 8.33 ms when recording at 120 FPS. Most observation logic and associated tolerances are designed with this limitation in mind. However, in certain edge cases, this gap may affect the accuracy of the observations. Being aware of this potential discrepancy is important during testing and debugging.

## Missed QR code detection

The observation framework relies on detecting QR codes in the recorded video frames, rather than analysing the entire screen content. In some cases, a frame may be presented on the device, but the QR code might not be clearly visible or recognizable in the recording. This can lead to missed detections and may impact the accuracy of the observation.

### Missing Frames at the Start of Playback
A small number of frames may be missing at the start of playback due to the screen fading in gradually, which can interfere with QR code detection. In such cases, the screen is not yet fully rendered or bright enough for the observation framework to detect the QR codes reliably.

On some devices, the first visible frame appears very dark and may or may not be detected by the system. The screen then gradually increases in brightness until it reaches its normal level. Additionally, on certain TVs, the fade-in effect may occur vertically from top to bottom, further delaying detection of QR codes located lower on the screen.

We already allow for one missed frame at the start as part of the observation tolerance. However, depending on the device and its fade-in behavior, more than one frame may be missed. This should be taken into account when analysing test results.

Some example images:

![image](https://github.com/user-attachments/assets/19fdcb3d-d7ba-41d1-8933-a78fca350553)
![image](https://github.com/user-attachments/assets/12e2597b-b593-4fd3-8168-e5aa0e5119c7)



### Out-of-Order Frame Detection at Start of Playback

During the "Random Access to Fragment" test, frame 603 was detected before frame 602, indicating an out-of-order frame detection.

Upon further investigation, it was found that the first display frame is rendered with a top-to-bottom fade-in effect. As a result, both frame numbers 602 and 603 appear on the screen simultaneously, but 602 is positioned lower on the screen and is initially too dim to be recognized by the QR detection system.
The figure below illustrates the situation:

In the first image, the QR code for frame 603 is clearly visible at the top, while the QR code for frame 602 is still too faint to be detected.

![image](https://user-images.githubusercontent.com/59022223/119528273-f63f4980-bd78-11eb-96e8-aab96c60ad28.png)

In the next frame of the recording, both QR codes—603 (top) and 602 (below)—are fully visible and successfully detected.

![image](https://user-images.githubusercontent.com/59022223/119528328-00f9de80-bd79-11eb-8d6a-ef423e32a60a.png)

This behaviour highlights an edge case caused by the display transition effect, which may lead to temporary misordering of frame detections during playback analysis.
