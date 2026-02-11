ver 6 error report

현재 발생하고 있는 문제는 window media player legacy 프로그램에서 영상이 잘 실행되는 것을 확인한 SDV_NG_01.avi 비디오파일 지정후 extract를 진행했을때 발생하는 에러와 관련된 것이다. SDV_NG_01.avi.파일은 다른 미디어플레이어 프로그램 예를들면 Movies & TV나 media player 프로그램에서 This file isn't playable. That might be because the file type is unsupported, the file extension is incorrect, or the file is corrupt. 0xc00d36c4 에러가 발생하면서 영상이 제생되지 않는 현상이 발견되었다. 

본 프로그램의 GUI에서 발생하는 에러로그는 아래와 같다.

Selected 1 file(s).
Extraction started.
[1] Processing SDV_NG_01.avi
[cv2] Trying backend: default
[cv2] Trying backend: cap_dshow
[cv2] Trying backend: cap_msmf
[cv2] Trying backend: cap_ffmpeg
[fallback] OpenCV decode failed for SDV_NG_01.avi. Trying ffmpeg backend.
[recovery] Trying tolerant ffmpeg recovery for SDV_NG_01.avi.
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
[avi @ 000002014c8a0140] Format avi detected only with low score of 1, misdetection possible!
[in#0 @ 000002014c89fd80] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.

Error opening input files: Invalid data found when processing input

Recovery decoder failed: [in#0 @ 000001dc82b1f5c0] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input

문제를 해결하여 깃허브 커밋/푸시 액션 exe재배포까지 완료해라