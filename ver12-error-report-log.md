ver12 error report log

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
[ERROR] SDV_NG_01.avi: Failed to decode video with fallback backend: Could not load meta information
=== stderr ===

ffmpeg version 7.1-essentials_build-www.gyan.dev Copyright (c) 2000-2024 the FFmpeg developers
  built with gcc 14.2.0 (Rev1, Built by MSYS2 project)
  configuration: --enable-gpl --enable-version3 --enable-static --disable-w32threads --disable-autodetect --enable-fontconfig --enable-iconv --enable-gnutls --enable-libxml2 --enable-gmp --enable-bzlib --enable-lzma --enable-zlib --enable-libsrt --enable-libssh --enable-libzmq --enable-avisynth --enable-sdl2 --enable-libwebp --enable-libx264 --enable-libx265 --enable-libxvid --enable-libaom --enable-libopenjpeg --enable-libvpx --enable-mediafoundation --enable-libass --enable-libfreetype --enable-libfribidi --enable-libharfbuzz --enable-libvidstab --enable-libvmaf --enable-libzimg --enable-amf --enable-cuda-llvm --enable-cuvid --enable-dxva2 --enable-d3d11va --enable-d3d12va --enable-ffnvcodec --enable-libvpl --enable-nvdec --enable-nvenc --enable-vaapi --enable-libgme --enable-libopenmpt --enable-libopencore-amrwb --enable-libmp3lame --enable-libtheora --enable-libvo-amrwbenc --enable-libgsm --enable-libopencore-amrnb --enable-libopus --enable-libspeex --enable-libvorbis --enable-librubberband
  libavutil      59. 39.100 / 59. 39.100
  libavcodec     61. 19.100 / 61. 19.100
  libavformat    61.  7.100 / 61.  7.100
  libavdevice    61.  3.100 / 61.  3.100
  libavfilter    10.  4.100 / 10.  4.100
  libswscale      8.  3.100 /  8.  3.100
  libswresample   5.  3.100 /  5.  3.100
  libpostproc    58.  3.100 / 58.  3.100
