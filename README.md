# 웹서비스설계 13주차 Docker 실습

Nginx로 제공하는 웹페이지를 Docker 이미지에 포함하여 실행하고, 이미지와 컨테이너의 차이, 포트 연결, 파일 격리, 재시작과 재생성, v1에서 v2로의 변경을 확인한 과제이다. 실습 1~7은 직접 수행했으며 실제 결과는 `docs/`의 캡처와 보고서에 기록하였다.

| 항목 | 내용 |
| --- | --- |
| 과목 | 웹서비스설계 (2) 한국어 분반 |
| 소속 | 전북대학교 컴퓨터인공지능학부 |
| 학번 / 성명 | 202346114 / 송세화 |
| 실습일 | 2026년 12월 6일 |
| 저장소 | https://github.com/sehwa-song/web-service-week13-docker |
| 현재 소스 버전 | v2 (`project/index.html`) |

## 실습 환경

| 항목 | 실제 사용 환경 |
| --- | --- |
| 운영체제 | Windows 11 Home 64비트, 버전 10.0.26200 |
| CPU | Intel Core Ultra 5 228V |
| Docker Desktop | 4.101.0 |
| Docker Client / Engine | 29.10.1 / 29.10.1 |
| 컨테이너 환경 | WSL 2, Linux/amd64 |
| Nginx | 1.28.3 |
| 편집기 / 터미널 / 브라우저 | Visual Studio Code / Windows PowerShell / Google Chrome |
| 호스트 포트 | A: 18381, B: 18382, v2: 18383 |
| 컨테이너 내부 포트 | 80 |

## 프로젝트 구조

아래 경로는 이 README가 있는 저장소 최상위 경로를 기준으로 한다.

```text
.
├── README.md                              # 제출용 개요, 실행 방법, 버전 비교
├── project/
│   ├── Dockerfile                         # Nginx 기반 이미지와 HTML 복사
│   ├── .dockerignore                      # Dockerfile과 index.html만 빌드에 포함
│   ├── index.html                         # 최종 v2 웹페이지
│   └── README.txt                         # 교수자 제공 시작 안내
├── docs/
│   ├── 00_Docker_실행환경.png
│   ├── ...                                # 01~21 및 추가 16-1 캡처, 총 23개
│   ├── Docker_정리기록.txt                 # PowerShell 정리 기록
│   ├── 202346114_송세화_웹설13_Docker.docx
│   └── 202346114_송세화_웹설13_Docker.pdf
├── Docker_실습보고서_양식.docx             # 교수자 제공 원본 양식
├── Week13_Docker_Lab_KO.html               # 실습 안내
├── 과제안내.html
├── 과제공지.txt
├── 제출_체크리스트.txt
├── 결과기록지.txt
└── 00_먼저읽기.txt
```

보고서: [PDF](docs/202346114_송세화_웹설13_Docker.pdf) / [Word](docs/202346114_송세화_웹설13_Docker.docx)

## Docker 실행 방법

아래 명령은 재현을 위한 안내이다. 원래 실습 자원은 실습 7에서 정리한 상태이며, 아래에 기록한 ID와 빌드 시간은 당시 관찰값이다. 재현 시 ID와 소요 시간은 달라질 수 있다.

### 현재 소스로 v2 실행

Docker Desktop의 Linux 컨테이너 환경을 준비하고 저장소 최상위 경로에서 PowerShell을 연다.

```powershell
Set-Location .\project
docker version
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
docker ps --filter name=wsd13ko-
```

브라우저에서 http://127.0.0.1:18383 을 열면 **Release v2 is online.** 이 표시된다. `docker version`에서는 Client와 Server가 모두 출력되어야 한다.

Dockerfile의 내용은 다음과 같다.

```dockerfile
FROM nginx:1.28-alpine
COPY index.html /usr/share/nginx/html/index.html
```

`FROM`은 Nginx가 준비된 기반 이미지를 선택한다. `COPY`는 빌드할 때 HTML을 이미지 안의 웹 경로로 복사한다. `docker build -t`는 이미지의 이름과 태그를 지정하며 마지막 `.`은 현재 `project` 폴더를 빌드 컨텍스트로 사용한다는 뜻이다.

