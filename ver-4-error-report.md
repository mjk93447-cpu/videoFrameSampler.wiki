ver 3에서 발생한 에러가 동일하게 발생.
테스트 스크립트와 테스트 비디오 파일 포멧에 대한 개선이 필요.
테스트 프로세스 대폭개선 업데이트 실시.
충분한 테스트 및 검증을 거친후 깃허브 커밋푸쉬 및 exe 재배포

[에러내용]
Selected 1 file(s).
Extraction started.
[1] Processing SDV_NG_01.avi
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
[avi @ 000001aec39f2a80] Format avi detected only with low score of 1, misdetection possible!
[in#0 @ 000001aec39f2680] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.

Error opening input files: Invalid data found when processing input

Recovery decoder failed: [in#0 @ 000001e8e2daf5c0] Error opening input: Invalid data found when processing input
Error opening input file D:\Non_Documents\SDV_NG_01.avi.
Error opening input files: Invalid data found when processing input