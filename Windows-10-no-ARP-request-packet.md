```netsh interface ip delete arpcache```

Refer. below batch file should run as administrator privilege.
```
@echo off

REM Should run as administrator
:check_Permissions
    echo Administrative permissions required. Detecting permissions...

    net session >nul 2>&1
    if %errorLevel% == 0 (
        echo Success: Administrative permissions confirmed.
    ) else (
        echo Failure: Current permissions inadequate.
		REM Delay 10seconds
		ping -n 11 127.0.0.1>nul
        exit -1
    )

:loop

REM Delete ARP cache
netsh interface ip delete arpcache>nul

REM Delay 3seconds
ping -n 4 127.0.0.1>nul

goto loop
```

[del_ARP_Cache.bat](files/del_ARP_Cache.bat)

[del_ARP_Cache.lnk](files/del_ARP_Cache.lnk)

