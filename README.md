# 협력업체 AUDIT · 제조업체 품질 이슈 대시보드

- `index.html` — 협력업체 AUDIT 이력
- `issue.html` — 제조업체별 품질 이슈 현황
- `summary.html` — 제조업체 요약 (업체 하나만 골라 보기)
- `claim-new.html` — 클레임 접수 현황 종합 관리 · 원본은 `07_제조사 AUDIT/_시안/클레임_대시보드_시안.html`
  **자료 출처는 두 곳뿐이다** (2026-12-01 지시) — 사후는 ERP 부적합처리방안조회, 사전은 관리품 관리대장
  2025·2026 의 적부판정 **부적합·특채**. `issueData`·`HIST_SEED`(제조사 AUDIT 폴더·메일에서 손으로
  모은 목록)는 **쓰지 않는다**. 다시 만들 때는 `_도구\클레임_빌드\만들기.bat` 한 번.
- `media/claim/<부적합번호>/` — 클레임 사진과 PDF 쪽 그림. ERP 「부적합처리방안등록」 첨부를
  줄여 둔 것이고, `claim-new.html` 이 주소로 가리킨다. **PDF 원본은 올리지 않는다**(앞 3쪽 그림만).
- `disposition.html` — 화장품 행정처분 사례 (의약품안전나라 화장품 행정처분, 매일 10시 20분 자동 갱신 · 원본은 `10_화장품 행정처분 사례/`)
- `coop-dashboard.html` — 협력사 협력도 대시보드 (성적서·관리품 제출속도, 클레임, 회신율 · 매일 10시 35분 자동 갱신 · 원본은 `06_협력업체 관리/`, Artifact 고정 주소: https://claude.ai/artifact/1cgj2SZb9UCR3X9yAhKUBs)

- `qdoc-center/` — 품질문서 발행센터 (제품표준서·완제품성적서 작성·발행, 작성 내용은 각자 브라우저에 저장 · 원본은 `16_제품표준서·성적서 발행/`, `_tool/deploy_web.py` 로 갱신, Artifact 공동 작업 주소: https://claude.ai/artifact/XvZyQm1vsXoMiKxksT8Bd7)

올리브인터내셔널 SCM본부 품질관리팀
