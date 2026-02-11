ver 7 error report

Selected 1 file(s).
Extraction started.
[1] Processing SDV_NG_01.avi
[cv2] Trying backend: default
[cv2] Trying backend: cap_dshow
[cv2] Trying backend: cap_msmf
[cv2] Trying backend: cap_ffmpeg
[fallback] OpenCV decode failed for SDV_NG_01.avi. Trying ffmpeg backend.
[recovery] Trying tolerant ffmpeg recovery for SDV_NG_01.avi.
[recovery] Trying forced input format: avi
[recovery] Trying forced input format: asf
[recovery] Trying forced input format: mpegts
[recovery] Trying forced input format: mov
[recovery] Trying forced input format: matroska
[recovery] Trying forced input format: h264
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
[avi @ 000001dd15d92d40] Format avi detected only with low score of 1, misdetection possible!
[in#0 @ 000001dd15d92980] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.

Error opening input files: Invalid data found when processing input

Recovery decoder failed: auto: [in#0 @ 00000266417ef5c0] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | avi: [in#0 @ 000002021274f6c0] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | asf: [in#0 @ 000001e59aacf640] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | mpegts: [in#0/mpegts @ 00000149f5a7f6c0] could not find codec parameters
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: End of file | mov: [mov,mp4,m4a,3gp,3g2,mj2 @ 000001e3cff4fac0] moov atom not found
[in#0 @ 000001e3cff4f6c0] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | matroska: [matroska,webm @ 000002766713fa40] EBML header parsing failed
[in#0 @ 000002766713f640] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input | h264: [h264 @ 00000171ea11b4c0] non-existing PPS 56 referenced
[h264 @ 00000171ea11b4c0] A non-intra slice in an IDR NAL unit.
[h264 @ 00000171ea11b4c0] decode_slice_header error
[h264 @ 00000171ea11b4c0] no frame!
[h264 @ 00000171ea11bd40] A non-intra slice in an IDR NAL unit.
[h264 @ 00000171ea11bd40] decode_slice_header error
[h264 @ 00000171ea11bd40] no frame!
[vist#0:0/h264 @ 00000171ea112ac0] [dec:h264 @ 00000171ea795c00] Decoding error: Invalid data found when processing input
[vist#0:0/h264 @ 00000171ea112ac0] [dec:h264 @ 00000171ea795c00] Decode error rate 1 exceeds maximum 0.666667
[vist#0:0/h264 @ 00000171ea112ac0] [dec:h264 @ 00000171ea795c00] Task finished with error code: -1145393733 (Error number -1145393733 occurred)
[vist#0:0/h264 @ 00000171ea112ac0] [dec:h264 @ 00000171ea795c00] Terminating thread with return code -1145393733 (Error number -1145393733 occurred)
Cannot determine format of input 0:0 after EOF
[vf#0:0 @ 00000171ea794640] Task finished with error code: -1094995529 (Invalid data found when processing input)
[vf#0:0 @ 00000171ea794640] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[vost#0:0/png @ 00000171ea5a0640] Could not open encoder before EOF
[vost#0:0/png @ 00000171ea5a0640] Task finished with error code: -22 (Invalid argument)
[vost#0:0/png @ 00000171ea5a0640] Terminating thread with return code -22 (Invalid argument)
[out#0/image2 @ 00000171eab80e40] Nothing was written into output file, because at least one of its streams received no packets.