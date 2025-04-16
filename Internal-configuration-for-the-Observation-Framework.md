# Observation Framework configuration [config.ini](https://github.com/cta-wave/device-observation-framework/blob/main/config.ini)
This page explains the internal configurations of the Device Observation Framework.

## General configurations
| Name                      | Default Value                | Description                                                                               |
| ------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------- |
| test_runner_url           | http://localhost:8000/_wave/ | URL to access Test Runner API                                                             |
| sort_input_files_by       | filename                     | input filenames in a folder can be sorted either by "filename" or by "timestamp"          |
| log_file_path             | logs                         | sub-directory for log files, relative to observation_platform directory                   |
| result_file_path          | results                      | sub-directory for results files, relative to observation_platform directory               |
| audio_mezzanine_file_path | audio_mezzanine              | sub-directory for audio mezzanine files, relative to observation_platform directory       |
| session_log_threshold     | 100                          | max number of session logs and session results,  older logs and results gets deleted when max number of session is exceeded                                                                                                                      |
| missing_frame_threshold   | 0                            | If the number of missing frames on an individual test is greater than this then posts an error result and terminates the session. Set to 0 to disable the feature                                                                               |
| consecutive_no_qr_threshold | 0 |  If number of consecutive camera frames has no QR code then posts an error result and terminates the session. This value is in number of mezzanine frames correspondent camera frame can be calculated by camera_frame_rate/mezzanine_frame_rate * consecutive_no_qr_threshold Set to 0 to disable the feature.|
| end_of_session_timeout | 600 | session timeout from receiving the status ended QR code |
| no_qr_code_timeout  | 5 | Check for no QR code is detected if timeout is exceeded then session is ended and observation framework terminates |
| search_qr_area_to | 60 | Search QR area in seconds, where the search end to 0 to disable search |
| qr_area_margin | 50 | margin to add around the detected area to crop |
| duplicated_qr_check_count | 3 | QR code list check back count for duplicated qr code detection |
| audio_alignment_tolerance | 4 | audio_alignment_tolerance in milliseconds. The time difference between two adjacent samples should not exceed this threshold. |
| audio_observation_neighborhood | 500 | only check in the expected neighbourhood of the segment to speed up the calculation 500ms sample is taken from the recording file on expected position instead of finding matches with whole recording file|
| audio_alignment_check_count | 100 | Align the archived copy of PN data (segmentdata) with the PN data in the recorded audio (subjectdata) loop audio_alignment_check_count times to check from start and end of segment if last 3 segments are aligned within the tolerance of segment duration. |
| max_search_frames_for_video_shift | 25 | amount of qr codes to look forwards and backwards around switching point for no visible video shifts |
| enable_cropped_scan_for_pre_test_qr | False | enable cropping of the pre-test qr code area this increases processing time only use when OF is unable to detect pre-test qr code True = Enabled, False = Disabled |

## Tolerances

### video tolerances
| Name                                | Default | Unit   | Description                                                                |
| ----------------------------------- | ------- | ------ | -------------------------------------------------------------------------- |
| start_frame_num_tolerance           | 0       | number | Number of video frames allowed to be skipped at the start of playback.     |
| end_frame_num_tolerance             | 0       | number | Number of video frames allowed to be skipped at the end of playback.       |
| mid_frame_num_tolerance             | 10      | number | Number of video frames allowed to be skipped in the middle of playback.    |
| splice_start_frame_num_tolerance    | 0       | number | Number of video frames allowed to be skipped at the start of splice point. |
| splice_end_frame_num_tolerance      | 0       | number | Number of video frames allowed to be skipped at the end of splice point.   |


### Audio tolerances
Each audio segment is 20 ms long.
| Name                               | Default | Unit   | Description                                                                  |
| ---------------------------------- | ------- | ------ | ---------------------------------------------------------------------------- |
| start_segment_num_tolerance        | 3       | number | Number of audio segments allowed to be skipped at the start of playback.     |
| end_segment_num_tolerance          | 4       | number | Number of audio segments allowed to be skipped at the end of playback.       |
| mid_segment_num_tolerance          | 10      | number | Number of audio segments allowed to be skipped in the middle of playback.    |
| splice_start_segment_num_tolerance | 0       | number | Number of audio segments allowed to be skipped at the start of splice point. |
| splice_end_segment_num_tolerance   | 0       | number | Number of audio segments allowed to be skipped at the end of splice point.   |

### Audio and Video tolerances
| Name                                | Default | Unit         | Description                                                                  |
| ----------------------------------- | ------- | ------------ | ---------------------------------------------------------------------------- |
| earliest_sample_alignment_tolerance | 60      | milliseconds | Defines the allowable time difference between video and audio streams at the start of video and audio playback. |
| av_sync_start_tolerance             | 1000    | milliseconds | Specifies the duration at the start of playback during which audio-video synchronization checks are skipped. |
| av_sync_end_tolerance               | 1000    | milliseconds | Specifies the duration at the end of playback during which audio-video synchronization checks are skipped. |
| av_sync_pass_rate                   | 95      | percent      | The percentage of playback sessions where audio and video remain within acceptable synchronization limits. |

## Calibration