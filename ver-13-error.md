Selected 1 file(s).
Extraction started.
[1] Processing SDV_NG_01.avi
[cv2] Trying backend: default
[cv2] Trying backend: cap_dshow
[cv2] Trying backend: cap_msmf
[cv2] Trying backend: cap_ffmpeg
[fallback] OpenCV decode failed for SDV_NG_01.avi. Trying ffmpeg backend.
[recovery] Trying tolerant ffmpeg recovery for SDV_NG_01.avi.
[recovery] Trying profile: auto
[recovery] Trying profile: forced_avi
[recovery] Trying profile: forced_asf
[recovery] Trying profile: forced_mpegts
[recovery] Trying profile: forced_mov
[recovery] Trying profile: forced_matroska
[recovery] Trying profile: forced_h264
[recovery] Trying profile: aggressive_h264
[recovery] Trying profile: aggressive_auto
[carve] Trying embedded container carving for SDV_NG_01.avi.
[repair] Trying video repair transcode for SDV_NG_01.avi.
[repair] Trying profile: repair_auto
[repair] Trying profile: repair_forced_avi
[repair] Trying profile: repair_forced_asf
[repair] Trying profile: repair_forced_mpegts
[repair] Trying profile: repair_forced_mov
[repair] Trying profile: repair_forced_matroska
[repair] Trying profile: repair_forced_h264
[repair] Trying profile: repair_aggressive_h264
[repair] Trying profile: repair_aggressive_auto
[legacy] Trying legacy codec bridge for SDV_NG_01.avi.
[legacy] Trying codec bridge profile: avisource
[legacy] Trying codec bridge profile: directshow
[salvage] Trying raw H264 salvage for SDV_NG_01.avi.
[error] Detailed decode report saved: D:\Non_Documents\videoFrameSampler\ver13\output\SDV_NG_01\decode_failure_report.txt
[error] Structured decode report saved: D:\Non_Documents\videoFrameSampler\ver13\output\SDV_NG_01\decode_failure_report.json
[ERROR] SDV_NG_01.avi: All decode pipelines failed for SDV_NG_01.avi.
Likely causes:
- AVI container header/index looks damaged or mislabeled.
- H264 bitstream likely misses required SPS/PPS metadata.
- MP4/MOV metadata atom is missing (container not valid as MP4).
- File does not contain a valid Matroska/WebM header.
- Stream parameters are not discoverable from current container headers.
Stage summary:
- fallback: Failed to decode video with fallback backend: Could not load meta information
- recovery: Recovery decoder failed: auto: [in#0 @ 000001af6c692cc0] Error opening input: Invalid data found when processing input
- carving: Container carving found no embedded stream signature.
- repair: Repair failed: repair_auto: [in#0 @ 000001efb4c32640] Error opening input: Invalid data found when processing input
- legacy: Legacy codec bridge failed: avisource: [in#0 @ 00000231b8592840] Error opening input: Unknown error occurred
- salvage: H264 salvage decoder failed: [h264 @ 000001fbc5d7b540] non-existing PPS 56 referenced
Detailed report: D:\Non_Documents\videoFrameSampler\ver13\output\SDV_NG_01\decode_failure_report.txt
Structured report: D:\Non_Documents\videoFrameSampler\ver13\output\SDV_NG_01\decode_failure_report.json