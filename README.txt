놓친 병원비·환급 1분 체커
==========================

3년치 병원비 중 놓친 돈을 찾아 우선순위와 서류를 알려주는 체커입니다.
최근 3년 병원·약국 지출, 실손보험, 큰 진료, 국가검진, 가구 소득 수준을 몇 번의 터치로 답하면
다음 5가지를 우선순위·시효 D-day·예상 회수액과 함께 정리합니다.

1) 실손의료보험 미청구 (청구 시효 3년, 통원·약제비 포함)
2) 본인부담상한제 사후환급 (소득분위별 상한액, 2026년 90만~843만원)
3) 재난적의료비 지원 (퇴원·최종진료일 다음날부터 180일 이내)
4) 국가건강검진·암검진 (2026년 짝수년도 출생자, 미수검 추가 신청)
5) 진료비 확인 요청 (심평원 · 비급여 임의·과다 청구 확인)

■ 이 폴더에 있는 것
- index.html : 앱 전체가 들어 있는 한 파일(외부 요청 없음, 오프라인 동작)
- manifest.webmanifest, sw.js : 홈 화면에 설치(PWA)하고 오프라인으로 열기
- og-image.png (1200×630) : 공유 카드 미리보기
- robots.txt, sitemap.xml : 검색 노출
- icons/ : 앱 아이콘

■ 쓰는 법
1) "진단"에서 10개 질문에 터치로 답합니다(모르면 건너뛰기).
2) "결과"에서 우선순위 카드 5장, 청구 시효 타임라인, AI 맞춤 추천 이유, 예상 회수액을 봅니다.
3) 카드의 "서류 체크리스트"로 필요한 서류를 체크하고, "공식 확인"으로 공식 기관 페이지를 엽니다.
4) "결과 요약 복사", "JSON 백업 저장/복원", "전체 초기화"(경고 모달·6초 되돌리기)를 쓸 수 있습니다.
5) "안내"에서 5개 제도의 기준과 2026년 상한액 표, 암검진 표, 공식 링크를 확인합니다.
6) 하단 "⚙️ 화면 설정"에서 테마(라이트·다크·세피아), 언어(한국어·English·日本語·中文),
   글자 크기, 화면 여백을 바꿀 수 있습니다.

■ 개인정보
- 답변·체크리스트·결과는 브라우저(localStorage)에만 저장되며 서버로 전송되지 않습니다.
- 회원가입, 광고, 추적 스크립트, 외부 API 호출이 없습니다.
- 브라우저나 기기를 초기화하면 저장 내용이 사라지므로, 중요한 기록은 꼭 JSON으로 백업하세요.

■ 알아 둘 점
- 결과는 공개된 제도·기준(기준일 2026-12-18)을 바탕으로 한 참고용 추정이며,
  실제 지급·환급·검진 대상 여부와 금액은 국민건강보험공단(1577-1000)·심평원(1644-2000)·보험사의
  공식 심사에 따라 달라질 수 있습니다.
- 이 체커는 의료·법률·세무 자문이 아니며, 신청 전 공식 기관에서 반드시 확인해야 합니다.
- 2026년 본인부담상한액·암검진 대상·재난적의료비 기준은 국민건강보험공단·보건복지부·심평원 공개 자료를 따랐습니다.

■ 직접 열기
- 이 폴더를 정적 호스팅(GitHub Pages 등)에 올리면 그대로 동작합니다.
- 서비스워커(PWA)는 https 또는 localhost에서만 켜집니다.

────────────────────────────────
English
- Missed Medical Bill & Refund Checker: answer ten quick tap questions about 3 years of clinic/pharmacy
  spending, indemnity insurance, large treatments, national checkups and income, and get a ranked order
  of five refund/aid items with D-day deadlines, estimated recovery, reasons, document checklists and
  official links.
- Covers indemnity insurance claims (3-year limit), out-of-pocket cap refunds, catastrophic medical aid
  (180-day deadline), national health & cancer screening, and HIRA medical-fee review requests.
- Everything is computed on your device. No server, no accounts, no tracking, no external requests.
- Reference estimates only (as of 2026-12-18); confirm officially with NHIS (1577-1000), HIRA (1644-2000)
  or your insurer before applying.
- Works offline once installed. Four languages (ko/en/ja/zh), light/dark/sepia themes.