`docker run`은 새 컨테이너를 생성한다. `-d`는 백그라운드 실행, `--name`은 이름 지정이다. `-p 127.0.0.1:18383:80`은 호스트의 18383번 포트를 컨테이너 내부 Nginx의 80번 포트에 연결한다.

### 원본 소스를 유지하면서 v1 재현

현재 `project/index.html`은 v2이므로 이 파일을 그대로 `wsd13ko:v1`로 빌드하면 **태그만 v1이고 내용은 v2**가 된다. v1을 비교하려면 h1 문구가 v1인 파일로 별도의 이미지를 빌드해야 한다.

다음은 `project` 폴더에서 실행하는 PowerShell 예시이다. 임시 빌드 폴더의 HTML만 v1 문구로 바꾸므로 저장소의 소스 파일은 유지된다.

```powershell
$v1Context = Join-Path ([IO.Path]::GetTempPath()) ("wsd13ko-v1-" + [guid]::NewGuid().ToString("N"))
New-Item -ItemType Directory -Path $v1Context | Out-Null
Copy-Item -LiteralPath .\Dockerfile -Destination $v1Context
Copy-Item -LiteralPath .\.dockerignore -Destination $v1Context
$htmlPath = (Resolve-Path .\index.html).Path
$html = [IO.File]::ReadAllText($htmlPath, [Text.Encoding]::UTF8)
$v1Html = $html.Replace('<h1>Release v2 is online.</h1>', '<h1>Release v1 is online.</h1>')
[IO.File]::WriteAllText((Join-Path $v1Context 'index.html'), $v1Html, [Text.UTF8Encoding]::new($false))
docker build -t wsd13ko:v1 $v1Context
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
```

이 절은 현재 v2 소스에서 v1을 재현하기 위한 방법이다. 실제 실습에서는 처음 제공된 v1 파일로 이미지를 만든 뒤, 실습 6에서 `project/index.html`을 v2로 수정하였다.

| 접속 대상 | 브라우저 주소 | 표시 문구 |
| --- | --- | --- |
| v1 컨테이너 A | http://127.0.0.1:18381 | Release v1 is online. |
| v1 컨테이너 B | http://127.0.0.1:18382 | Release v1 is online. |
| v2 컨테이너 | http://127.0.0.1:18383 | Release v2 is online. |

## v1과 v2의 변경 사항

수정한 소스는 **`project/index.html`의 h1 문구 한 줄**이다. Dockerfile과 컨테이너 내부 포트는 동일하게 유지하였다.

```diff
-  <h1>Release v1 is online.</h1>
+  <h1>Release v2 is online.</h1>
```

| 비교 항목 | v1 | v2 |
| --- | --- | --- |
| h1 문구 | Release v1 is online. | Release v2 is online. |
| 이미지 태그 | `wsd13ko:v1` | `wsd13ko:v2` |
| 당시 이미지 ID | `8bedca630fc8` | `ce1991f6ac3d` |
| 호스트 포트 | A: 18381, B: 18382 | 18383 |
| 기반 이미지 | `nginx:1.28-alpine` | `nginx:1.28-alpine` |
| 내부 포트 | 80 | 80 |

로컬 파일 수정 → v2 이미지 빌드 → v2 컨테이너 실행은 별개의 과정이었다. 파일만 수정했을 때와 v2를 빌드·실행한 뒤에도 기존 A는 v1을 계속 제공하였다. `COPY`는 빌드 시점의 파일을 복사하므로 이후의 로컬 편집 내용을 기존 이미지나 컨테이너에 자동으로 반영하지 않는다. 이번 실습에는 소스 폴더를 연결하는 바인드 마운트를 사용하지 않았다.

변경 근거: [HTML 수정](docs/14_index_HTML_v2수정.png), [재빌드 전 v1](docs/15_재빌드전_v1유지확인.png), [v2 화면](docs/18_v2_브라우저접속.png), [재빌드 후 v1](docs/19_재빌드후_v1유지확인.png).

