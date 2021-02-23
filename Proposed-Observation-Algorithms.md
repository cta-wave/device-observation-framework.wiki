# Observation Algorithms

This page defines observation algorithms for each observation.

* Detected Mezzanine QR codes: [QRa, QRb, QRc .... QRn]
* Sample duration in ms of recording: Dr = 1000ms / camera_frame_rate
* Delay in QR creation on Test Runner (extracted from T.R. QR code): d
* Maximum permitted startup delay (CTA-2003: 120ms): TSMax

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

        (QRn.camera_frame_num - QRa.camera_frame_num) * Dr == cmaf_track_duration +/- tolerance

## The start-up delay should be sufficiently low, i.e., TR [k, 1] – Ti < TSMax

        start_up_delay = (QRa.camera_frame_num * Dr) - ((play_event.camera_frame_num * Dr) - d)
        start_up_delay < TSMax

## The presented sample matches the one reported by the currentTime value within the tolerance of the sample duration

---

**NOTE**
The algorithm for this observation is to be defined later.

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
