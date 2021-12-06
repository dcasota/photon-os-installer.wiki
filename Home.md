Welcome to the photon-os-installer wiki!


How to build photon-os-installer on Photon 4 revision 1

```
tdnf install git python3-devel build-essential python3-curses -y
git clone https://github.com/dcasota/photon-os-installer.git
cd photon-os-installer
pyinstaller --onefile photon-installer.spec
```

Actual issue which doesn't occur with the latest original source file.
```
root@ph4rev1 [ ~/photon-os-installer/dist ]# ./photon-installer
Traceback (most recent call last):
  File "photon-installer.py", line 30, in <module>
  File "/usr/lib/python3.9/site-packages/PyInstaller/loader/pyimod03_importers.py", line 493, in exec_module
    exec(bytecode, module.__dict__)
  File "installer.py", line 20, in <module>
    import curses
ModuleNotFoundError: No module named 'curses'
[3403] Failed to execute script photon-installer
root@ph4rev1
```