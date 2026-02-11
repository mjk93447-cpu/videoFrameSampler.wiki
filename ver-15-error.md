ver 15 error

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
[salvage] SPS/PPS scan: no SPS, no PPS
[salvage] Trying candidate offset 1962480 (idr).
[salvage] Trying AVCC length-prefixed conversion at offset 1962480.
[salvage] Trying AVCC length-prefixed conversion at offset 1962476.
[salvage] Trying AVCC length-prefixed conversion at offset 1962472.
[salvage] Trying AVCC length-prefixed conversion at offset 1962468.
[salvage] Trying AVCC length-prefixed conversion at offset 1962464.
[salvage] Trying AVCC length-prefixed conversion at offset 1962456.
[salvage] Trying AVCC length-prefixed conversion at offset 1962448.
[error] ----- decode failure diagnostics begin -----
[error][hint] AVI container header/index looks damaged or mislabeled.
[error][hint] H264 bitstream likely misses required SPS/PPS metadata.
[error][hint] MP4/MOV metadata atom is missing (container not valid as MP4).
[error][hint] File does not contain a valid Matroska/WebM header.
[error][hint] Stream parameters are not discoverable from current container headers.
[error][hint] No secondary embedded container signature was detected in raw bytes.
[error][hint] AviSynth/DirectShow bridge is unavailable or script parsing failed.
[error][summary] fallback: Failed to decode video with fallback backend: Could not load meta information
[error][summary] recovery: Recovery decoder failed: auto: [in#0 @ 000002176e112cc0] Error opening input: Invalid data found when processing input
[error][summary] carving: Container carving found no embedded stream signature.
[error][summary] repair: Repair failed: repair_auto: [in#0 @ 0000026ab0342640] Error opening input: Invalid data found when processing input
[error][summary] legacy: Legacy codec bridge failed: avisource: [in#0 @ 0000022ca88a2840] Error opening input: Unknown error occurred
[error][summary] salvage: H264 salvage decoder failed: idr@1962480: [h264 @ 000001c68ea1d1c0] non-existing PPS 56 referenced
[error][detail:fallback] begin
[error][detail:fallback] Failed to decode video with fallback backend: Could not load meta information
[error][detail:fallback] === stderr ===
[error][detail:fallback] 
[error][detail:fallback] ffmpeg version 7.1-essentials_build-www.gyan.dev Copyright (c) 2000-2024 the FFmpeg developers
[error][detail:fallback]   built with gcc 14.2.0 (Rev1, Built by MSYS2 project)
[error][detail:fallback]   configuration: --enable-gpl --enable-version3 --enable-static --disable-w32threads --disable-autodetect --enable-fontconfig --enable-iconv --enable-gnutls --enable-libxml2 --enable-gmp --enable-bzlib --enable-lzma --enable-zlib --enable-libsrt --enable-libssh --enable-libzmq --enable-avisynth --enable-sdl2 --enable-libwebp --enable-libx264 --enable-libx265 --enable-libxvid --enable-libaom --enable-libopenjpeg --enable-libvpx --enable-mediafoundation --enable-libass --enable-libfreetype --enable-libfribidi --enable-libharfbuzz --enable-libvidstab --enable-libvmaf --enable-libzimg --enable-amf --enable-cuda-llvm --enable-cuvid --enable-dxva2 --enable-d3d11va --enable-d3d12va --enable-ffnvcodec --enable-libvpl --enable-nvdec --enable-nvenc --enable-vaapi --enable-libgme --enable-libopenmpt --enable-libopencore-amrwb --enable-libmp3lame --enable-libtheora --enable-libvo-amrwbenc --enable-libgsm --enable-libopencore-amrnb --enable-libopus --enable-libspeex --enable-libvorbis --enable-librubberband
[error][detail:fallback]   libavutil      59. 39.100 / 59. 39.100
[error][detail:fallback]   libavcodec     61. 19.100 / 61. 19.100
[error][detail:fallback]   libavformat    61.  7.100 / 61.  7.100
[error][detail:fallback]   libavdevice    61.  3.100 / 61.  3.100
[error][detail:fallback]   libavfilter    10.  4.100 / 10.  4.100
[error][detail:fallback]   libswscale      8.  3.100 /  8.  3.100
[error][detail:fallback]   libswresample   5.  3.100 /  5.  3.100
[error][detail:fallback]   libpostproc    58.  3.100 / 58.  3.100
[error][detail:fallback] [avi @ 000002c544ed2cc0] Format avi detected only with low score of 1, misdetection possible!
[error][detail:fallback] [in#0 @ 000002c544ed2940] Error opening input: Invalid data found when processing input
[error][detail:fallback] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:fallback] 
[error][detail:fallback] Error opening input files: Invalid data found when processing input
[error][detail:fallback] end
[error][detail:recovery] begin
[error][detail:recovery] Recovery decoder failed: auto: [in#0 @ 000002176e112cc0] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input | forced_avi: [in#0 @ 0000015696942dc0] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input | forced_asf: [in#0 @ 0000013bb44c2dc0] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input | forced_mpegts: [in#0/mpegts @ 0000025142502dc0] could not find codec parameters
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: End of file | forced_mov: [mov,mp4,m4a,3gp,3g2,mj2 @ 000002731f72f800] moov atom not found
[error][detail:recovery] [in#0 @ 000002731f732dc0] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input | forced_matroska: [matroska,webm @ 0000024228c3f800] EBML header parsing failed
[error][detail:recovery] [in#0 @ 0000024228c42dc0] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input | forced_h264: [h264 @ 000002dd2721b400] non-existing PPS 56 referenced
[error][detail:recovery] [h264 @ 000002dd2721b400] A non-intra slice in an IDR NAL unit.
[error][detail:recovery] [h264 @ 000002dd2721b400] decode_slice_header error
[error][detail:recovery] [h264 @ 000002dd2721b400] no frame!
[error][detail:recovery] [h264 @ 000002dd2721bbc0] A non-intra slice in an IDR NAL unit.
[error][detail:recovery] [h264 @ 000002dd2721bbc0] decode_slice_header error
[error][detail:recovery] [h264 @ 000002dd2721bbc0] no frame!
[error][detail:recovery] [vist#0:0/h264 @ 000002dd27212800] [dec:h264 @ 000002dd27775a80] Decoding error: Invalid data found when processing input
[error][detail:recovery] [vist#0:0/h264 @ 000002dd27212800] [dec:h264 @ 000002dd27775a80] Decode error rate 1 exceeds maximum 0.666667
[error][detail:recovery] [vist#0:0/h264 @ 000002dd27212800] [dec:h264 @ 000002dd27775a80] Task finished with error code: -1145393733 (Error number -1145393733 occurred)
[error][detail:recovery] [vist#0:0/h264 @ 000002dd27212800] [dec:h264 @ 000002dd27775a80] Terminating thread with return code -1145393733 (Error number -1145393733 occurred)
[error][detail:recovery] Cannot determine format of input 0:0 after EOF
[error][detail:recovery] [vf#0:0 @ 000002dd277744c0] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:recovery] [vf#0:0 @ 000002dd277744c0] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:recovery] [vost#0:0/png @ 000002dd27580580] Could not open encoder before EOF
[error][detail:recovery] [vost#0:0/png @ 000002dd27580580] Task finished with error code: -22 (Invalid argument)
[error][detail:recovery] [vost#0:0/png @ 000002dd27580580] Terminating thread with return code -22 (Invalid argument)
[error][detail:recovery] [out#0/image2 @ 000002dd27b60d40] Nothing was written into output file, because at least one of its streams received no packets. | aggressive_h264: [h264 @ 0000027c73d8b580] non-existing PPS 56 referenced
[error][detail:recovery] [h264 @ 0000027c73d8b580] A non-intra slice in an IDR NAL unit.
[error][detail:recovery] [h264 @ 0000027c73d8b580] decode_slice_header error
[error][detail:recovery] [h264 @ 0000027c73d8b580] no frame!
[error][detail:recovery] [h264 @ 0000027c73d8c580] A non-intra slice in an IDR NAL unit.
[error][detail:recovery] [h264 @ 0000027c73d8c580] decode_slice_header error
[error][detail:recovery] [h264 @ 0000027c73d8c580] no frame!
[error][detail:recovery] [vist#0:0/h264 @ 0000027c73d82900] [dec:h264 @ 0000027c744d3980] Decoding error: Invalid data found when processing input
[error][detail:recovery] Cannot determine format of input 0:0 after EOF
[error][detail:recovery] [vf#0:0 @ 0000027c744d2740] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:recovery] [vf#0:0 @ 0000027c744d2740] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:recovery] [vost#0:0/png @ 0000027c742f0640] Could not open encoder before EOF
[error][detail:recovery] [vost#0:0/png @ 0000027c742f0640] Task finished with error code: -22 (Invalid argument)
[error][detail:recovery] [vost#0:0/png @ 0000027c742f0640] Terminating thread with return code -22 (Invalid argument)
[error][detail:recovery] [out#0/image2 @ 0000027c744f0e40] Nothing was written into output file, because at least one of its streams received no packets. | aggressive_auto: [in#0 @ 0000013d002cf5c0] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input
[error][detail:recovery] end
[error][detail:carving] begin
[error][detail:carving] Container carving found no embedded stream signature.
[error][detail:carving] end
[error][detail:repair] begin
[error][detail:repair] Repair failed: repair_auto: [in#0 @ 0000026ab0342640] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input | repair_forced_avi: [in#0 @ 0000026905422740] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input | repair_forced_asf: [in#0 @ 0000018a53742740] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input | repair_forced_mpegts: [in#0/mpegts @ 0000021963f72740] could not find codec parameters
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: End of file | repair_forced_mov: [mov,mp4,m4a,3gp,3g2,mj2 @ 000002b23a012a00] moov atom not found
[error][detail:repair] [in#0 @ 000002b23a012740] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input | repair_forced_matroska: [matroska,webm @ 000001a6879c2a00] EBML header parsing failed
[error][detail:repair] [in#0 @ 000001a6879c2640] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input | repair_forced_h264: [h264 @ 0000024f0c1cd7c0] non-existing PPS 56 referenced
[error][detail:repair] [h264 @ 0000024f0c1cd7c0] A non-intra slice in an IDR NAL unit.
[error][detail:repair] [h264 @ 0000024f0c1cd7c0] decode_slice_header error
[error][detail:repair] [h264 @ 0000024f0c1cd7c0] no frame!
[error][detail:repair] [h264 @ 0000024f0c1d2140] A non-intra slice in an IDR NAL unit.
[error][detail:repair] [h264 @ 0000024f0c1d2140] decode_slice_header error
[error][detail:repair] [h264 @ 0000024f0c1d2140] no frame!
[error][detail:repair] [vist#0:0/h264 @ 0000024f0c1bff40] [dec:h264 @ 0000024f0c1d0900] Decoding error: Invalid data found when processing input
[error][detail:repair] [vist#0:0/h264 @ 0000024f0c1bff40] [dec:h264 @ 0000024f0c1d0900] Decode error rate 1 exceeds maximum 0.666667
[error][detail:repair] [vist#0:0/h264 @ 0000024f0c1bff40] [dec:h264 @ 0000024f0c1d0900] Task finished with error code: -1145393733 (Error number -1145393733 occurred)
[error][detail:repair] [vist#0:0/h264 @ 0000024f0c1bff40] [dec:h264 @ 0000024f0c1d0900] Terminating thread with return code -1145393733 (Error number -1145393733 occurred)
[error][detail:repair] Cannot determine format of input 0:0 after EOF
[error][detail:repair] [vf#0:0 @ 0000024f0c1cfa00] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:repair] [vf#0:0 @ 0000024f0c1cfa00] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:repair] [vost#0:0/libx264 @ 0000024f0c1ce640] Could not open encoder before EOF
[error][detail:repair] [vost#0:0/libx264 @ 0000024f0c1ce640] Task finished with error code: -22 (Invalid argument)
[error][detail:repair] [vost#0:0/libx264 @ 0000024f0c1ce640] Terminating thread with return code -22 (Invalid argument)
[error][detail:repair] [out#0/mp4 @ 0000024f0a659080] Nothing was written into output file, because at least one of its streams received no packets. | repair_aggressive_h264: [h264 @ 000001dcf122c9c0] non-existing PPS 56 referenced
[error][detail:repair] [h264 @ 000001dcf122c9c0] A non-intra slice in an IDR NAL unit.
[error][detail:repair] [h264 @ 000001dcf122c9c0] decode_slice_header error
[error][detail:repair] [h264 @ 000001dcf122c9c0] no frame!
[error][detail:repair] [h264 @ 000001dcf1231040] A non-intra slice in an IDR NAL unit.
[error][detail:repair] [h264 @ 000001dcf1231040] decode_slice_header error
[error][detail:repair] [h264 @ 000001dcf1231040] no frame!
[error][detail:repair] [vist#0:0/h264 @ 000001dcf1220040] [dec:h264 @ 000001dcf122f6c0] Decoding error: Invalid data found when processing input
[error][detail:repair] Cannot determine format of input 0:0 after EOF
[error][detail:repair] [vf#0:0 @ 000001dcf122e580] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:repair] [vf#0:0 @ 000001dcf122e580] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:repair] [vost#0:0/libx264 @ 000001dcf122d040] Could not open encoder before EOF
[error][detail:repair] [vost#0:0/libx264 @ 000001dcf122d040] Task finished with error code: -22 (Invalid argument)
[error][detail:repair] [vost#0:0/libx264 @ 000001dcf122d040] Terminating thread with return code -22 (Invalid argument)
[error][detail:repair] [out#0/mp4 @ 000001dcef74ec40] Nothing was written into output file, because at least one of its streams received no packets. | repair_aggressive_auto: [in#0 @ 000001c59b3e2840] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input
[error][detail:repair] end
[error][detail:legacy] begin
[error][detail:legacy] Legacy codec bridge failed: avisource: [in#0 @ 0000022ca88a2840] Error opening input: Unknown error occurred
[error][detail:legacy] Error opening input file C:\Users\SDNUSE~1\AppData\Local\Temp\tmphkpvx_c6\bridge_avisource.avs.
[error][detail:legacy] Error opening input files: Unknown error occurred | directshow: [in#0 @ 0000017d0d3b28c0] Error opening input: Unknown error occurred
[error][detail:legacy] Error opening input file C:\Users\SDNUSE~1\AppData\Local\Temp\tmphkpvx_c6\bridge_directshow.avs.
[error][detail:legacy] Error opening input files: Unknown error occurred
[error][detail:legacy] end
[error][detail:salvage] begin
[error][detail:salvage] H264 salvage decoder failed: idr@1962480: [h264 @ 000001c68ea1d1c0] non-existing PPS 56 referenced
[error][detail:salvage] [h264 @ 000001c68ea1d1c0] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 000001c68ea1d1c0] decode_slice_header error
[error][detail:salvage] [h264 @ 000001c68ea1d1c0] no frame!
[error][detail:salvage] [h264 @ 000001c68ea24e40] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 000001c68ea24e40] decode_slice_header error
[error][detail:salvage] [h264 @ 000001c68ea24e40] no frame!
[error][detail:salvage] [vist#0:0/h264 @ 000001c68ea0f840] [dec:h264 @ 000001c68ea229c0] Decoding error: Invalid data found when processing input
[error][detail:salvage] Cannot determine format of input 0:0 after EOF
[error][detail:salvage] [vf#0:0 @ 000001c68ea21680] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vf#0:0 @ 000001c68ea21680] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vost#0:0/png @ 000001c68f490440] Could not open encoder before EOF
[error][detail:salvage] [vost#0:0/png @ 000001c68f490440] Task finished with error code: -22 (Invalid argument)
[error][detail:salvage] [vost#0:0/png @ 000001c68f490440] Terminating thread with return code -22 (Invalid argument)
[error][detail:salvage] [out#0/image2 @ 000001c68f33e780] Nothing was written into output file, because at least one of its streams received no packets. | avcc@1962480: too few AVCC units | avcc@1962476: too few AVCC units | avcc@1962472: too few AVCC units | avcc@1962468: too few AVCC units | avcc@1962464: too few AVCC units | avcc@1962456: too few AVCC units | avcc@1962448: too few AVCC units
[error][detail:salvage] end
[error] Detailed decode report saved: D:\Non_Documents\videoFrameSampler\ver15\output\SDV_NG_01\decode_failure_report.txt
[error] Structured decode report saved: D:\Non_Documents\videoFrameSampler\ver15\output\SDV_NG_01\decode_failure_report.json
[error] ----- decode failure diagnostics end -----
[ERROR] SDV_NG_01.avi: All decode pipelines failed for SDV_NG_01.avi.
Likely causes:
- AVI container header/index looks damaged or mislabeled.
- H264 bitstream likely misses required SPS/PPS metadata.
- MP4/MOV metadata atom is missing (container not valid as MP4).
- File does not contain a valid Matroska/WebM header.
- Stream parameters are not discoverable from current container headers.
Stage summary:
- fallback: Failed to decode video with fallback backend: Could not load meta information
- recovery: Recovery decoder failed: auto: [in#0 @ 000002176e112cc0] Error opening input: Invalid data found when processing input
- carving: Container carving found no embedded stream signature.
- repair: Repair failed: repair_auto: [in#0 @ 0000026ab0342640] Error opening input: Invalid data found when processing input
- legacy: Legacy codec bridge failed: avisource: [in#0 @ 0000022ca88a2840] Error opening input: Unknown error occurred
- salvage: H264 salvage decoder failed: idr@1962480: [h264 @ 000001c68ea1d1c0] non-existing PPS 56 referenced
Detailed report: D:\Non_Documents\videoFrameSampler\ver15\output\SDV_NG_01\decode_failure_report.txt
Structured report: D:\Non_Documents\videoFrameSampler\ver15\output\SDV_NG_01\decode_failure_report.json