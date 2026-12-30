# 모두의 생활백서 — 생활 계산기 3종 + 결로 자가진단기 + 연말정산 체크리스트 + Smart Living Lab 대기전력 계산기

GitHub Pages에서 바로 쓰는 **무료 생활 도구**입니다. 빌드 도구·외부 스크립트·트래커 없이 정적 HTML 파일만으로 동작합니다.

- 라이브: https://a7892a-dot.github.io/modu-calc/
- 겨울철 결로·곰팡이 위험 자가진단기: https://a7892a-dot.github.io/modu-calc/condensation.html
- 연말정산 체크리스트: https://a7892a-dot.github.io/modu-calc/checklist.html
- 영문 대기전력 계산기(Smart Living Lab): https://a7892a-dot.github.io/modu-calc/energy-calc.html

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 2027년 기준 생활 계산기 3종 (자동차세 연납 · 최저임금/주휴수당 · 겨울 난방비 절약) + 결로 자가진단기·연말정산 체크리스트 배너 + 결과별 `결과·링크 복사 공유` 버튼 |
| `condensation.html` | 겨울철 결로·곰팡이 위험 자가진단기 (실내온도·상대습도·표면온도 또는 바깥기온+TDR 입력 → Magnus 공식 이슬점·결로 위험 등급 안전/주의/위험, 오늘의 환기 체크리스트 7개 localStorage 저장(KST 날짜별), 결과·링크 복사, 안전 주의·공식 출처) |
| `checklist.html` | 2026 귀속 연말정산 누락 방지 체크리스트 (19개 항목, 진행률·필터·localStorage 저장·요약 복사·결과·링크 복사 공유·전체 초기화) |
| `energy-calc.html` | Smart Living Lab 영문 `Standby Power Cost Calculator` (기기 프리셋 6종·일/월/연 kWh·비용·스마트 전원 스트립 회수 기간·Share/Copy Result) |
| `fonts/` | Smart Living Lab 브랜드 폰트 Poppins 3종(Regular·SemiBold·ExtraBold, OFL) — `energy-calc.html`에서만 자체 호스팅(외부 폰트 요청 없음) |
| `sitemap.xml` · `robots.txt` | 검색엔진용 사이트맵(4개 페이지)·크롤링 안내 |
| `sources.md` | 생활 계산기 공식 수치·근거·가정 정리 |
| `work/sll-energy-calc/sources.md` | 대기전력 계산기 기기별 기준값·공식 출처·확인 내역(작업 폴더, 저장소 밖) |

## 겨울철 결로·곰팡이 위험 자가진단기 (`condensation.html`)

- **입력**: 실내 온도(5~35℃) · 상대습도(10~95%) · 표면 온도 직접 입력 또는 바깥 기온 + 국토교통부 설계기준 TDR(서울 유리 중앙 0.18 / 유리 모서리 0.24 / 창틀·창짝 0.28, 단열 취약 0.45는 가정)로 추정
- **계산**: 개선된 Magnus 공식(계수 17.62 / 243.12, Alduchov & Eskridge 1996)으로 이슬점 Td 계산. `γ = ln(RH/100) + 17.62×T/(243.12+T)`, `Td = 243.12×γ/(17.62−γ)`
- **판정**: 표면온도 ≤ 이슬점 → 위험 / 이슬점+3℃ 이내 → 주의 / 3℃ 초과 → 안전. 습도 80% 이상(결로 없이도 곰팡이 서식 가능, LH)·60% 초과·40% 미만, 실내 22℃ 초과·18℃ 미만 경고
- **체크리스트**: 오늘의 환기·습도 루틴 7개, 한국 시간(KST) 날짜별 `localStorage` 저장(`modu-condensation-checklist-v1`), 진행률·2단계 초기화
- **기타**: 프리셋 3종(겨울 거실 / 목욕 후 / 한파 창가), 결과·링크 복사, 락스+산성 세제(식초·구연산)·온수 혼합 금지 등 안전 주의, 공식 출처 7개 링크
- **검증**: `work/modu-auto-20261230-pm/verify_condensation.py` — 데스크톱·모바일(390×844) 82개 검사 통과(계산·등급 전환·경고·프리셋·TDR 추정·localStorage 저장/복원/초기화·복사·가로 넘침 0·콘솔 오류 0·기존 3개 페이지 회귀 포함)
- **참고**: 표면온도 추정은 설계기준 TDR 기반 참고값이며 실측값이 아님. 공식 자료 확인일 2026-12-30.

## 연말정산 체크리스트 (`checklist.html`)

- **구성**: `12/31 전 마감` 4개 · `1/15 간소화 개통 후` 4개 · `직접 서류 챙기기` 6개 · `해당 시 추가 확인` 5개 = 총 19개
- **기능**: 실시간 진행률(퍼센트·항목 수·진행 바), 남은 12/31 마감 항목·D-day(한국 시간 기준 자동 계산), 상황별 필터, 체크 상태 `localStorage` 자동 저장(`modu-yearend-2026-checklist-v1`), 미완료 항목만 클립보드로 복사, 2단계 확인 전체 초기화
- **출처**: 국세청 보도참고자료(2026-12-02·12-16·12-23), 국세청 연말정산 종합 안내(연금계좌·기부금·신용카드·의료비/교육비·월세), 국세청 연말정산 Q&A, 조세특례제한법 제30조 개정문, 국세청 연말정산신고안내(2026.12) — 공식 확인 기준일 2026-12-30
- **검증**: `work/modu-tax-checklist/verify_checklist.py` — 데스크톱·모바일(390×844) 브라우저에서 112개 항목 통과(진행률·저장/복원·필터·복사·초기화·가로 넘침 없음·콘솔 오류 0건·기존 계산기 회귀 포함)
- **주의**: 체크리스트는 공식 자료 정리본이며, 실제 공제 가능 여부·환급액은 개인 상황과 회사·관할 세무서 안내에 따라 달라집니다. 허위·추정 환급액은 표기하지 않았습니다.

