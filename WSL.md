#### 참고
- [윈도우10 SSH 접속시 PEM 파일 퍼미션 에러 해결방법](https://techsoda.net/windows10-pem-file-permission-settings/)
- [WSL 로그인 사용자 변경하기](https://jootc.com/p/201811112197)
- [WSL의 기본 명령](https://learn.microsoft.com/ko-kr/windows/wsl/basic-commands)
***
#### WSL 설치
```
wsl --install
```
>WSL 및 Linux의 기본 Ubuntu 배포판을 설치합니다. [자세히 알아보기](https://learn.microsoft.com/ko-kr/windows/wsl/install).  
>이 명령을 사용하여 wsl --install <Distribution Name>을(를) 실행하여 추가 Linux 배포를 설치할 수도 있습니다.  
>유효한 배포 이름 목록을 보려면 wsl --list --online을(를) 실행합니다. 
>
>표시되는 옵션은 다음과 같습니다. 
> -distribution: 설치할 Linux 배포를 지정합니다. wsl --list --online을(를) 실행하여 사용 가능한 배포를 찾을 수 있습니다.  
> -no-launch: Linux 배포를 설치하지만 자동으로 시작하지는 않습니다.  
> -web-download: Microsoft Store를 사용하는 대신 온라인 원본에서 설치합니다.  
>
>WSL이 설치되지 않은 경우 옵션은 다음과 같습니다.  
> -inbox: Microsoft Store를 사용하는 대신 Windows 구성 요소를 사용하여 WSL을 설치합니다. (WSL 업데이트는 스토어를 통해 사용 가능으로 푸시되는 대신 Windows 업데이트를 통해 수신됩니다.)  
> -enable-wsl1: Microsoft Store 버전의 WSL을 설치하는 동안 "Linux용 Windows 하위 시스템" 선택적 구성 요소를 사용하도록 설정하여 WSL 1을 사용하도록 합니다.  
> -no-distribution: WSL을 설치할 때 배포를 설치하지 마세요  


#### 사용 가능한 Linux 배포판 나열
```
wsl --list --online
```

#### 설치된 Linux 배포판 나열
```
wsl --list --verbose
```
#### WSL 버전을 1에서 2로 설정
```
wsl --set-version <distribution name> <versionNumber>
```

#### 기본 WSL 버전 설정
```
wsl --set-default-version <Version>
```

#### 기본 Linux 배포판 설정
```
wsl --set-default <Distribution Name>
```

#### PowerShell 또는 CMD에서 특정 Linux 배포판 실행
```
wsl --distribution <Distribution Name> --user <User Name>
```

#### 특정 사용자로 실행
```
wsl --user <Username>
```
> 기본으로 설정되어 있는 Linux 배포판을 구동하면서 특정 사용자로 실행한다.

#### 배포의 기본 사용자 변경
```
<DistributionName> config --default-user <Username>
```
> 배포 로그인에 대한 기본 사용자를 변경합니다. 사용자가 기본 사용자가 될 수 있도록 배포 내에 이미 있어야 합니다.
> 예를 들어 Ubuntu2004 config --default-user teddy는 Ubuntu-20.04 배포에 대한 기본 사용자를 "teddy" 사용자로 변경합니다.
> wsl -l로 확인한 배포판 이름과 명령어에서 사용한 배포판 이름이 다를 수 있다.


#### 종료
```
wsl --shutdown
```
> 실행 중인 모든 배포판과 WSL 2 경량 유틸리티 가상 머신을 즉시 종료합니다. 이 명령은 [메모리 사용 제한 변경](https://learn.microsoft.com/ko-kr/windows/wsl/disk-space) 또는 [.wslconfig 파일 변경](https://learn.microsoft.com/ko-kr/windows/wsl/manage#)처럼 WSL 2 가상 머신 환경을 다시 시작해야 하는 인스턴스에서 필요할 수 있습니다.

#### Terminate
```
wsl --terminate <Distribution Name>
```
> 지정된 배포판을 종료하거나 실행을 중지하려면 <Distribution Name>을 대상 배포판의 이름으로 바꿉니다.


