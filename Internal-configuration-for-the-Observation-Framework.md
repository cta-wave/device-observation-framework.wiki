This page explains the internal configurations of the Device Observation Framework, which are managed in [config.ini](https://github.com/cta-wave/device-observation-framework/blob/main/config.ini)

# General
| Name                      | Default Value                | Description                                                                               |
| ------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------- |
| `test_runner_url`         | http://localhost:8000/_wave/ | URL endpoint used to access the Test Runner API.                            |
| `sort_input_files_by`       | filename                     | How input filenames within a folder are sorted - either by `filename` or by `timestamp`. |
| `log_file_path`             | logs                         | Sub-directory for log files, relative to the Observation Framework root directory.|
| `result_file_path`          | results                      | Sub-directory for result files, relative to the Observation Framework root directory. |
| `audio_mezzanine_file_path` | audio_mezzanine              | Sub-directory for audio mezzanine files, relative to the Observation Framework root directory. |
| `session_log_threshold`     | 100                          | Maximum number of session logs and session results to retain. Older logs and results will be deleted automatically when the maximum session limit is exceeded. |
| `missing_frame_threshold`   | 0                            | Threshold for the number of missing frames on an individual test. If the number exceeds this value, an error result is posted, and the session is terminated. Set to 0 to disable this feature. |
| `consecutive_no_qr_threshold` | 0 |  Threshold for the number of consecutive camera frames without a QR code. If this threshold is exceeded, an error result is posted, and the session is terminated. The threshold is measured in mezzanine frames, and the corresponding camera frame count can be calculated using the formula: camera_frame_rate / mezzanine_frame_rate * consecutive_no_qr_threshold. Set to 0 to disable this feature. |
| `end_of_session_timeout` | 600 | Session timeout period after receiving the 'status ended' QR code. The session will automatically terminate if no further activity is detected within this period. |
| `no_qr_code_timeout`  | 5 | Checks for the absence of a QR code. If the timeout is exceeded without detecting a QR code, the session is ended, and the observation framework terminates. |
| `search_qr_area_to` | 60 | Duration (in seconds) to search for the QR code area. Setting this value to 0 will disable the search. |
| `qr_area_margin` | 50 | Margin (in pixels) to add around the detected area for cropping. |
| `qr_scan_thread_count` (staging branch only) | 8 | Number of worker threads used for the QR code full scan. Frames are still read and processed in recording order; only the scan itself is shared across threads. Set to 0 or 1 to disable threading and scan frames sequentially. `--qr_scan_thread_count` overrides this value for a single run. Long duration playback tests gain little from this, since they scan one frame at a time between their detection windows instead - see the [LONGDURATION] section below. |
| `duplicated_qr_check_count` | 3 | Number of QR codes to check for duplication during detection. This value defines how many QR codes are considered when checking for duplicates. |
| `audio_alignment_tolerance` | 4 | Audio alignment tolerance in milliseconds. The time difference between two adjacent samples must not exceed this threshold. |
| `audio_observation_neighborhood` | 500 | Limits the check to the expected neighbourhood of the segment to speed up the calculation. A 500ms sample is taken from the recording file at the expected position, instead of searching for matches throughout the entire recording. |
| `audio_alignment_check_count` | 100 | Align the archived copy of PN data with the PN data in the recorded audio by looping the defined number of times. The check is performed from both the start and end of the segment to verify that the last 3 segments are aligned within the tolerance of the segment duration. The alignment check stops when a match is found or when the `audio_alignment_check_count` is reached. If the alignment is not found after the specified number of checks, the audio observation cannot be made. |
| `max_search_frames_for_video_shift` | 25 | Number of QR codes to search forwards and backwards from the switching point to detect any visible video shifts. |
| `enable_cropped_scan_for_pre_test_qr` | False | Enables cropping of the pre-test QR code area. This feature is useful when testing on small devices, such as mobile phones, where detecting the QR code may be challenging. Set to True to enable, or False to disable. |
| `enable_reduced_scan_between_tests` (staging branch only) | True | Between the end of one test and the pre-test screen of the next, scan only the middle of the image instead of the full frame, once a pre-test QR code has been detected there. Nothing is narrowed on a recording that draws the code somewhere else. |
| `reduced_scan_between_tests_timeout` (staging branch only) | 8 | Seconds to keep the reduced scan running without a pre-test QR code before giving up and scanning the rest of the gap in full. The wait is counted from the test reporting finished, not from the pre-test screen appearing, so it must outlast the device reaching the pre-test screen and end before that screen leaves, so a code the reduced scan misses is still there for the full scan. The wait is given again on each entry into the gap. |
| `reduced_scan_between_tests_margin` (staging branch only) | 50 | Once a pre-test QR code has been detected, the scanned area is narrowed further to that code's own location, plus this percentage of its own width/height added on each side, to tolerate the code drifting slightly between tests. |

# Tolerances

## Video tolerances
| Name                                | Default | Unit   | Description                                                                |
| ----------------------------------- | ------- | ------ | -------------------------------------------------------------------------- |
| `start_frame_num_tolerance`           | 1       | number | Number of video frames allowed to be skipped at the start of playback.     |
| `end_frame_num_tolerance`             | 0       | number | Number of video frames allowed to be skipped at the end of playback.       |
| `mid_frame_num_tolerance`             | 10      | number | Number of video frames allowed to be skipped in the middle of playback.    |
| `splice_start_frame_num_tolerance`    | 0       | number | Number of video frames allowed to be skipped at the start of splice point. |
| `splice_end_frame_num_tolerance`      | 0       | number | Number of video frames allowed to be skipped at the end of splice point.   |


## Audio tolerances
Note, each audio segment is 20ms.
| Name                               | Default | Unit   | Description                                                                  |
| ---------------------------------- | ------- | ------ | ---------------------------------------------------------------------------- |
| `start_segment_num_tolerance`        | 4       | number | Number of audio segments allowed to be skipped at the start of playback.     |
| `end_segment_num_tolerance`          | 4       | number | Number of audio segments allowed to be skipped at the end of playback.       |
| `mid_segment_num_tolerance`          | 10      | number | Number of audio segments allowed to be skipped in the middle of playback.    |
| `splice_start_segment_num_tolerance` | 0       | number | Number of audio segments allowed to be skipped at the start of splice point. |
| `splice_end_segment_num_tolerance`   | 0       | number | Number of audio segments allowed to be skipped at the end of splice point.   |

## Audio and Video tolerances
| Name                                | Default | Unit         | Description                                                                  |
| ----------------------------------- | ------- | ------------ | ---------------------------------------------------------------------------- |
| `earliest_sample_alignment_tolerance` | 80      | milliseconds | Allowable time difference between video and audio streams at the start of video and audio playback. |
| `av_sync_start_tolerance`             | 1000    | milliseconds | Duration at the start of playback during which audio-video synchronization checks are skipped. |
| `av_sync_end_tolerance`               | 1000    | milliseconds | Duration at the end of playback during which audio-video synchronization checks are skipped. |
| `av_sync_pass_rate`                   | 95      | percent      | Minimum percentage of matched audio and video samples in a test that must be in sync for the observation to pass. |

# Capture device audio-video calibration
| Name                 | Default | Unit         | Description                                                                  |
| -------------------- | ------- | ------------ | ---------------------------------------------------------------------------- |
| `flash_and_beep_count` | 60      | number       | Number of flash-and-beep pairs included in the test stream for automated calibration. |
| `max_allowed_offset`   | 200     | milliseconds | Maximum allowed audio-video (AV) synchronization offset for the recording device, beyond which the recording device is considered unacceptable to be used. |
| `allowed_offset`       | 40      | milliseconds | Acceptable audio-video (AV) synchronization offset for the recording device, beyond which a warning will be triggered. However, the camera can still be used when the offset is applied to the observation. |
| `flash_threshold`      | 150     | number       | Flash threshold, which can be adjusted as needed to accommodate varying screen brightness and environment conditions during recording. |
| `x_ratio`              | 0.5     | float        |  Coordinate ratios (ranging from 0 to 1) used to define the region for monitoring flash occurrences. Can be adjusted as needed to suit different recording conditions. |
| `y_ratio`              | 0.25    | float        |  Coordinate ratios (ranging from 0 to 1) used to define the region for monitoring flash occurrences. Can be adjusted as needed to suit different recording conditions. |
| `window_size`          | 50      | number       | Dimensions of the monitoring window centered around the specified (x, y) pixel, used to detect flashes. |
| `fade_out_frames`      | 5       | number       | Number of frames to wait after a flash is detected before allowing another flash to be registered. |
| `beep_threshold`       | 0.3     | float        | Audio beep detection threshold. Can be adjusted as needed to accommodate different audio levels or recording conditions. |
| `min_silence_duration` | 0.9     | seconds      | Minimum duration of silence required to separate audio beeps. |

# Long duration playback tests
| Name                     | Default | Unit    | Description                                                                  |
| ------------------------ | ------- | ------- | ----------------------------------------------------------------------------- |
| `starting_check_duration` | 30      | seconds | Time from the start of playback to begin mid-test checks. |
| `mid_check_duration`      | 30      | seconds | Duration in the middle of playback for periodic checks. |
| `ending_check_duration`   | 30      | seconds | Time before the end of playback to perform final checks. |
| `check_interval_seconds`  | 600     | seconds | Interval at which periodic QR detection is performed during the middle of playback. Set to 0 to disable periodic QR detection. |
