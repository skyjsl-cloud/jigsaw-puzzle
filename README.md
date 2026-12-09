# 직소 퍼즐

사진이나 기본 그림으로 직소 퍼즐을 맞추는 앱 (폰·태블릿 겸용).

## 기능
- 기본 그림 6종 + 내 사진(갤러리/카메라)
- 9 ~ 100조각, 조각끼리 맞물림, 보드 제자리 맞춤
- 힌트(보드에 흐린 그림), 원본 보기, 테두리 조각 모으기, 섞기
- 조각 수별 최고 기록, 중간에 나가도 이어하기 (기본 그림만)

## APK 받기
1. 이 저장소에 push 하면 GitHub Actions가 자동으로 빌드합니다.
2. 저장소 → **Actions** → 최근 "APK 빌드" 실행 → 아래 **Artifacts**의 `jigsaw-puzzle-apk` 다운로드
3. 압축을 풀고 `jigsaw-puzzle.apk`를 폰에 옮겨 설치 (출처를 알 수 없는 앱 허용 필요)

수동 실행: Actions → APK 빌드 → **Run workflow**

## 파일 구성
- `www/index.html` — 앱 전체 (HTML 한 파일)
- `capacitor.config.json` — 앱 이름·패키지명
- `assets/` — 앱 아이콘 원본
- `.github/workflows/build-apk.yml` — APK 자동 빌드