## 실습 1~7의 실제 검증 결과

아래 ID는 비교를 위해 앞 12자리로 표기하였다. 컨테이너 A는 실습 5의 삭제·재생성 전후로 ID가 달라지므로 구분하였다.

### 실습 1. 이미지 빌드와 컨테이너 실행

처음 제공된 v1 HTML이 있는 `project` 폴더에서 다음 명령으로 빌드·실행하였다.

```powershell
docker build -t wsd13ko:v1 .
docker image ls wsd13ko
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker ps --filter name=wsd13ko-
```

`wsd13ko:v1`의 이미지 ID는 `8bedca630fc8`, 최초 A의 컨테이너 ID는 `9b5973c5447b`였다. 이미지 목록에서 디스크 사용량은 92.5MB, 콘텐츠 크기는 26MB로 표시되었다. 두 값은 서로 다른 표시 항목이다. 18381번 주소에서 **Release v1 is online.** 을 확인하여 빌드·실행·포트 연결이 정상임을 검증하였다.

증거: [v1 빌드](docs/01_v1_이미지빌드.png), [A 실행](docs/02_컨테이너A_실행.png), [v1 접속](docs/03_v1_브라우저접속.png).

### 실습 2. HTTP 요청과 로그·포트 확인

브라우저에서 `http://127.0.0.1:18381/?visit=1`과 `http://127.0.0.1:18381/?visit=2`에 순서대로 접속한 뒤 다음 명령으로 확인하였다.

```powershell
docker logs wsd13ko-a
docker port wsd13ko-a
```

| 요청 | 실제 상태 코드 | 응답 본문 크기 |
| --- | --- | --- |
| `GET /?visit=1` | 200 | 1,484바이트 |
| `GET /?visit=2` | 200 | 1,484바이트 |

`docker logs`는 Nginx의 요청 로그를, `docker port`는 공개 포트 연결을 보여준다. 포트 출력은 `80/tcp -> 127.0.0.1:18381`이었다. 두 요청에서는 304가 아닌 200 응답을 실제로 관찰하였다. 별도의 `favicon.ico` 요청은 아이콘 파일이 없어 404가 발생했지만 HTML 본문은 정상적으로 제공되었다.

증거: [두 요청의 로그와 포트 출력](docs/04_요청로그_포트확인.png).

### 실습 3. 컨테이너 중지와 시작

```powershell
docker ps -a --filter name=wsd13ko-
docker stop wsd13ko-a
docker ps -a --filter name=wsd13ko-
docker start wsd13ko-a
docker ps -a --filter name=wsd13ko-
```

| 시점 | A의 ID | 상태 | 새 브라우저 요청 |
| --- | --- | --- | --- |
| 중지 전 | `9b5973c5447b` | Up | v1 정상 접속 |
| 중지 후 | `9b5973c5447b` | Exited (0) | ERR_CONNECTION_REFUSED |
| 다시 시작 후 | `9b5973c5447b` | Up | v1 접속 복구 |

`stop`은 컨테이너를 중지하고 `start`는 기존 컨테이너를 다시 시작하므로 ID는 유지되었다. 중지 후에는 브라우저를 새로고침하여 실제 요청 실패를 확인하였다. 이미 열어 둔 화면이 남아 있는 것과 서버가 새 요청에 응답하는 것은 구분하였다.

증거: [중지 전후](docs/05_컨테이너A_중지전후.png), [접속 실패](docs/06_컨테이너A_접속실패.png), [다시 시작](docs/07_컨테이너A_다시시작.png), [접속 복구](docs/08_컨테이너A_접속복구.png).

### 실습 4. 같은 이미지로 만든 A와 B의 파일 격리

같은 v1 이미지로 B를 생성하고 `inspect`로 각 컨테이너의 ID와 기반 이미지 ID를 비교하였다. `exec`로 A 내부에만 파일을 만든 뒤 두 컨테이너에서 읽었다.

```powershell
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
docker inspect --format '{{.Name}} ContainerID={{.Id}} ImageID={{.Image}}' wsd13ko-a wsd13ko-b
docker exec wsd13ko-a sh -c "echo 'This file belongs to container A.' > /tmp/note.txt"
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
```

