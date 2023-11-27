# Debug Observation Failures

This document provides a detailed guide to help users debug observation failures.

You will need access to the recording files to play back, identify faults and analyse causes of failure.

For detailed analysis you will need a video editor or video playback tool that gives you a frame accurate view of the file and allows you to seek to a specific frame number or time, and step forwards and backwards frame-by-frame e.g. for Windows, VLC media player, and for Linux, PiTiVi.

The following steps will help to debug a test where the observation framework reports a failure:

### 1. Run the observation framework again with --log debug to get more detailed log information in logs folder ([more details](https://github.com/cta-wave/device-observation-framework/wiki/Debug-Observation-Framework))

### 2. Find the frame number where the test starts in "logs/session.log" file.
e.g. "Start a New test: cfhd_12.5_25_50-local/sequential-track-playback__t3.html".

### 3. Using a video editor or video playback tool view the recording and go to the start frame or time of that test.

### 4. Analyse the recording

#### Obvious failures

From the starting frame of the test, play the recording until the test finishes (where s:"finished") to check for obvious failures, such as:

* Clarity of captured QR codes can lead to big chunks of missing frames.
* Test streams should normally start with a green frame and finish with a red frame (except specific tests such as random access). One common reason for failure is the first and/or last frames not being visible which should be obvious given these markers. 
* Video fading in or presented from the top down when playback starts.
* If a decoder stalls for a few tens or hundreds of milliseconds during playback, the duration being reported will be longer than expected by the length of the stall.
* Failure to play 12.5Hz/15Hz content or 50Hz/60Hz content at the correct frame rate will appear as both a (much larger) duration failure and a currentTime failure.
* Long start up delay indicated by the gap between "s: playing" until the display of the next frame change (normally frame number 2)

#### Detailed analysis
For any nonobvious failure, analyse by seeking to a specific point in the recording and stepping forwards and backwards frame-by-frame.

When a small number of frames are reported missing:
If, for example, frame 166 is reported missing, go to any of previous detected frames and step forwards in the recording frame-by-frame. If the next frame after 165 is 167, it indicates that frame 166 is actually missing. If 166 presented, check that the QR code is clear enough to be detected by observation framework.

When start up delay has failed:
Find the starting frame of the test in "logs/session.log", then step forwards in the recording to find the following frame numbers:
* Where the playback status start(where s:"playing") is first detected. e.g.: Status=playing Last Action=play
* Where the first frame change after play is first detected.
Find the first of these frame numbers in the recording. 
Note: there may be an offset between the frame numbers used in your video tool and those reported by the Observation Framework. You may need to move forwards and backwards in the video tool to determine this offset.

When duration match has failed:
Find the starting frame of the test in "logs/session.log", then step forwards in the recording to find the following frame numbers:
* Where the second decoded frame is first detected
* Where the last decoded frame of that test is first detected
Find the first of your frame numbers in the recording.
Note: many tests are 30s and, if using 25Hz video, 30s at 25Hz is 750 frames so look for the next instance of "Frame Number=750".
Note: there may be an offset between the frame numbers used in your video tool and those reported by the Observation Framework. You may need to move forwards and backwards in the video tool to determine this offset.

When currentTime match has failed:
Detailed currentTime results are logged in the file "logs/*ct_diff.csv". You can sort by "Time Difference" to get all currentTime values that exceeded the tolerance.
Find the currentTime reports from "logs/session.log" to get the detected frame number in recording.
e.g.: for currentTime 23643 from csv file, it is presented as "Current Time=23.643" from "logs/session.log" file. 
Find the first of your frame numbers in the recording. 
Note: there may be an offset between the frame numbers used in your video tool and those reported by the Observation Framework. You may need to move forwards and backwards in the video tool to determine this offset.
