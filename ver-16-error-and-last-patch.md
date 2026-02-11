ver 16 error and last patch
이 단계에서도 실패. 에러로그가 발생하며 생성된 mp4 파일도 재생되지 않는다. 대상이 되는 SDV_NG_01.avi 파일은 windows media player legacy에서 분명히 확실하게 재생된다. 이번 마지막 시도에서 반드시 문제를 해결해야 한다. 가능한 모든 해결책을 10개 이상 한번에 적용해도 되며, 모든 자원을 다 활용하고, 규칙에 얽매이지 않고 검색과 질문, 모든 기능을 다 사용해라. 지금까지 너와 나의 대화로그 및 패치과정도 모두 살펴보고 설명할 필요도 없으니 무조건 문제를 해결해서 깃허브 커밋 푸시하고 exe 파일을 생성해라.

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
[salvage] Trying AVCC length-prefixed conversion at offset 1962480 (len=4).
[salvage] Trying AVCC length-prefixed conversion at offset 1962480 (len=2).
[salvage] Trying AVCC length-prefixed conversion at offset 1962480 (len=1).
[salvage] Trying AVCC length-prefixed conversion at offset 1962480 (len=3).
[salvage] Trying AVCC length-prefixed conversion at offset 1962476 (len=4).
[salvage] Trying AVCC length-prefixed conversion at offset 1962476 (len=2).
[salvage] Trying AVCC length-prefixed conversion at offset 1962476 (len=1).
[salvage] Trying AVCC length-prefixed conversion at offset 1962476 (len=3).
[salvage] Trying AVCC length-prefixed conversion at offset 1962472 (len=4).
[salvage] Trying AVCC length-prefixed conversion at offset 1962472 (len=2).
[salvage] Trying AVCC length-prefixed conversion at offset 1962472 (len=1).
[salvage] Trying AVCC length-prefixed conversion at offset 1962472 (len=3).
[salvage] Trying AVCC length-prefixed conversion at offset 1962468 (len=4).
[salvage] Trying AVCC length-prefixed conversion at offset 1962468 (len=2).
[salvage] Trying AVCC length-prefixed conversion at offset 1962468 (len=1).
[salvage] Trying AVCC length-prefixed conversion at offset 1962468 (len=3).
[salvage] Trying AVCC length-prefixed conversion at offset 1962464 (len=4).
[salvage] Trying AVCC length-prefixed conversion at offset 1962464 (len=2).
[salvage] Trying AVCC length-prefixed conversion at offset 1962464 (len=1).
[salvage] Trying AVCC length-prefixed conversion at offset 1962464 (len=3).
[salvage] Trying AVCC length-prefixed conversion at offset 1962456 (len=4).
[salvage] Trying AVCC length-prefixed conversion at offset 1962456 (len=2).
[salvage] Trying AVCC length-prefixed conversion at offset 1962456 (len=1).
[salvage] Trying AVCC length-prefixed conversion at offset 1962456 (len=3).
[salvage] Trying AVCC length-prefixed conversion at offset 1962448 (len=4).
[salvage] Trying AVCC length-prefixed conversion at offset 1962448 (len=2).
[salvage] Trying AVCC length-prefixed conversion at offset 1962448 (len=1).
[salvage] Trying AVCC length-prefixed conversion at offset 1962448 (len=3).
[error] ----- decode failure diagnostics begin -----
[error][hint] AVI container header/index looks damaged or mislabeled.
[error][hint] H264 bitstream likely misses required SPS/PPS metadata.
[error][hint] MP4/MOV metadata atom is missing (container not valid as MP4).
[error][hint] File does not contain a valid Matroska/WebM header.
[error][hint] Stream parameters are not discoverable from current container headers.
[error][hint] No secondary embedded container signature was detected in raw bytes.
[error][hint] AviSynth/DirectShow bridge is unavailable or script parsing failed.
[error][summary] fallback: Failed to decode video with fallback backend: Could not load meta information
[error][summary] recovery: Recovery decoder failed: auto: [in#0 @ 00000217230df5c0] Error opening input: Invalid data found when processing input
[error][summary] carving: Container carving found no embedded stream signature.
[error][summary] repair: Repair failed: repair_auto: [in#0 @ 00000214c0562640] Error opening input: Invalid data found when processing input
[error][summary] legacy: Legacy codec bridge failed: avisource: [in#0 @ 000001b9bc422840] Error opening input: Unknown error occurred
[error][summary] salvage: H264 salvage decoder failed: idr@1962480: [h264 @ 00000215c5e2b500] non-existing PPS 56 referenced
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
[error][detail:fallback] [avi @ 000001aeb048ff80] Format avi detected only with low score of 1, misdetection possible!
[error][detail:fallback] [in#0 @ 000001aeb048fbc0] Error opening input: Invalid data found when processing input
[error][detail:fallback] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:fallback] 
[error][detail:fallback] Error opening input files: Invalid data found when processing input
[error][detail:fallback] end
[error][detail:recovery] begin
[error][detail:recovery] Recovery decoder failed: auto: [in#0 @ 00000217230df5c0] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input | forced_avi: [in#0 @ 000002912a400140] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input | forced_asf: [in#0 @ 0000020c1f772dc0] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input | forced_mpegts: [in#0/mpegts @ 000002aa715c48c0] could not find codec parameters
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: End of file | forced_mov: [mov,mp4,m4a,3gp,3g2,mj2 @ 000001c926b9f800] moov atom not found
[error][detail:recovery] [in#0 @ 000001c926ba2e40] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input | forced_matroska: [matroska,webm @ 000001e2102df800] EBML header parsing failed
[error][detail:recovery] [in#0 @ 000001e2102e2dc0] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input | forced_h264: [h264 @ 000002b693e6b3c0] non-existing PPS 56 referenced
[error][detail:recovery] [h264 @ 000002b693e6b3c0] A non-intra slice in an IDR NAL unit.
[error][detail:recovery] [h264 @ 000002b693e6b3c0] decode_slice_header error
[error][detail:recovery] [h264 @ 000002b693e6b3c0] no frame!
[error][detail:recovery] [h264 @ 000002b6942f7c40] A non-intra slice in an IDR NAL unit.
[error][detail:recovery] [h264 @ 000002b6942f7c40] decode_slice_header error
[error][detail:recovery] [h264 @ 000002b6942f7c40] no frame!
[error][detail:recovery] [vist#0:0/h264 @ 000002b693e62880] [dec:h264 @ 000002b6942f4d80] Decoding error: Invalid data found when processing input
[error][detail:recovery] [vist#0:0/h264 @ 000002b693e62880] [dec:h264 @ 000002b6942f4d80] Decode error rate 1 exceeds maximum 0.666667
[error][detail:recovery] [vist#0:0/h264 @ 000002b693e62880] [dec:h264 @ 000002b6942f4d80] Task finished with error code: -1145393733 (Error number -1145393733 occurred)
[error][detail:recovery] [vist#0:0/h264 @ 000002b693e62880] [dec:h264 @ 000002b6942f4d80] Terminating thread with return code -1145393733 (Error number -1145393733 occurred)
[error][detail:recovery] Cannot determine format of input 0:0 after EOF
[error][detail:recovery] [vf#0:0 @ 000002b6942f3b40] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:recovery] [vf#0:0 @ 000002b6942f3b40] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:recovery] [vost#0:0/png @ 000002b694100700] Could not open encoder before EOF
[error][detail:recovery] [vost#0:0/png @ 000002b694100700] Task finished with error code: -22 (Invalid argument)
[error][detail:recovery] [vost#0:0/png @ 000002b694100700] Terminating thread with return code -22 (Invalid argument)
[error][detail:recovery] [out#0/image2 @ 000002b6946e0e40] Nothing was written into output file, because at least one of its streams received no packets. | aggressive_h264: [h264 @ 000001ed7219b540] non-existing PPS 56 referenced
[error][detail:recovery] [h264 @ 000001ed7219b540] A non-intra slice in an IDR NAL unit.
[error][detail:recovery] [h264 @ 000001ed7219b540] decode_slice_header error
[error][detail:recovery] [h264 @ 000001ed7219b540] no frame!
[error][detail:recovery] [h264 @ 000001ed7219d080] A non-intra slice in an IDR NAL unit.
[error][detail:recovery] [h264 @ 000001ed7219d080] decode_slice_header error
[error][detail:recovery] [h264 @ 000001ed7219d080] no frame!
[error][detail:recovery] [vist#0:0/h264 @ 000001ed72192940] [dec:h264 @ 000001ed727b4c00] Decoding error: Invalid data found when processing input
[error][detail:recovery] Cannot determine format of input 0:0 after EOF
[error][detail:recovery] [vf#0:0 @ 000001ed727b3640] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:recovery] [vf#0:0 @ 000001ed727b3640] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:recovery] [vost#0:0/png @ 000001ed725d0640] Could not open encoder before EOF
[error][detail:recovery] [vost#0:0/png @ 000001ed725d0640] Task finished with error code: -22 (Invalid argument)
[error][detail:recovery] [vost#0:0/png @ 000001ed725d0640] Terminating thread with return code -22 (Invalid argument)
[error][detail:recovery] [out#0/image2 @ 000001ed727d0e40] Nothing was written into output file, because at least one of its streams received no packets. | aggressive_auto: [in#0 @ 00000202d3e101c0] Error opening input: Invalid data found when processing input
[error][detail:recovery] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:recovery] Error opening input files: Invalid data found when processing input
[error][detail:recovery] end
[error][detail:carving] begin
[error][detail:carving] Container carving found no embedded stream signature.
[error][detail:carving] end
[error][detail:repair] begin
[error][detail:repair] Repair failed: repair_auto: [in#0 @ 00000214c0562640] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input | repair_forced_avi: [in#0 @ 00000268cd6b0540] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input | repair_forced_asf: [in#0 @ 0000023abe032740] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input | repair_forced_mpegts: [in#0/mpegts @ 000001ffb0822740] could not find codec parameters
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: End of file | repair_forced_mov: [mov,mp4,m4a,3gp,3g2,mj2 @ 0000024a58230ac0] moov atom not found
[error][detail:repair] [in#0 @ 0000024a58230800] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input | repair_forced_matroska: [matroska,webm @ 0000017cf854fc80] EBML header parsing failed
[error][detail:repair] [in#0 @ 0000017cf854f9c0] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input | repair_forced_h264: [h264 @ 0000020938b3d7c0] non-existing PPS 56 referenced
[error][detail:repair] [h264 @ 0000020938b3d7c0] A non-intra slice in an IDR NAL unit.
[error][detail:repair] [h264 @ 0000020938b3d7c0] decode_slice_header error
[error][detail:repair] [h264 @ 0000020938b3d7c0] no frame!
[error][detail:repair] [h264 @ 0000020938b42140] A non-intra slice in an IDR NAL unit.
[error][detail:repair] [h264 @ 0000020938b42140] decode_slice_header error
[error][detail:repair] [h264 @ 0000020938b42140] no frame!
[error][detail:repair] [vist#0:0/h264 @ 0000020938b2ff40] [dec:h264 @ 0000020938b40900] Decoding error: Invalid data found when processing input
[error][detail:repair] [vist#0:0/h264 @ 0000020938b2ff40] [dec:h264 @ 0000020938b40900] Decode error rate 1 exceeds maximum 0.666667
[error][detail:repair] [vist#0:0/h264 @ 0000020938b2ff40] [dec:h264 @ 0000020938b40900] Task finished with error code: -1145393733 (Error number -1145393733 occurred)
[error][detail:repair] [vist#0:0/h264 @ 0000020938b2ff40] [dec:h264 @ 0000020938b40900] Terminating thread with return code -1145393733 (Error number -1145393733 occurred)
[error][detail:repair] Cannot determine format of input 0:0 after EOF
[error][detail:repair] [vf#0:0 @ 0000020938b3fa00] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:repair] [vf#0:0 @ 0000020938b3fa00] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:repair] [vost#0:0/libx264 @ 0000020938b3e640] Could not open encoder before EOF
[error][detail:repair] [vost#0:0/libx264 @ 0000020938b3e640] Task finished with error code: -22 (Invalid argument)
[error][detail:repair] [vost#0:0/libx264 @ 0000020938b3e640] Terminating thread with return code -22 (Invalid argument)
[error][detail:repair] [out#0/mp4 @ 0000020936e09080] Nothing was written into output file, because at least one of its streams received no packets. | repair_aggressive_h264: [h264 @ 0000020290e3c9c0] non-existing PPS 56 referenced
[error][detail:repair] [h264 @ 0000020290e3c9c0] A non-intra slice in an IDR NAL unit.
[error][detail:repair] [h264 @ 0000020290e3c9c0] decode_slice_header error
[error][detail:repair] [h264 @ 0000020290e3c9c0] no frame!
[error][detail:repair] [h264 @ 0000020290e41040] A non-intra slice in an IDR NAL unit.
[error][detail:repair] [h264 @ 0000020290e41040] decode_slice_header error
[error][detail:repair] [h264 @ 0000020290e41040] no frame!
[error][detail:repair] [vist#0:0/h264 @ 0000020290e30040] [dec:h264 @ 0000020290e3f6c0] Decoding error: Invalid data found when processing input
[error][detail:repair] Cannot determine format of input 0:0 after EOF
[error][detail:repair] [vf#0:0 @ 0000020290e3e580] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:repair] [vf#0:0 @ 0000020290e3e580] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:repair] [vost#0:0/libx264 @ 0000020290e3d040] Could not open encoder before EOF
[error][detail:repair] [vost#0:0/libx264 @ 0000020290e3d040] Task finished with error code: -22 (Invalid argument)
[error][detail:repair] [vost#0:0/libx264 @ 0000020290e3d040] Terminating thread with return code -22 (Invalid argument)
[error][detail:repair] [out#0/mp4 @ 000002028f0d9100] Nothing was written into output file, because at least one of its streams received no packets. | repair_aggressive_auto: [in#0 @ 0000025580252840] Error opening input: Invalid data found when processing input
[error][detail:repair] Error opening input file D:\Non_Documents\SDV_NG_01.avi.
[error][detail:repair] Error opening input files: Invalid data found when processing input
[error][detail:repair] end
[error][detail:legacy] begin
[error][detail:legacy] Legacy codec bridge failed: avisource: [in#0 @ 000001b9bc422840] Error opening input: Unknown error occurred
[error][detail:legacy] Error opening input file C:\Users\SDNUSE~1\AppData\Local\Temp\tmprxzwt3_d\bridge_avisource.avs.
[error][detail:legacy] Error opening input files: Unknown error occurred | directshow: [in#0 @ 000002c28e8928c0] Error opening input: Unknown error occurred
[error][detail:legacy] Error opening input file C:\Users\SDNUSE~1\AppData\Local\Temp\tmprxzwt3_d\bridge_directshow.avs.
[error][detail:legacy] Error opening input files: Unknown error occurred
[error][detail:legacy] end
[error][detail:salvage] begin
[error][detail:salvage] H264 salvage decoder failed: idr@1962480: [h264 @ 00000215c5e2b500] non-existing PPS 56 referenced
[error][detail:salvage] [h264 @ 00000215c5e2b500] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 00000215c5e2b500] decode_slice_header error
[error][detail:salvage] [h264 @ 00000215c5e2b500] no frame!
[error][detail:salvage] [h264 @ 00000215c5e60000] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 00000215c5e60000] decode_slice_header error
[error][detail:salvage] [h264 @ 00000215c5e60000] no frame!
[error][detail:salvage] [vist#0:0/h264 @ 00000215c5e22c40] [dec:h264 @ 00000215c4111740] Decoding error: Invalid data found when processing input
[error][detail:salvage] Cannot determine format of input 0:0 after EOF
[error][detail:salvage] [vf#0:0 @ 00000215c6cd0380] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vf#0:0 @ 00000215c6cd0380] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vost#0:0/png @ 00000215c6620840] Could not open encoder before EOF
[error][detail:salvage] [vost#0:0/png @ 00000215c6620840] Task finished with error code: -22 (Invalid argument)
[error][detail:salvage] [vost#0:0/png @ 00000215c6620840] Terminating thread with return code -22 (Invalid argument)
[error][detail:salvage] [out#0/image2 @ 00000215c5ec7c80] Nothing was written into output file, because at least one of its streams received no packets.
[error][detail:salvage] avcc@1962480/len4: too few AVCC units
[error][detail:salvage] avcc@1962480/len2: too few AVCC units
[error][detail:salvage] avcc@1962480/len1: too few AVCC units
[error][detail:salvage] avcc@1962480/len3: too few AVCC units
[error][detail:salvage] avcc@1962476/len4: too few AVCC units
[error][detail:salvage] avcc@1962476/len2: no decodable slices in AVCC units
[error][detail:salvage] avcc@1962476/len1: no decodable slices in AVCC units
[error][detail:salvage] avcc@1962476/len3: too few AVCC units
[error][detail:salvage] avcc@1962472/len4: too few AVCC units
[error][detail:salvage] avcc@1962472/len2: no decodable slices in AVCC units
[error][detail:salvage] avcc@1962472/len1: [h264 @ 0000012d804fb580] non-existing PPS 56 referenced
[error][detail:salvage] [h264 @ 0000012d804fb580] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 0000012d804fb580] decode_slice_header error
[error][detail:salvage] [h264 @ 0000012d804fb580] no frame!
[error][detail:salvage] [h264 @ 0000012d804fb580] non-existing PPS 0 referenced
[error][detail:salvage] [h264 @ 0000012d804fb580] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 0000012d804fb580] decode_slice_header error
[error][detail:salvage] [h264 @ 0000012d804fb580] no frame!
[error][detail:salvage] [h264 @ 0000012d80500c40] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 0000012d80500c40] decode_slice_header error
[error][detail:salvage] [h264 @ 0000012d80500c40] no frame!
[error][detail:salvage] [h264 @ 0000012d80d80940] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 0000012d80d80940] decode_slice_header error
[error][detail:salvage] [h264 @ 0000012d80d80940] no frame!
[error][detail:salvage] [vist#0:0/h264 @ 0000012d804f2a80] [dec:h264 @ 0000012d804fe7c0] Decoding error: Invalid data found when processing input
[error][detail:salvage]     Last message repeated 1 times
[error][detail:salvage] Cannot determine format of input 0:0 after EOF
[error][detail:salvage] [vf#0:0 @ 0000012d804fd480] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vf#0:0 @ 0000012d804fd480] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vost#0:0/png @ 0000012d80570d40] Could not open encoder before EOF
[error][detail:salvage] [vost#0:0/png @ 0000012d80570d40] Task finished with error code: -22 (Invalid argument)
[error][detail:salvage] [vost#0:0/png @ 0000012d80570d40] Terminating thread with return code -22 (Invalid argument)
[error][detail:salvage] [out#0/image2 @ 0000012d8056dc80] Nothing was written into output file, because at least one of its streams received no packets.
[error][detail:salvage] avcc@1962472/len3: too few AVCC units
[error][detail:salvage] avcc@1962468/len4: too few AVCC units
[error][detail:salvage] avcc@1962468/len2: no decodable slices in AVCC units
[error][detail:salvage] avcc@1962468/len1: no decodable slices in AVCC units
[error][detail:salvage] avcc@1962468/len3: too few AVCC units
[error][detail:salvage] avcc@1962464/len4: too few AVCC units
[error][detail:salvage] avcc@1962464/len2: no decodable slices in AVCC units
[error][detail:salvage] avcc@1962464/len1: [h264 @ 000001be2fb8b580] non-existing PPS 56 referenced
[error][detail:salvage] [h264 @ 000001be2fb8b580] non-existing PPS 8 referenced
[error][detail:salvage] [h264 @ 000001be2fb8b580] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 000001be2fb8b580] decode_slice_header error
[error][detail:salvage] [h264 @ 000001be2fb8b580] no frame!
[error][detail:salvage] [h264 @ 000001be2fb8b580] non-existing PPS 8 referenced
[error][detail:salvage] [h264 @ 000001be2fb8b580] decode_slice_header error
[error][detail:salvage] [h264 @ 000001be2fb8b580] no frame!
[error][detail:salvage] [h264 @ 000001be2fb8b580] sps_id 6 out of range
[error][detail:salvage] [h264 @ 000001be2fb8b580] sps_id 0 out of range
[error][detail:salvage] [h264 @ 000001be2fb8b580] missing picture in access unit with size 1717
[error][detail:salvage] [h264 @ 000001be2fb8b580] sps_id 6 out of range
[error][detail:salvage] [h264 @ 000001be2fb8b580] sps_id 0 out of range
[error][detail:salvage] [h264 @ 000001be2fb8b580] no frame!
[error][detail:salvage] [h264 @ 000001be2fb93400] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 000001be2fb93400] decode_slice_header error
[error][detail:salvage] [h264 @ 000001be2fb93400] no frame!
[error][detail:salvage] [h264 @ 000001be30490940] non-existing PPS 8 referenced
[error][detail:salvage] [h264 @ 000001be30490940] decode_slice_header error
[error][detail:salvage] [h264 @ 000001be30490940] no frame!
[error][detail:salvage] [h264 @ 000001be2fbad400] sps_id 6 out of range
[error][detail:salvage] [h264 @ 000001be2fbad400] sps_id 0 out of range
[error][detail:salvage] [h264 @ 000001be2fbad400] no frame!
[error][detail:salvage] [vist#0:0/h264 @ 000001be2fb829c0] [dec:h264 @ 000001be2fb91440] Decoding error: Invalid data found when processing input
[error][detail:salvage]     Last message repeated 2 times
[error][detail:salvage] Cannot determine format of input 0:0 after EOF
[error][detail:salvage] [vf#0:0 @ 000001be2fb8c700] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vf#0:0 @ 000001be2fb8c700] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vost#0:0/png @ 000001be2fb8b680] Could not open encoder before EOF
[error][detail:salvage] [vost#0:0/png @ 000001be2fb8b680] Task finished with error code: -22 (Invalid argument)
[error][detail:salvage] [vost#0:0/png @ 000001be2fb8b680] Terminating thread with return code -22 (Invalid argument)
[error][detail:salvage] [out#0/image2 @ 000001be2fbb99c0] Nothing was written into output file, because at least one of its streams received no packets. | avcc@1962464/len3: too few AVCC units | avcc@1962456/len4: too few AVCC units | avcc@1962456/len2: no decodable slices in AVCC units | avcc@1962456/len1: [h264 @ 0000023698b2b580] non-existing PPS 56 referenced
[error][detail:salvage] [h264 @ 0000023698b2b580] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 0000023698b2b580] decode_slice_header error
[error][detail:salvage] [h264 @ 0000023698b2b580] slice type 14 too large at 6
[error][detail:salvage] [h264 @ 0000023698b2b580] decode_slice_header error
[error][detail:salvage] [h264 @ 0000023698b2b580] SEI type 133 size 167 truncated at 19
[error][detail:salvage] [h264 @ 0000023698b2b580] non-existing PPS 0 referenced
[error][detail:salvage]     Last message repeated 1 times
[error][detail:salvage] [h264 @ 0000023698b2b580] decode_slice_header error
[error][detail:salvage] [h264 @ 0000023698b2b580] no frame!
[error][detail:salvage] [h264 @ 0000023698b2b580] Clipping illegal num_reorder_frames 24
[error][detail:salvage] [h264 @ 0000023698b2b580] sps_id 0 out of range
[error][detail:salvage] [h264 @ 0000023698b2b580] missing picture in access unit with size 708
[error][detail:salvage] [h264 @ 0000023698b2b580] Clipping illegal num_reorder_frames 24
[error][detail:salvage]     Last message repeated 2 times
[error][detail:salvage] [h264 @ 0000023698b2b580] no frame!
[error][detail:salvage] [h264 @ 0000023698b31dc0] Clipping illegal num_reorder_frames 24
[error][detail:salvage]     Last message repeated 2 times
[error][detail:salvage] [h264 @ 0000023698b31dc0] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 0000023698b31dc0] decode_slice_header error
[error][detail:salvage] [h264 @ 0000023698b31dc0] slice type 14 too large at 6
[error][detail:salvage] [h264 @ 0000023698b31dc0] decode_slice_header error
[error][detail:salvage] [h264 @ 0000023699180a40] non-existing PPS 0 referenced
[error][detail:salvage] [h264 @ 0000023699180a40] decode_slice_header error
[error][detail:salvage] [h264 @ 0000023699180a40] no frame!
[error][detail:salvage] [h264 @ 0000023698b4df80] Clipping illegal num_reorder_frames 24
[error][detail:salvage]     Last message repeated 2 times
[error][detail:salvage] [h264 @ 0000023698b4df80] no frame!
[error][detail:salvage] [vist#0:0/h264 @ 0000023698b592c0] [dec:h264 @ 0000023698b2fac0] Decoding error: Invalid data found when processing input
[error][detail:salvage]     Last message repeated 1 times
[error][detail:salvage] Cannot determine format of input 0:0 after EOF
[error][detail:salvage] [vf#0:0 @ 0000023698b2e780] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vf#0:0 @ 0000023698b2e780] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vost#0:0/png @ 0000023698b5ae00] Could not open encoder before EOF
[error][detail:salvage] [vost#0:0/png @ 0000023698b5ae00] Task finished with error code: -22 (Invalid argument)
[error][detail:salvage] [vost#0:0/png @ 0000023698b5ae00] Terminating thread with return code -22 (Invalid argument)
[error][detail:salvage] [out#0/image2 @ 0000023698b589c0] Nothing was written into output file, because at least one of its streams received no packets. | avcc@1962456/len3: too few AVCC units | avcc@1962448/len4: too few AVCC units | avcc@1962448/len2: [h264 @ 000001993b3eb580] non-existing PPS 56 referenced
[error][detail:salvage] [h264 @ 000001993b3eb580] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 000001993b3eb580] decode_slice_header error
[error][detail:salvage] [h264 @ 000001993b3eb580] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 000001993b3eb580] decode_slice_header error
[error][detail:salvage] [h264 @ 000001993b3eb580] no frame!
[error][detail:salvage] [h264 @ 000001993b3f2380] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 000001993b3f2380] decode_slice_header error
[error][detail:salvage] [h264 @ 000001993b3f2380] A non-intra slice in an IDR NAL unit.
[error][detail:salvage] [h264 @ 000001993b3f2380] decode_slice_header error
[error][detail:salvage] [h264 @ 000001993b3f2380] no frame!
[error][detail:salvage] [vist#0:0/h264 @ 000001993b3e2a80] [dec:h264 @ 000001993b3eff00] Decoding error: Invalid data found when processing input
[error][detail:salvage] Cannot determine format of input 0:0 after EOF
[error][detail:salvage] [vf#0:0 @ 000001993b3eebc0] Task finished with error code: -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vf#0:0 @ 000001993b3eebc0] Terminating thread with return code -1094995529 (Invalid data found when processing input)
[error][detail:salvage] [vost#0:0/png @ 000001993be30440] Could not open encoder before EOF
[error][detail:salvage] [vost#0:0/png @ 000001993be30440] Task finished with error code: -22 (Invalid argument)
[error][detail:salvage] [vost#0:0/png @ 000001993be30440] Terminating thread with return code -22 (Invalid argument)
[error][detail:salvage] [out#0/image2 @ 000001993b8fe880] Nothing was written into output file, because at least one of its streams received no packets. | avcc@1962448/len1: no decodable slices in AVCC units | avcc@1962448/len3: too few AVCC units
[error][detail:salvage] end
[error] Detailed decode report saved: D:\Non_Documents\videoFrameSampler\ver16\output\SDV_NG_01\decode_failure_report.txt
[error] Structured decode report saved: D:\Non_Documents\videoFrameSampler\ver16\output\SDV_NG_01\decode_failure_report.json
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
- recovery: Recovery decoder failed: auto: [in#0 @ 00000217230df5c0] Error opening input: Invalid data found when processing input
- carving: Container carving found no embedded stream signature.
- repair: Repair failed: repair_auto: [in#0 @ 00000214c0562640] Error opening input: Invalid data found when processing input
- legacy: Legacy codec bridge failed: avisource: [in#0 @ 000001b9bc422840] Error opening input: Unknown error occurred
- salvage: H264 salvage decoder failed: idr@1962480: [h264 @ 00000215c5e2b500] non-existing PPS 56 referenced
Detailed report: D:\Non_Documents\videoFrameSampler\ver16\output\SDV_NG_01\decode_failure_report.txt
Structured report: D:\Non_Documents\videoFrameSampler\ver16\output\SDV_NG_01\decode_failure_report.json