## 영문 대기전력 계산기 (`energy-calc.html`, Smart Living Lab)

- **브랜드**: 딥 네이비 `#0F172A` · 에메랄드 `#10B981` · 앰버 `#F59E0B` · 오프화이트 `#F8FAFC`
- **기기 프리셋 6종**(모두 미국 정부·EPA·LBNL 공식 문서의 기준값/범위만 사용, 선택 시 근거 문구 표시): TV 1.0 W (ENERGY STAR TV v9.1) · Game Console 0.5 W (EPA Game Console v1.0) · Cable Box 15 W (U.S. EIA: often 15–20 W) · Microwave 3 W (U.S. DOE: large majority 2.1–3 W) · Phone Charger 0.1 W (U.S. DOE Level VI no-load ≤0.1 W) · Desktop PC 8.0 W (U.S. DOE FEMP less-efficient example)
- **입력**: Standby Watts(W) · Hours/day in standby · Electricity rate($/kWh, 기본 0.13 = Berkeley Lab 예시 요율, 직접 수정 안내) · Number of devices · Smart strip price(선택)
- **출력**: Daily / Monthly / Yearly kWh & cost($), 계산 내역, Smart power strip payback 한 줄(16시간/일 꺼둘 때 절약액, 스트립 가격 입력 시 회수 개월), Share/Copy Result·Copy link 버튼
- **하단 연결**: YouTube `@SmartLivingLabDaily`, 블로그 `smart-living-lab-tips.blogspot.com`, EP2 가이드(`.../stop-vampire-energy-drain-standby-power-fixes.html`), Pinterest `pinterest.com/smartlivinglabtips`

## 로컬에서 확인하기

```bash
cd work/modu-calc-deploy
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

## 검증

```bash
LD_LIBRARY_PATH=/workspace/.local/chromium-libs/usr/lib/x86_64-linux-gnu \
  python3 work/modu-tax-checklist/verify_checklist.py
```

- 미리보기: `work/modu-tax-checklist/preview-desktop.png`, `work/modu-tax-checklist/preview-mobile.png`
- 공식 근거 노트: `work/modu-tax-checklist/sources.md`

## 계산 기준과 주의사항

- **자동차세**: 비영업용 승용자동차 표준세율(1,000cc 이하 80원/cc, 1,600cc 이하 140원/cc, 1,600cc 초과 200원/cc), 차령 3년차부터 연 5%·12년차 이상 최대 50% 경감, 지방교육세 30%를 반영했습니다. 1월 연납 공제는 `연세액 × 334/365 × 5%`(약 4.58%)를 적용하고 10원 미만을 절사했습니다. 실제 고지액은 지자체 공고·조례·감면·일할계산 및 끝수 처리에 따라 소액 달라질 수 있습니다. **최종 금액은 위택스·이택스·관할 지자체 고지서가 기준입니다.**
- **최저임금·주휴수당**: 2027년 최저시급 10,700원, 주 40시간·주휴 포함 표준형은 고용노동부 월 환산 기준 209시간(2,236,300원)을 적용했습니다. 그 외 근무형태는 `주급 × 4.345`로 환산하고, 주 15시간 미만은 주휴수당을 자동 제외합니다. 세금은 **세전** 또는 **3.3% 사업소득 원천징수 참고치**만 반영했습니다.
- **난방비**: 한국에너지공단의 1℃ 낮춤 7% 안내와 2025년 보도자료 5.5% 추정을 범위로 보여주고, 보조 습관 추정치(창문 단열 3종 5.5%, 밸브 4.4%, 샤워 5분 7.2%)를 곱셈 결합한 참고 모델입니다. 실제 절감액은 집 구조·단열·요금제에 따라 달라집니다.
- **연말정산 체크리스트**: 국세청 보도참고자료·연말정산 종합 안내·Q&A, 조세특례제한법 개정문 등 공식 자료만으로 정리했습니다. 추정 환급액·절약률은 쓰지 않았습니다.
- **대기전력 계산기**: `kWh = W × 시간 × 365 ÷ 1,000`, `비용 = kWh × 요율`. 프리셋은 스펙 한도 또는 조사 범위이며 특정 기기의 실측값이 아닙니다. 스마트 스트립 절약 예시는 가이드의 "하루 16시간 꺼둠" 가정입니다. 기본 요율 13¢/kWh는 Berkeley Lab FAQ의 예시 요율이며 현재 미국 평균 요금이 아닙니다.

## 주의사항

- 외부 분석 도구·트래커·광고 스크립트는 넣지 않았습니다. 추후 광고 연결용 주석만 각 HTML 하단에 남겼습니다.
- 체크 상태는 방문자의 브라우저(localStorage)에만 저장되며 서버로 전송하지 않습니다.
- 계산기 공식 수치 확인 기준일은 2026-12-29, 체크리스트 공식 자료 확인 기준일은 2026-12-30입니다.
