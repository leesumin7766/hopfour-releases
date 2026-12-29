# Hopfour

Windows 탐색기의 장점을 그대로 쓰면서 **최대 4분할 + 탭**을 지원하는 가벼운 한국어 파일 관리자입니다.

이 저장소는 **배포용**입니다. 소스 코드는 포함되어 있지 않으며, 실행 파일은 [Releases](../../releases)에서 받을 수 있습니다.

## 다운로드와 실행

1. [Releases](../../releases)에서 최신 버전의 `Hopfour.exe`를 받습니다.
2. **.NET 10 Desktop Runtime**을 설치합니다. 설치되어 있지 않으면 실행 시 안내가 나옵니다.
   - 다운로드: https://dotnet.microsoft.com/download/dotnet/10.0 에서 "Desktop Runtime"
3. `Hopfour.exe`를 더블클릭해서 실행합니다. 별도 설치 과정은 없습니다.

## 파일이 변조되지 않았는지 확인하기 (권장)

각 릴리즈에는 `Hopfour.exe.sha256` 파일이 함께 올라갑니다. PowerShell에서 아래 명령으로 두 값이 같은지 확인하세요.

```powershell
(Get-FileHash .\Hopfour.exe -Algorithm SHA256).Hash
Get-Content .\Hopfour.exe.sha256
```

앞의 값(해시)이 뒤의 값과 같으면 받은 파일이 배포된 파일과 같습니다. 다르면 파일을 실행하지 말고 다시 받으세요.

## 설정 파일

설정은 `%APPDATA%\Hopfour\settings.json`에 저장됩니다. 파일을 지우면 기본 설정으로 시작합니다.

## 버전과 변경 내용

각 릴리즈 페이지에서 버전별 변경 내용을 볼 수 있습니다. 버전 번호는 `주.부.수` 형식입니다.

## 문제가 생기면

- 실행이 안 되면 .NET 10 Desktop Runtime이 설치되어 있는지 먼저 확인하세요.
- 문제를 발견하면 이 저장소의 **Issues**에 남겨 주세요. 재현 방법(사용한 Windows 버전, 어떤 작업을 했는지)을 적어 주시면 도움이 됩니다.
