# 직소 퍼즐

사진이나 기본 그림으로 직소 퍼즐을 맞추는 앱 (폰·태블릿 겸용).

## 기능
- 기본 그림 6종 + 내 사진(갤러리/카메라)
- 9 ~ 100조각, 조각끼리 맞물림, 보드 제자리 맞춤
- 시작할 때 완성 그림 5초 보여주기, 힌트 3번(완성 그림 3초), 테두리 조각 모으기, 섞기
- 추가한 사진은 앱을 꺼도 계속 보관 (✕로 삭제)
- 조각 수별 최고 기록, 그림마다 따로 저장되는 이어하기 (사진 퍼즐 포함, "진행 중" 표시)

## APK 받기
push 하면 GitHub Actions가 자동으로 빌드하고 **Releases**에 올립니다.

- 최신 APK 바로 받기: https://github.com/skyjsl-cloud/jigsaw-puzzle/releases/latest/download/jigsaw-puzzle.apk
- 빌드할 때마다 버전 번호(1.0.N)가 올라가고 같은 서명키(`keystore/debug.keystore`)를 쓰므로,
  새 APK를 설치하면 **기존 앱 위에 업데이트**되고 사진·기록·이어하기가 그대로 유지됩니다.

수동 실행: Actions → APK 빌드 → **Run workflow**

## 파일 구성
- `www/index.html` — 앱 전체 (HTML 한 파일)
- `capacitor.config.json` — 앱 이름·패키지명
- `assets/` — 앱 아이콘 원본
- `.github/workflows/build-apk.yml` — APK 자동 빌드
