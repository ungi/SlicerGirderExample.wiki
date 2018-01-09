# Prerequisites

* Install girder-client python module in the python package that Slicer uses
** Start a terminal (cmd.exe in Windows) as an Administrator user
** Start another terimal with the Slicer environment
*** Change directory to the Slicer installation directory. E.g. cd "c:\Program Files\Slicer 4.9.0-2018-01-03\Slicer.exe"
*** Launch cmd.exe with this command: Slicer.exe --launch C:\Windows\System32\cmd.exe /c start cmd
** Install girder client using pip: import pip, pip.main(['install', 'girder-client'])
* Avoid a blocking error by commenting out a Python code line




