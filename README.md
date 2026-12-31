# <img src="images/logo.png" width="36" alt="Hopfour 로고"> Hopfour

**최대 4분할 + 탭**을 지원하는 가벼운 한국어 파일 관리자입니다. (Windows 10/11, 64비트)

Hopfour는 토끼가 깡충(hop) 뛰듯 네 개(four)의 창을 가볍게 오간다는 뜻입니다. 로고의 토끼와 네 칸도 여기서 왔습니다.

![Hopfour 4분할 화면](images/screenshot.png)

## 설치

1. **[Hopfour.exe 내려받기](https://github.com/leesumin7766/hopfour-releases/releases/latest/download/Hopfour.exe)**
2. 다운로드가 끝나면 브라우저의 다운로드 알림에서 **파일 열기**를 누릅니다.
3. "Hopfour 를 이 PC에 설치할까요?" 창에서 **설치**를 누릅니다. 바로 가기가 만들어지고 Hopfour가 열립니다.

- **.NET이 필요하다는 안내가 나오면** [.NET 10 다운로드 페이지](https://dotnet.microsoft.com/download/dotnet/10.0)에서 **Desktop Runtime x64**를 설치한 뒤 다시 여세요.
- **"Windows의 PC 보호" 또는 "알 수 없는 게시자"가 나오면** 아직 Windows용 게시자 인증서로 서명하지 않아서 나오는 안내입니다. 이 페이지에서 받은 파일이 맞는지 확인한 뒤 실행하세요. ([파일 확인 방법](#받은-파일-확인하기-선택))

## 업데이트

Hopfour에서 **도움말 → 업데이트 확인**을 누르세요. 바뀐 내용은 [Releases](https://github.com/leesumin7766/hopfour-releases/releases)에서 볼 수 있습니다.

## 삭제

Hopfour를 닫고 설치 폴더(기본 `%LOCALAPPDATA%\Programs\Hopfour`)와 바로 가기를 지우면 됩니다. 설정까지 지우려면 `%APPDATA%\Hopfour`도 지우세요.

## 받은 파일 확인하기 (선택)

[최신 릴리즈](https://github.com/leesumin7766/hopfour-releases/releases/latest)의 `Hopfour.exe.sha256`을 `Hopfour.exe`와 같은 폴더에 받고, 설치하기 전에 그 폴더의 PowerShell에서 실행하세요. 두 값이 같으면 정상입니다.

```powershell
(Get-FileHash .\Hopfour.exe -Algorithm SHA256).Hash
Get-Content .\Hopfour.exe.sha256
```

## 문제가 생기면

[Issues](https://github.com/leesumin7766/hopfour-releases/issues)에 Windows 버전과 하던 작업을 적어 주세요.
