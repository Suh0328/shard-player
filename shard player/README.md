# Shard Player

순수 HTML/CSS/JavaScript로 만든 로컬 음악 보관함 및 Google Drive 스트리밍 PWA입니다. 프레임워크나 빌드 과정은 필요하지 않습니다.

## 로컬 테스트

`file://` 주소에서는 IndexedDB 일부 기능, Google OAuth, Service Worker가 제한될 수 있으므로 로컬 HTTP 서버를 사용하세요.

```powershell
python -m http.server 8000
```

브라우저에서 `http://localhost:8000`을 엽니다. 로컬 보관함에 오디오 파일을 추가하고 새로고침 후 보관함 유지, 검색, 재생/정지, 셔플, 자동 넘김, 곡 삭제를 확인하세요. 브라우저 저장소 설정에 따라 보관 가능한 용량은 달라질 수 있습니다.

## GitHub Pages 배포

1. `index.html`, `manifest.json`, `sw.js`, `README.md`를 저장소에 올립니다.
2. GitHub 저장소의 **Settings → Pages**에서 배포 브랜치와 폴더를 선택합니다.
3. Pages가 제공하는 HTTPS URL에서 앱을 엽니다. 앱 파일 참조는 상대 경로를 사용하므로 저장소 하위 경로에서도 동작합니다.
4. PWA 설치 및 오프라인 셸 캐시는 HTTPS 배포에서 사용할 수 있습니다. `localhost`도 개발 목적으로 지원됩니다.

## Google Drive OAuth 설정

1. Google Cloud Console에서 프로젝트를 만들고 **Google Drive API**를 사용 설정합니다.
2. OAuth 동의 화면을 구성하고, 테스트 중이면 사용하는 Google 계정을 테스트 사용자에 추가합니다.
3. OAuth 클라이언트 ID 유형으로 **웹 애플리케이션**을 만듭니다.
4. 앱을 실행할 주소를 **승인된 JavaScript 원본**에 정확히 등록합니다. 예: `http://localhost:8000`, `https://<사용자>.github.io`.
5. 앱의 **설정**에서 클라이언트 ID와 Google Drive 폴더 URL 또는 ID를 저장한 뒤 **Google Drive 연결**을 누릅니다.
6. 최소 권한을 위해 앱은 `drive.readonly` 스코프만 요청합니다. 본계정 전체 접근을 피하려면 음악 전용 부계정에 음악 폴더만 공유해 연결하세요.

OAuth 토큰은 메모리에만 유지되고 앱 서버로 전송되지 않습니다. 연결을 새로고침한 뒤에도 유지하려면 세션 갱신을 선택해야 합니다. Google Drive 재생은 네트워크 연결이 필요하며, 스트리밍/저장 시 브라우저 메모리와 저장소 용량에 유의하세요.
