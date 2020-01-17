Windows 10 에서 ping으로 DWBS 디바이이스 확이되고 있는 상태에서 DWBS를 reboot하거나 power off -> on하면 이후 ping으로 DWSB 디바이스가 확인 되지 않는 문제를 검토한 결과 해당 IP에 대하여 ARP request를 브로드케스트하고 응답이 없으면 1초 간격으로 3회 DWSB 디바이스 MAC으로 ARP request를 재전송하고 응답이 없으면 1초 간격으로 3회 ARP request를 브로드케스트 재전송하고 응답이 없으면 1분 넘게 다시 해당 IP에 대한 ARP request를 브로드케스트를 하지 않고 있음.

이에 ARP cache time out 설정을 변경해 보았으나 해결되지 않았고,

해당 IP가 있는 네트워크의 NIC만 남겨두고 다른 NIC들을 "사용안함"으로 설정하면 해결된다.

또는, ARP request를 재전송하는 시간을 1초에서 10초로 변경하는 아래의 명령을 관리자 권한으로 실행하면 재전송 간격이 늘어나 총 1분(10초 x 3회 + 10초 x 3회) 동안 ARP request가 전송된다.

```
C:\WINDOWS\system32>C:\WINDOWS\system32>netsh interface ipv4 show interfaces
색인     메트릭         MTU          상태                이름
---  ----------  ----------  ------------  ---------------------------
 19          70        1500  disconnected  Wi-Fi
  1          75  4294967295  connected     Loopback Pseudo-Interface 1
  8          25        1500  disconnected  로컬 영역 연결* 3
 23          25        1500  connected     이더넷
 26          25        1500  disconnected  로컬 영역 연결* 4
  5          25        1500  connected     VirtualBox Host-Only Network
 18          25        1500  connected     이더넷 2
 14          35        1500  connected     VMware Network Adapter VMnet1
 17          35        1500  connected     VMware Network Adapter VMnet8
```
위의 출력내용에서 DWSB 디바이스가 연결된 인터페이스의 색인 번호이 23을 아래 interface 다음에 입력한다.
```
C:\WINDOWS\system32>netsh interface ipv4 set interface 23 retransmittime=10000
```

또는, ARP cache를 지우는 아래의 명령을 관리자 권한으로 실행하면 이후 ARP request를 브로드케스트 된다.

```C:\WINDOWS\system32>netsh interface ip delete arpcache```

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
echo Deleting ARP cache...

REM Delay 7 seconds
ping -n 8 127.0.0.1>nul

goto loop
```

위의 내용을 아래의 링크에서 압축파일로 다운로드 받을 수 있다. (압축파일에 있는 batch 파일을 관리자 권한으로 실행하면 된다.)

[del_ARP_Cache.zip](files/del_ARP_Cache.zip)