[avi @ 000002c8c2942d00] Format avi detected only with low score of 1, misdetection possible!
[in#0 @ 000002c8c2942940] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.

Error opening input files: Invalid data found when processing input

Recovery decoder failed: auto: [in#0 @ 0000019c3ff22cc0] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | forced_avi: [in#0 @ 0000017d2d8c2e40] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | forced_asf: [in#0 @ 000001d74e030140] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | forced_mpegts: [in#0/mpegts @ 000001e4dbe22dc0] could not find codec parameters
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: End of file | forced_mov: [mov,mp4,m4a,3gp,3g2,mj2 @ 000001875dfef800] moov atom not found
[in#0 @ 000001875dff2dc0] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | forced_matroska: [matroska,webm @ 000001eb0017f800] EBML header parsing failed
[in#0 @ 000001eb00182dc0] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | forced_h264: [h264 @ 0000027bd997b400] non-existing PPS 56 referenced
[h264 @ 0000027bd997b400] A non-intra slice in an IDR NAL unit.
[h264 @ 0000027bd997b400] decode_slice_header error
[h264 @ 0000027bd997b400] no frame!
[h264 @ 0000027bd997bbc0] A non-intra slice in an IDR NAL unit.
[h264 @ 0000027bd997bbc0] decode_slice_header error
[h264 @ 0000027bd997bbc0] no frame!
[vist#0:0/h264 @ 0000027bd9972800] [dec:h264 @ 0000027bda1e5a80] Decoding error: Invalid data found when processing input
[vist#0:0/h264 @ 0000027bd9972800] [dec:h264 @ 0000027bda1e5a80] Decode error rate 1 exceeds maximum 0.666667
[vist#0:0/h264 @ 0000027bd9972800] [dec:h264 @ 0000027bda1e5a80] Task finished with error code: -1145393733 (Error number -1145393733 occurred)
[vist#0:0/h264 @ 0000027bd9972800] [dec:h264 @ 0000027bda1e5a80] Terminating thread with return code -1145393733 (Error number -1145393733 occurred)
Cannot determine format of input 0:0 after EOF
[vf#0:0 @ 0000027bda1e44c0] Task finished with error code: -1094995529 (Invalid data found when processing input)
[vf#0:0 @ 0000027bda1e44c0] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[vost#0:0/png @ 0000027bd9ff0580] Could not open encoder before EOF
[vost#0:0/png @ 0000027bd9ff0580] Task finished with error code: -22 (Invalid argument)
[vost#0:0/png @ 0000027bd9ff0580] Terminating thread with return code -22 (Invalid argument)
[out#0/image2 @ 0000027bda1f0d40] Nothing was written into output file, because at least one of its streams received no packets. | aggressive_h264: [h264 @ 000002d5f6ffb580] non-existing PPS 56 referenced
[h264 @ 000002d5f6ffb580] A non-intra slice in an IDR NAL unit.
[h264 @ 000002d5f6ffb580] decode_slice_header error
[h264 @ 000002d5f6ffb580] no frame!
[h264 @ 000002d5f6ffc580] A non-intra slice in an IDR NAL unit.
[h264 @ 000002d5f6ffc580] decode_slice_header error
[h264 @ 000002d5f6ffc580] no frame!
[vist#0:0/h264 @ 000002d5f6ff2900] [dec:h264 @ 000002d5f76b3980] Decoding error: Invalid data found when processing input
Cannot determine format of input 0:0 after EOF
[vf#0:0 @ 000002d5f76b2740] Task finished with error code: -1094995529 (Invalid data found when processing input)
[vf#0:0 @ 000002d5f76b2740] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[vost#0:0/png @ 000002d5f74d0640] Could not open encoder before EOF
[vost#0:0/png @ 000002d5f74d0640] Task finished with error code: -22 (Invalid argument)
[vost#0:0/png @ 000002d5f74d0640] Terminating thread with return code -22 (Invalid argument)
[out#0/image2 @ 000002d5f7a70e40] Nothing was written into output file, because at least one of its streams received no packets. | aggressive_auto: [in#0 @ 000002433d2ff9c0] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input

Container carving found no embedded stream signature.

Repair failed: repair_auto: [in#0 @ 0000020b01de2640] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | repair_forced_avi: [in#0 @ 000002bfe39d2740] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | repair_forced_asf: [in#0 @ 00000235c2190a80] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | repair_forced_mpegts: [in#0/mpegts @ 0000021530702740] could not find codec parameters
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: End of file | repair_forced_mov: [mov,mp4,m4a,3gp,3g2,mj2 @ 00000151801d2a00] moov atom not found
[in#0 @ 00000151801d2740] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | repair_forced_matroska: [matroska,webm @ 000001ef1e982ac0] EBML header parsing failed
[in#0 @ 000001ef1e982740] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | repair_forced_h264: [h264 @ 00000239a05bd7c0] non-existing PPS 56 referenced
[h264 @ 00000239a05bd7c0] A non-intra slice in an IDR NAL unit.
[h264 @ 00000239a05bd7c0] decode_slice_header error
[h264 @ 00000239a05bd7c0] no frame!
[h264 @ 00000239a05c1900] A non-intra slice in an IDR NAL unit.
[h264 @ 00000239a05c1900] decode_slice_header error
[h264 @ 00000239a05c1900] no frame!
[vist#0:0/h264 @ 00000239a05aff40] [dec:h264 @ 00000239a05bf2c0] Decoding error: Invalid data found when processing input
[vist#0:0/h264 @ 00000239a05aff40] [dec:h264 @ 00000239a05bf2c0] Decode error rate 1 exceeds maximum 0.666667
[vist#0:0/h264 @ 00000239a05aff40] [dec:h264 @ 00000239a05bf2c0] Task finished with error code: -1145393733 (Error number -1145393733 occurred)
[vist#0:0/h264 @ 00000239a05aff40] [dec:h264 @ 00000239a05bf2c0] Terminating thread with return code -1145393733 (Error number -1145393733 occurred)
Cannot determine format of input 0:0 after EOF
[vf#0:0 @ 00000239a05bf1c0] Task finished with error code: -1094995529 (Invalid data found when processing input)
[vf#0:0 @ 00000239a05bf1c0] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[vost#0:0/libx264 @ 00000239a05bde00] Could not open encoder before EOF
[vost#0:0/libx264 @ 00000239a05bde00] Task finished with error code: -22 (Invalid argument)
[vost#0:0/libx264 @ 00000239a05bde00] Terminating thread with return code -22 (Invalid argument)
[out#0/mp4 @ 000002399e978c40] Nothing was written into output file, because at least one of its streams received no packets. | repair_aggressive_h264: [h264 @ 0000015430ccc980] non-existing PPS 56 referenced
[h264 @ 0000015430ccc980] A non-intra slice in an IDR NAL unit.
[h264 @ 0000015430ccc980] decode_slice_header error
[h264 @ 0000015430ccc980] no frame!
[h264 @ 0000015430cd0fc0] A non-intra slice in an IDR NAL unit.
[h264 @ 0000015430cd0fc0] decode_slice_header error
[h264 @ 0000015430cd0fc0] no frame!
[vist#0:0/h264 @ 0000015430cc0040] [dec:h264 @ 0000015430ccf680] Decoding error: Invalid data found when processing input
Cannot determine format of input 0:0 after EOF
[vf#0:0 @ 0000015430cce540] Task finished with error code: -1094995529 (Invalid data found when processing input)
[vf#0:0 @ 0000015430cce540] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[vost#0:0/libx264 @ 0000015430cccfc0] Could not open encoder before EOF
[vost#0:0/libx264 @ 0000015430cccfc0] Task finished with error code: -22 (Invalid argument)
[vost#0:0/libx264 @ 0000015430cccfc0] Terminating thread with return code -22 (Invalid argument)
[out#0/mp4 @ 000001542efb8c80] Nothing was written into output file, because at least one of its streams received no packets. | repair_aggressive_auto: [in#0 @ 0000017535042840] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input

Legacy codec bridge failed: avisource: [in#0 @ 00000212b9002840] Error opening input: Unknown error occurred
Error opening input file C:\Users\SDNUSE~1\AppData\Local\Temp\tmpvgx02qx7\bridge_avisource.avs.
Error opening input files: Unknown error occurred | directshow: [in#0 @ 0000021d4258fb80] Error opening input: Unknown error occurred
Error opening input file C:\Users\SDNUSE~1\AppData\Local\Temp\tmpvgx02qx7\bridge_directshow.avs.
Error opening input files: Unknown error occurred

H264 salvage decoder failed: [h264 @ 000002143d7cd2c0] non-existing PPS 56 referenced
[h264 @ 000002143d7cd2c0] A non-intra slice in an IDR NAL unit.
[h264 @ 000002143d7cd2c0] decode_slice_header error
[h264 @ 000002143d7cd2c0] no frame!
[h264 @ 000002143d7d3ec0] A non-intra slice in an IDR NAL unit.
[h264 @ 000002143d7d3ec0] decode_slice_header error
[h264 @ 000002143d7d3ec0] no frame!
[vist#0:0/h264 @ 000002143d7bf800] [dec:h264 @ 000002143d7d1a00] Decoding error: Invalid data found when processing input
Cannot determine format of input 0:0 after EOF
[vf#0:0 @ 000002143d7d0700] Task finished with error code: -1094995529 (Invalid data found when processing input)
[vf#0:0 @ 000002143d7d0700] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[vost#0:0/png @ 000002143dd9ed40] Could not open encoder before EOF
[vost#0:0/png @ 000002143dd9ed40] Task finished with error code: -22 (Invalid argument)
[vost#0:0/png @ 000002143dd9ed40] Terminating thread with return code -22 (Invalid argument)
[out#0/image2 @ 000002143dd9e700] Nothing was written into output file, because at least one of its streams received no packets.