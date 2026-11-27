# 웹서비스설계 13주차 · Docker 이미지와 컨테이너 실습

최소 HTML 페이지를 Nginx 기반 Docker 이미지로 만들고, 컨테이너 실행·격리·버전 변경(v1 → v2)을 확인한 실습입니다.

## 파일 구성

| 파일 | 역할 |
|---|---|
| `Dockerfile` | `nginx:1.28-alpine`을 기본 이미지로 사용하고, `index.html`을 Nginx 웹 폴더에 복사 |
| `.dockerignore` | 빌드 컨텍스트에 `Dockerfile`과 `index.html`만 포함 |
| `index.html` | 실습용 웹페이지 (현재 v2) |

## 실행 환경

- macOS · Apple Silicon (arm64)
- Docker Desktop 4.100.1 (Engine 29.9.3, linux/arm64)

## 실행 방법

이 폴더에서 터미널을 열고 실행합니다.

```bash
# 이미지 빌드
docker build -t wsd13ko:v2 .

# 컨테이너 실행 (호스트 18383 → 컨테이너 80)
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저에서 http://127.0.0.1:18383 에 접속하면 `Release v2 is online.`이 표시됩니다.

정리:

```bash
docker stop wsd13ko-v2
docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

## 포트

| 컨테이너 | 이미지 | 호스트 포트 → 컨테이너 포트 |
|---|---|---|
| wsd13ko-a | wsd13ko:v1 | 18381 → 80 |
| wsd13ko-b | wsd13ko:v1 | 18382 → 80 |
| wsd13ko-v2 | wsd13ko:v2 | 18383 → 80 |

## v1 → v2 변경 내용

`index.html`의 `<h1>` 문구 한 줄만 수정했습니다.

```diff
-  <h1>Release v1 is online.</h1>
+  <h1>Release v2 is online.</h1>
```

수정 후 `wsd13ko:v2`로 다시 빌드하고 새 컨테이너를 18383번 포트로 실행했습니다. 기존 v1 컨테이너(18381)는 v1 이미지로 만들어졌기 때문에 계속 v1을 표시합니다. 변경 이력은 커밋 기록에서도 확인할 수 있습니다.
