Windows 10 에서 ping으로 DWSB 디바이스가 확인 되지 않는 문제를 검토한 결과 해당 IP에 대하여 ARP request를 브로드케스트하고 응답이 없으면 1분 넘게 다시 해당 IP에 대한 ARP request를 브로드케스트를 하지 않고 있음.
이에 ARP cache time out 설정을 변겨해 보았으나 해결되지 않았고,
해당 IP가 있는 네트워크의 NIC만 남겨두고 다른 NIC들을 "사용안함"으로 설정하면 해결된다.
또는, APR cache를 지우는 아래의 명령을 관리자 권한으로 실행하면 이후 ARP request를 브로드케스트 된다.

```netsh interface ip delete arpcache```

이를 주기적으로 실행하는 batch 파일은 다음과 같다. (관리자 권한으로 실행하여야한다.)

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

아래의 링크로 파일을 다운로드 받을 수 있다. (파일중 바로가기를 실행하면 관리자권한으로 실행된다.)

[del_ARP_Cache.zip](files/del_ARP_Cache.zip)

