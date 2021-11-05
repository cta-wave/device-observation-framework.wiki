# Observation Algorithms

This page defines observation algorithms for each observation.

* Detected Mezzanine QR codes: [QRa, QRb, QRc .... QRn]
* Sample duration in ms of recording: Dr = 1000ms / camera_frame_rate
* Delay in QR creation on Test Runner (extracted from T.R. QR code): d
* Maximum permitted startup delay (CTA-2003: 120ms): TSMax
* A FIXED arbitrary value equivalent to calculate a half of the recording frame: CAMERA_FRAME_ADJUSTMENT = 0.5
* tolerance = 10ms

## Every sample S[k,s] shall be rendered and the samples shall be rendered in increasing presentation time order

1. check the first sample is rendered.

        QRa.mezzanine_frame_num == 1

    for the random access to frame

        QRa.mezzanine_frame_num == random_access_frame_num

    for the random access to time

        QRa.mezzanine_frame_num == rounddown(random_access_time * mezzanine_frame_rate)

2. check the last sample is rendered.

        QRn.mezzanine_frame_num == rounddown(cmaf_track_duration * mezzanine_frame_rate)

3. check that the samples shall be rendered in increasing order.

        for QRb to QRn:
            QR[i-1].mezzanine_frame_num + 1 == QR[i].mezzanine_frame_num

### Switching and Splicing test

1. check the first sample is rendered.
2. check the last sample is rendered.
3. Based on playout parameter work out the switching and splicing point.
4. Based on step 3 check the ending frame and starting frame at the switching and splicing point.
5. check that the samples shall be rendered in increasing order with in the same switching and splicing block.

## The playback duration of the playback matches the duration of the CMAF Track, i.e. TR [k, S] = TR [k, 1] + td[k]
Some devices display frame 1 before the play event. Measurement starts from a detected frame after the play().
There are some devices hold on to the last frame until the next test is loaded. Actual playback duration is measured from the first detection time of the first detected frame till the first detection time of the last detected frame. The last frame duration is added to account for the whole duration.
        expected_track_duration = cmaf_track_duration - start_missing_frame_duration - ending_missing_frame_duration - frame_duration_prior_to_play
        actual_playback_duration = (QRn.first_appear_camera_frame_num - QRa.first_appear_camera_frame_num) * Dr + last_frame_duration
        actual_playback_duration == expected_track_duration +/- tolerance

---

**NOTE**
Devices hold on to the last frame is a mirror image of issue with the first frame. However, Observation Framework can not handle it in a same way that it does for the fist frame. The ended() event cannot be calculated of its actual position in time. Because this is the last event. There is no following event from Test Runner, so that the QR code generation delay can not be obtained to the ended() event.

---

## The start-up delay should be sufficiently low, i.e., TR [k, 1] â€“ Ti < TSMax
start_up_delay is calculated on first appear camera frame number after play(). If device display frame 1 before play() then start up delay is measured to frame 2, when there are some frames missing at the beginning the start up delay is measured to the first detected frame.

        start_up_delay = (QRa.first_appear_camera_frame_num_after_play * Dr) - ((play_event.camera_frame_num * Dr) - d)
        start_up_delay < TSMax

## The presented sample matches the one reported by the currentTime value within the tolerance of the sample duration

        sample_tolerance_in_recording = ct_frame_tolerance * 1000/mezzanine_frame_rate/(1000/camera_frame_rate) = camera_frame_rate/mezzanine_frame_rate
        sample_tolerance = ct_frame_tolerance * 1000/mezzanine_frame_rate
        
        target_camera_frame_num_of_ct_event = ct_event.first_seen_camera_frame_num - (ct_event.d / Dr)
        first_possible_camera_frame_num_of_target = target_camera_frame_num_of_ct_event - CAMERA_FRAME_ADJUSTMENT - sample_tolerance_in_recording
        last_possible_camera_frame_num_of_target = target_camera_frame_num_of_ct_event + CAMERA_FRAME_ADJUSTMENT  + sample_tolerance_in_recording
        
        for first_possible_camera_frame_num_of_target to last_possible_camera_frame_num_of_target
                foreach mezzanine_qr_code on camera_frame that within the range
                        if mezzanine_qr_code.media_time == (ct_event.current_time +/- (sample_tolerance + tolerance))
                                test is PASSED

### For the splicing test the acutal media time is calculated by adding previous period duration
        previous_period is calculated based on playout parameter from the TR.
        mezzanine_qr_code.media_time[i] = mezzanine_qr_code.media_time[i] + previous_period

## Every sample for every media type included in the CMAF Presentation duration shall be rendered and shall be rendered in order

---

**NOTE**
In phase one, the algorithm for this observation is same as "Every sample S[k,s] shall be rendered and the samples shall be rendered in increasing presentation time order"

---

## The presentation starts with the earliest video sample and the audio sample that corresponds to the same presentation time

---

**NOTE**
In phase one, the algorithm for this observation is same as "The presented sample matches the one reported by the currentTime value within the tolerance of the sample duration" but the check will be done for the 1st frame.

---
