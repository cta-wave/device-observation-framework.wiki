# Observation Framework configuration [config.ini](https://github.com/cta-wave/device-observation-framework/blob/main/config.ini)
This page explains the internal configurations of the Device Observation Framework.

## General configurations
| Name                      | Default Value                | Description                                                                               |
| ------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------- |
| `test_runner_url`         | http://localhost:8000/_wave/ | Specifies the URL endpoint used to access the Test Runner API.                            |
| `sort_input_files_by`       | filename                     | Specifies how input filenames within a folder are sorted—either by 'filename' or by 'timestamp'. |
| `log_file_path`             | logs                         | Specifies the sub-directory for log files, relative to the observation_platform directory.|
| `result_file_path`          | results                      | Specifies the sub-directory for result files, relative to the observation_platform directory. |
| `audio_mezzanine_file_path` | audio_mezzanine              | Specifies the sub-directory for audio mezzanine files, relative to the observation_platform directory. |
| `session_log_threshold`     | 100                          | Specifies the maximum number of session logs and session results to retain. Older logs and results will be deleted automatically when the maximum session limit is exceeded. |
| `missing_frame_threshold`   | 0                            | Specifies the threshold for the number of missing frames on an individual test. If the number exceeds this value, an error result is posted, and the session is terminated. Set to 0 to disable this feature. |
| `consecutive_no_qr_threshold` | 0 |  Specifies the threshold for the number of consecutive camera frames without a QR code. If this threshold is exceeded, an error result is posted, and the session is terminated. The threshold is measured in mezzanine frames, and the corresponding camera frame count can be calculated using the formula: camera_frame_rate / mezzanine_frame_rate * consecutive_no_qr_threshold. Set to 0 to disable this feature. |
| `end_of_session_timeout` | 600 | Specifies the session timeout period after receiving the 'status ended' QR code. The session will automatically terminate if no further activity is detected within this period. |
| `no_qr_code_timeout`  | 5 | Checks for the absence of a QR code. If the timeout is exceeded without detecting a QR code, the session is ended, and the observation framework terminates. |
| `search_qr_area_to` | 60 | Specifies the duration (in seconds) to search for the QR code area. Setting this value to 0 will disable the search. |
| `qr_area_margin` | 50 | Specifies the margin (in pixels) to add around the detected area for cropping. |
| `duplicated_qr_check_count` | 3 | Specifies the number of QR codes to check for duplication during detection. This value defines how many QR codes are considered when checking for duplicates. |
| `audio_alignment_tolerance` | 4 | Specifies the audio alignment tolerance in milliseconds. The time difference between two adjacent samples must not exceed this threshold. |
| `audio_observation_neighborhood` | 500 | Limits the check to the expected neighbourhood of the segment to speed up the calculation. A 500ms sample is taken from the recording file at the expected position, instead of searching for matches throughout the entire recording. |
| `audio_alignment_check_count` | 100 | Align the archived copy of PN data with the PN data in the recorded audio by looping the audio alignment check audio_alignment_check_count times. The check is performed from both the start and end of the segment to verify that the last 3 segments are aligned within the tolerance of the segment duration. The alignment check stops when a match is found or when the audio_alignment_check_count is reached. If the alignment is not found after the specified number of checks, the audio observation cannot be made. |
| `max_search_frames_for_video_shift` | 25 | Specifies the number of QR codes to search forwards and backwards from the switching point to detect any visible video shifts. |
| `enable_cropped_scan_for_pre_test_qr` | False | Enables cropping of the pre-test QR code area. This feature is useful when testing on small devices, such as mobile phones, where detecting the QR code may be challenging. Set to True to enable, or False to disable. |

## Tolerances

