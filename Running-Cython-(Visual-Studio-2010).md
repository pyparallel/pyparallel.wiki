Targets available:
* AllCython
* Cython
* CythonForce
* CythonCpp
* CythonCppForce
* ListCython
* CythonAnnotate

From a VS 2010 prompt, change into `PCbuild`, run `msbuild /t:<type> pythoncore.vcxproj`, e.g.:

```
C:\Users\Trent\Home\src\pyparallel\PCbuild>msbuild /t:AllCython pythoncore.vcxproj
Microsoft (R) Build Engine version 4.6.79.0
[Microsoft .NET Framework, version 4.0.30319.42000]
Copyright (C) Microsoft Corporation. All rights reserved.

Build started 10/23/2015 2:52:57 PM.
Project "C:\Users\Trent\Home\src\pyparallel\PCbuild\pythoncore.vcxproj" on node 1 (AllCython target(s)).
Cython:
  cython -3 avrt.pyx -w . -I . --fast-fail --timestamps
  cython -3 adv.pyx -w . -I . --fast-fail --timestamps
  cython -3 user.pyx -w . -I . --fast-fail --timestamps
  cython -3 rtl.pyx -w . -I . --fast-fail --timestamps
  cython -3 processthreads.pyx -w . -I . --fast-fail --timestamps
  cython -3 error.pyx -w . -I . --fast-fail --timestamps
  cython -3 base.pyx -w . -I . --fast-fail --timestamps
  px patch-cython-generated-file --path C:\Users\Trent\Home\src\pyparallel\PCbuild\..\contrib\windows\avrt.c
  px patch-cython-generated-file --path C:\Users\Trent\Home\src\pyparallel\PCbuild\..\contrib\windows\adv.c
  px patch-cython-generated-file --path C:\Users\Trent\Home\src\pyparallel\PCbuild\..\contrib\windows\user.c
  px patch-cython-generated-file --path C:\Users\Trent\Home\src\pyparallel\PCbuild\..\contrib\windows\rtl.c
  px patch-cython-generated-file --path C:\Users\Trent\Home\src\pyparallel\PCbuild\..\contrib\windows\processthreads.c
  px patch-cython-generated-file --path C:\Users\Trent\Home\src\pyparallel\PCbuild\..\contrib\windows\error.c
  px patch-cython-generated-file --path C:\Users\Trent\Home\src\pyparallel\PCbuild\..\contrib\windows\base.c
CythonCpp:
  cython -3 --cplus gdiplus.pyx -w . -I . --fast-fail --timestamps -o gdiplus.cpp
  px patch-cython-generated-file --path C:\Users\Trent\Home\src\pyparallel\PCbuild\..\contrib\windows\gdiplus.cpp
Done Building Project "C:\Users\Trent\Home\src\pyparallel\PCbuild\pythoncore.vcxproj" (AllCython target(s)).


Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:00:05.79
```