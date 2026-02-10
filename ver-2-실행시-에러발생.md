ver 2 실행시 에러발생
avi 파일 추출 시작시 다음과 같은 에러가 발생하면서 추출이 완료되지 않았다.

Selected 1 file(s).
Extraction started.
[1] Processing SDV_NG_01.avi
[fallback] OpenCV decode failed for SDV_NG_01.avi. Trying ffmpeg backend.
[ERROR] SDV_NG_01.avi: Fallback backend is unavailable: No module named 'imageio'

SDV_NG_01.avi 파일은 윈도우에서 실행할때도 movie & TV 프로그램에서는 실행이 되지 않고 can't play This file isn't playable. That might be because the file type is unsupported, the file extension is incorrect, or the file is corrupt. 에러를 발생시켰다.
반면 같은 파일을 window media player legacy에서 실행할때는 문제없이 실행되었다.

이 점에 착안하여 문제를 정확히 진단하고 테스트를 거쳐 문제가 완전히 해결되었음을 확인한 이후에만 커밋푸쉬를 거쳐 액션 exe 파일을 생성하라