### video tolerances
| Name                                | Default | Unit   | Description                                                                |
| ----------------------------------- | ------- | ------ | -------------------------------------------------------------------------- |
| `start_frame_num_tolerance`           | 1       | number | Number of video frames allowed to be skipped at the start of playback.     |
| `end_frame_num_tolerance`             | 0       | number | Number of video frames allowed to be skipped at the end of playback.       |
| `mid_frame_num_tolerance`             | 10      | number | Number of video frames allowed to be skipped in the middle of playback.    |
| `splice_start_frame_num_tolerance`    | 0       | number | Number of video frames allowed to be skipped at the start of splice point. |
| `splice_end_frame_num_tolerance`      | 0       | number | Number of video frames allowed to be skipped at the end of splice point.   |


### Audio tolerances
Each audio segment is 20 ms long.
| Name                               | Default | Unit   | Description                                                                  |
| ---------------------------------- | ------- | ------ | ---------------------------------------------------------------------------- |
| `start_segment_num_tolerance`        | 4       | number | Number of audio segments allowed to be skipped at the start of playback.     |
| `end_segment_num_tolerance`          | 4       | number | Number of audio segments allowed to be skipped at the end of playback.       |
| `mid_segment_num_tolerance`          | 10      | number | Number of audio segments allowed to be skipped in the middle of playback.    |
| `splice_start_segment_num_tolerance` | 0       | number | Number of audio segments allowed to be skipped at the start of splice point. |
| `splice_end_segment_num_tolerance`   | 0       | number | Number of audio segments allowed to be skipped at the end of splice point.   |

### Audio and Video tolerances
| Name                                | Default | Unit         | Description                                                                  |
| ----------------------------------- | ------- | ------------ | ---------------------------------------------------------------------------- |
| `earliest_sample_alignment_tolerance` | 60      | milliseconds | Defines the allowable time difference between video and audio streams at the start of video and audio playback. |
| `av_sync_start_tolerance`             | 1000    | milliseconds | Specifies the duration at the start of playback during which audio-video synchronization checks are skipped. |
| `av_sync_end_tolerance`               | 1000    | milliseconds | Specifies the duration at the end of playback during which audio-video synchronization checks are skipped. |
| `av_sync_pass_rate`                   | 95      | percent      | The percentage of playback sessions where audio and video remain within acceptable synchronization limits. |

## Calibration
| Name                 | Default | Unit         | Description                                                                  |
| -------------------- | ------- | ------------ | ---------------------------------------------------------------------------- |
| `flash_and_beep_count` | 60      | milliseconds | Specifies the number of flash-and-beep pairs included in the test stream for automated calibration. |
| `max_allowed_offset`   | 200     | milliseconds | Specifies the maximum allowed audio-video (AV) synchronization offset for the recording device, beyond which the recording device is considered unacceptable to be used. |
| `allowed_offset`       | 40      | milliseconds | Specifies the acceptable audio-video (AV) synchronization offset for the recording device, beyond which a warning will be triggered. However, the camera can still be used when the offset is applied to the observation. |
| `flash_threshold`      | 150     | number       | Specifies the flash threshold, which can be adjusted as needed to accommodate varying screen brightness and envoriment conditions during recording. |
| `x_ratio`              | 0.5     | float        |  Specifies the coordinate ratios (ranging from 0 to 1) used to define the region for monitoring flash occurrences. Can be adjusted as needed to suit different recording conditions. |
| `y_ratio`              | 0.5     | float        |  Specifies the coordinate ratios (ranging from 0 to 1) used to define the region for monitoring flash occurrences. Can be adjusted as needed to suit different recording conditions. |
| `window_size`          | 50      | number       | Defines the dimensions of the monitoring window cantered around the specified (x, y) pixel, used to detect flashes. |
| `fade_out_frames`      | 5       | number       | Specifies the number of frames to wait after a flash is detected before allowing another flash to be registered. |
| `beep_threshold`       | 0.3     | float        | Specifies the audio beep detection threshold. Can be adjusted as needed to accommodate different audio levels or recording conditions. |
| `min_silence_duration` | 0.9     | seconds      | Specifies the minimum duration of silence required to separate audio beeps. |
