# STRUCTURE · eveon-sample (v0.1 · 원페이지 · Skin Journal · 사진 없음)

```
eveon-sample/
├─ index.html                 단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml              name = eveon-sample → eveon-sample.lgt3232.workers.dev
├─ .assetsignore              img/ · _old/ · 문서 · wrangler 배포 제외 (레포에 꼭 있어야 함 · R-86)
├─ ev-gilda-v01.woff2         영문 제목 · 워드마크(Gilda Display 400 · 라틴만)
├─ ev-pretendard-v01.woff2    본문 · 한글(Pretendard 300–700 · 페이지 글자 서브셋)
├─ og-ev-v01.jpg · favicon-v01.png
├─ img/                       인스타 원본 39장(손님 얼굴 · 전후 사진 포함 · 레포에 올리지 말 것) + _원문.md + _크리에이터링크_비교.md
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38 · R-86)
```

## 섹션 순서
헤더 → 히어로(`svg.orbit` 타원 · 가운데 정렬) → `.facts` 띠(예약금 · 시간 · 주차) → 01 `#about`(글 + `.career`) → 02 `#program`(`.grid` 6 · Signature `.grid` 6 · Body/Package `.rows`) → 03 `#extraction`(`.dark` 검정 · `.steps` 4) → 04 `#note`(`.note2` 2) → 05 `#booking`(`.policy` · `.room`) → 06 `#visit`(`.info` + 지도) → 마무리 → 푸터 + `.quick`(900 미만).

## 규칙
- 색: 종이 #F4F4F2 · 흰 #FFFFFF · 검정 #151515 · 본문 #3D3D3D · 보조 #666666 · 코코아 #7A4535(라벨 · 번호 · 선만) · 선 #DCDCD9. 모서리 2px(궤도 원은 SVG 타원).
- 제목 Gilda Display 400(굵기 지정 · R-58) · 라벨 · 번호는 Pretendard.
- `.career li`는 grid 금지(안에 `.nw` 넣으면 칸이 갈라짐) → padding-left + ::before 절대 위치.
- 시간 범위 `.nw`(R-74) · 앵커 이동 JS(R-25) · 리빌 안전망 1.6s.

## 링크
- 카카오톡 채널 pf.kakao.com/_KcKzX(메인) · 전화 010-6466-8752 · 네이버 지도 place 2058966692 · 블로그 eveon_aesthetic · 인스타 @eveon_aesthetic
