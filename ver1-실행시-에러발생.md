ver1 실행시 에러발생
에러 내용은 아래와 같다.
잠깐 시간을 두고 문제를 분석한 후 진단을 내려라. 
문제를 해결하고 테스트를 거쳐 정상적으로 실행되는 것을 확인한 후에 다시 커밋푸쉬 및 exe 파일 생성해라. 새로 커밋 하기전에 version번호는 ver2로 업데이트하라.

Traceback (most recent call last):
  File "importlib\metadata\__init__.py", line 563, in from_name
StopIteration

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "app.py", line 1, in <module>
  File "pyimod02_importers.py", line 457, in exec_module
  File "ui\main_window.py", line 28, in <module>
  File "pyimod02_importers.py", line 457, in exec_module
  File "core\frame_extractor.py", line 8, in <module>
  File "pyimod02_importers.py", line 457, in exec_module
  File "imageio\__init__.py", line 21, in <module>
  File "importlib\metadata\__init__.py", line 1009, in version
  File "importlib\metadata\__init__.py", line 982, in distribution
  File "importlib\metadata\__init__.py", line 565, in from_name
importlib.metadata.PackageNotFoundError: No package metadata was found for imageio
