# Tools to download 

## Python 2.4.1 
  available at https://www.python.org/downloads/release/python-241/

  It is the exact version Civ4Col uses.\
  Better install it on a short folder e.g `C:\Python24\`.\
  It is not needed to put it in the `PATH `.

## HAP debugger
   available at this link : https://sourceforge.net/projects/hapdebugger/files/HapDebugger%20Binaries/Hap%20Debugger%205.1/HapDebugger_Aug_27_2005.zip/download\
That one works on my Windows 10 computer.\
 The 2013 compiled one doesn't.  Don't know why.

## JetBrains community edition 2016.1 
   Available at https://www.jetbrains.com/pycharm/download/other.html \
   Take the Community Edition
> [!IMPORTANT]
> It is the last version of this IDE to support Python 2.4

***

# How to enable Python debugging within Civ

In the ``CivilizationIV.ini`` of your personal folder. Reeplace these options:

```
; Move along
CheatCode = chipotle

<let the other entries at their values>

; Establish connection to Python Debugger
HAPDebugger = 1

```

The next time you launch Colonization, it will hang at the `Init Python` step, waiting for the debugger to connect.

Launch ``HAPDebugger.exe``
![image](https://github.com/We-the-People-civ4col-mod/Mod/assets/7459821/6c9cc5b7-cebe-40a4-90e7-6069b094349e)

Then\
![image](https://github.com/We-the-People-civ4col-mod/Mod/assets/7459821/7c064a45-704c-480d-af64-89351c5a9fce)
