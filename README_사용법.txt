Android PSS Memory Monitor — 사용법

1. 실행
   - 같은 폴더의 MemInfoMonitor.exe 를 더블클릭하세요.
   - 별도 Python / ADB 설치는 필요 없습니다 (모두 번들 포함).

2. Android 기기 준비
   - 설정 → 휴대전화 정보 → 빌드번호 7회 탭하여 개발자 옵션 활성화
   - 개발자 옵션 → USB 디버깅 ON
   - USB 케이블로 PC 연결 → 기기에서 "이 컴퓨터 허용" 선택
   - 앱 좌상단 [기기 새로고침] 으로 인식 확인

3. 폴더 구성
   MemInfoMonitor/
     MemInfoMonitor.exe   ← 실행 파일
     _internal/           ← Python/Qt 의존성 (건드리지 마세요)
     assets/adb/          ← 번들된 Android Platform-Tools
     README_사용법.txt

4. 문제 해결
   - "ADB 없음" 경고가 뜨면:
       • 앱이 시스템 PATH 의 ADB 를 자동 탐색합니다.
       • 그래도 못 찾으면 Google 공식 platform-tools 다운로드를 제안합니다.
   - 기기가 인식되지 않으면 USB 디버깅 권한 다이얼로그가 사라졌는지 확인하세요.
   - 메뉴 → 설정 → "ADB 재탐색" 으로 다시 시도할 수 있습니다.