| 대상 | 컨테이너 ID | 이미지 ID | 파일 읽기 |
| --- | --- | --- | --- |
| A / 18381 | `9b5973c5447b` | `8bedca630fc8` | 파일 내용 출력 |
| B / 18382 | `cbc569063511` | `8bedca630fc8` | 파일 없음 |

A의 출력:

```text
This file belongs to container A.
```

B의 출력:

```text
cat: can't open '/tmp/note.txt': No such file or directory
```

볼륨과 바인드 마운트를 사용하지 않았으므로 A에서 만든 파일은 A의 독립적인 쓰기 영역에 저장되었다. 같은 이미지로 만든 B에 파일이 공유되지 않는 것을 확인하였다. B의 파일 읽기 실패는 의도한 실험 결과이다.

증거: [A·B ID 비교](docs/09_컨테이너AB_ID비교.png), [B 웹 접속](docs/10_컨테이너B_브라우저접속.png), [파일 격리](docs/11_컨테이너AB_파일격리.png).

### 실습 5. 재시작과 삭제 후 재생성

재시작 실험에서는 `inspect`와 `cat`으로 전후 ID와 파일 내용을 확인하였다.

```powershell
docker inspect --format '{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
docker restart wsd13ko-a
docker inspect --format '{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

다음으로 A를 중지·삭제한 뒤 같은 이름과 포트로 새 컨테이너를 만들었다.

```powershell
docker stop wsd13ko-a
docker rm wsd13ko-a
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker inspect --format '{{.Name}} ContainerID={{.Id}} ImageID={{.Image}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

| 시점 | A의 ID | note.txt |
| --- | --- | --- |
| 재시작 전 | `9b5973c5447b` | 존재, 내용 출력 성공 |
| 재시작 후 | `9b5973c5447b` | 존재, 내용 유지 |
| 삭제 후 재생성 | `d20eaa6e0d92` | 없음, 읽기 실패 |

재생성 후에도 기반 이미지 ID는 `8bedca630fc8`이었다. `restart`는 같은 컨테이너의 쓰기 영역을 유지하지만 `rm`은 기존 컨테이너와 그 쓰기 영역을 제거한다. 이미지에는 `note.txt`가 들어 있지 않으므로 새 A에는 파일이 없었다. 같은 이름과 포트를 사용해도 같은 컨테이너가 아니라는 점을 확인하였다. 별도 저장소를 연결하지 않은 이번 실습의 결과이다.

증거: [재시작 전후](docs/12_컨테이너A_재시작전후.png), [삭제 후 재생성](docs/13_컨테이너A_삭제후재생성.png).

### 실습 6. v1에서 v2로 변경

`project/index.html`의 h1 문구를 v2로 바꾸고, 재빌드 전 18381번 A에서 여전히 v1이 표시되는지 먼저 확인하였다. 그 후 새 이미지를 빌드하고 v2 컨테이너를 실행하였다.

```powershell
docker build -t wsd13ko:v2 .
docker image ls wsd13ko
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
```

v2 빌드는 3.3초에 완료되었고 `FROM` 단계에서 `CACHED`가 표시되었다. 기반 이미지 단계는 재사용하고, 수정한 HTML을 `COPY`하여 새 이미지를 만들었다.

| 비교 대상 | 컨테이너 ID | 이미지 ID | 호스트 포트 | 실제 화면 |
| --- | --- | --- | --- | --- |
| 재생성한 A / v1 | `d20eaa6e0d92` | `8bedca630fc8` | 18381 | Release v1 is online. |
| B / v1 | `cbc569063511` | `8bedca630fc8` | 18382 | Release v1 is online. |
| 신규 v2 | `7ab57c863aa7` | `ce1991f6ac3d` | 18383 | Release v2 is online. |

이미지 2개와 컨테이너 3개가 동시에 존재하였다. v2가 실행된 뒤에도 기존 A는 v1을 유지하였다. 소스 수정만으로 기존 서비스가 바뀌지 않고 새 이미지 빌드와 해당 이미지의 컨테이너 실행이 필요함을 검증하였다.

