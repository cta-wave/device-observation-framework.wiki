# Observation Algorithms

This page defines observation algorithms for each observation.

* Detected Mezzanine QR codes: [QRa, QRb, QRc .... QRn]
* Sample duration in ms of recording: Dr = 1000ms / camera_frame_rate
* Delay in QR creation on Test Runner (extracted from T.R. QR code): d
* Maximum permitted startup delay (CTA-2003: 120ms): TSMax
* A FIXED arbitrary value equivalent to calculate a half of the recording frame: camera_frame_adjustment = 0.5
* tolerance = 10ms

## Every sample S[k,s] shall be rendered and the samples shall be rendered in increasing presentation time order

1. check the first sample is rendered.

        QRa.mezzanine_frame_num == 1

    for the random access to frame

        QRa.mezzanine_frame_num == random_access_frame_num

    for the random access to time

        QRa.mezzanine_frame_num == round(random_access_time * mezzanine_frame_rate)

2. check the last sample is rendered.

        QRn.mezzanine_frame_num == round(cmaf_track_duration * mezzanine_frame_rate)

3. check that the samples shall be rendered in increasing order.

        for QRb to QRn:
            QR[i-1].mezzanine_frame_num + 1 == QR[i].mezzanine_frame_num

---

**NOTE**
The algorithms for switching and splicing test are to be defined later.

---

## The playback duration of the playback matches the duration of the CMAF Track, i.e. TR [k, S] = TR [k, 1] + td[k]

        (QRn.last_appear_camera_frame_num - QRa.first_appear_camera_frame_num) * Dr == cmaf_track_duration +/- tolerance

## The start-up delay should be sufficiently low, i.e., TR [k, 1] – Ti < TSMax

        start_up_delay = (QRa.first_appear_camera_frame_num * Dr) - ((play_event.camera_frame_num * Dr) - d)
        start_up_delay < TSMax

## The presented sample matches the one reported by the currentTime value within the tolerance of the sample duration

        sample_tolerance_in_recording = 1000/mezzanine_frame_rate/(1000/camera_frame_rate) = camera_frame_rate/mezzanine_frame_rate
        sample_tolerance = 1000/mezzanine_frame_rate
        
        target_camera_frame_num_of_ct_event = ct_event.first_seen_camera_frame_num - (ct_event.d / Dr)
        first_possible_camera_frame_num_of_target = target_camera_frame_num_of_ct_event - camera_frame_adjustment - sample_tolerance_in_recording
        last_possible_camera_frame_num_of_target = target_camera_frame_num_of_ct_event + camera_frame_adjustment  + sample_tolerance_in_recording
        
        for first_possible_camera_frame_num_of_target to last_possible_camera_frame_num_of_target
                foreach mezzanine_qr_code on camera_frame that within the range
                        if mezzanine_qr_code.media_time == (ct_event.current_time +/- (sample_tolerance + tolerance))
                                test is PASSED

---

**NOTE**
The algorithms for switching and splicing test are to be defined later.

---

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