증거: [v2 빌드와 캐시](docs/16-1_v2_빌드과정.png), [두 이미지 ID](docs/16_v2_이미지빌드_버전비교.png), [세 컨테이너 실행](docs/17_v2_컨테이너실행.png), [v2 접속](docs/18_v2_브라우저접속.png), [기존 v1 유지](docs/19_재빌드후_v1유지확인.png).

### 실습 7. 자원 정리

증거 화면을 저장한 뒤 `project` 폴더에서 PowerShell 기록을 시작하고 실습 자원만 정리하였다.

```powershell
Start-Transcript -Path ..\docs\Docker_정리기록.txt
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm --no-prune wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
docker image ls nginx
ls -Force
Stop-Transcript
```

`stop`과 `rm`으로 컨테이너 3개를 중지·삭제하고, `image rm`으로 이미지 태그 2개를 제거하였다. `--no-prune`은 태그가 없는 부모 이미지를 추가로 정리하지 않는 옵션이다. Transcript 명령은 정리 과정을 파일에 기록하기 위해 사용하였다.

| 확인 항목 | 실제 결과 |
| --- | --- |
| `docker ps -a --filter name=wsd13ko-` | 실습 컨테이너 없음, 제목 줄만 출력 |
| `docker image ls wsd13ko` | v1·v2 이미지 태그 없음 |
| `docker image ls nginx` | 해당 이름으로 조회되는 별도 이미지 태그 없음 |
| 로컬 프로젝트 파일 | Dockerfile, .dockerignore, index.html, README.txt 유지 |
| 증거 자료 | 캡처와 PowerShell 정리 기록 유지 |

Nginx 기본 이미지나 빌드 캐시는 별도 삭제 명령으로 정리하지 않았다. `nginx` 조회 목록이 빈 결과만으로 기본 레이어나 빌드 캐시까지 모두 삭제되었다고 판단하지 않았다. 정리 기록에는 일부 Docker 출력이 빠져 있어 정리 후 빈 목록은 실제 캡처도 함께 근거로 삼았다.

증거: [자원 정리 완료 화면](docs/20_Docker_자원정리완료.png), [PowerShell 정리 기록](docs/Docker_정리기록.txt).

## 오류와 해결

- **Docker Desktop 실행 오류:** `Virtual Machine Platform is not enabled`가 발생했다. 관리자 PowerShell에서 `VirtualMachinePlatform` 기능을 활성화하고 Windows를 재부팅한 뒤 `docker version`의 Client·Server 정상 출력을 확인하였다. [실행 환경](docs/00_Docker_실행환경.png)
- **HTML 수정 경로 오류:** `project` 외부에 잘못 생성한 `index.html`을 삭제하고 올바른 `project/index.html`의 h1을 수정하였다. [수정한 파일](docs/14_index_HTML_v2수정.png)
- **favicon.ico 404:** 아이콘 파일 부재로 발생했으며 HTML의 정상 접속에는 영향을 주지 않았다.

컨테이너 중지 후 접속 실패, B 및 재생성한 A의 파일 읽기 실패는 환경 오류가 아니라 실습 목적에 따라 확인한 결과이다.

## AI 활용과 참고 자료

ChatGPT와 Codex를 활용하여 Docker 명령어의 의미와 실행 절차를 학습하고 보고서와 README의 구성 및 문장 정리에 도움을 받았다. Docker 명령 실행, 브라우저 접속, 파일 격리, 컨테이너 ID 비교, 버전 변경 및 자원 정리는 직접 수행하고 실제 결과를 캡처하여 검증하였다.

- 교수자가 제공한 [13주차 실습 안내](Week13_Docker_Lab_KO.html)와 [과제 안내](과제안내.html)
- [Dockerfile 작성과 FROM·COPY](https://docs.docker.com/learn/content/write-your-first-dockerfile/)
- [컨테이너 쓰기 영역과 저장소](https://docs.docker.com/engine/storage/)
- [docker container restart](https://docs.docker.com/reference/cli/docker/container/restart/)
