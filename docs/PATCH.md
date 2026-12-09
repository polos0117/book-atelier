# 패치 기록

파일을 고친 쪽이 직접 한 칸 적는다. 규칙은 `AGENTS.md` 의 "4. 고쳤으면 적는다" 에 있다.

모양은 두 줄이 전부다. 한 칸은 `##` 으로 시작하고 `날짜 · 누가 · 무엇을 바꿨나` 를
가운뎃점으로 나눈다. 그 아래 `-` 줄에 `파일 — 왜/무엇` 을 파일마다 하나씩 적는다.
날짜는 `2026-10-15` 꼴, 누가는 `claude` 또는 `gpt`, 새 칸이 위로 간다.
이 안내글은 첫 `##` 앞이라 읽히지 않는다. `node tests/patch.cjs` 가 모양을 본다.


## 2026-12-09 · claude · 즐겨찾기 removeMany · restore — 공방 모음의 골라서 빼기

- lib/favorites.js — 화풍공방 shared 원본에서 맞춤(sync.cjs). 여러 칸을 한 번에 빼고(한 번 읽고 한 번 쓴다 · 사건 한 번) 되돌리는 removeMany · restore 를 더했다. 허브 favorites.html 「골라서 빼기」 가 쓴다 — 공방 도감 동작은 그대로

## 2026-12-06 · claude · core v15 — 나이 baby_faced(동안)
- 사용자 「설계표에 19세랑 동안 값도 같이 넣고 기존 이미지 있는것도 포함해서 재분배 시켜줘. 다른 공방도 마찬가지야」
- lib/prompt-spec.js — style-atelier core v15 블록(나이 baby_faced), prompt.html ?v=core15

## 2026-12-06 · claude · core v14 — 나이 nineteen(열아홉 성인)
- 사용자 「성인 나이 지시에 nineteen years old adult 도 만들어줘」
- lib/prompt-spec.js — style-atelier core v14 블록(나이 nineteen — 이 공방 나이 표엔 열쇠가 없어 글은 그대로), prompt.html ?v=core14

## 2026-12-02 · claude · core v13 — 갈색 눈(노랗게 그리지 않게)
- 사용자 「4개공방 눈 색에 노란색이 왜 이렇게 많은거 같아?」 → 「응 대전 먼저 올리고 눈 색 작업해줘」
- lib/prompt-spec.js — style-atelier core v13 블록: dark_brown 「…, not amber or gold」, hazel 「green-brown, not yellow」(이 공방 표에 있는 열쇠만 덮는다 — 새 열쇠 chestnut_brown · black_brown · soft_brown · grey_brown 은 공방 표에 넣을 때 쓴다)
- prompt.html — ?v=core13

## 2026-11-30 · claude · core v12 — 길고 가는 눈은 뜬 눈으로
- 사용자 「이거봐봐 완전 못생겼잖아」(GPT 세션 베이징 사이버펑크 · 제갈량 메카 1안 — 긴 홑꺼풀 눈이 실눈 · 눈 감은 웃음으로) → 「응 고쳐서 다시 그리는데 gpt 세션에서도 그려봐야겠어」
- lib/prompt-spec.js — style-atelier core v12 블록(core/sync.cjs): 눈 monolid_long · fox · phoenix 에 「fully open … not squinting」, half_smile 에 「eyes open」, 인상 decadent 의 heavy-lidded → 뜬 눈
- prompt.html — prompt-spec.js · look-spec.js ?v=core12

## 2026-11-30 · claude · core v11 블록
- lib/prompt-spec.js — core v11(체형 여섯 · 헤어스타일 열둘) 블록. 이 공방 표에 없는 열쇠는 들이지 않아 지시문은 그대로
- prompt.html — ?v=worldx

## 2026-11-29 · claude · core v10 블록
- lib/prompt-spec.js — core v10(가르마 · 머리 길이 칸) 블록. 이 공방 표에 없는 열쇠는 들이지 않아 지시문은 그대로
- prompt.html — ?v=hair10

## 2026-11-29 · claude · core v9 블록
- lib/prompt-spec.js — core v9(외형 문구 늘리기 — 새 값 · 광대 · 눈 간격 · 눈매 디테일) 블록. 이 공방 표에 없는 열쇠는 들이지 않아 지시문은 그대로
- prompt.html — ?v=face9

## 2026-11-29 · claude · core v8 블록
- lib/prompt-spec.js — core v8 얼굴 낱말 블록(화풍공방 core/v8)
- prompt.html — ?v=face8 · casual-tree-v2.js ?v=far1(앞서 바뀐 공용 모듈 캐시)

## 2026-11-26 · claude · 공용 casual-tree.js 받기(세계 장면 장소)
- lib/casual-tree.js — 공용(style-atelier/shared) 그대로: isRequired 가 required.world.scene_places 를 본다(삼국지 2026-11-26). 이 공방 표엔 그 칸이 없어 하는 일은 같다
- prompt.html — casual-tree.js ?v=req1

## 2026-11-26 · claude · 새 판 살피기 — 주소에 시각 붙이지 않기
- lib/fresh.js — 사용자 「공방에서 뒤로가기로 허브 이동한때마다 떠」(GitHub Pages 「Rate limit exceeded」): 새 판을 묻는 HEAD 주소에서 `?_=시각` 을 뺐다. 시각을 붙이면 CDN 캐시를 건너뛰어 화면을 열 때마다 원본까지 갔다. 브라우저 캐시는 그대로 no-store 로 건너뛴다(Pages 가 십 분 캐시하므로 새 판은 늦어도 십 분 안에 보인다)
- *.html — lib/fresh.js ?v=cdn1

## 2026-11-25 · claude · 즐겨찾기 알림 말 — 공용 파일에서 빼서 낱말 표로
- lib/words.js · lib/favorites.js(공용 사본) · ?v — 공용 favorites.js 에 박혀 「화면 코드에 한글 금지」 검사(words)를 깨던 가득 · 저장 공간 알림 말을 빼고, 낱말 표 dex.fav.full · dex.fav.quota 로

## 2026-11-25 · claude · 허브 즐겨찾기 — 크게 보기 꽉 채우기 · 가로 보기 · 한도
- lib/favorites.js — style-atelier shared 판(원본이 공방 모음에서 shared 로): 3000칸, 가득이면 오래된 것을 빼지 않고 거절 · error() · message() · room(), 저장 공간 모자람(QuotaExceededError)은 'quota'(담아 둔 칸 그대로)
- dex.html — 상세 · 크게 보기 하트 알림이 가득 · 저장 공간이면 그 말(FAV.message()), favorites ?v=2
- AGENTS.md — favorites.js 원본은 style-atelier shared

## 2026-11-25 · claude · 공용 파일 한 곳에서 — style-atelier shared · sync
- lib/casual-tree.js — style-atelier shared 판(`animals` 함수 하나 더함 — 동물이 배경에 나오는 장소, 이 공방은 아직 안 씀). 계획기 출력(네 책 × 씨앗 둘) 앞뒤 같다
- lib/casual-tree-v2.js — 그대로: shared 판(도시 · 삼국지 · 원소 · 포켓몬)과 갈라진 뒤 쌓인 규칙이 이 공방 검사기(`tools/casual-tree-v2.py`)와 지시문 검사(뒷모습 돌아보기 손 줄)와 어긋나 sync 밖 — 옮기려면 검사기 · 검사를 같이
- AGENTS.md — `lib/casual-tree.js` 는 style-atelier `shared/` 에서만 고치고 `node shared/sync.cjs` 로 옮긴다
- prompt.html — casual-tree ?v=4

## 2026-11-23 · claude · 인상 열네 개 더함 — 섹시 · 도발 · 퇴폐 · 팜파탈 · 새침 · 도도 · 여우 · 몽환 · 신비 · 당당 · 냉미녀 · 수줍음 · 당찬 · 아련함
- lib/prompt-spec.js — 화풍공방 core v7 블록 다시 옮김(FACE_DESIGN.impression 에 열네 열쇠 — 이 공방은 얼굴 설계 표가 없어 지시문은 그대로). 사용자 2026-11-23 「인상중에 뭔가 섹시,도발, 퇴폐 느낌이 없네」 → 「다 넣어주고 공방 다 적용해줘. 설계 있는거에서도 옮겨주고」. prompt-spec ?v= 올림

## 2026-11-23 · claude · core v7 나이 문장 — 20대 초 youthful · 중반 young-adult · 후반 clear adult
- lib/prompt-spec.js — 화풍공방 core v7 블록 다시 옮김(나이 문장: 20대 초 youthful · 중반 young-adult · 후반 clear adult). prompt-spec ?v= 올림

## 2026-11-20 · claude · core v7 — 얼굴 낱말에서 크기 말을 빼고 모양 · 방향만
- 사용자 「이건 공통적으로 손볼 부분 같긴한데」 → 「이건 지금 고치자」 → 「옮겨주고」. style-atelier core/v7 — VOCAB_EN 얼굴 낱말(face_shape · eyes · brows · nose · lips 스물다섯)과 FACE_DESIGN.eye_size 에서 크기 말을 빼고, 이목구비 크기는 자연스러운 범위 · 차이는 눈꼬리 · 눈썹 곡선 · 입꼬리 · 턱선으로(예: square_soft · broad_soft · wide_smile · round_large). 도시 공방 해치 스팀펑크 시험에서 각진 얼굴 · 넓은 코 · 넓은 입 · 긴 아몬드 눈이 겹쳐 넓적하게 나왔다. 열쇠는 그대로 — 이 공방 lib/ 끝 core 블록을 node core/sync.cjs 로 v7 로 옮겼다(블록은 손으로 고치지 않는다). 이미 그린 그림은 그대로.

## 2026-11-20 · claude · 자세별 구도 제한 풀기 — 엎드리기 추천 · 카메라 높이 · 가슴 위 뒤 3/4
- 사용자 「엎드린 자세는 위에서 찍은거 밖에 안나오는거 같던데」 → 「구도제한 다 풀어주고, 다른 공방도 같이 적용해줘」. 엎드리기 추천이 「전신 · 정면」 하나라 세로 화면에서 늘 위에서 찍혔다.  
  data/casual-tree-v2.json — 엎드리기 추천 더함: lie_front_face(바닥 높이 · 가슴 위 · 얼굴 정면) · lie_front_side(바닥 높이 · 환경 컷 · 옆모습) · lie_front_top(바로 위에서). 카메라 floor(바닥 높이)는 서기 · 걷기도 받고(서면 올려다본다) 누운 자세 말을 더했다, top(바로 위에서)은 앉기 · 무릎 꿇기도 받는다 — 이 공방엔 floor · top 이 없어 새로 넣었다. 쪼그려 앉기는 가슴 위 컷도.  
  data/casual-tree.json — frame_rules.chest_up 의 no_orients 에서 뒤 3/4(rear_3q · three_quarter_back)을 뺐다(어깨 너머로 돌아보는 가슴 위 컷). 등 돌림 · 뒤 · 걸어가는 뒷모습은 그대로 막는다. tests/casual-tree.cjs 단언을 새 규칙으로.

## 2026-11-13 · claude · core v6 · 체형 두 열쇠(슬림 근육형 · 아담한 풍만형)
- lib/prompt-spec.js VOCAB_EN.body · data/book-design.json vocab.body — lean_toned · petite_voluptuous(삼국지에서 만든 글, core v6). 사용자 「공통으로 다 넣어주면 돼」 — 책 설계표 체형은 그대로(새 캐릭터부터). 체형을 자동으로 고르는 도구는 없다(book-design.py 는 검사만)
- lib/prompt-spec.js — core:v6 블록 · prompt.html ?v= 올림

## 2026-11-12 · claude · 검사 정리 — 겹친 검사 하나 지우고 반복 줄이기
- tests/core-sync.cjs — 지움. 화풍공방 tests/core.cjs 가 같은 core 블록 대조를 한다
- tests/casual-plan.cjs — 버전1(--v1 옛 길)은 다섯 권 × 씨앗 하나, 「안 쓴 값 먼저」 셈은 다섯 권(118초 → 27초)
- tests/casual-tree-v2.cjs — 랜덤 2000 · 바꾸기 1500 → 300 · 200(공방 공통 수), 들 것 없는 책 확인은 다섯 권 × 열 번(61~106초 → 10초)
- tests/header-layout.cjs — 크기 다섯 → 덮개 · PC · 낮은 가로 셋, 밀도 둘은 PC 에서만(94초 → 20초)
- tests/theme-screen.cjs — 테마 다섯은 서재에서만, 크기 다섯 → 덮개 · PC(55초 → 17초)
- tests/duel-screen.cjs — 크기 넷 → 휴대폰 가로 · PC(돌리면 세로까지 본다), 끝까지 두기는 가로에서만(80초 → 46초)
- tests/scene-motion.cjs — 9단계 크기 다섯 → 덮개 · PC(48초 → 35초)
- tests/bookshelf-screen.cjs — 크기 다섯은 첫 테마에서만 셋, 다른 테마는 PC 하나(펼치기 15번 → 5번). 그림 저장소 img/ 가 없는 곳에선 전처럼 실패
- tests/gallery-screen.cjs — 폭 넷 → 344 · 1440(21초 → 6초)
- AGENTS.md — 검사 목록 설명을 줄인 크기에 맞췄다(테마 여덟 → 다섯)
- 사용자 2026-11-12 「각 공방별로 필요없고 쓸데없이 시간만 잡아먹는 검사들 좀 없애줘.」 — 보는 것은 남기고 반복만 줄였다

## 2026-11-12 · claude · 서가 크게 보기에 즐겨찾기 하트
- dex.html — 크게 보기 위 띠에 하트(♡/♥ + 「즐겨찾기」, 원본 크기 앞, 좁은 화면은 쪽 수 줄에). 지금 넘겨 보는 그림 한 장을 담고 뺀다, 넘기면 그 그림의 상태. 칸 만들기를 `favEntry` 하나로 빼 상세 하트와 같이 쓴다(같은 a·key·sub·link ?book=&pic=). 알림은 위 띠 바로 밑(넘기기 단추와 안 겹친다), 저장이 막히면 상세와 같은 「못 담았어요」. CSS 는 dex.html 안이라 ?v= 올릴 것 없음
- tests/dex-favorites.cjs — 크게 보기 하트(344×882 터치): 44px · 넘침 · 원본 크기 단추와 같은 줄 높이, 칸 꼴이 상세와 같다, 넘기기 · 닫으면 상세 하트와 맞다, 알림 자리, 저장이 막힌 브라우저
- 사용자 2026-11-12 「크게보기에도 즐겨찾기 추가 다 해야돼. 지금까지 그게 없었어」

## 2026-11-12 · claude · 공방 지도의 문에서 넘어올 때 페이드
- index.html · dex.html · prompt.html · duel.html · run.html · mosaic.html · sprite.html — 머리(`<title>` 바로 아래)에 한 줄: `@view-transition { navigation: auto; }`(동작 줄이기면 꺼진다)와, 여기서 나갈 때는 전환을 그만두는 `pageswap` · 끊긴 전환의 콘솔 오류를 받아 두는 `pagereveal` 한 마디씩. 공방 지도(polos0117.github.io)의 대미궁에서 문을 누르면 이 페이지가 페이드로 들어온다 — 공방 안에서 쪽을 옮길 때는 전과 같다. 문서 간 전환을 모르는 브라우저도 전과 같다
- 사용자 2026-11-12 「각 공방 저장소에도 한 줄 넣고 VT_READY 에 더해줘」 — 약속은 공방 지도 README 「방에 들어가는 연출」

## 2026-11-11 · claude · core v5 블록
- core 블록 판만 v5(표식 red_lip 을 연하게) — 이 공방엔 표식 표가 없어 지시문 변화 없음

## 2026-11-11 · claude · 연출 줄 장식에서 흉갑 · 코르셋 빼기(감사 B1 일부)
- PRESENTATION(칸 꼴 1칸 Presentation): 「decorative metal or gold accents (trim, clasps, a breastplate or corset, jewelry)(금속 · 금 장식 — 테두리 · 잠금쇠 · 흉갑이나 코르셋 · 보석)」 → 「(trim, clasps, jewelry)(테두리 · 잠금쇠 · 보석)」 — 정장 · 비행복 · 한복 책에도 흉갑 · 코르셋이 붙고, 노출 줄의 「corset-like waist」 와 겹쳐 코르셋이 두 번 나온 책이 49권
- 화려함(glamorous · 고밀도 · 금속 장식 · 역광 · 대비)은 그대로 — 사용자 2026-11-11 「g1,b1은 일부만」. 폼 150 · 개방의 그 한 토막만. prompt.html prompt-spec ?v 올림, 검사 — 원래 깨진 둘 말고 통과

## 2026-11-11 · claude · 폼 초상 · 개방 지시문을 칸 꼴로(3단계)
- lib/prompt-book.js · lib/prompt-spec.js BOOK_SECTIONS — 새 인물 · 이어가기 · 개방 지시문을 화풍공방 core 칸 틀(CORE_FRAME — 삼국지 · 원소 · 게임과 같은 틀)의 머리말 + 다섯 칸으로 짓는다. 글은 줄 꼴 그대로 자리만 옮겼고 일상컷은 그대로
- 칸 대조 — 머리말: INPUT · OUTPUT · BOOK · SUBJECT · 따옴표 읽는 법 / 1 STYLE: STYLE · STYLE REFERENCE · PRESENTATION / 2 CHARACTER: 첨부 그림의 그 사람 · AGE · FACE · SILHOUETTE(→ Body and hair) · IDENTITY · EXPRESSION · MOTIFS · ANATOMY(→ Proportions) · BODY · 해부 줄 / 3 COSTUME — 단계: FORM(→ Costume) · FORM NOTE · MATERIAL · GARMENT · 실루엣 palette(→ Colours) · EXPOSURE / 4 SCENE: STANCE(→ Pose, 낮은 카메라 글 그대로) · LOOK-BACK · HANDS · 빛(→ Light 한 줄) · 구도 · SCENE NOTE · NOTE / 5 CONSTRAINTS: ONE FIGURE ONLY · SOURCE ONLY · HOLD BACK · FINAL CHECK · Avoid
- 바뀐 글 — 줄 머리(대문자 머리는 첫 글자만 대문자), 「No …」 나열(한 사람 줄 · 비율 줄 · 계통 풀이 · 옛 화풍 판 글) → Avoid, 옛 줄 이름(FORM · FACE · STANCE)을 가리키던 말 일곱 곳 → 자리 말, core 해부 줄과 글자 그대로 겹치는 몸 · 손 마디 빼기, 빛 줄 하나. 글을 나눈 한 곳: 개방의 「Keep her face, hair, body, costume, camera, framing and subject scale.」 → 2칸 「Keep her face, hair and body.」 · 3칸 「keep her costume.」 · 4칸 「keep her camera, framing and subject scale.」(3칸이 비지 않게, 뜻 그대로)
- 켜는 곳 — data/style.json 꼭대기 sections: true(false 면 줄 꼴, 판에 sections: false 면 그 판만). lib/prompt-ui.js · tools/prompt-pack.cjs 가 같은 스위치(sectionsOn)
- 검사 — tests/prompt-sections.cjs(새로): 쉰 권 × 세 단계 × 세 갈래 450장 + 변주 50장이 여섯 덩어리 · 칸 머리 = CORE_FRAME · 2칸 끝 해부 줄 · 빛 줄 하나 · Avoid 맨 끝 · 옛 줄 이름 없음 · 줄 꼴과 마디마다 견줘 잃은 마디 0 · 새로 쓴 글 0(달라진 마디는 검사 안 CHANGED 표). prompt-book · prompt-screen · prompt-pack-screen 은 칸 꼴 기준으로, 줄 꼴은 스위치 끈 판으로 계속 본다
- IMAGE_RULES.md 2절 칸 꼴 단락 · docs/ART_STYLE.md 한 줄 · AGENTS.md 검사 줄 · lib/words.js(얼굴 줄 이름) · prompt.html ?v=(prompt-spec 32 · prompt-book 12 · prompt-ui 5 · words 26, words 를 싣는 다른 화면도 26)
- 사용자 2026-11-11 「초안 없이 다 진행해줘」(3단계 — 칸 꼴 통일)

## 2026-11-11 · claude · core v4 블록
- core 블록 판을 v4 로 — 칸 꼴 틀(CORE_FRAME)이 같이 오지만 이 공방 지시문은 아직 제 구조라 바뀐 것 없음. 칸 꼴로 옮길 땐 대조표 초안 먼저(사용자 2026-11-11 3단계)

## 2026-11-11 · claude · core v3 — 각진 얼굴 · 웃는 입 글
- square_soft 「softly squared face with a rounded jaw」, wide_smile 「a wide mouth with softly upturned corners」(감사 B4). 폼 지시문 400개 중 57개 FACE 줄만 바뀜
- 사용자 2026-11-11 「정리하는 김에 깔끔하게 하는게 낫지?」
- prompt.html ?v=30

## 2026-11-11 · claude · core v2 — 긴 얼굴 글
- face_shape.long 「long face」 → 「gently long oval face」(감사 B4 · X9). 폼 지시문 400개 중 27개 FACE 줄만 바뀜
- 사용자 2026-11-11 「넣어주고」(원소 금 시험 두 쌍)
- prompt.html ?v=29

## 2026-11-11 · claude · 표정 표를 공방 공통 글(core v1)로
- lib/prompt-spec.js 끝에 화풍공방 core/v1 블록 — 표정 표 32개가 공통 글(삼국지 11-03 순화본)로. VOCAB_EN 공통 열쇠 42개는 이미 같아 그대로
- 사용자 2026-11-11 「프롬포트 … 문구관리를 하나의 공방에서」 → 「응 1번부터 진행해줘」
- 폼 지시문 400개 중 250개에서 EXPRESSION 줄만 바뀜(예: 코스모스 발단 「one brow raised higher, head tilted, eyes wide…」 → 「one brow slightly raised, attentive eyes」)
- tests/prompt-book.cjs 「soft smile 없음」 검사는 표정 줄 밖에서만(soft_smile 표정 글 자체에 들어가서), 새 tests/core-sync.cjs, prompt.html ?v=28

## 2026-11-03 · claude · 일상컷 얼굴 · 화풍은 첨부 그림에 맡긴다
- lib/prompt-book.js — 일상컷 지시문 끝에서 refLock: 화풍 문장 → 「STYLE: keep the attached image's rendering exactly …」, 나이 줄 → 「FACE: exactly the face of the attached image …」(없으면 CHARACTER 밑에), 표정 줄 끝에 「눈썹 · 눈꺼풀 · 입꼬리로만」, FINAL CHECK 줄 뺌. 사용자 「일상컷 저거 너무 이상해」 → 「이제 좀 낫네」 → 「응 다 적용해줘」 — 화풍 · 얼굴 문장을 새로 주면 GPT 세션이 첨부 그림의 얼굴을 다시 그렸다(헬륨 메카 일상)
- tests — 일상컷 화풍 · 얼굴 · 표정 줄 검사로 바꾸고 일상컷 낱말 상한을 올렸다
- IMAGE_RULES.md — 일상컷 규칙 한 줄
## 2026-11-03 · gpt · 마션 그림 등록과 색인
- data/img.json — 마션 폼 3장·개방 3장·일상 5장 자동 등록 확인.
- data/art-index.json · data/art-similar.json — 마션 썸네일 11장의 특징을 더하고 525장 기준 닮은 그림 목록을 재계산. 기존 514장 계산 결과 일치 및 목록 검사 통과.
- 그림·생성 기록은 book-atelier-img의 records/the_martian. 화풍의 실사 편향·종이 필기 흔적·전개 개방의 안전 재계획에 따른 구도 변경을 QA 미달로 기록. 일상4는 노출 보통으로 낮춤.

## 2026-11-03 · gpt · 해리 포터 결말 두 컷의 왼손 방향 수정
- book-atelier-img의 harry_potter_stone 결말·결말 개방 — 인물 기준 왼손에 오른손처럼 배치됐던 엄지와 네 손가락을 바로잡았다. 엄지는 화면 왼쪽·몸 안쪽, 새끼손가락은 화면 오른쪽이며 다섯 손가락과 손목 연결을 검수했다.
- records/harry_potter_stone/ — 사용자 수정 요청·편집 프롬프트·수정 전후 원본 서명·검수 기록을 보존했다. 이전 검수는 손가락 수만 확인하고 엄지 방향 오류를 놓쳤음을 기록했다.
- data/art-index.json · data/art-similar.json — 자동 갱신된 두 썸네일의 특징을 다시 계산하고 닮은 그림 목록을 갱신했다. 다른 그림의 특징은 보존했다.

## 2026-11-03 · gpt · 해리 포터와 마법사의 돌 그림 11장
- book-atelier-img의 harry_potter_stone — 폼 3장·개방 3장·트리 버전2 일상 5장을 추가했다. 발단을 정본으로 고정하고 각 폼을 개방의 기준으로 첨부했다.
- records/harry_potter_stone/ — 프롬프트·선택값·일상 계획·원본 서명·첨부 기준·검수를 기록했다. 일상1·2의 넓어진 크롭, 일상5의 책 소지와 시선 차이는 검수 실패로 보존했다. 일상5의 PROP 책 안기와 OUTPUT 책 소지 금지가 충돌한다.
- data/img.json — 자동 썸네일 및 그림 등록 워크플로를 확인했다.
- data/art-index.json · data/art-similar.json — 기존 그림 특징을 보존하고 자동 썸네일에서 새 11장의 특징과 전체 닮은 그림 목록을 갱신했다. Rust 실행 환경이 없어 기존 art-core 호환 계산기를 재사용하고 기존 특징·유사도와 대조했다.

## 2026-11-03 · gpt · 삼국지 그림 11장
- book-atelier-img의 삼국지 — 도원결의·적벽·오장원의 폼 3장과 개방 3장, 트리 버전2 일상 5장을 생성해 추가했다. 첫 발단 그림을 정본으로 고정하고 각 폼을 개방의 기준으로 썼다.
- records/three_kingdoms/ — 생성기 지시문·선택값, 일상 계획, 첨부 기준, 원본 서명과 팔·손·구도 검수를 기록했다. 전개 및 전개 개방의 표정, 일상4의 시대 의상·크롭, 일상5의 몸 방향 차이는 검수 실패로 보존했다.
- data/img.json — 자동 썸네일 작업 성공과 그림 11장의 자동 도감 등록을 확인했다.
- data/art-index.json · data/art-similar.json — 기존 492장 특징을 보존하며 자동 썸네일에서 새 11장의 특징을 계산하고 503장 전체의 닮은 그림을 갱신했다. 기존 유사도 3936칸과 참고 그림의 특징 계산 일치를 확인했다.

## 2026-11-03 · gpt · 장자 일상1 새 구도 재생성
- book-atelier-img의 장자 일상1 — 사용자가 이전 왼팔 보정 구도를 거절해 정면 3/4 시점에서 양팔꿈치를 좌우로 벌린 머리 말리기 자세로 다시 생성했다. 두 팔의 어깨·상완·팔꿈치·손목 연결을 확인했다.
- records/zhuangzi/casual1-ui.json · casual1-import.json · casual-plan.json — 새 구도와 사용자 지정 1번 칸, 생성·검수 기록을 반영하고 이전 계획·기록을 revisions에 보존했다.
- data/art-index.json · data/art-similar.json — 일상1 특징을 교체하고 기존 492장 전체의 유사도를 다시 계산했다.

## 2026-11-03 · gpt · 장자 일상1 왼팔 연결 수정
- book-atelier-img의 장자 일상1 — 사용자가 지적한 끊어진 왼팔 상완과 소매를 어깨·팔꿈치·손목으로 자연스럽게 연결했다. 얼굴·복장·머리 말리는 동작과 온천 배경을 유지했다.
- records/zhuangzi/casual1-ui.json · casual1-import.json — 수정 요청과 생성기 추가 연출, 첨부 원본 서명 및 검수를 기록하고 이전 기록을 revisions에 보존했다.
- data/art-index.json · data/art-similar.json — 수정된 한 장의 특징을 갱신하고 492장의 닮은 그림을 다시 계산했다. 기존 Rust 점수 3936칸과 계산 결과가 일치함을 확인했다.

## 2026-11-02 · gpt · 장자 그림 11장
- 장자의 발단·전개·결말과 개방 6장, 일상 5장을 생성하고 그림 저장소에 지시문·인물 기준·검수·필터 거절 및 노출 조정 기록을 반영했다.
- data/art-index.json · data/art-similar.json — 기존 481장 색인을 보존하며 장자 11장을 더하고 닮은 그림을 다시 계산했다. 썸네일 자동 생성과 data/img.json 자동 등록을 확인했다.
- 검수: 전개의 표주박·자세, 전개 개방의 서 있는 자세, 일상1의 추가 표주박, 일상2의 상체 자세, 일상3의 크롭·시대 의상 차이를 기록했다. 일상1은 필터 거절 후 노출을 보통으로 낮췄다.

## 2026-11-02 · gpt · 피터 팬 그림 11장
- 피터 팬의 발단·전개·결말과 개방 6장, 일상 5장을 생성하고 그림 저장소에 지시문·첨부 기준·검수·필터 재시도 기록을 함께 반영했다.
- data/art-index.json · data/art-similar.json — 기존 470장의 색인을 보존하며 피터 팬 11장을 더하고 닮은 그림을 다시 계산했다.
- 검수: 전개 개방 자세 변경, 발단 개방의 요정 형상, 일상1 의상 형태·무늬, 일상3·4 크롭 및 일상5 시대 의상 차이를 기록했다.

## 2026-11-02 · gpt · 오페라의 유령 일상5 새 계획 완료
- 오페라의 유령 일상5 — 사용자 재시도 요청에 따라 계획기 seed 627050003으로 1880년대 파리 북클럽 거실·드레스·탁자 위 책장 넘기기 옆모습 전신컷을 생성. 1024×1536 WebP 및 UI·원본 해시·검수·새 계획 기록 추가, 자동 썸네일 및 도감 등록 확인. 기존 10장과 이전 거절 기록 보존.
- records/phantom_of_the_opera/casual5-import.json(그림 저장소) — 정본 팔레트 전이, 장미 모티프·책장의 글자 형태·완전 옆면과의 차이를 qa.passed=false로 기록.
- data/art-index.json · data/art-similar.json — 기존 469장 특징을 보존하고 이번 자동 썸네일 1장을 추가해 470장으로 갱신. 기존 닮음 점수 3,752칸 일치와 최종 닮은 그림 검사 통과.
- records/automation/claims/phantom_of_the_opera.json(그림 저장소) — 사용자 요청으로 이전 중단을 해제하고 일상 5장 등록 후 재시도 작업 완료 처리. GitHub 연결로 강제 갱신 없이 main 반영.

## 2026-11-02 · gpt · 오페라의 유령 10장 등록·색인 및 일상5 중단
- 오페라의 유령 — 폼 3장·개방 3장·일상 4장, 1024×1536 WebP 10장과 생성기 UI·원본 SHA·검수 기록을 그림 저장소에 추가. 자동 썸네일 및 도감 10장 등록 확인.
- records/phantom_of_the_opera/*(그림 저장소) — 정본의 웨이브, 거울 반사, 표정·시선·손 좌우·크롭·의상 및 추가 장미 모티프 등 계획 차이를 qa.passed=false로 보존. 일상1은 같은 지시문 재시도 성공. 일상5는 원 계획 및 계획기 한 번 변경 모두 bold 두 번→moderate→low에서 안전 거절되어 미완료·blocked로 기록.
- data/art-index.json · data/art-similar.json — 기존 459장 특징을 보존하고 이번 자동 썸네일 10장을 더해 469장으로 갱신. 기존 Rust 특징·닮음 실행 파일을 재사용하고 기존 점수 3,672칸 일치 확인.
- main 반영 — Git CLI 쓰기 인증 부재로 연결된 GitHub 도구에서 강제 갱신 없는 fast-forward로 반영. 기존 이미지·다른 worktree 변경·이력 보존.

## 2026-11-02 · gpt · 서유기 11장 등록·색인
- 서유기 — 폼 3장·개방 3장·일상 5장, 1024×1536 WebP와 생성기 UI·정확한 지시문·해시·검수 기록을 그림 저장소에 추가. 자동 썸네일 성공 및 도감 11장 등록 확인.
- records/journey_to_the_west/*-import.json(그림 저장소) — 복식·표정·시대·프레이밍·시선·추가 소품 등 계획과 다른 점을 qa.passed=false로 보존. 일상1은 안전 거절 뒤 과감 2회·보통 1회·적게 1회 순서로 생성했고 낮춘 설정과 실제 노출의 차이도 기록.
- data/art-index.json · data/art-similar.json — 기존 448장 특징을 보존하고 실제 자동 썸네일 11장을 더해 459장으로 갱신. 기존 art-core Rust 실행 파일을 재사용했고 기존 닮은 그림 3,584칸의 점수 일치를 확인.
- main 반영 — Git CLI 쓰기 인증 부재로 연결된 GitHub 도구의 일반 fast-forward를 사용. 기존 파일·이력·다른 worktree 변경을 보존.

## 2026-11-02 · gpt · 냉정과 열정 사이 11장 등록·색인
- data/book-design.json — 발단의 책 휴대 묘사를 코트 안감의 제본 재료로 바꾸고 양팔 자세를 명확히 했다.
- 냉정과 열정 사이 — 폼 3장·개방 3장·일상 5장과 정확한 지시문·검수·재시도 기록을 반영. 썸네일·자동 등록 성공 확인. 손 좌우·시선·추가 소품 등 차이는 qa.passed=false로 보존했으며 일상2는 노출 보통으로 생성했다.
- data/art-index.json · data/art-similar.json — 기존 437장 특징을 보존하고 새 썸네일 11장으로 448장 갱신. art-core를 rustc로 실행했으며 기존 닮은 그림 3,496칸 점수가 모두 일치함을 확인.
- main 반영 — Git CLI 인증 부재로 연결된 GitHub 도구를 사용해 기존 이력을 보존하는 fast-forward로 반영했다.

## 2026-11-02 · gpt · 왕의 귀환 그림 등록·색인
- 왕의 귀환 — 폼 3장·개방 3장·일상 5장, 1024×1536 WebP와 정확한 지시문·UI·검수·재시도 기록을 그림 저장소에 반영. 썸네일 Actions 성공·자동 등록 11장 확인.
- data/art-index.json · data/art-similar.json — 기존 426장 특징을 보존하고 새 썸네일 11장으로 437장 갱신. Cargo가 없어 기존 art-core 대응 C++ 계산기를 재사용했으며 기존 닮은 그림 3,408칸의 점수가 모두 일치함을 확인.
- 검수 — 실사 쪽 화풍, 일부 크롭·손 방향·가림, 결말 개방의 검→횃불, 일상5의 책 소품과 금지문 충돌을 실패로 기록. 자동 세션 규칙에 따라 재생성하지 않고 보존·등록. 일상1·4는 안전 거절 뒤 각 한 번 계획 변경했고 일상4는 low로 생성.

## 2026-11-02 · gpt · 두 개의 탑 그림 등록·색인
- 두 개의 탑 — 폼 3장·개방 3장·일상 5장, 1024×1536 WebP와 생성기·검수 기록을 그림 저장소에 반영. 자동 등록 11장 확인.
- data/art-index.json · data/art-similar.json — 기존 415장 특징을 보존하고 새 썸네일 11장을 더해 426장으로 갱신. 이 환경에는 Cargo가 없어 art-core의 계산을 임시 C++ 도구로 동일하게 수행했고, 기존 닮은 그림 3,320칸의 점수가 모두 일치함을 확인.
- 검수 편차는 records/two_towers/*-import.json에 기록. 전개 개방의 손 자세 변경, 일상4의 책 소지·의상 충돌, 일상 프레이밍·손 좌우 차이를 통과로 바꾸지 않음.


## 2026-11-02 · claude · 공용 트리 모듈 복사 — 코스튬 컷의 안 쓰는 프레이밍 칸
- lib/casual-tree.js · lib/casual-tree-v2.js — 공용 트리 모듈(game 원본)을 그대로 복사. 표에 costume_required.not_frames 가 있으면 그 옷 계열 컷에 그 프레이밍을 안 쓴다(이유 code costume). 이 공방 표엔 그 칸이 없어 동작은 그대로
- tools/casual-tree.py — 같이 복사(코스튬 칸이 있을 때만 보는 검사)

## 2026-11-02 · claude · 책 열 번째 다섯 권 — 피터 팬·장자·삼국지·해리 포터와 마법사의 돌·마션
- data/book-design.json — 다섯 권 설계표(쉰 권). 사용자 「삼국지, 해리포터와 마법사의 돌, 마션 이렇게 넣어줘」 + 앞서 고른 피터 팬·장자. 삼국지는 비극(비극 여섯, 과학 넷, 나머지 다섯씩). 새 재료·자세·색 다섯씩. 피터 팬 해외 보호(영국 GOSH)·해리 포터·마션은 생존 작가 — 따라 하지 않을 각색(디즈니 튜닉·팅커벨, 영화 교복·안경, 영화 우주복)을 적었다
- lib/duel.js · data/duel.json · lib/words.js · lib/duel-ui.js — 다섯 권 결투 규칙(요정 가루 · 소요유 · 맹세 · 의심과 단서 · 테이프와 감자), 판 위 「의심」 깃발. 3,000판에서 쉰 권 모두 42~59%, 선공 44.5%. 마션 처음 62.1% → 테이프 하나, 오페라의 유령 60.5% → 5번 박스 −1
- lib/prompt-spec.js · lib/book-frame.js — 새 재료·자세·색의 영어와 서가 틀 색
- tests/duel.cjs — 다섯 권 규칙 검사(피터 팬은 떠나도 패배로 안 센다, 해리 포터의 의심은 한 피해에 한 번)
- docs/DUEL_DESIGN.md · docs/GAME_CONCEPT.md · docs/RUN_DESIGN.md · AGENTS.md · tests/casual-plan.cjs — 4절 표 · 5절 균형 표 · 9-9 · 권수
- 화면 words.js ?v=25 · duel.js ?v=8 · duel-ui.js ?v=6 · book-frame.js ?v=7 · prompt-spec.js ?v=27

## 2026-11-02 · claude · 책 아홉 번째 다섯 권 — 두 개의 탑·왕의 귀환·냉정과 열정 사이·서유기·오페라의 유령
- data/book-design.json — 다섯 권 설계표(마흔다섯 권). 반지의 제왕 2부·3부를 따로, 겐지 이야기 대신 냉정과 열정 사이(사용자 「겐지 이야기는 냉정과 열정사이로 바꿔줘」). 새 재료·자세·색 다섯씩. 톨킨 둘 · 냉정과 열정 사이는 보호 중 — 따라 하지 않을 각색(영화 의상·배우 얼굴·두오모 구도)을 적었다. 오페라의 유령은 만료지만 뮤지컬의 반쪽 흰 가면·장미를 각색 칸에 적어 막는다(원작은 얼굴 전체 검은 가면)
- lib/duel.js · data/duel.json · lib/words.js — 다섯 권 결투 규칙(길 · 상처 · 약속 · 소란 · 가면). 3,000판에서 마흔다섯 권 모두 42~58%, 선공 46.2%. 왕의 귀환 처음 60.4% → 상처 셋까지 · 봉화는 다른 아군만, 서유기 처음 59.1% → 소란 둘까지
- lib/prompt-spec.js · lib/book-frame.js — 새 재료·자세·색의 영어와 서가 틀 색
- tests/duel.cjs — 다섯 권 규칙 검사(오페라의 유령은 숨은 동안 치지도 맞지도 않는다, 냉정과 열정 사이는 전개에만 되살린다)
- docs/DUEL_DESIGN.md · docs/GAME_CONCEPT.md · docs/RUN_DESIGN.md · AGENTS.md · tests/casual-plan.cjs — 4절 표 · 5절 균형 표 · 9-8 · 장편 나누기(반지의 제왕 세 권) · 권수
- 화면 words.js ?v=24 · duel.js ?v=7 · book-frame.js ?v=6 · prompt-spec.js ?v=26

## 2026-11-02 · claude · 반지의 제왕을 1부 「반지 원정대」 로 — 두 개의 탑 · 왕의 귀환은 따로 책
- data/book-design.json — 열쇠 lord_of_the_rings 는 그대로(올린 그림 이름이 안 깨진다), 제목 「반지의 제왕: 반지 원정대」 · 범위 1부(1954)만. 결말 폼 · 개방을 회색 항구(3부 끝) → 아몬 헨 · 라우로스 강가에서 홀로 배를 띄우는 1부 끝으로, 결말 목소리 · 답 · 지역 · 장면 카드(톰 봄바딜의 숲 · 깊은골의 회의 · 로스로리엔의 거울)도 1부로. 사용자 「반지의 제왕 추가할 때 부제목 별로 나눌걸 그랬네」 → 「A안으로 진행」
- lib/words.js · lib/duel.js · docs/DUEL_DESIGN.md · docs/GAME_CONCEPT.md — 결말 규칙 말 「반지를 던진다」 → 「홀로 배를 띄운다 — 가장 센 상대를 끌고 내려간다」(효과 · 수는 그대로). 화면 words.js ?v=23
- 그림: 결말 폼 · 결말 개방 두 장은 새 결말로 다시 그린다(옛 sha256 은 그림 저장소 records/lord_of_the_rings/replacement.json)

## 2026-11-02 · gpt · 별의 전령 이미지 11장 등록
- data/img.json — 폼 3장·개방 3장·트리 v2 일상 5장 자동 등록을 확인했다.
- data/art-index.json · data/art-similar.json — 새 썸네일 11장의 특징을 art-core로 계산하고 기존 색인을 보존해 닮은 그림 목록을 다시 만들었다. 환경에 cargo가 없어 rustc로 같은 코어를 실행했다.
- 생성·검수 기록은 book-atelier-img의 records/sidereus_nuncius/에 남겼다. 전개·전개 개방의 책 소지, 결말 개방의 위성 개수와 일부 일상 구도·손·모티프 차이는 QA 실패로 기록하고 자동화 규칙에 따라 재생성 없이 등록했다.

## 2026-11-02 · gpt · 신곡 11장 등록·그림 색인 갱신
- data/img.json — 그림 등록 워크플로가 발단·전개·결말과 각 개방 3장, 일상 5장을 자동 등록했다.
- data/art-index.json · data/art-similar.json — 기존 393개 특징을 보존하고 자동 썸네일 11개의 Rust art-core 특징과 닮은 그림을 갱신했다. 임시 FFI로 기존 유사도 점수 전체와 대조했으며, 구형 rustc를 위해 사용하지 않는 matcher의 Option 문법만 호환 표기로 바꿨다. 저장소 소스는 바꾸지 않았다.
- 이미지 저장소 records/divine_comedy/ — 생성기 지시문·트리 버전2 계획·원본 해시·AI 검수를 보존했다. 일상3은 같은 지시문 재시도 한 번으로 생성됐다. 사실적인 화풍, 발단 개방의 배경 인물, 일상 구도·손 좌우·시대 표현 등 계획 불일치는 미통과로 기록하고 자동 규칙대로 재생성 없이 등록했다.

## 2026-11-01 · gpt · 우리들 11장 등록·그림 색인 갱신
- data/img.json — 그림 등록 워크플로가 발단·전개·결말과 개방 3장, 일상 5장을 등록했다.
- data/art-index.json · data/art-similar.json — 기존 항목을 보존하고 우리들 11장의 자동 썸네일 특징과 닮은 그림을 갱신했다. Cargo가 없어 기존 C float32 대응 계산을 재사용하고 기존 유사도 점수 전체와 대조했다.
- 이미지 저장소 records/we/ — 생성기 지시문 설정·트리 버전2 계획·원본 해시·검수·필터 재시도 이력을 보존했다. 일상2는 노출 보통으로 낮췄고 일상4는 최저 노출까지 차단되어 한 번 재계획했다. 결말의 개방 연출 선반영, 일상 구도·손 좌우·신발 여백 차이는 미통과로 기록해 자동 규칙대로 등록했다.

## 2026-11-01 · gpt · 월장석 11장 등록·그림 색인 갱신
- data/img.json — 그림 등록 워크플로가 폼 3·개방 3·일상 5장을 등록했다.
- data/art-index.json · data/art-similar.json — 기존 색인을 보존하고 월장석 11장의 썸네일 특징·유사 이미지 목록을 추가했다. Cargo가 없어 기존에 검증한 C float32 대응 계산을 재사용하고 기존 유사도 점수 전체와 대조했다.
- 이미지 저장소 records/moonstone/ — 생성기 원문·트리 버전2 계획·원본 해시·컷별 검수를 보존했다. 의상 차별화 부족, 결말 개방 손 자세, 일상2 의상 등 계획과 다른 점은 미통과로 기록하고 자동 규칙에 따라 재생성하지 않았다.

## 2026-11-01 · gpt · 맥베스 그림 등록
- 맥베스 폼 3장·개방 3장·일상 5장의 생성 설정과 AI 검수 기록을 그림 저장소에 추가했다.
- data/img.json — 자동 등록 11장을 확인했다.
- data/art-index.json·data/art-similar.json — 기존 항목을 보존하며 맥베스의 색인과 닮은 그림을 갱신했다.

## 2026-11-01 · claude · 책 다섯 권 더 — 맥베스·월장석·우리들·신곡·별의 전령
- data/book-design.json — 여덟 번째 다섯 권 설계표: 비극·추리·SF·사상·과학에 네 번째 책(이제 열 장르에 네 권씩, 마흔 권). 지역 처음 넷 — 스코틀랜드 고지대·인도 신전과 요크셔 해안·유리 미래 도시·저승. 정한 말 열다섯(재료 prophecy_tartan·testimony_folios·glass_timetable·canto_scrolls·lens_sketches, 자세 dagger_reach·moonlit_gem·ranks_halt·lantern_descent·telescope_sight, 팔레트 heath_crown·moon_saffron·glass_verdant·inferno_starlight·lunar_brass). 폼 표정 단계마다 다르게, 얼굴은 어느 책과도 2+ 다르게, 폼 지시문 충돌 0(상징이 개방 장면과 겹친 것 · 복식 구조 말이 빠진 것 고침). 다섯 권 모두 한국·해외 보호가 끝난 책. 사용자 「추천 조합으로 진행해줘」
- lib/prompt-spec.js · lib/book-frame.js — 새 정한 말의 영어, 책 틀 색 다섯
- lib/duel.js — `BOOK` 에 효과 다섯: 맥베스 예언 셋·칠 때 예언으로 +2·닫으면 힘 +2·결말에 예언으로 피해를 막고 없으면 +1, 월장석 증언(셋까지)·칠 때 표적 덧힘 1 을 가져옴·결말에 증언마다 센 상대 −2, 우리들 번호(판 위 아군 수)·전개에 아군 피해 −2·결말에 남은 번호마다 약한 아군 +2, 신곡 칠 때 죄(셋까지)·장 끝에 죄만큼 깎음·전개 힘 +1(셋까지)·결말 아군 모두 +1, 별의 전령 관측(방패 없음)·전개 내 턴마다 관측·결말 관측마다 +2(넷까지). 새 갈고리는 없다
- data/duel.json — 새 다섯 권의 수. 3,000판에서 마흔 권 모두 43~59%, 선공 45.5%(보정 +5 그대로). 신곡은 처음 61.0% → 천국의 빛 +2 → +1(56.7%)
- lib/words.js · lib/duel-ui.js — 규칙 기록 말 열여섯, 판 위 깃발 「죄 n」·「관측」. 화면들의 words.js ?v=22, duel.js ?v=6, duel-ui.js ?v=5, book-frame.js ?v=5, prompt-spec.js ?v=25
- tests/duel.cjs — 새 다섯 권 규칙 확인 21가지. tests/prompt-book.cjs — 버전2 일상컷 낱말 한도를 900 → 800 으로 되돌림(뒷모습 팔 줄을 뺀 뒤 가장 긴 것 785)
- docs/DUEL_DESIGN.md · docs/GAME_CONCEPT.md · docs/RUN_DESIGN.md · AGENTS.md · tests/casual-plan.cjs — 4절 표에 다섯 줄, 5절 균형을 마흔 권으로 다시, 9-7절 여덟 번째 다섯 권, "서른다섯 권" → "마흔 권"

## 2026-11-01 · gpt · 허생전 발단 개방을 팔 수정본 기준으로 재생성
- book-atelier-img/img/heo_saeng_begin_open_literary_fantasy_f.webp — 팔을 복원한 현재 발단을 첨부해 인물·얼굴·양팔·의상·전신 카메라를 고정하고 비 새는 오두막·책 더미·빈 쌀독의 개방 배경을 다시 만들었다.
- book-atelier-img/records/heo_saeng/repairs/2026-11-01-begin-open/ — 사용자 지시, 기준 발단 해시, 교체 전후 해시, 생성기 명장면 세부 요청·UI 상태, 양팔 유지 검수 기록을 보존했다. 이전 개방 이미지와 기록은 Git 이력에 남는다.
- data/art-index.json · data/art-similar.json — 자동 썸네일로 발단 개방 한 장의 특징과 전체 닮은 그림 순위를 갱신했다. 나머지 359장 특징은 보존했다. Cargo 없는 환경의 기존 C float32 변환을 사용하고 기존 점수 2880개 일치를 확인했다.

## 2026-11-01 · claude · 「난간에서 돌아보기」 빼기 — 뒷모습으로 돌아보며 얼굴 · 머리에 손 안 대기
- data/casual-tree-v2.json — 자세 추천 rail_lookback(뒤 3/4 · 어깨 너머 · 오른손 난간 · 왼손 머리 넘기기)을 뺐다. 좌우 · 팔 줄을 적은 시험 세 장도 사용자가 「아니 지금도 이상해. 그냥 지금 구도는 갈래에서 없애줘」
- lib/casual-tree-v2.js(공용) — 몸이 뒤쪽(far)이고 머리가 어깨 너머(look_back)면 얼굴 · 머리에 대는 손(zone face)을 못 고른다(why lookback — 화면 · 랜덤 · 계획기가 같이 막는다). backLook 은 팔 줄 없이 왼쪽 어깨 · 손의 화면 쪽만. 예전 기록의 그 손은 다시 검사(repair)가 비운다
- tools/casual-tree-v2.py — 추천이 그 조합이면 건다
- lib/words.js — 못 고르는 까닭 낱말 lookback. 생성기 캐시 번호 올림


## 2026-11-01 · gpt · 허생전 발단·일상1 팔 연결 수정
- book-atelier-img/img/heo_saeng_begin_literary_fantasy_f.webp — 화면 왼쪽 오른손의 갓끈 동작을 유지하고, 화면 오른쪽 소매에서 이어지는 왼팔·손목·빈손을 복원했다. 얼굴·머리·의상·배경·전신 구도는 유지했다.
- book-atelier-img/img/heo_saeng_literary_fantasy_f_casual1.webp — 양팔이 각 어깨에서 이어지도록 복원하고 오른손(뒷모습의 화면 오른쪽)으로 등불을 자연스럽게 잡게 했다. 화면 왼쪽 왼팔은 빈손으로 내리며 옛 등불 손을 제거했다.
- book-atelier-img/records/heo_saeng/repairs/2026-11-01-arms/ — 사용자 지시·수정 전후 해시·생성기 추가 요청과 UI 상태·수정본 검수를 보존했다. 이전 검수에서 누락 팔을 가려진 팔로 판단한 오류를 정정했다. 이전 이미지와 기록은 Git 이력에 남는다.
- data/art-index.json · data/art-similar.json — 자동 재생성된 실제 썸네일로 대상 두 장의 특징과 전체 닮은 그림 순위를 갱신했다. 나머지 358장 특징은 보존했다. Cargo 없는 환경의 기존 C float32 변환을 쓰고 변경 전 닮은 그림 점수 2880개가 모두 일치함을 확인했다.

## 2026-11-01 · gpt · 허생전 그림 열한 장 등록
- book-atelier-img — 발단·전개·결말 폼 셋, 개방 셋, 트리 버전2 일상 다섯을 1024×1536 WebP로 추가했다. 생성기 UI 설정·프롬프트 해시·원본 및 변환 해시·AI 검수 기록을 records/heo_saeng/에 보존했다. 화풍은 literary_fantasy v7, 정본은 발단이다.
- records/heo_saeng/*-import.json(그림 저장소) — 현대 남산 탑·혼합 건축, 결말의 은 꾸러미 동작, 일상컷 손 좌우·크롭·시대 각색·의상 재료 불일치 등 관찰한 문제를 검수 실패로 기록했다. GPT 작업 규칙대로 임의 재생성 없이 올렸다.
- data/img.json — 자동 그림 등록으로 새 열한 장과 등록일이 추가됐다. 기존 항목과 날짜는 보존했다.
- data/art-index.json · data/art-similar.json — 기존 색인 특징을 보존하고 새 열한 장의 실제 워크플로 썸네일 특징과 전체 닮은 그림 순위를 갱신했다. Cargo가 없는 환경이라 기존 C float32 변환을 사용하고 기존 닮은 그림 점수 2792개가 모두 일치함을 확인했다.

## 2026-11-01 · claude · 뒷모습 돌아보기 — 돌아보는 어깨 · 손의 화면 쪽 · 얼굴 손의 팔
- lib/casual-tree-v2.js(공용, game 원본 · book · element · pkm 같은 파일) — backLook: 몸이 뒤쪽(far)이고 머리가 어깨 너머(look_back)면 돌아보는 어깨를 얼굴에 닿는 손(zone face)의 쪽으로(없으면 왼쪽) 정하고, 손 줄에 붙일 화면 쪽 말과 얼굴 손의 팔 줄을 준다. 「어깨 너머」 만 적으니 모델이 아무 쪽으로 돌렸고 뒷모습에서 「her own right hand」 를 자주 뒤집어, 얼굴 쪽과 반대 팔이 귀를 만지려 머리 뒤를 가로질렀다(element 「난간에서 돌아보기」 — 사용자 「지속적으로 뒷태에서 머리 만지는 컷이 팔 구조 해석이 잘못됐는지」). 시험 세 장(o-blood 메카 일상1 두 번 · c 판타지 일상1)에서 팔이 같은 쪽 어깨에서 올라갔다
- tests/prompt-book.cjs — 버전2 일상컷 낱말 한도 800 → 900(이 줄로 844)
- lib/prompt-book.js — COMPOSITION 의 머리 말을 「her own left shoulder — the shoulder on the image's left side」 로, 손 줄 끝에 「on the image's … side, since her back is to the camera」, 얼굴 손이면 ARM 줄(같은 쪽 어깨에서 · 팔꿈치는 옆으로 · 머리 · 목 뒤를 가로지르지 않는다). 앞모습은 그대로. 생성기 캐시 번호 올림


## 2026-11-01 · gpt · 지킬 박사와 하이드 그림 열한 장 등록
- data/book-design.json — 약병은 발단에서 드는 소품이므로 끓어오르는 약과 발단 개방의 어휘 중복을 검토 후 허용했다. 개방의 실험실·플라스크·보랏빛 김은 폼 배경에서 보류한다.
- book-atelier-img — 발단·전개·결말 폼 셋, 개방 셋, 트리 버전2 일상 다섯을 1024×1536 WebP로 추가했다. UI 설정·원본 및 변환 해시·프롬프트·시도·검수 기록을 함께 보존했다. 일상1은 필터 거절 뒤 계획기 재계획 한 번, 일상2는 노출 보통으로 생성했다.
- records/jekyll_hyde/qa-summary.json(그림 저장소) — 발단 배경의 개방 요소 선행, 결말 개방의 자세 변경, 일상1 커버업 형태와 구도, 일상3·5 크롭 불일치를 검수 실패로 기록했다. GPT 작업 규칙대로 임의 재생성 없이 올렸다.
- data/art-index.json · data/art-similar.json — 기존 색인 특징은 보존하고 새 그림의 실제 워크플로 썸네일 특징과 전체 닮은 그림 순위를 갱신했다. Cargo가 없는 환경이라 기존 방식의 C float32 변환을 사용했고 기존 닮은 그림 점수 2704개가 모두 일치함을 확인했다.

## 2026-11-01 · claude · 일상컷 의상 계열 「할로윈 코스튬」
- data/casual-tree.json · data/casual-tree-v2.json — 의상 계열 할로윈 코스튬(halloween) 열여섯 벌: 마녀 · 뱀파이어 · 검은 고양이 · 악마 · 서큐버스 · 미라 · 유령 신부 · 해골 · 호박 · 늑대 · 해적 · 거미 여왕 · 타락 천사 · 박쥐 · 시스루 유령 · 메두사(수위 있게 — 코르셋 · 하이 슬릿 · 바디수트 · 사이하이). 시대는 지금 · 무대·환상(옛 시대 줄 「그 시대 평상복만」 과 부딪혀 뺐다), 장소는 무대 의상을 받는 곳 + 거실 · 바 · 옥상 파티 · 축제 거리, 무대 의상을 받는 하는 일. 필수 갈래는 아니다. 버전2 어색한 조합에 목욕 · 운동 · 물가. 사용자 「각 공방에 일상컷 의상중에 할로윈 코스튬 의상 등 좀 더 추가해줘. 수위가 좀 있는걸로」

## 2026-11-01 · claude · 표정 「윙크」 더하기
- lib/prompt-spec.js — EXPRESSION_OPTIONS · EXPRESSION_DETAIL 에 wink(한쪽 눈 감은 윙크 · 입꼬리 한쪽)를 game 표와 같은 글로 더했다. 일상컷 트리 버전2 표정표(data/casual-tree-v2.json)에는 이미 있었다. 사용자 「book 쪽에 윙크 표정 추가해줘」
- data/book-design.json — 아르센 뤼팽 전개 폼 표정을 playful(윙크가 없어 대신 썼다) → wink 로 되돌렸다
- prompt.html — prompt-spec.js 캐시 번호 23 → 24

## 2026-11-01 · claude · 폼 표정 — 발단 · 전개 · 결말 단계마다 다른 기본 표정
- data/book-design.json — 폼마다 expr(표정 표 열쇠)를 책 성격대로 적었다: 발단 — 이야기가 열리는 호기심 · 평온(curious · calm · playful …), 전개 — 갈등의 결의 · 당혹(determined · surprised · focused …), 결말 — 그 책 결말의 정서(비극은 wistful · exhausted, 해피엔딩은 relieved · gentle · laughing_open). 사용자 「element 작업했던것 중 표정 관련된 내용을 game,book 공방도 공방 성격에 맞게 반영해줘. book 은 발단, 전개, 결말 / game 은 타이틀, 중반, 엔딩의 표정이 다 비슷비슷해보여」
- lib/prompt-book.js · lib/prompt-spec.js — 표정을 고르지 않으면 EXPRESSION 줄(이어가기 폼은 첨부 그림의 표정을 바꾼다). AGE 줄에서 「soft full cheeks · soft smile」 을 뺐다(첫 폼에 미소가 박혀 다음 폼까지 따라갔다)
- tools/book-design.py — 폼마다 expr 이 있고 셋이 다르다. tests/prompt-book.cjs — 단계마다 표정 줄 · 고른 표정이 이긴다 · AGE 줄에 미소 없음
- IMAGE_RULES.md 2절 · html 판 올림. 이미 그린 그림은 그대로 둔다

## 2026-11-01 · claude · 일상컷 트리 버전2 4단계 — 계획기(기본 버전2) · 지시문 묶음 · 책 사이 안 쓴 값 먼저 · 문서
- tools/casual-plan.cjs — game 의 계획기 버전2(plan2 · check2 · randomSlot2)를 책 꼴로(상징 · 들 알아볼 거리 없음), 기본이 버전2(--v1 은 예전 길), 기록 읽기 · 묶음 검사도 버전2 를 안다. 다른 책 기록(--usage)에서 장소 · 옷 · 표정 · 자세 추천 · 자세 · 소품을 세어 안 쓴 값 먼저(무게 4, 쓴 값 1/(1+횟수)² — game · element 와 같다). 사용자 「book쪽도 tree2로 옮긴뒤에 같은작업까지 진행해줘」
- tools/prompt-pack.cjs — 버전2 계획을 받는다(버전2 트리로 검사, 생성기 blankV2 꼴 상태, tree2 로 조립)
- tests/casual-plan.cjs — 서른다섯 권 × 씨앗 둘 버전2 묶음 규칙 · 기록 · 지시문 · 버전1 위에 더 짜기 · 안 쓴 장소 · 자세 추천 · 표정이 60% 넘게. tests/casual-plan-screen.cjs · tests/prompt-pack-screen.cjs — 버전2 계획이 화면과 같은 지시문
- IMAGE_RULES.md 2절 「일상컷 트리 버전2」 · docs/IMAGE_AUTOMATION.md 3절 — 버전2 가 기본, --v1 · --usage none 은 쓰지 않는다. 옛 책 일상컷은 생성기 꼴 기록이 없어 셈에 안 들어간다

## 2026-11-01 · claude · 일상컷 트리 버전2 3단계 — 생성기 화면
- lib/prompt-ui.js — 새 일상컷 · 버전2 기록은 버전2 칸(시대 → 장소 → 날씨 → 의상 → 옷 → 상징 → 안경 → 자세 추천 → 몸 자세 · 받침 · 구도 · 몸 방향 · 머리 · 카메라 → 오른손 · 왼손 → 소품 동작 → 다리 → 시선 → 표정, 트리 밖 값 🔓 해방, 맞지 않는 칸이면 복사 막기), 버전1 기록은 버전1 칸 그대로 열고 「버전2 로 옮기기」 단추. game 의 화면을 책 꼴로(원작 시대 이름 · 상징)
- lib/prompt-random.js — 버전2 장면 랜덤(game 과 같다 — 책 이름 · 상징만). lib/words.js — 버전2 화면 말 일흔둘(game 그대로). lib/prompt-spec.js — CASUAL_HAND_WORDS
- prompt.html — lib/casual-tree-v2.js 를 싣고 판 올림(words 20 · prompt-spec 22 · prompt-book 9 · prompt-random 5 · prompt-ui 4)
- tests/prompt-screen.cjs — 일상컷 6절을 버전2 칸으로(제본 공방 · 원작 시대 · 이야기 세계 · 잠근 시대 · 각색 · 표정 꺼짐 · 상징 · 필수 갈래 · 기록 treeV 2)

## 2026-11-01 · claude · 일상컷 트리 버전2 2단계 — 지시문 줄
- lib/prompt-book.js — 장면이 treeV 2 이고 버전2 표가 오면 버전2 줄(game 의 buildCasualV2 · casualDetailsV2 를 책 꼴로): POSTURE · SUPPORT · COMPOSITION · 렌즈 자동 · 손 둘(인물 기준) · PROP · LEGS · GAZE · 표정(시선 말을 뗀). 원작 시대 · 이야기 세계(story_place 는 WORLD 의 장소) · 각색 줄 · 전통 의상 말은 버전1 과 같은 자리. 책엔 들 알아볼 거리가 없어 상징 줄은 늘 싣는다. 버전1 기록은 버전1 그대로
- lib/prompt-spec.js — 버전2 줄(casualOutputV2 는 책 문장 「never a carried book」 그대로, 끝만 「Everything else follows SCENE」) · FRAME · CROP · BODY · HANDS · PROP · 돌아보기
- tests/prompt-book.cjs — 서른다섯 권 × 추천 48 이 버전2 줄로 · 800 낱말 안 · 원작 시대 · 이야기 세계 · 각색 · 버전1 기록은 버전1

## 2026-11-01 · claude · 일상컷 트리 버전2 1단계 — 표 · 모듈 · 검사기
- data/casual-tree-v2.json — game 의 버전2 표를 책 몫으로 바꿨다(tools/casual-tree-v2-from-game.py 로 다시 만들 수 있다): 게임 장소 game_* → 이야기 장소 story_*, 책에 없는 오락실 · 개발실 장소를 빼고 서재 아홉 · 살롱 여섯 · 각색 여섯의 받침을 닮은 자리에서, 오락실 소품 · 휴대용 게임기(연도 소품)를 빼고 서재 · 살롱 · 각색 장소에 책 · 편지 · 찻잔 · 마이크 … 를 붙였다, 시대 release → book, 책 표에 없는 옷(game 이 넓힌 여덟)은 가리키지 않는다, 각색 의상 외투 차림은 옷깃. 사용자 「book쪽도 tree2로 옮긴뒤에 같은작업까지 진행해줘」
- lib/casual-tree-v2.js · tools/casual-tree-v2.py — game 과 같은 파일(공방이 같이 쓰는 모듈 · 검사기)
- tests/casual-tree-v2.py · tests/casual-tree-v2.cjs — game 시험을 책 몫으로(알아볼 거리 없음 · 연도 소품 없음 · 이야기 · 서재 · 살롱 · 각색 장소)

## 2026-11-01 · gpt · 제인 에어 11장 등록과 그림 색인 갱신
- data/img.json — 그림 등록 워크플로가 제인 에어 폼 3·개방 3·일상 5장을 등록. book-atelier-img의 생성·QA 기록에 사실적인 채색, 종이 글씨 무늬, 일부 구도·의상 이탈을 미통과로 남겼다.
- data/art-index.json · data/art-similar.json — 등록된 338장 전체를 색인·닮은 그림에 반영. Cargo가 없어 rust/art-core 수식을 C float32로 옮겨 계산했다. 기존 154장의 dHash·Lab과 닮은 그림 점수·목록은 일치하고, 색 막대는 148장 일치·6장 최대 1/255 차이여서 기존 특징값은 보존했다. 계산 방식은 색인의 computation에도 명시했다.

## 2026-11-01 · gpt · 제인 에어 이미지 제작 사전 검토
- data/book-design.json — 제인 에어의 바람 상징과 결말 개방의 단어 겹침을 검토해 허용. 폼은 숄의 움직임만 표현하고, 밤 황야·낮은 구름의 명장면은 개방에 남긴다.

## 2026-11-01 · claude · 안전 필터에 막히면 — 다시 · 노출 낮추기 · 계획 바꾸기
- IMAGE_RULES.md 1절 — 같은 지시문으로 한 번 더 → 노출을 한 단계씩 낮춰(과감 → 보통 → 적게) 단계마다 한 번 → 그래도 막히면 계획을 바꾼다(한 번, 새 계획도 같은 순서). 노출 칸 말고 다른 말은 바꾸지 않는다. 시도는 generation.retries 에. 사용자 「생성룰에 필터 문제로 막히면 재시도 후, 노출 수위를 낮춰가며 재시도로 바꿔줘. 그래도 안될 땐 계획 변경으로」
- docs/IMAGE_AUTOMATION.md — GPT 세션의 멈춤 조건과 일상 한 칸 다시 정하기를 같은 순서로
- tools/prompt-pack.cjs — 노출 낮추기 칸 `slots.<자리>.exposure`(폼 · 개방은 그 자리만 card.exposure 대신, 일상은 피부 노출 축): moderate · low 만, 까닭(why) 필수
- tests/prompt-pack-screen.cjs — 폼 한 자리 low · 일상 한 칸 moderate 가 화면과 같은 지시문, 까닭 없는 낮추기 · bold 는 build 가 막는다

## 2026-10-31 · claude · GPT 세션 이미지 규칙 — 잠금 · 지시문 묶음 · 묻지 않고 올리기 · 일상컷 다섯 장
- docs/IMAGE_AUTOMATION.md — 사람이 안 지켜보는 GPT 세션의 길(pkm · game 과 같게, 사용자 2026-10-31): 실행마다 한 권 · 하루 열두 권, 잠금 → 일상컷 계획 → 지시문 묶음 → 그리기 → AI 검수 → 묻지 않고 올리기 → 끝. 멈출 때와 기록 꼴
- tools/prompt-pack.cjs — 브라우저 없이 생성기와 같은 지시문 · 기록을 파일로(폼 셋 · 개방 셋 · 일상 다섯, game 판을 책 꼴로). 틀린 칸이 있으면 아무것도 안 쓴다
- tools/image-claim.cjs — 잠금(그림 저장소 records/automation/claims/<책>.json), 다음 차례 · 빈 자리(일상컷 다섯 장까지) · 끝 · 멈춤 · 풀기. game 과 같은 도구
- IMAGE_RULES.md — 한 책의 일상컷은 다섯 장(적은 옛 책은 모자란 번호만), GPT 세션은 IMAGE_AUTOMATION 0절
- tests/prompt-pack-screen.cjs · tests/image-claim.cjs · AGENTS.md

## 2026-10-30 · claude · 두 손에 일이 하나씩이면 왼손·오른손을 적는다
- IMAGE_RULES.md — 2절 칸끼리 규칙: 가슴 위·클로즈업에서 두 손이 다 일하면 추가 연출 요청에 오른손·왼손을 갈라 적는다(game 하스스톤 일상5에서 손이 둘 다 오른손으로 나왔다, 사용자)

## 2026-10-29 · claude · 헤엄치기 문장·컷
- data/casual-tree.json — 하는 일 swim 의 en 「swimming through the water mid-stroke」 → 「swimming breaststroke, her head and shoulders above the water」, not_frames 에 three_quarter 를 더했다. game 리니지 일상4 가 두 번 다 물속에 앉아 기댔다 — 무릎까지 담는 3/4 컷이 수평으로 누운 헤엄과 부딪혀 몸을 세웠다

## 2026-10-29 · claude · 오즈의 마법사 얼굴 계통 African → Mediterranean
- data/book-design.json — 사용자가 생성기에서 얼굴 계통을 지중해로 바꿔 열한 장을 그렸다. 다음 일상컷도 같은 계통을 싣도록 설계표를 그림에 맞췄다

## 2026-10-29 · claude · 하는 일 「화장대 앞 치장」 문장을 동작 하나로
- data/casual-tree.json — makeup 의 en 「putting on earrings and makeup」 → 「fastening one earring」(game 워크래프트 III 일상4 에서 팔이 가슴 사이로 튀어나왔다 — 두 동작이라 두 손이 다 얼굴로)

## 2026-10-29 · claude · 첫 그림 두 장은 사람이 고른다
- IMAGE_RULES.md — 2절: 첫 그림 A·B 를 보여 주고 어느 쪽으로 갈지 물은 뒤 나머지를 그린다(사용자, game 디아블로 II 에서)

## 2026-10-29 · claude · 일상컷 트리 모듈 — 해방 까닭(why·unlocked)
- lib/casual-tree.js — game 원본 다시 복사: 허브 통합 생성기(polos0117.github.io/prompt.html)의 「해방」 몫 `why`(트리 밖 값의 까닭 code, 안이면 null — 안 쓰는 값은 `banned` 가 먼저)와 `unlocked`(장면의 `unlocked` 칸은 repair 가 고치지 않는다). prompt.html casual-tree v=3.
- tests/casual-tree.cjs — 트리 안 값은 까닭이 없고, 다른 시대 장소·없는 값·계열 밖 자세엔 까닭이 붙고, 해방한 자세는 고치기에도 남는지.

## 2026-10-29 · claude · 일상컷 트리 모듈 — game 원본 다시 복사, 잠근 칸을 지키는 랜덤
- lib/casual-tree.js · tools/casual-tree.py — 트리 표마다의 규칙 칸 넷을 더했다(pkm 일상컷 트리, 2026-10-29): 안 쓰는 값 `banned`(방향·프레이밍 — 메뉴·랜덤·고치기에서 빠진다), 프레이밍 규칙 `not_required`(필수 갈래 컷엔 안 씀 — frameOk 에 장면을 주면 본다), 동료 자세 `companion`(동료가 있는 하는 일에서만), 세대의 해 `gen_years`(year(tree, 대상) — 카드의 gen). 이 표엔 그 칸이 없어 지금과 같다. 동료 묶음 companion() 을 더했다. 검사기는 새 칸을 본다.
- lib/prompt-random.js — 일상컷 랜덤은 잠근 칸이 살아남는 값만 뽑는다(시대를 뽑았는데 잠근 장소가 그 시대에 없으면 다른 시대 — 전에는 잠근 장소가 풀렸다). 세부 축을 뽑아도 추천 조합 표시를 안 지운다. prompt.html casual-tree v=2 · prompt-random v=4.

## 2026-10-29 · claude · 일상컷 트리 — game-atelier 의 구조를 책으로
- data/casual-tree.json · lib/casual-tree.js — 일상컷을 갈래·예시 대신 시대 → 장소 → 하는 일 → 의상 → 구도 한 줄로(사용자 「이 구조로 다른 저장소도」). 트리 모듈은 game 원본을 그대로 복사, 표는 책 몫으로 바꿨다: 시대 넷(지금 · 원작 시대·지역 · 이야기 세계 안 · 무대·환상), 게임 몫 장소(PC방·개발실·방송·출시일 줄 …)를 빼고 도서관·서점·낭독회·북클럽·무대·영화 각색 묶음과 이야기 세계의 장소, 각색 의상 계열. 예전 갈래·예시 477개는 추천 조합 276개·변환표 446줄로(빠진 것 0). 필수 갈래는 란제리풍·수영복·역할극 또는 이야기 속 일상(섹시).
- lib/prompt-spec.js — 예전 갈래·예시 표(CATS·EXAMPLE_MAP·EX_NOTE·CAT_KO·EXAMPLE_DETAIL)를 지우고 game 의 일상컷 줄을 책 말로: CROP(가까운 컷 잘리는 선)·가까운 컷 옷·몸 줄·배경 인물 허용(ONE MAIN FIGURE)·WORLD·SETTING·SYMBOLS(설계표 상징 하나~둘)·SCREENS, 자세 「손가락 하나로 쉿」·「엄지 척」, 폼 자세가 돌아보기면 LOOK-BACK 줄(FORM_LOOK_BACK). STORY PLACE 줄은 WORLD 로. prompt-spec v=21.
- lib/prompt-book.js — 트리 길로 짓고 고른 장면을 FRAME 바로 뒤로. 원작 시대 → ERA, 이야기 세계 안 → WORLD, 각색 무대(장소 묶음 adapt) → ADAPTATION, 시대·지역은 따옴표로. 전통 의상은 고른 전통이 책의 지역을 이긴다(Outfit note — 예전 갈래 문구의 몫). prompt-book v=8.
- lib/prompt-ui.js · lib/prompt-random.js · lib/words.js · prompt.html 외 다섯 화면 — 생성기 일상컷 칸을 트리로(추천 조합·칸끼리 규칙·상징·필수 갈래 ★), game 의 일상컷 고정값(전체 강도 strong · 피부 노출 bold · 2:3 잠김)도. 시대는 다시 랜덤·잠금이 된다 — 트리가 시대에 맞는 장소·옷만 남기니 따로 막을 까닭이 없다(game 과 같다). prompt-ui v=3, prompt-random v=3, words v=19.
- tools/casual-tree.py · tools/casual-plan.cjs — 트리 검사기와 일상컷 묶음 계획기(game 판, 설계표 symbols·style default 없음 맞춤). tools/book-design.py — `conflicts`(폼 지시문 충돌 후보, game 판 — 복식 구조↔발단 차림, 상징↔개방, 자세↔개방, 차림↔자세). 그림 없는 책 후보 5.
- tests/prompt-book.cjs · tests/prompt-screen.cjs · tests/casual-tree.cjs · tests/casual-tree.py · tests/casual-plan.cjs · tests/casual-plan-screen.cjs · tests/book-design.py — 트리·계획기·충돌 후보. 폼 길이 한도 800 → 820(돌아보기 LOOK-BACK 줄 20낱말).
- IMAGE_RULES.md · AGENTS.md — 일상컷 트리·고정값·필수 갈래·묶음 짜기·구도 돌리기, 계획대로 안 나오면 먼저 묻기, 명령.

## 2026-10-29 · claude · 일상컷 — 장면 랜덤이 시대를 고르지 않게, 분리형 선호는 예시의 옷에 진다
- lib/prompt-random.js · lib/prompt-ui.js — game 젤다 일상2 가 장면 랜덤이 고른 시대(출시 당시) 줄과 미래풍 예시가 부딪혀 예시와 다르게 나왔다. book 의 원작 시대도 같은 길이라 함께 고쳤다(사용자 「game 이랑 book 만」). 시대는 장면 랜덤에 넣지 않고, 시대 칸은 랜덤·잠금 단추 없는 고르기로만 둔다. prompt-random v=2, prompt-ui v=2.
- lib/prompt-spec.js — 분리형 선호(separates_preference)는 옷 칸이나 장면 예시에 적힌 옷에 진다(예시의 가운·원피스가 상하의로 바뀌던 것). prompt-spec v=19.
- tests/prompt-screen.cjs · tests/prompt-book.cjs — 시대 칸에 랜덤·잠금 단추가 없고 장면 랜덤을 돌려도 시대 그대로, 분리형 줄이 예시의 옷을 말한다.
- lib/prompt-spec.js · tests/prompt-book.cjs — 갈래 「와일드카드」 설명이 「새 장면을 하나 지어내라」 라 고른 예시를 이겼다(game 젤다 일상2). 이제 「예시를 골랐으면 그 장면·장소·옷을 그대로」. prompt-spec v=20.

## 2026-10-29 · claude · 일상컷 옷 — 첨부 그림의 색·무늬를 따라가지 않게, 책은 장신구·주변 사물로
- lib/prompt-spec.js · prompt.html — game 일상컷 옷이 첨부 그림을 따라 비슷비슷하던 것과 같은 문구가 여기도 있었다(사용자 「book 이랑 pkm 도 같이」). OUTPUT 은 책을 장신구·주변 사물로만(옷의 색·무늬·재단엔 넣지 않는다, 들고 있는 책은 여전히 안 된다), WARDROBE 는 첨부 그림의 색·무늬·장식을 옷에 옮기지 말라, 원본 반영 축(source_influence)은 subtle 장신구 하나 / balanced 장신구 하나와 주변 사물 하나 / strong 장신구·소품 몇 가지(옷은 늘 그 장면의 옷). prompt-spec v=18.
- tests/prompt-book.cjs — 옷에 책 색·무늬를 넣으라는 말이 없고, 원본 반영 세 값이 장신구·사물을 말한다.
- IMAGE_RULES.md 2절 — 일상컷 줄.

## 2026-10-28 · claude · 도트 재생기 복사 — 머리말(여섯 공방)
- lib/sprite-actor.js — 공방 모음 원본 복사. 머리말만 바뀜(게임 공방이 여섯째로 붙어 「여섯 공방 저장소」) — 동작 그대로라 캐시 꼬리표는 안 올림

## 2026-10-28 · claude · 일상컷 화면비 — FRAME 줄을 늘 싣기
- lib/prompt-spec.js · lib/prompt-book.js — 일상컷 지시문에 화면비가 빠졌다. 2:3 이 아닐 때만 "Aspect ratio" 를 실어 기본 2:3 에서는 비율 말이 하나도 없었다(사용자, game 에서 먼저 찾음). 일상컷은 이제 OUTPUT 바로 뒤에 FRAME 줄(2:3 이면 "a vertical 2:3 (1024×1536)")을 늘 싣고, SCENE 에는 겹쳐 싣지 않는다. 폼은 그대로(card 줄이 2:3 을 말한다).
- prompt.html — prompt-spec v=17, prompt-book v=7.
- tests/prompt-book.cjs — 기본 2:3 과 다른 비율 넷의 FRAME 줄, SCENE 에 겹치지 않음.

## 2026-10-28 · claude · 뤼팽(귀환) 도트 — 공방 그림 중 골라 4K 한 벌
- data/sprites.json — arsene_lupin(책 arsene_lupin · 결말 폼 · 4K 칸 192×256 · dot 0.5 · 걷기 115). 사용자 「마음에 드는 그림 하나 골라 도트로」 — 뤼팽 결말(귀환) 그림을 골랐다. 앨리스·손자·춘향 4K 와 같은 길로 뽑아 그림 저장소 sprites/arsene_lupin/ 에 올렸다(원본 gen1, 기록 records/sprites/arsene_lupin/*_4k.json). 서재 바닥·도감 상세·서고 복도에 저절로 선다
- lib/words.js — sprite.name.arsene_lupin 「뤼팽 (귀환)」

## 2026-10-28 · claude · 서재 바닥 — 책마다 한 명, 재생기 복사(floor 도 카드마다 한 명)
- lib/bookshelf.js — 바닥에 세울 인물을 책마다 하나만(alice 와 alice_classic 이 같이 서지 않는다 — 자료에서 앞선 4K 가 선다)
- lib/sprite-actor.js — 공방 모음 원본 복사(floor 가 카드마다 한 명만 세운다). index·dex·run·sprite.html 의 ?v=9
- tests/shelf-sprite-screen.cjs — 실제 자료에서 바닥의 인물이 책마다 하나인지 본다

## 2026-10-28 · claude · 4K 가 기본 — 앨리스·손자·춘향 4K 한 벌, 처음 도트는 *_classic
- data/sprites.json — alice·sunzi·chunhyang 이 4K 한 벌(칸 192×256 · dot 0.5 · 발 96,254)로 기본이 되고, 121줄 도트는 alice_classic·sunzi_classic·chunhyang_classic 으로 그대로 남긴다(alice_4k 열쇠는 없앴다). 손자·춘향 4K 는 앨리스와 같은 길(도트 공방 지시문 · 2160×3840 · 원본 격자 그대로)로 뽑아 그림 저장소 sprites/ 에 올렸다
- lib/words.js — sprite.name.alice_4k 대신 *_classic 셋의 이름 「… (처음 도트)」
- tests/sprite-screen.cjs — 대기 차례는 인물의 order 를 읽어 본다(4K 앨리스는 네 칸 다 씀), 화소비는 dot 0.5 를 셈에 넣어 시트 두 화소 = 도트 한 칸이 정수 화소인지 본다
- tests/shelf-sprite-screen.cjs · tests/dex-dot-screen.cjs — 주석의 alice_4k 를 classic 으로

## 2026-10-28 · claude · 앨리스 4K 한 벌(시험) — alice_4k 인물, 재생기 v3(dot)
- data/sprites.json — alice_4k 인물: 2160×3840 으로 그려 원본 격자 그대로(16px, 약 230줄) 정리한 정지·대기·걷기·반응(그림 저장소 sprites/alice/*_4k.png, 기록 records/sprites/alice/*_4k.json). 칸 192×256 · 발 [96, 254] · dot 0.5(도트 한 칸이 보통 인물의 반 — 재생기가 화면 크기를 같게 맞춘다). 걷기 빠르기 130 · dy 는 오르내림 두 칸. 지금 앨리스는 그대로 — 서재 바닥·진열실(sprite.html?who=alice_4k)에서 나란히 본다(polos0117.github.io docs/DOT_4K_PLAN.md)
- lib/sprite-actor.js — 공방 모음 원본 v3 그대로(인물 칸의 dot — 1 아래면 그만큼 잘게 찍은 인물이라 CSS 크기를 같게. 화소비 1 에선 반 화소라 브라우저가 줄여 그린다). 쓰는 화면 넷의 ?v=8
- lib/words.js — sprite.name.alice_4k
- tests/sprites-data.py — 걷기 오르내림 검사의 곡선을 칸 높이에 맞춰(256줄 칸은 두 칸)

## 2026-10-28 · claude · 지도 생성기를 규칙 표로 — 다른 공방이 제 표로 평면도를 짠다
- rust/shelf-gen/src/lib.rs — 아홉 층 책 규칙이 코드에 박혀 있던 것을 규칙 표(JSON — 층·열·가운데 방·들어온/나가는 자리·층지기·급한 차례·채움·아이템·뽑기)를 읽어 짜는 꼴로 다시 썼다. 책 규칙은 BOOK_SPEC 한 장(plan 은 그대로), plan_spec(seed, 표) 로 아무 표든 받는다(틀리면 0 과 {error}). 손으로 쓴 JSON 읽기. API 2. 검사 여섯 — 책 표 3000 씨앗 규칙 그대로 · 책이 모자라면(열 권) None · 신화 꼴 표 · 틀린 표
- lib/shelf-gen.wasm — 다시 지음(73KB) · lib/shelf-gen.js — API 2, planSpec·bookSpec·lastError·loaded. 신화 공방(myth-atelier lib/)에 둘을 글자 그대로 복사해 던전이 두 층 평면도를 짠다
- tests/run-gen.cjs — v 2 · 책 모자람 null 과 까닭 · bookSpec · planSpec(책 표) == plan · 신화 꼴 표(두 층·9열·계단 앞 열 전부 싸움) · 틀린 표 null
- docs/RUN_DESIGN.md · rust/README.md — 규칙 표 절

## 2026-10-27 · claude · 헤어스타일 — 여성 머리 여섯 더하기
- lib/prompt-spec.js — 생성기 헤어스타일에 아프로 · 아프로 퍼프 · 박스 브레이드 · 콘로 · 피시테일 땋기 · 비치 웨이브를 더했다(라벨·설명·견본 그림 수치). pkm 과 같은 말이다 — 아프로·브레이드 계열이 표에 없었다(사용자). prompt.html 판 올림.

## 2026-10-27 · claude · 가벼운 조깅 — 자세에서 빼고 액티브 갈래 예시로
- lib/prompt-spec.js — 자세 「가벼운 조깅」(small_jog)을 뺐다. 자세로 고르면 어느 갈래에서든 옷까지 조깅복으로 바뀌었다(사용자). 대신 일상 갈래 「액티브 / 무브먼트 패션」에 예시 「가벼운 아침 조깅」(light_jog — 공원 길을 러닝웨어 차림으로 가볍게 뛴다)을 더했다. 조깅복은 그 갈래에서만 나온다. 옛 기록의 small_jog 값은 그대로 둔다(읽기만 한다). prompt.html 판 올림.

## 2026-10-27 · claude · 가벼운 조깅 자세 — 옷차림은 그대로
- lib/prompt-spec.js — 자세 「가벼운 조깅」 영어 문장 "Jog lightly with compact arm movement and a believable running step." 이 의상까지 조깅복으로 바꿨다(사용자). "Move at a light, quick jog … ; her outfit stays exactly as described." 로 — 금지어 대신 옷은 고른 그대로라고 적는다. 한국어 설명도 맞췄다. 걷기·스트레칭·댄스 스텝 문장에는 운동복을 부르는 말이 없어 그대로. prompt.html 판 올림.
- tests/prompt-screen.cjs — 개방 단추를 누른 뒤 주소가 바뀔 때까지 기다린다(화면이 그린 뒤에 주소를 적어 세 번에 두 번 앞 모드를 읽었다 — game 과 같은 고침).

## 2026-10-27 · claude · 폼 초상 — 폼 자세와 부딪히던 줄 셋
- lib/prompt-book.js · lib/prompt-spec.js — 마리오 엔딩("깃대를 두 손으로 잡고 미끄러져 내려오는 자세")에서 팔이 하나 더 생기려 했다. game 마리오 엔딩에서 찾은 것과 같은 줄이 여기도 있다. ① 새 인물의 SILHOUETTE 에 실루엣 자세 축("springing upward, one fist raised")이 STANCE 와 같이 들어갔다 — 폼 자세·고른 자세·연출이 있으면 빠진다(설계표 폼마다 자세가 있어 폼 초상에서는 사실상 빠진다). ② 카드 출력 줄의 "no foreground occlusion" 이 몸 앞을 지나는 깃대와 부딪혔다 — "nothing in front of her but what she holds". ③ HOLD BACK 이 개방 장면의 "핵심 물건" 을 빼라 해 엔딩 개방의 깃발과 STANCE 의 깃대가 부딪혔다 — 개방의 사건만 빼고 "An object named in FORM or in her pose stays."
- tests/prompt-book.cjs — 폼 초상에 실루엣 자세가 없고, 쥔 것은 앞을 가려도 되며, 폼·자세가 쥔 물건은 남는지. prompt.html 판 올림.

## 2026-10-27 · claude · 그림 규칙 — 배경 속 사람은 괜찮다
- IMAGE_RULES.md — "인물은 그녀 한 명" 을 "주인공은 그녀 한 명" 으로. 배경 속 사람(흐릿한 손님·행인·객석)은 나와도 괜찮다(사용자). 다시 만드는 것은 주인공을 다투는 사람·몸에 닿은 사람·같은 얼굴 하나 더. pkm·game 과 같은 기준 — 개방 명장면은 설계표대로 한 명.

## 2026-10-27 · claude · 생성 프롬프트 — 몸 개수 줄, 손 줄은 짧은 긍정형, 일상컷 손 규칙
- lib/prompt-spec.js · lib/prompt-book.js — pkm 과 같게. 폼·이어가기·개방·일상컷 모두에 BODY 줄(머리 하나·팔 둘·다리 둘, 제 관절에 붙고 사람처럼 굽음, 손·발은 가려져도 된다). 손가락 개수는 적지 않는다 — 쥐거나 가려져야 할 구도에서도 다섯을 다 보이려 한다. HANDS 줄은 "natural human hands." — "엄지 하나와 손가락 넷, 엄지는 안쪽, 합쳐지거나 … 더 생기지 않게" 는 금지를 늘어놓아 손에 주의를 끌었다(pkm 그림 저장소의 팔·다리·손 고침이 10-21 부터 늘었다). 손 기본 자세·자세 있는 손·개방의 손 줄에서도 금지어를 뺐다(빈손은 empty 로). 일상컷에 HAND TASK 줄(자세·장면대로, 쉬는 손은 편하게, 가려져도 된다 — 사용자 문장).
- tests/prompt-book.cjs — 손 줄에 손가락 개수·금지어가 없는지, 몸 줄·HAND TASK, 길이 한도 760 → 800. prompt.html 판 올림.

## 2026-10-26 · gpt · 어두운 공간 테마 촛불 서재 추가
- lib/workspace-theme.js · lib/workspace.css — 다섯 번째 공간 candlelit. 짙은 자주빛 바탕·호박빛 강조색·어두운 기본 컨트롤을 적용하고 선택값과 모바일 브라우저 상단 색을 저장한다.
- lib/room.css — 새 촛불 서재 배경과 휴대폰 축소본을 연결했다. 배경은 그림 저장소 backgrounds/, 생성·변환 기록은 records/backgrounds/candlelit-study.json에 둔다.
- lib/bookshelf.css · lib/workspace-ui.js — 마호가니 책장 색과 촛불 문양을 더했다. 공간 선택 목록은 기존 공통 목록을 그대로 따른다.
- lib/words.js — 촛불 서재 이름과 공간 설명을 낱말 표에 더했다.
- index.html · dex.html · prompt.html · duel.html · run.html · mosaic.html · sprite.html — 테마 관련 공통 파일의 판을 올려 기존 방문자에게도 새 선택지가 뜨게 했다.
- tests/theme-screen.cjs — 다섯 공간의 글자 대비·저장·다섯 화면·다섯 크기·보조 화면 검사에 새 테마와 배경 실제 읽기를 포함했다.

## 2026-10-26 · claude · 일상컷 갈래 여덟 — 레트로 글래머·서브컬처 패션과 세부 갈래 여섯
- lib/prompt-spec.js — 일상컷 갈래 여덟을 더했다. 큰 갈래 둘은 레트로 글래머(18 — 20년대 플래퍼부터 50년대 핀업·70년대 디스코·80년대 에어로빅·Y2K까지)·서브컬처 패션(17 — 고스·펑크·록·갸루·데코라·사이버고스·그런지·스팀펑크·고딕 로리타·비주얼계 …)이다. 세부 갈래 여섯은 나이트라이프(10)·댄스 무대(12)·스파·온천·사우나(9)·판타지 코스튬(10)·웨딩·브라이덜(10)·레드카펫·갈라(9)다. 갈래마다 영어 지시·한국어 설명, 예시마다 한국어 설명을 달았고 생성기의 선(불투명·가슴과 골반 가림·한 명)은 그대로다. 오늘 넣은 예시 가운데 아직 안 쓴 열 개(50년대 비키니·핀업 란제리·옥상 파티·재즈 바·인어 쇼·발레·카바레 쇼걸·사우나 라운지·뱀파이어·브라이덜 레이스)를 새 갈래로 옮겼다 — 핼러윈 마녀는 pkm 엘레이드 일상2가 이미 써서 역할극에 둔다. 그 전부터 있던 예시는 기록·장부가 「갈래/예시」 짝으로 쥐고 있어 옮기지 않는다. prompt.html 판 spec 11.

## 2026-10-26 · claude · 수영복·역할극·란제리·홈웨어·이브닝 예시 더하기
- lib/prompt-spec.js — 수위 높은 갈래에 예시 33개를 더했다(한국어 설명 포함). 수영복 10(컷아웃·딥 플런지·50년대 하이웨이스트·링 장식·크로셰·요트 갑판·폭포 웅덩이·비치발리볼·패들보드·튜브), 역할극 10(카바레 쇼걸·핼러윈 마녀·뱀파이어 백작 부인·마조렛·세일러 무대·라이프가드·고양이 카페·크리스마스 파티·인어 쇼·발레 무대), 란제리 8(브라이덜 레이스·새틴 테디·레트로 핀업·벨벳·스트랩 등판·스포티 코튼·실크 슈미즈·앞 끈 코르셋), 홈웨어 3(사우나 라운지·발코니 해먹·침대 위 아침), 프라이빗 이브닝 2(옥상 파티·재즈 바 피아노)다. 생성기의 기존 선(안감 댄 불투명 소재, 가슴·골반 가림)은 그대로다. 역할극 문구에서 'corset' 은 빼고 'bodice'·'cinched waist' 로 썼다 — pkm 계획기의 옷 종류 셈이 란제리로 읽는다. prompt.html 판 spec 10.

## 2026-10-26 · claude · 일상컷 예시가 적은 갈래 늘리기
- lib/prompt-spec.js — 예시를 20개 더했다(한국어 설명 포함). 여행은 6개에서 11개(페리·산장·케이블카·온천 족욕·사막 나침반), 축제는 6개에서 11개(꽃차 퍼레이드·고리 던지기·겨울 조명·꽃관·춤판), 취미는 6개에서 12개(보드게임·낚시·탐조·종이접기·뜨개질·별 보기)로 늘었다. 서고의 일상은 8개에서 12개(이야기 시간 준비·이동 도서관·폐관 순찰·지도실)가 됐다. 여행·축제·취미는 pkm 에 넣은 것을 옮겼다. prompt.html 판 spec 9.

## 2026-10-26 · claude · 일상컷 갈래 셋 — 이야기 속 장소, 무대·영화 각색, 낭독회·북클럽
- lib/prompt-spec.js — 일상컷 갈래 셋과 예시 여섯씩(한국어 설명 포함)을 더했다. 이야기 속 장소는 전망대·옛길·돌계단·스케치·새벽·숙소 창가다. 무대·영화 각색은 의상 피팅·대본 리딩·촬영 대기·리허설·분장실·시사회로, 의상은 책의 시대를 따라 새로 짓고 이미 있는 영화·무대 디자인을 베끼지 않는다. 낭독회·북클럽은 카페 낭독회·북클럽·작가와의 대화·시 낭송·정원 독서 모임·문학 살롱이다. 그동안 책 세계관에서만 나오는 갈래는 「서고의 일상」 하나였다. 문장 둘(`casualStoryPlace`·`casualAdaptation`)도 두었다. prompt.html 판 spec 8·book 4.
- lib/prompt-book.js — 이야기 속 장소이면 그 책의 STORY PLACE 줄을, 각색이면 책의 시대·지역을 담은 ADAPTATION 줄을 싣는다.
- data/book-design.json · tools/book-design.py · docs/GAME_CONCEPT.md — 서른다섯 권에 `place`(이야기 속 장소, 영어 한 줄)를 더하고, 설계표 검사가 빈칸을 막는다.
- tests/prompt-book.cjs — 두 줄이 맞는 갈래에만 실리는지 본다.

## 2026-10-25 · claude · 뒤돌아보는 일상컷 — 등 위에 정면 얼굴이 붙던 것
- lib/prompt-spec.js · lib/prompt-book.js · prompt.html — prompt-spec.js ?v=7, prompt-book.js ?v=3. 등이 카메라를 보는 각도 넷(뒤 3/4·뒤 강조·어깨 너머·뒷태)과 돌아보는 자세의 문장에 "고개는 어깨 너머로 4분의 1까지, 얼굴은 옆얼굴이나 3/4" 를 적고, 그 각도·자세를 골랐을 때만 일상컷에 LOOK-BACK 줄을 싣는다 — 턱은 가까운 어깨 위, 목 옆선이 돌아간 것이 보이고, 카메라 쪽으로 오는 것은 얼굴이 아니라 눈. pkm 공방에서 등과 날개뼈가 보이는데 얼굴은 정면인 그림이 되풀이된 것과 같은 문장이다
- tests — 네 각도·자세에는 LOOK-BACK 줄이 있고, 다른 각도·자세에는 없다

## 2026-10-25 · claude · 바닥에 앉는 자세 — 다리·발이 뭉개지던 것
- lib/prompt-spec.js · prompt.html — prompt-spec.js ?v=6. 일상컷의 바닥에 앉는 자세 다섯(바닥에 앉기·무릎 대기·한쪽 무릎 세우기·옆으로 앉기·책상다리) 문장에 무릎이 향하는 쪽·정강이가 놓이는 곳·두 발의 자리를 적었다. "다리를 한쪽으로 접어 앉는다" 처럼 접는다는 말만 있으면 뒤에서 본 각도에서 다리가 몸에 가려 모델이 짐작해 그렸고, 다리가 방석에 섞이거나 발이 무릎 옆에 튀어나왔다(pkm 공방과 같은 문장)

## 2026-10-24 · claude · 책 다섯 권 더 — 삼총사·오즈의 마법사·제인 에어·지킬 박사와 하이드·허생전
- data/book-design.json — 일곱 번째 다섯 권 설계표: 모험·동화·로맨스·공포·희극에 네 번째 책(서른다섯 권). 지역 처음 둘 — 캔자스(와 오즈)·잉글랜드 북부 황야. 정한 말 열다섯(재료 challenge_letters·brick_storybook·governess_diary·split_casebook·ledger_coins, 자세 lunge_salute·road_skip·wind_shawl·potion_toast·coin_toss, 팔레트 musketeer_azure·emerald_brick·heather_slate·fog_violet·brine_brass). 다섯 권 모두 한국·해외 보호가 끝난 책 — 오즈는 1939년 영화(루비 구두)를 `adaptations` 에 적고 원작의 은 구두로
- lib/prompt-spec.js · lib/book-frame.js — 새 정한 말의 영어, 책 틀 색 다섯
- lib/duel.js — `BOOK` 에 효과 다섯: 삼총사 맹세(발단·전개, 동료 둘)·동료 피해 반을 대신 받기·결말에 셋이 함께 친다, 오즈 소원(발단에 만난 아군, 셋까지)·커튼(가장 큰 덧힘을 걷기)·결말 은 구두(떠나며 소원마다 +3), 제인 에어 인내(힘 1 되찾기)·동등(센 표적에 차이의 반)·결말 가장 센 상대만큼, 지킬 약(셋까지)·전개 하이드(약마다 +2)·결말 폭주(맞은편을 약만큼, 자신 −1), 허생전 만 냥(돈 셋)·사재기(공격 대신 묶고 힘 2 옮기기)·결말 바다에 던지기(돈마다 +2). 새 갈고리는 없다
- lib/duel.js · data/book-design.json — 춘향전 결말 반격은 공격할 때만(들어오며 친 것·절정 빼고). 서른다섯 권에서 60.2% → 59.3%
- data/duel.json — 새 다섯 권의 수. 3,000판에서 서른다섯 권 모두 44~60%, 선공 47.5%(보정 +5 그대로). 삼총사 결말이 600판에서 0회라 맹세는 발단·전개 내내
- lib/words.js · lib/duel-ui.js — 규칙 기록 말 열다섯, 판 위 깃발 「동료」·「소원」. 화면들의 words.js ?v=17, duel.js ?v=5, duel-ui.js ?v=4, book-frame.js ?v=4, prompt-spec.js ?v=5
- tests/duel.cjs — 새 다섯 권 규칙 확인 27가지, 춘향전 반격이 절정엔 없다
- docs/DUEL_DESIGN.md · docs/GAME_CONCEPT.md · docs/RUN_DESIGN.md · AGENTS.md — 4절 표에 다섯 줄, 5절 균형을 서른다섯 권으로 다시, 9-6절 일곱 번째 다섯 권, "서른 권" → "서른다섯 권"

## 2026-10-24 · claude · 일상컷 얼굴이 첫 그림의 각도를 따라 하던 것
- lib/prompt-spec.js · lib/prompt-book.js — 일상컷 프롬프트에 ANGLE 줄: 첨부한 첫 그림은 누구인지만 정하고, 고개 각도·기울기·시선·화면 속 얼굴 크기·카메라 높이·자르기는 따르지 않는다 — 장면 설정의 방향대로 고개를 돌리고(옆얼굴·3/4·내려다보기·딴 데 보기) 그 각도에서 자연스럽게, 생김새는 그대로. 첫 그림의 정면 3/4 얼굴이 일상컷마다 되풀이돼 부자연스러웠다. 줄 이름을 "POSE AND CAMERA" 로 했다가 "CAMERA:" 가 시대 줄(ERA:) 검사에 걸려 ANGLE 로. prompt.html 의 prompt-spec.js ?v=4 · prompt-book.js ?v=2
- IMAGE_RULES.md — 2절 표의 일상컷 칸
- tests/prompt-book.cjs — 일상컷에만 ANGLE 줄, 장면 설정 앞

## 2026-10-23 · claude · 책 다섯 권 더 — 위대한 개츠비·모르그 가의 살인·로봇(R.U.R.)·군주론·종의 기원
- data/book-design.json — 여섯 번째 다섯 권 설계표: 비극·추리·SF·사상·과학에 세 번째 책(이제 열 장르에 세 권씩, 서른 권). 지역 처음 넷 — 롱아일랜드·외딴섬 공장·르네상스 피렌체·갈라파고스. 정한 말 열다섯(재료 gilt_invitations·gazette_columns·blueprint_sheets·sealed_dispatches·specimen_plates, 자세 dock_reach·candle_deduce·assembly_rise·throne_lean·specimen_sketch, 팔레트 champagne_green·gaslight_umber·factory_steel·medici_crimson·volcanic_teal). 다섯 권 모두 한국·해외 보호가 끝난 책
- lib/prompt-spec.js · lib/book-frame.js — 새 정한 말의 영어, 책 틀 색 다섯
- lib/duel.js — `BOOK` 에 효과 다섯: 개츠비 손님(파티)·장 끝 손님마다 +1·결말에 센 상대를 발단으로 되돌리고 스러짐, 모르그 가 흔적·흔적마다 +1·결말에 흔적 붙은 가장 센 책을 닫음, 로봇 부품(닫힐 때마다)·서가의 닫힌 책을 손패로·봉기(닫힌 책마다 아군 +1), 군주론 두려움(가장 약한 책부터)·두려운 책의 피해 −1·결말에 두려운 책 모두 묶음, 종의 기원 장르 익히기·익힌 장르 피해 −2·결말 자연선택. 새 갈고리는 없다
- lib/duel.js · data/book-design.json — 춘향전 결말 반격을 다른 상대 모두 → 가장 센 하나로(서른 권에서 60.5% → 59.4%)
- data/duel.json — 새 다섯 권의 수. 3,000판에서 서른 권 모두 42~60%, 선공 47.2%(보정 +5 그대로). 모르그 가 결말이 0회라 흔적은 발단·전개 내내·문턱 하나, 군주론·종의 기원도 발단·전개 내내 모은다
- lib/words.js · lib/duel-ui.js — 규칙 기록 말 열다섯, 판 위 깃발 「흔적」·「두려움」. 화면들의 words.js ?v=16, duel.js ?v=4, duel-ui.js ?v=3, book-frame.js ?v=3, prompt-spec.js ?v=3
- tests/duel.cjs — 새 다섯 권 규칙 확인 27가지, 춘향전 반격이 하나에게만
- tests/run.cjs — 「이기면 전리품 둘」 이 씨앗 하나의 전리품 둘이 덱 밖이라고 가정했다(서른 권에서 하나가 덱 안) — 덱에 있는 책을 뺀 전리품과 견준다
- docs/DUEL_DESIGN.md · docs/GAME_CONCEPT.md · docs/RUN_DESIGN.md · AGENTS.md — 4절 표에 다섯 줄, 5절 균형을 서른 권으로 다시, 9-5절 여섯 번째 다섯 권, "스물다섯 권" → "서른 권"

## 2026-10-22 · claude · 폴드·150% 화면에서 도트 머리가 잘리던 것
- lib/sprite-actor.js — 공방 모음 원본 그대로(grow: 공간이 실제 도트 크기만큼 늘어난다 — 화소 배율 2.625 면 도트가 1.14배, 1.5 면 1.33배로 커진다). 쓰는 화면 넷의 ?v=7
- lib/bookshelf.js · dex.html · run.html — 서재 바닥·서가 상세 무대·서고 복도가 grow 를 쓴다
- tests/shelf-sprite-screen.cjs · tests/dex-dot-screen.cjs · tests/run-sprite-screen.cjs — 폴드 겉·속(2.625)·150% 노트북(1.5)에서 머리가 안 잘리는지

## 2026-10-22 · claude · 책을 펼치면 그 책의 도트가 뛰쳐나와 화면을 거닌다
- lib/bookshelf.js — 펼친 책(reading-dialog)이 열리고 0.56초 뒤, 그 책의 도트 인물이 있으면 그림 장에서 튀어나와 화면 바닥에 내려앉고 가로질러 걷는다(공용 재생기 popOut — dialog 안 맨 위 층, 휴대폰 1배·넓은 화면 2배). 누르면 반응, 책을 닫으면 책으로 뛰어 들어간다. 움직임 끔이면 뛰지 않고 서 있다, 도트 그림을 못 받으면 아무것도 없다. bookshelf.js ?v=12
- lib/words.js — home.sprite.out(뛰쳐나온 도트의 이름). 일곱 화면 words.js ?v=15
- lib/sprite-actor.js — 공방 모음 원본 그대로(뛰쳐나오기 닫는 시간 · 그림 못 받으면 판째 치우기)
- tests/shelf-sprite-screen.cjs — 뛰쳐나오기: 책에서 나온다·바닥에 내려앉는다·이름·거닌다·판은 누름을 지나 보낸다·닫으면 들어간다·동작 줄이기면 서 있다·그림 없음이면 없다

## 2026-10-22 · claude · 도트 재생기 v2 — 여러 인물의 바닥·뛰쳐나오기·카드 열쇠로 찾기
- lib/sprite-actor.js · lib/sprite-actor.css — 공방 모음 원본 v2 를 그대로 복사: floor(공방 메인의 바닥)·popOut(요소에서 튀어나와 화면을 걷는다)·actorFor/forCard(카드 열쇠로 인물). 한 명 재생(create)은 그대로. 화면들의 ?v=6 · .css ?v=4
- tests/sprite-actor-copy.cjs — v2 의 내보내기 일곱

## 2026-10-22 · claude · 도트 재생기를 다섯 공방이 같이 쓰는 모듈로 — 원본은 공방 모음
- lib/sprite-actor.js · lib/sprite-actor.css — 원본을 공방 모음(polos0117.github.io)의 sprite-actor.js·.css 로 옮기고(판 v1) 그대로 복사했다. 셈은 그대로, 대기 시트가 없는 인물도 정지 도트로 서 있다가 걷는다(세 인물은 대기가 있어 달라지는 것 없음). 설명의 book 문서 길을 공방 모음 README 「도트 재생기」로
- index.html · dex.html · run.html · sprite.html — sprite-actor.js ?v=5 · .css ?v=3
- tests/sprite-actor-copy.cjs — 새 검사: 복사본이 원본과 글자 하나 다르지 않다(다섯 저장소 같은 파일) · AGENTS.md — 공용 모듈 한 줄과 검사 목록, 새 인물은 공방 모음의 도트 공방(dot.html)에서

## 2026-10-22 · gpt · 숲속 서재 공간 테마 추가
- lib/workspace-theme.js · lib/workspace.css · lib/words.js — 숲속 서재 선택지와 안내, 초록 잉크·밝은 종이 팔레트. 기존 저장값과 기본 공간을 유지하고 새 선택을 모든 화면에 저장
- lib/room.css · lib/bookshelf.css — 숲이 보이는 창가 배경과 초록 책장. 그림 저장소 backgrounds/forest-study.webp 및 800px 축소본, 배경 끄기와 모바일 구도 지원
- index.html · dex.html · prompt.html · duel.html · run.html · mosaic.html · sprite.html — 일곱 화면의 테마 자산·낱말 표 캐시 버전 일치
- tests/theme-screen.cjs — 네 공간의 글자 대비·선택 저장·배경 끄기·다섯 화면 크기, 모자이크와 도트 진열실의 테마 유지 확인

## 2026-10-21 · claude · 책 다섯 권 더 — 해저 2만 리·천일야화·구운몽·크툴루의 부름·한여름 밤의 꿈
- data/book-design.json — 다섯 번째 다섯 권 설계표: 모험·동화·판타지·로맨스·공포·희극·풍자에 세 번째 책(지역 처음 셋 — 아라비아·당나라 꿈·미국 바다). 정한 말 열셋(재료 logbook_brass·clippings·petal_script, 자세 porthole_gaze·tale_gesture·cloud_recline·recoil_reach·mischief_leap, 팔레트 deep_pearl·lamp_indigo·lotus_cloud·drowned_green·moon_moss). 천일야화는 작자 미상(anonymous), 구운몽은 한지 틀
- lib/prompt-spec.js · lib/book-frame.js — 새 정한 말의 영어, 책 틀 색 다섯
- lib/duel.js — `BOOK` 에 효과 다섯: 해저 2만 리 깊이(받는 피해 −1)·충각(깊이마다 +2, 닫으면 하나 되찾음)·소용돌이(아군도), 천일야화 이야기·하룻밤 미루기·되살리기(이야기 수만큼), 구운몽 인연(양편이 들어올 때)·영화(+1)·깨어남(센 상대 규칙을 잠재움), 크툴루 조각(전개에도)·광기(묶음)·깨어남(상대 힘 반), 한여름 밤의 꿈 꽃즙(휴전)·장난(제 편을 친다)·잔치(약한 아군 +2). 새 갈고리는 없다
- data/duel.json — 새 다섯 권의 수. 3,000판에서 스물다섯 권 모두 45~59%, 선공 45.2%(보정 +5 그대로). 크툴루 결말이 3회라 조각을 전개에도 모은다
- lib/words.js · lib/duel-ui.js — 규칙 기록 말 열일곱, 판 위 깃발 「꽃즙」. 화면들의 words.js ?v=13, duel.js ?v=3, duel-ui.js ?v=2, book-frame.js ?v=2, prompt-spec.js ?v=2
- tests/duel.cjs — 새 다섯 권 규칙 확인 30가지
- tests/dex-recent-screen.cjs — 「새 그림만」 이 풀린 서가 칸 수를 20 고정에서 설계표의 책 수로
- docs/DUEL_DESIGN.md · docs/GAME_CONCEPT.md · docs/RUN_DESIGN.md · AGENTS.md — 4절 표에 다섯 줄, 5절 균형을 스물다섯 권으로 다시, 9-4절 다섯 번째 다섯 권, "스무 권" → "스물다섯 권"

## 2026-10-21 · claude · 도트 걷기 v2 — 다리가 번갈아 나가게
- tools/walk-swap.py — 새 도구: 걷기 반 주기 세 칸 + 다리 표시를 맞바꾼 세 칸. 다리 안내를 붙여 다시 뽑은 시트도 같은 다리만 앞이라(1·4칸이 같다) 뒤 세 칸을 만든다 — alice 스타킹 무늬, 손자 맨 허벅지(그늘·새로 그림), 춘향 신 자리
- data/sprites.json — 세 인물 walk 를 `_walk_v2.png` 로(지난 시트는 그대로), 빠르기 alice 55 → 63·손자 55 → 82·춘향 49 → 52, dy 다시 셈(tools/sprite-bob.py)
- docs/ATELIER_PIXEL_ART_PLAN.md — 10절 걷기 v2 기록, AGENTS.md 도구 줄

## 2026-10-21 · claude · 도트 걷기 다시 뽑기 준비 — 다리 자세 안내
- tools/walk-guide.py — 새 도구: 걷기 다리 자세 안내 그림(3×2 칸, 가까운 다리 남색·먼 다리 회색, 4칸은 1칸의 거울, 두 마디 IK). 생성 시트가 1·3·4·6 칸을 다 "가까운 다리 앞" 으로 그려 다리가 번갈아 나가지 않았다
- docs/ATELIER_PIXEL_ART_PLAN.md — 11절에 걷기 다시 뽑기 지시문(세 인물, 칸마다 다리 자리)과 받은 뒤 정리 순서

## 2026-10-21 · claude · 도트 걷기 — 발이 미끄러지고 오르내림이 다리와 어긋나던 것
- data/sprites.json — 걷기 칸 110 → 200ms(사용자: 더 천천히), 빠르기를 보폭에서 셈(접지 칸의 발 폭 ÷ 반 주기): alice·손자 32 → 55, 춘향 30 → 49. 다리가 몸보다 세 배 빨라 제자리에서 미끄러지듯 걸었다
- data/sprites.json — 걷기 칸마다 dy: 생성 시트의 뒤 세 칸이 오르내림 위상이 어긋나(alice 지나감 칸이 낮다, 춘향은 뒤 절반이 통째로 2줄 아래) 몸이 다리와 따로 출렁였다 → 머리 높이를 접지 가운데·내려앉음 1칸 아래·지나감 1칸 위 곡선에 맞추는 만큼 칸을 옮긴다(±2, 1/3 도트까지)
- tools/sprite-bob.py — 새 도구: 걷기 시트에서 그 dy 를 셈. lib/sprite-actor.js — 칸의 dy 를 실제 화소에 맞춰 옮기고 발밑 그림자는 반대로(땅에 둔다). 화면들의 sprite-actor.js ?v=4
- run.html — 탐험 복도 벽 흐름 120 → 38px(0.7초 × 걷기 빠르기)
- tests/sprites-data.py — 새 검사: 도트 자료 꼴, 그림 저장소가 옆에 있으면 시트 크기·걷기 빠르기 = 보폭 ÷ 반 주기(±15%)·dy 로 맞춘 머리 높이가 다리 교차를 따른다. AGENTS.md 검사 줄, docs/ATELIER_PIXEL_ART_PLAN.md 기록

## 2026-10-21 · claude · 생성기 — 상징 "들지 않는다" 와 손에 쥔 소품이 부딪히던 것, 안나 발단 자세
- lib/prompt-spec.js — SUBJECT 줄의 "Symbols worn as costume motifs, never carried" 에 "폼 글이나 자세가 손에 쥐어 준 한 가지는 예외" 를 더했다. 안나(손가방)·오만과 편견(편지)·걸리버(컴퍼스)·파우스트(플라스크·계약서)·자산어보(공책)는 폼이 소품을 손에 쥐는데 같은 프롬프트가 "들지 말라" 해서, 손이 소품을 어정쩡하게 걸치고 자세가 꼬였다
- data/book-design.json — 안나 발단 자세: "기차 계단을 한 칸 내려서며 … 어깨 너머를 돌아보는" 은 등을 보이라는 말이라 출력 줄(뒷모습 금지)·HOLD BACK(기차는 개방 장면)과 부딪혔다 → 승강장에 몸을 카메라 쪽 3/4으로, 한 손은 모피 깃, 다른 손은 손목에 빨간 손가방(두 손 할 일을 정했다)

## 2026-10-21 · claude · 도트 확대 P2 — 손자·춘향이 서재에, 바닥은 폭에 맞춰
- data/sprites.json — 손자·춘향(정지·대기·걷기·반응, 대기 차례 0→1→2→3, 춘향 걷기 30/초). 서재 바닥·서가·진열실·탐험 복도에 같이 나온다
- lib/bookshelf.js — 바닥 폭에 칸(96px × 1.25)이 드는 만큼만 세운다(휴대폰 둘, 넓은 화면 셋) — 셋이면 휴대폰에서 칸이 겹쳤다. 날마다 차례를 한 칸씩 돌려 모두 나온다. 두 자리는 제 구역 안(칸 반 폭만큼 안쪽). index.html — bookshelf.js ?v=11
- tools/sprite-sheet.py — --rows N(시트마다 프레임 높이 중앙값을 N 줄로, 고른 격자), --grid CxR(프레임끼리 붙으면 기대 경계 가까이 가장 빈 세로줄에서 자른다), 넓은 프레임은 칸 안으로 민다. alice 시트 결과는 바이트 같음
- tests/shelf-sprite-screen.cjs — 한 인물 검사는 alice 만 둔 자료로, 실제 자료로 폭(344·390 둘, 1280 셋)·겹침 없음·다음 날 차례 돎. tests/dex-dot-screen.cjs — 「도트」 표는 자료의 인물 책 모두
- docs/ATELIER_PIXEL_ART_PLAN.md — 확대 P2 결과. AGENTS.md — 서재 줄·도트 정리 도구 줄

## 2026-10-21 · claude · 도트 확대 P1 — 손자·춘향 정지 도트
- tools/sprite-grid.py — --rows N(인물 높이를 N 줄로 나눈 고른 격자, 시작점만 찾는다)·--outline(바깥 윤곽 한 칸). 격자 찾기가 빗나가는 생성 도트용, 인물끼리 키 맞추기. 기본 길은 그대로(alice 결과 바이트 같음)
- tools/sprite_px.py — sample_fixed(고른 격자, 칸 안 최다 색, 어두운 색이 30% 넘으면 그 색)
- docs/ATELIER_PIXEL_ART_PLAN.md — 확대 P1 결과, 반전 허용(손자·춘향), 체크포인트를 확대 P2 대기로. 그림은 book-atelier-img `sprites/sunzi/`·`sprites/chunhyang/`·`records/sprites/`

## 2026-10-21 · claude · 도트를 서가와 진열실에서 — 목록 「도트」 표·상세 도트 줄·sprite.html 진열실
- dex.html — data/sprites.json 을 한 번 받아, 도트 인물이 있는 책의 목록 칸에 「도트」 표(오른쪽 위), 상세의 닮은 그림 줄 밑에 작은 무대(대기·걷기·반응 단추, 인물을 눌러도 반응, 진열실 길). 그림을 못 받으면 줄째 숨김, 자료가 틀리면 표도 줄도 없음. sprite-actor.js·css 를 싣는다
- sprite.html — 도트 시범 → 도트 진열실. 무대는 ?who= 로 고른 인물(없으면 첫 인물), 아래에 인물마다 정지 도트·상태별 칸 띠(원래 크기)·무대에 세우기·서가·만든 기록(그림 저장소 records/sprites/)
- lib/bookshelf.js·css — 서재 바닥이 서면 바닥 밑 글줄에 「도트 진열실」 길. index.html — bookshelf ?v=10·8
- lib/words.js — sprite.title·subtitle(진열실), sprite.gallery·card.*, dex.dot.*, home.sprite.room
- tests/dex-dot-screen.cjs — 새 검사. tests/sprite-screen.cjs — 진열실 6가지. tests/shelf-sprite-screen.cjs — 진열실 길 2가지
- AGENTS.md — 서가·진열실 줄, 검사 줄. docs/ATELIER_PIXEL_ART_PLAN.md — 서가·진열실 기록

## 2026-10-21 · claude · 도트 확대 준비 — 서재 바닥에 셋까지, 손자·춘향 P0
- lib/bookshelf.js — 서재 바닥이 data/sprites.json 의 인물을 셋까지 세운다. 바닥을 나눠 인물마다 제 구역의 두 자리, 처음 자리·대기 시간을 엇갈리게. 못 받은 인물만 빠지고 한 명이라도 서면 바닥이 보인다. 펼친 동안 모두 쉰다. index.html — bookshelf.js ?v=9
- lib/words.js — sprite.name.sunzi·chunhyang
- tests/shelf-sprite-screen.cjs — 여럿(제 구역·못 받은 인물 빠짐·그 인물의 책·모두 쉼) 6가지
- docs/ATELIER_PIXEL_ART_PLAN.md — 확대 P0(손자·춘향, 기준 그림 경로·해시·고른 까닭), 11절 확대 P1 지시문, 체크포인트

## 2026-10-21 · claude · 도트 시범 P5 — 서고 탐험 복도의 길동무
- run.html — 지도 위 복도 띠(Corridor). 덱에서 도트가 있는 첫 책의 주인공이 서고, 방·계단·보스를 고르면 상태는 바로 적고 0.7초 제자리 걸음·벽 흐름 뒤 그 방을 띄운다(누르면 바로). 쉼에서 등불·이긴 뒤 전리품에 반응. 움직임 끔·동작 줄이기·휴대폰 가로·새로고침·도트 없는 덱이면 바로. sprite-actor.js·css 를 싣는다
- lib/sprite-actor.js — wander 옵션(저절로 걷지 않기), march(ms) 제자리 걸음. 화면들의 sprite-actor.js 를 ?v=3
- lib/words.js — run.corridor·run.walker
- tests/run-sprite-screen.cjs — 새 검사. docs/RUN_DESIGN.md 5절·docs/ATELIER_PIXEL_ART_PLAN.md P5 결과·AGENTS.md 탐험 줄·검사 줄

## 2026-10-21 · claude · 도트 시범 P4 — 서재 바닥의 alice
- lib/bookshelf.js — 책장 밑 바닥 줄(.shelf-floor)에 도트 인물 하나(data/sprites.json 의 인물 중 설계표에 책이 있는 것). 누르면 그 책을 펼친다(책장에 없어도), 펼친 동안 pause('reading')·닫으면 resume, 펼침·닫힘 움직임과 초점은 인물에서. 도트를 못 받으면 바닥째 숨김
- lib/bookshelf.css — 바닥 줄(가로 마루결, 테마마다 나무 빛). index.html — sprite-actor.js·css 를 싣고 bookshelf ?v=7·8
- lib/sprite-actor.js — api 를 인물 단추에 단다(el.sprite). data/sprites.json — 배율 1(사용자 결정)
- lib/words.js — home.sprite.floor·home.sprite.actor
- tests/shelf-sprite-screen.cjs — 새 검사. docs/ATELIER_PIXEL_ART_PLAN.md — P4 결과·알려진 문제, 체크포인트 P5 대기. AGENTS.md — 서재 줄·검사 줄

## 2026-10-21 · claude · 도트 시범 P3 — 독립 재생(sprite.html)
- lib/sprite-actor.js·lib/sprite-actor.css — 새 재생 모듈(window.AtelierSprite). 시트 한 장의 background-position·transform 만, 대기 차례·걷기(두 자리, 가는 쪽 반전)·고르기 반응, 고르기는 바로 알리고 반응 중 누른 것은 버린다, pause/resume(이유별)·숨은 탭·화면 밖·움직임 끔·동작 줄이기, 도트 한 칸 = 실제 화소 정수배(fit 이면 낮은 공간에 맞춰 낮춘다), 그림 실패면 숨김
- data/sprites.json — 새 자료. alice 발단 — 칸 96×128·발 기준선·배율 2·반전 허용, 정지·대기(1→4→1→3)·걷기(32/초)·반응 시트와 시간
- sprite.html — 새 예제 화면(머리 항해에 없다). 서재 배경 바닥의 작은 공간, 대기·걷기·고르기·멈춤·1/2/3배·움직임 끔, 고른 횟수
- lib/words.js — sprite.* 낱말. 화면들의 words.js 를 ?v=12(지난 즐겨찾기 낱말 변경에서 빠졌던 것도 함께)
- lib/workspace-ui.js — 부제 있는 화면에 sprite. 화면들의 workspace-ui.js 를 ?v=7 로 맞춤(5·6 이 섞여 있었다)
- tests/sprite-screen.cjs · tests/fixtures/make-sprites.py — 새 검사·가짜 시트. tests/browser-harness.cjs — 그림 저장소 sprites/ 경로, 화소비(dpr)·동작 줄이기(reducedMotion) 열기
- docs/ATELIER_PIXEL_ART_PLAN.md — P3 결과·알려진 문제, 체크포인트 P4 대기. AGENTS.md — 화면 표·검사 줄

## 2026-10-21 · claude · 도트 시범 P2 — alice 대기·걷기·반응 시트
- tools/sprite-sheet.py — 새 도구. 한 장에 격자로 그린 프레임을 찾아(칸 경계에 걸쳐도), 프레임마다 느슨한 격자(10~13px 로 들쭉날쭉한 생성 도트를 따라)로 칸 안쪽 최다 색을 뽑고, 정지 도트 팔레트·발 기준선·몸 중심으로 가로 시트. --fixed-pitch·--cell·--speck
- tools/sprite_px.py — 새 공용(격자 찾기·Lab 팔레트·가까운 색·느슨한 격자). tools/sprite-grid.py 는 이것을 쓰도록 — 결과는 바이트까지 그대로
- docs/ATELIER_PIXEL_ART_PLAN.md — P2 결과(블록 11.6px → 절반 간격 6.0 으로 정리한 까닭, idle 재생 1→4→1→3, walk 오르내림), 체크포인트를 P3 대기로. 그림은 book-atelier-img `sprites/alice/`·`records/sprites/alice/`
- AGENTS.md — 도트 줄에 시트 도구

## 2026-10-21 · claude · 도트 계획 — P2 동작 시트 생성 지시문
- docs/ATELIER_PIXEL_ART_PLAN.md — 11절에 P2 지시문(공통 + idle 4 · walk 6 · react 4, 세로 한 장 격자 칸, 6×6 화소, 정지 도트 6배 첨부)과 받은 뒤 정리 순서

## 2026-10-21 · claude · 도트 계획 — gen2 재작업 요청 문구
- docs/ATELIER_PIXEL_ART_PLAN.md — gen2 를 만든 이어 요청(큰 화소·16색·4등신·장식 절반)을 체크포인트에 적고 P2 지시문에도 넣기로

## 2026-10-21 · claude · 도트 시범 P1 — alice 발단 정지 도트 확정
- tools/sprite-grid.py — 새 도구. 생성 그림의 실제 도트 격자(간격·시작점)를 찾아 칸 가운데 색을 뽑고 Lab 묶음 팔레트로 96×128 셀·발 기준선에 앉힌다(면적 평균 축소는 격자가 어긋나 뭉갰다)
- docs/ATELIER_PIXEL_ART_PLAN.md — P1 결과(gen1 안 씀·gen2 채택·정리 수치·합성 판단), 반전 허용 확정, 체크포인트를 P2 대기로. 그림은 book-atelier-img `sprites/alice/`·`records/sprites/alice/still.json`
- AGENTS.md — 도트 줄에 정리 도구

## 2026-10-21 · claude · 서가 상세 단추 줄 정리 — 담기와 도구 두 줄
- dex.html — 단추·글자가 한 줄에 섞이던 것을 둘로: 위는 담기(♡ 즐겨찾기 + 붙은 칸의 담은 수 링크 ›, 진열 단추 + 붙은 칸의 진열 수), 아래는 도구(움직임·틀·모자이크·생성기 — 테두리 없이 조용히). 묶음마다 role=group 이름
- lib/words.js — dex.fav.count·dex.hall.count 를 수만, 링크 이름 dex.fav.open, 묶음 이름 dex.bar.keep·dex.bar.tools, 진열 수 풀이 dex.hall.count.note
- lib/gallery.css — 붙은 칸 모서리, 담기 줄 글자색. 화면들의 gallery.css 를 ?v=6

## 2026-10-21 · claude · 모자이크 화면 검사를 머리 탭 다섯에 맞춤
- tests/mosaic-screen.cjs — 서고 탐험(run.html)이 머리 항해에 들어와 탭이 다섯이 됐다. 항해 넷을 기대하던 확인 셋(세로·가로·PC)을 다섯으로
- tests/header-layout.cjs · AGENTS.md — 주석과 모자이크 줄의 "탭 넷/다섯" 말을 지금 항해에 맞춤

## 2026-10-21 · claude · 서가 즐겨찾기 — 지금 보이는 그림을 하트로 담고, 공방 모음에서 모아 본다
- lib/favorites.js — 공방 넷과 공방 모음(polos0117.github.io)이 같이 쓰는 즐겨찾기 모듈(판 v1). 원본은 공방 모음의 favorites.js, 글자 하나 다르지 않게 복사했다. 열쇠 atelier_favorites_v1(한 출처라 공방끼리 같은 목록), 약속은 그쪽 README 「즐겨찾기」절
- dex.html — 서가 상세의 바로가기 줄 맨 앞에 하트 「즐겨찾기」(aria-pressed) — 책이 아니라 큰 그림에 떠 있는 그 그림(폼·개방·연출·일상·특별)을 담는다. 담은 수 「즐겨찾기 n」 은 /favorites.html 로, 담았다·뺐다·저장이 막혔다는 알림(aria-live). ?book=&pic= 로 오면 그 그림의 화풍·폼·컷으로 열고, 다음 주소에는 pic 을 끌고 가지 않는다
- lib/words.js — dex.fav.* 낱말 여섯
- tests/dex-favorites.cjs — 새 검사: 하트·저장된 칸의 모양·그림마다 따로·새로고침·link 로 열기·저장 막힘·다섯 크기 44px·넘침·초점, 공방 모음 원본과 같은 파일인가 · AGENTS.md — 공용 모듈 한 줄과 검사 목록

## 2026-10-21 · claude · 도트 계획에 서고 탐험 자리
- docs/ATELIER_PIXEL_ART_PLAN.md — 3절 적용안 표에 서고 탐험(복도 띠 걷기·대기·반응, 덱 첫 책 주인공, P5에서 판단) 한 줄

## 2026-10-21 · claude · 도트 캐릭터 시범 계획 편입과 P0
- docs/ATELIER_PIXEL_ART_PLAN.md — 사용자 검토안을 들이고 검토를 반영(시트 한 장 생성·팔레트 고정 정리, 실제 화소 정수배, dialog 멈춤, P1에 서재 바닥 합성). P0: 시범 alice 발단, 정본·도트 기준 그림 경로와 해시, 파일 자리, P1 생성 지시문
- AGENTS.md — 먼저 읽을 문서 표에 한 줄
- IMAGE_RULES.md — 7절 도트 스프라이트 자리(sprites/, img/ 밖)

## 2026-10-21 · claude · 서고 탐험 화면 — run.html, 머리 탭 다섯, 설계 문서

- run.html — 새 화면. 고르기(책 셋·전적·오늘의 서고·이어가기) → 지도(층·장·등불·덱 막대, SVG 평면도 — 길 닿는 방은 금테·다녀온 방은 흐리게, 갈 수 있는 방 단추, 지난 일 한 줄, 덱 띠) → 싸움(결투 판 조각, 끝나면 결과 띠와 계속) → 전리품·독서대·장면 상자(가득이면 내놓을 책) → 계단·보스 다시 도전 → 끝(갇힘·완주, 함께 간 책). 매 수 저장(book_run_v1), ?seed= 고정 씨앗, ?daily 오늘의 서고(날짜 씨앗), 끝나면 오늘 기록·탐험 전적(book_run_rec_v1). 가로 PC 는 덱이 오른쪽, 세로 폰은 지도를 옆으로 민다
- lib/words.js — run.*(화면 말 60여 개) · nav.run
- lib/workspace-ui.js — PAGES 에 run(탭 다섯), 부제 있는 화면
- lib/gallery.css · lib/workspace.css — 폴드 덮개(344)에서도 탭 다섯이 안 잘리게 아주 좁은 화면 규칙(gallery.css 의 같은 세기 선택자로)
- docs/RUN_DESIGN.md — 새 문서: 뼈대·지도 규칙·걷는 규칙·균형(욕심쟁이 58%)·화면
- tests/run-screen.cjs — 고르기 셋·지도(길 닿는 방만 = node 의 wasm 과 같은 지도)·1층 끝까지(독서대·장면·싸움·전리품)·계단·새로고침·나오기·끝 화면(오늘 기록·전적 한 번만)·오늘의 서고·네 크기 · tests/header-layout.cjs · theme-screen.cjs — 화면 다섯
- AGENTS.md · README.md · rust/README.md · docs/GAME_CONCEPT.md — 탐험 화면·검사·shelf-gen 짓는 법·11절 7번

## 2026-10-21 · claude · 닮은 그림 — 서가 상세의 큰 그림 아래 한 줄, 색인에서 미리 셈한 top-8

- rust/art-core/src/lib.rs — `similarity`(0.40·dHash 해밍/64 + 0.35·색 막대 카이제곱 + 0.25·min(1, Lab 서명 거리/40), 0..1, 대칭) · `similarity_score`(×1000 정수) · `nearest`(점수 오름차순·같으면 번호 차례·자기 자신 없음·한 책 per_group 장까지) · `near_duplicates`. 단위 검사: 같은 그림 0, 흔든 사본 < 0.05, 뒤집은 그림·빨강↔파랑 > 0.5, 대칭, 책 묶기·비김·거의 같은 쌍
- rust/art-index/src/main.rs — `--similar`(`--index`·`--check` 함께): 색인 + 등록부만 읽어 data/art-similar.json 을 쓴다(그림마다 8장, 한 책 2장, near_below 50). 색인을 다시 만들면 다음 단계를 알린다. base64 되읽기·문서 만들기 단위 검사
- data/art-similar.json — 새 파일. 154장 × 8, 73 KB(gzip 7 KB), 한 그림 한 줄. 거의 같은 쌍 없음(가장 가까운 쌍은 같은 책의 폼 ↔ 개방 85). data/art-index.json 은 다시 셈해도 그대로
- lib/mosaic.wasm · mosaic.html — art-core 소스 셈이 바뀌어 다시 지음(맞추기는 그대로), `mosaic.wasm?v=2`
- dex.html — `Similar`: 상세를 처음 열 때 한 번만 받고, 지금 보는 그림의 줄(그림이 바뀌면 같이), 등록부에 없는 그림은 뺀다. 다른 책이면 그 책 상세를 그 그림·그 화풍으로(?book=), 같은 책이면 그 자리에서. 자료가 없거나 틀리면 줄째 안 그린다
- lib/gallery.css · lib/landscape.css — 줄 모양(그 안에서만 옆으로, 칸 72/64px·44px 넘게, focus-visible). 펼친 쪽은 그림 단 밑, 휴대폰 가로는 글 단 밑. `gallery.css?v=5` · `landscape.css?v=4`
- lib/words.js — dex.similar.title · note · label, 낱말 표 `?v=11`(화면 다섯)
- tests/similar.cjs · tests/similar-screen.cjs — 새 검사: 자료가 색인·등록부와 맞나(k ≤ 8·자기 자신 없음·오름차순·한 책 둘까지·서로 같은 점수) / 화면(열 때 받기·그림 따라 바뀜·누르면 그 책 그 그림·같은 책·Enter·자료 없음이면 숨김·다섯 크기)
- docs/ART_INDEX.md · rust/README.md · AGENTS.md — 닮은 그림을 "한 것" 으로: 두 파일 다시 만드는 차례(그림 등록 뒤 색인 → --similar), 무게·고르기·꼴, 검사 목록

## 2026-10-21 · claude · 서고 탐험 — 지도 생성기(Rust → wasm)·탐험 엔진·시뮬레이터, 결투 판 조각 나누기 (화면은 다음 칸)

- rust/shelf-gen — 새 상자. 씨앗 하나로 아홉 층의 평면도(열 4~5, 들어온 자리·가운데 방 2~3·계단/보스, 이웃 열 사이 단조 길, 방 종류 meet·read·rest·scene, 계단 앞 열은 모두 층지기, 4층부터 싸움 하나 더, 짝수 층 쉼, 독서대 하나 이상, 층 안 책 겹침 없음·윗층 책·보스 책 피함, 상대 덱 여섯·전리품 둘·독서대 다섯). 손으로 쓴 JSON, splitmix64, build.rs 소스 셈. cargo test 가 3000 씨앗을 돈다
- lib/shelf-gen.wasm · lib/shelf-gen.js — 지은 wasm(35KB)과 싣개(load·plan·seedOf·nextOf)
- lib/duel.js — newMatch(opts: start 시작 장·chapters 몇 장)·validateDeck(opts.loose: 셋~여섯). 첫 장의 선공 보정은 판의 첫 장에, 마지막 장은 lastChapter — 서고 탐험의 한 장 결투가 쓴다. 보통 판은 그대로
- lib/run.js · data/run.json — 탐험 엔진: 지도 위를 걷는 규칙(enter·fightMove/fightAi·settle·takeLoot·read·scene·descend·challenge·autoPlay). 등불 셋, 덱 셋→여섯, 깊이가 곧 장, 보스는 세 장, 보스에게 지면 다시 도전. 상태는 통째로 JSON(지도 포함)
- lib/duel-ui.js · lib/duel.css — duel.html 의 판 조각(useData·picOf·Pic·Unit·Match·대화상자·speak)과 CSS 를 따로 — 결투와 탐험이 같이 쓴다. Match 의 결과 단추는 actions 로 받고 판 접기는 onForfeit 가 있을 때만
- duel.html — 조각을 가져다 쓴다(동작 그대로)
- tests/duel.cjs — 한 장 결투·시작 장·느슨한 덱 · tests/run-gen.cjs — wasm 소스 셈·330 씨앗 규칙 · tests/run.cjs — 탐험 규칙 47 · tests/run-sim.cjs — 400판 완주율(욕심쟁이 58%, 25~65% 문턱) · tests/duel-sim.cjs 그대로 통과

## 2026-10-21 · claude · 감상 흐름 — 장마다 방의 빛, 명장면 앞의 한 줄, 어디까지 읽었나 리본

- lib/bookshelf.js · lib/bookshelf.css — 장마다 방의 빛(`.reading-mood`): 그 책의 표지·금박 빛(book-frame COVER)을 발단 차고 어둡게·전개 세고 따뜻하게·결말 노을로, 명장면은 한층 세게. 색 변수를 @property 로 등록해 0.6초에 바뀐다. 책이 다가올 때 서고의 빛도 0.42초에 걸쳐 어두워진다(전에는 바로 떴다). 명장면을 열면 장면 글이 어두운 무대에 0.85초 먼저 뜨고 그다음 그림이 열리고 입자는 천천히 — 누르거나 Enter 면 바로 연 상태로. 동작 줄이기·움직임 끄기면 글과 그림이 함께. 책등 리본은 읽는 중이면 책갈피(없으면 마지막) 장의 첫 글자와 명장면 표, 이름 "전개 명장면까지 읽음"·"발단에 책갈피"(책등 단추 이름에도), 다 읽으면 ✓ 그대로
- lib/words.js — home.read.skip · home.read.ribbon.*
- tests/reading-journey-screen.cjs — 움직임을 켠 채: 장마다 빛이 다르다(화면 값도), 명장면 글이 먼저·그림은 그 뒤, Enter 로 건너뛰기, 포커스는 장 제목, 리본 이름이 장·명장면·책갈피를 따른다. 동작 줄이기면 앞의 한 줄이 없다
- docs/SCENE_MOTION.md — 서재 감상의 차례·방의 빛·리본

## 2026-10-21 · claude · 감상 흐름에 움직임 — 켄 번스·명장면 열리기·장면 입자

- lib/scene-motion.js · lib/scene-motion.css — 새 파일(판 1). 정지 그림으로 만드는 움직임: `kenBurns`(씨앗으로 방향·12~20초가 정해지는 느린 밀기), `particles`(캔버스 하나·rAF 고리 하나, 종류 16 — 꽃잎·눈·불티·재·박쥐·먼지·불꽃·물방울·잎·종잇조각·카드·별·비·안개·금빛·반딧불, 크기·화소비에 맞춘 개수와 상한, 화면 밖·숨은 탭이면 멈춤, 한 번 터지기), `reveal`(그림이 그려진 크기에 맞춘 조리개 + 빛 고리·번짐 + 그 장면 입자 터짐 + 켄 번스로 이어지는 밀어 들어가기, 1.1초), `turn`(엇갈려 사라지며 읽는 쪽으로 조금), `ghost`·`snapshot`(갈아 끼운 그림의 정지 사본). 동작 줄이기면 켄 번스·떠도는 입자 없이 빠른 사라짐, 스위치는 `atelier_motion_v1`(공방 넷이 같이), 같은 열쇠로 부르면 앞의 것을 끊는다. 책 말이 없다 — 네 공방에 글자 그대로 복사한다
- lib/bookshelf.js · lib/bookshelf.css · index.html — 감상 그림에 켄 번스, 명장면 장에는 그 장면 입자가 떠돈다. 같은 장의 초상 → 명장면은 열리기, 다른 장 이동·책갈피·마치기는 넘기기(옛 3D 책장 넘김 애니메이션을 걷었다). 링크 줄에 "움직임 끄기·켜기". 책갈피·이어보기·완료·포커스·주소·뒤로 가기는 그대로
- dex.html — 큰 그림에서 폼 ↔ 그 폼의 개방은 열리기(개방으로 갈 때만 입자), 크게 보기는 켄 번스·입자 없음, 링크 줄에 움직임 단추. duel.html — 절정 장면이 그 폼의 초상에서 열리고 그 개방의 입자가 터진다
- data/book-design.json · tools/book-design.py · tests/book-design.py — 개방 60칸마다 `particles` 하나(명장면 글에서: 드라큘라 안개·박쥐·재, 춘향전 꽃잎·비·꽃잎, 자산어보 물방울·안개·물방울, 헤일메리 금빛·별·안개 …), `vocab.particles`, 정한 말 검사(폼은 적을 때만)
- lib/words.js · index.html · dex.html · prompt.html · duel.html · mosaic.html — motion.on·off·note·reduced, 낱말 표 `?v=10`(화면 다섯 같은 판), bookshelf.css `?v=6` · bookshelf.js `?v=7`
- tests/scene-motion.cjs — 새 검사: 같은 파일(판·바깥 없음)·설계표 입자 = 모듈 종류, 입자(화소 변화·숨김·화면 밖·destroy·종류마다), 켄 번스, 열리기·끊기·넘기기·사본, 스위치(저장·새로고침), 동작 줄이기, 서재·서가·크게 보기·결투, 다섯 크기 넘침·오류 없음
- docs/SCENE_MOTION.md · AGENTS.md — API·종류·복사 규칙, 공방마다 자료를 종류로 잇는 법(pkm 타입·myth 원소·건담), 검사 목록

## 2026-10-21 · claude · 결투 전적 — 통산·연승·오늘의 판 연속, 책마다 판·승과 첫 승 도장
- lib/today.js — v2(다섯 저장소 공통): bump 가 atelier_record_v1:book 에 통산 {n, w, streak, best, days, dstreak, dbest} 도 같이 쌓는다. record()·dailyAlive()
- duel.html — 덱 화면 위에 전적 칸(통산 n판 w승·승률·연승(최고)·오늘의 판 연속 일수, 이긴 책 n/20), 책 칸마다 '{n}판 {w}승' 과 첫 승 도장(✓). 판이 끝나면 덱의 여섯 권에 판·승을 더한다(book_duel_rec_v1)
- lib/words.js — duel.rec.title · none · line · daily · books · cell
- tests/duel-screen.cjs — 세 판 뒤 통산 줄·책 칸의 3판·도장 수·이긴 책 수

## 2026-10-21 · claude · 말풍선 — 판에 들어온 책이 그 장의 말을 한다
- data/book-design.json — 스무 권에 voice(발단·전개·결말 한 줄씩). 명대사 인용이 아니라 설계표의 인물로 새로 쓴 말(저작권 문제 없게). 머리말에 뜻
- tools/book-design.py · tests/book-design.py — voice 가 있으면 셋 다 있고 70자까지(없는 책은 그냥 통과)
- lib/speech.js — 새 파일(원본은 지도 저장소 speech.js, 다섯 저장소에 같은 파일). 요소 위에 꼬리 달린 풍선 — 둘까지, 글 길이만큼, 움직임 줄이기면 애니메이션 없이. 화면 말 없음
- duel.html — 내기(내 것도 상대 것도)에 그 책의 그 장 voice 를 자리 위에, 판이 끝나면 이긴 쪽 첫 책이 결말의 말
- tests/duel-screen.cjs — 춘향전을 내면 발단의 말이 풍선으로

## 2026-10-21 · claude · 서가 최근 추가 줄과 새 표 — 등록한 날(added)

- tools/register-images.py — img.json 에 `added` {파일: "YYYY-MM-DD"}. 이번에 새로 적힌 그림만 오늘, 있던 날짜는 그대로, 틀린 날짜는 버린다, `--prune` 으로 빠진 그림은 날짜도. `--backfill-added <그림 저장소>` 는 날짜 없는 그림에만 git 이력의 처음 더해진 날(`git log --diff-filter=A --format=%cs` 와 같은 셈, 얕으면 `--depth` 를 늘려 받고 그래도 잘린 경계 커밋의 날짜는 안 쓴다). 날짜는 지어내지 않는다 — 이력에 없으면 날짜 없이 둔다
- data/img.json — 지금 등록된 154장 모두 그림 저장소(얕지 않은 로컬 체크아웃) 이력에서 한 번 채웠다(10-16 ~ 10-21). 워크플로의 그림 저장소 체크아웃은 기본 얕은 받기라 거기서는 채우지 않고 새 그림의 오늘만 적는다 — 워크플로는 안 고쳤다
- dex.html · lib/dex-filter.js · lib/img.js — 목록 맨 위(공간 띠 밑) "최근 추가": 7일 안에 등록된 그림, 새 날짜부터 24장, 줄 안에서만 옆으로 구른다. 누르면 그 책 상세를 그 그림(화풍·폼·컷)으로 연다(`?book=`), 돌아오면 그 칸에 초점. 없으면 줄째 숨는다. 지난번에 들른 뒤 들어온 그림은 목록 칸·최근 추가 칸 왼쪽 위에 "새"(대표 그림 목록은 그 책에 새 그림이 있으면, 컷을 고른 목록은 그 그림이). 들른 표는 시계가 아니라 그때 자료의 가장 늦은 날짜와 그날의 그림으로 적어(`book_dex_seen_v1`) 등록기(UTC)와 보는 사람의 날짜가 어긋나도 빠지거나 겹치지 않는다. 처음 오면 새 표 없음, 떠날 때(pagehide·숨김) 적고 이번 들름(30분 넘게 비우지 않으면, 새로고침 포함)은 기준이 그대로. 작업 현황에 "새 그림만"(새 그림이 있을 때만)
- lib/gallery.css · lib/landscape.css — 최근 추가 줄(넓으면 이름이 왼쪽, 좁으면 위, 휴대폰 가로는 검색 줄 밑 낮게)·새 표. 칸 44px 넘게, focus-visible
- lib/words.js · index.html · prompt.html · duel.html · mosaic.html — dex.recent.* · dex.new.* · dex.art.new, 거르기 안내에 새 그림만. 같은 날 감상 흐름이 올린 `?v=8` 위에 낱말 표 `?v=9`, img.js·dex-filter.js `?v=2`, gallery.css `?v=4`, landscape.css `?v=3` — 화면 다섯 모두 같은 판
- tests/register-images.py · tests/dex-recent-screen.cjs — 등록한 날 갈래와 git 이력 채우기(교체·지운 것·얕은 저장소 경계), 줄·새 표·새 그림만·다섯 크기(344×882·390×844·844×390·690×829·1280×900) 브라우저 검사
- tests/gallery-screen.cjs — "첫 화면에 그림" 을 최근 추가 줄이 있으면 그 줄로 보고, 책 칸은 첫 화면 안에서 시작하는지 따로 본다(줄이 책 칸을 백여 px 밀어 690 폭에서 600 선을 넘었다)
- data/art-index.json — `cargo run --release -p art-index` 로 다시 셈했다. 154장 그대로(이미 최신이라 바뀐 줄 없음)
- AGENTS.md · IMAGE_RULES.md — 서가 표에 최근·새, 검사 목록, 등록한 날과 한 번 채우기

## 2026-10-21 · gpt · 한 권을 꺼내 감상하고 서고로 돌아오는 흐름

- lib/bookshelf.js — 발단·전개·결말의 초상과 명장면을 순서대로 넘긴다. 장면 책갈피·마지막 장·감상 완료를 book_reading_v1 에 저장하고 다시 열면 이어본다. 마지막 장 뒤 여운 화면에서 책을 꽂거나 책갈피로 돌아간다. 서고에 돌아오면 같은 책등에 포커스와 리본·완료 표시가 남는다. 기존 주소·뒤로 가기와 연동, 그림 없음·저장 차단에도 감상은 계속된다
- lib/bookshelf.css — 펼친 책의 그림과 조작부는 화면에 남기고 본문만 스크롤. 작은 화면·가로 화면·폴드 대응, 장 넘김과 책 복귀 연출, 동작 줄이기·키보드 포커스 지원
- lib/words.js · index.html · dex.html · prompt.html · duel.html · mosaic.html — 감상 안내 문구와 새 자산 버전. 동시에 추가된 모자이크 진입 링크도 현재 장면에 맞춰 보존
- tests/reading-journey-screen.cjs — 다섯 화면 크기에서 세 장 감상·명장면·책갈피·새로고침·이어보기·완료·책등 포커스·스크롤 복귀·그림 없음·저장 차단 확인

## 2026-10-21 · claude · 모자이크 — 그림 한 장을 서가의 조각으로 (Rust → WebAssembly)

- rust/ — 새 cargo 작업 공간. `art-core`(2×3 칸 Lab 서명·dHash 64·Lab 4×4×4 색 막대·칸마다 조각 고르기: 벌점·최대 횟수·이웃 간격·씨앗, 단위 검사), `art-index`(등록된 그림만 읽어 색인 쓰기, `--check`), `mosaic-wasm`(`extern "C"` 내보내기 + 포인터·길이, 소스 셈을 wasm 안에). 다시 짓는 법은 rust/README.md
- lib/mosaic.wasm · lib/mosaic.js — 크기 우선 판으로 지은 wasm(31 KB, 바깥에서 받는 것 없음)과 손으로 쓴 싣개·화면 없는 셈(칸·자르기·씨앗·파일 이름)
- data/art-index.json — 그림 저장소 썸네일 154장의 서명·dHash·색 막대(38 KB). 그림을 더하면 다시 만든다(등록 흐름은 그대로, 색인에 없는 그림은 모자이크가 건너뛴다)
- mosaic.html — 바탕 고르기(책 → 그림, `?file=`), 조각 밀도 거칠게·보통·촘촘하게(32·48·72칸), 휴대폰 배경 1170×2532·세로 포스터 2048×3072, 원본 겹치기 0–40%, 한 그림 반복, PNG/JPEG 받기, 다른 배치. 쓰인 조각만 받고 못 받으면 빼고 다시 맞춘다, 줄 단위로 나눠 그린다. 조각을 누르거나 방향키로 옮기면 그 책·그 그림과 서가 링크. wasm 이 없으면 낱말 표의 말. 세로·휴대폰 가로·PC 배치
- dex.html · lib/bookshelf.js · lib/bookshelf.css · index.html — 서가 상세 틀 단추 옆 "모자이크로 만들기"(지금 큰 그림), 서재 펼친 책에도 같은 길(초상·개방 따라). 머리 항해는 344 폭에 다섯이 안 들어 그대로 넷
- lib/words.js · lib/workspace-ui.js — 모자이크 말 전부, 모자이크 화면의 머리 소개. 낱말 표 판은 화면 다섯 모두 `?v=7`(duel.html · prompt.html 도 — 새 말이 캐시의 옛 표에 막히지 않게)
- tests/mosaic.cjs · tests/mosaic-screen.cjs · tests/fixtures/make-art-index.py · tests/dex-screen.cjs · tests/browser-harness.cjs — 묵은 wasm(소스 셈)·같은 씨앗·최대 횟수·간격·색인 꼴, 화면 61가지, 서가·서재 단추. 검사 서버의 그림 응답에 GitHub Pages 처럼 `Access-Control-Allow-Origin: *`
- docs/ART_INDEX.md · AGENTS.md · .gitignore — 색인 꼴·다시 만들기·다음 일 "닮은 그림" 계획(거리 = 해시 해밍 + 색 막대 카이제곱 + Lab 서명, top-k 는 따로 `data/similar.json`), `rust/target/` 은 올리지 않는다

## 2026-10-21 · claude · 결투 「오늘의 판」과 오늘 기록 — 공방 지도가 읽는다
- lib/today.js — 새 파일. 다섯 공방이 한 출처(polos0117.github.io)라 localStorage 를 같이 쓴다: 판이 끝나면 atelier_today_v1:book 에 {d, n, w, daily, at, seen} 한 칸(bump), 다녀가면 seen(visit), 날짜 씨앗(seed), ?daily(isDaily). 모양의 약속은 지도 저장소 README 「오늘 기록」절, 다섯 저장소에 같은 파일
- duel.html — 덱 화면에 「오늘의 판」 단추(날짜가 씨앗 → 하루 동안 같은 상대 덱·같은 순서·같은 선공)와 오늘 n판 w승·끝냈나 글, ?daily 로 오면 덱이 갖춰졌을 때 바로 시작, 판이 끝나는 수에서 오늘 기록 한 칸(st.recorded 가 두 번을 막는다), 결과 머리에 「오늘의 판」 표, 열면 다녀간 자국
- lib/words.js — duel.deck.daily · daily.note · daily.done · today, duel.result.daily
- tests/duel-screen.cjs — 끝난 판 둘이 오늘 기록에(n 2·daily 아직·오늘 날짜), 덱 화면의 오늘 2판, 오늘의 판을 두 번 열면 상대 덱·손패 순서·선공이 같다, 끝내면 n 3·daily, 결과의 표, 덱 화면의 끝냈다 표시
- AGENTS.md · docs/GAME_CONCEPT.md — 결투 화면 표와 11절 6번에 오늘의 판·오늘 기록

## 2026-10-20 · claude · 책 다섯 권 더 — 열 장르에 두 권씩

- data/book-design.json — 프로젝트 헤일메리(SF)·안나 카레니나(비극)·괴도 신사 아르센 뤼팽(추리)·파우스트(사상)·자산어보(과학) 설계표(앞 커밋). 결투에 맞춰 안나 발단 "(최대 3)" → "(최대 2)", 헤일메리 전개 연료에 "(최대 4)"
- lib/prompt-spec.js · lib/book-frame.js · docs/GAME_CONCEPT.md — 새 정한 말의 영어, 책 틀 색 다섯, 9-3절 네 번째 다섯 권(앞 커밋). 결투 안내의 "열다섯 권" → "스무 권"
- lib/duel.js — `BOOK` 에 효과 다섯: 헤일메리 표본(받는 피해 −1)·연료·선생님(아군 타격 +1), 안나 열정·시선·기차(맞은편과 함께 닫힌다), 뤼팽 예고장·변장(빈 자리로)·훔치기, 파우스트 계약(+2)·빚(어느 자리든)·갚기, 자산어보 표식(+1)·번짐(같은 장르)·기록. 갈고리 둘(`allyPlayed` · `chapterEnd`), 들어오며 치는 첫 타격도 `targets` 를 거친다
- data/duel.json — 새 다섯 권의 수. 스무 권에서 선공 41% → `first_bonus` 4 → 5, 춘향전 60.2% → 절개 `max` 2 → 1, 안나 열정 `max` 3 → 2
- lib/words.js · duel.html — 새 규칙 기록 말 열아홉, 판 위 깃발(예고장·표식·표본·선생님), 규칙 한 장의 선공 보정 "+n" 은 자료에서
- tests/duel.cjs · tests/duel-sim.cjs · tests/duel-screen.cjs — 새 다섯 권 규칙 확인, 책 수는 설계표에서(15 고정 걷기), 춘향전 절개 문턱은 자료에서
- docs/DUEL_DESIGN.md · AGENTS.md — 4절 표에 다섯 줄, 5절 균형을 스무 권 3,000판으로 다시

## 2026-10-20 · claude · 크게 보기 「원본 열기」를 「원본 크기」로

- dex.html — 크게 보기의 「원본 열기」는 그림 파일을 새 창으로 열었는데, 홈 화면 앱(허브 범위 `/`)에서는 같은 앱 창에 그림만 떠서 돌아올 길이 없었다. 새 창 대신 크게 보기 안에서 제 픽셀 크기로 펼쳐 손가락·휠로 미는 「원본 크기」 단추로(다시 누르면 「화면에 맞추기」, 넘기면 다시 맞춘다). 원본 크기에서는 넘기기 손짓을 끈다
- lib/words.js · lib/gallery.css — 단추 말, 원본 크기 칸(가로·세로로 굴림)
- tests/gallery-screen.cjs — 새 창이 안 열리고, 제 픽셀 크기로 펼치고, 다시 누르면 맞추는지

## 2026-10-20 · claude · 휴대폰 서재 탭, 결투 판 접기, 서재 아래 링크 카드 걷기

- lib/workspace.css · lib/gallery.css — 휴대폰에서 숨기던 서재 탭을 되살렸다. 탭이 넷뿐이라 344 폭에서도 한 줄에 든다(간격·안쪽 여백을 줄였다). pkm 시절 "연구소·일곱 탭" 주석도 고쳤다
- lib/workspace-ui.js — 머리의 서재 링크를 문양 하나로 줄였다. 화면 제목("서가"·"결투")을 감싼 링크의 접근성 이름이 "서재" 라 보이는 이름과 어긋났다(WCAG 2.5.3). 제목은 이제 링크가 아니다
- duel.html · lib/words.js — 한 판 도중 손패 줄에 "판 접기". 확인 상자(alertdialog — 기본 포커스는 계속 두기, Esc·바깥 누르기면 그대로, 그동안 상대도 기다린다)를 거쳐 판을 지우고 덱 고르기로. 고른 여섯 권은 남는다. 끝난 판에는 없다(덱 바꾸기가 있다)
- index.html · lib/words.js · lib/workspace.css · lib/gallery.css — 서재 아래 "01 / SHELF·02 / STUDIO·03 / DUEL" 링크 카드 셋을 지웠다. 위 탭과 같은 길이고 다른 곳에서 쓰지 않는다
- tests/header-layout.cjs — 다섯 크기 모두 탭 넷이 보이는지, 머리의 링크는 글자 없는 문양 하나뿐이고 제목은 링크가 아닌지. tests/duel-screen.cjs — 판 접기의 포커스·inert·Esc·계속 두기·접기(덱은 그대로)

## 2026-10-20 · claude · 주소에 상태 남기기 — 서가 상세·생성기·펼친 책

- dex.html — 상세를 열면 기록 칸에 ?book=<열쇠> 를 싣는다(pushState). 상세 안에서 책을 넘기면 주소만 바꾸고(replaceState), 앞으로 가기면 다시 그 책. 상세에서 새로고침해도 그 책이고 기록 칸이 늘지 않는다. 바로 온 ?book= 주소는 목록 칸 위에 상세 칸을 쌓아 뒤로 가기가 목록으로 간다
- lib/prompt-ui.js — 고른 책·모드를 ?book=&mode= 로 늘 적는다(replaceState — 고르기마다 기록이 쌓이지 않게). 주소의 모드가 저장값보다 먼저다. 공유한 주소가 그 책·그 모드로 열린다
- lib/bookshelf.js · index.html — 책을 펼치면 ?open=<열쇠>(서가의 ?book= 과 짝). 닫거나 뒤로 가기면 빠지고 포커스는 그 책등으로, 새로고침·앞으로 가기·공유면 그 책이 펼쳐진다
- tests/dex-screen.cjs · tests/prompt-screen.cjs · tests/bookshelf-screen.cjs — 주소·새로고침·뒤로·앞으로·공유 주소를 본다

## 2026-10-20 · claude · 글꼴을 실제로 싣고, 영어 어깨 글자를 걷다

- index.html · dex.html · prompt.html · duel.html — Google Fonts 에서 명조(Noto Serif KR 500·600·700)와 고딕(IBM Plex Sans KR 400–700)을 싣는다. preconnect 두 줄 + display=swap. 못 받으면 기기 글꼴로 그대로 뜬다(검사는 바깥이 막힌 채로 돈다)
- lib/workspace.css · lib/gallery.css — 본문은 IBM Plex Sans KR 를 먼저. 제목·책등은 이미 쓰던 --gallery-serif(Noto Serif KR). .editorial-kicker 는 고정폭·자간 큰 대문자 꼴을 버리고 본문 글꼴로
- lib/bookshelf.css — 책등·판·쪽 번호의 Georgia 를 같은 명조로. 걷어 낸 어깨 글자 자리의 규칙도 지웠다
- duel.html — 정의되지 않은 var(--display) 대신 --gallery-serif(절정 제목·이름표)
- lib/words.js · lib/workspace-ui.js · lib/bookshelf.js · dex.html · lib/room.css — "LIBRARY × ATELIER / BOOK / 001"·"STORIES THAT FIGHT"·"THE PRIVATE LIBRARY"·"A STORY BETWEEN THE PAGES"·"THE LITERARY PORTRAITS" 를 지웠다(정보가 없는 장식). 같은 사이트 안 링크의 ↗ 도 뺐다(서가에서 자세히 보기·책 고르기·생성기에서 열기·서가에서 보기·서가 칸). 원본 그림을 새 탭으로 여는 링크의 ↗ 만 남는다
- tests/header-layout.cjs — 화면 넷의 글꼴 링크(명조·고딕·swap·preconnect)와 영어 어깨 글자가 없는지 본다. tests/bookshelf-screen.cjs — 펼친 책의 서가 링크에 ↗ 가 없는지

## 2026-10-20 · claude · 책등 빛을 그 책의 팔레트에서, 제목은 한 줄로 다

- lib/bookshelf.js — 이름 해시로 여섯 색 중 하나를 고르던 것을 없애고, 서가 장정 틀과 같은 lib/book-frame.js 의 표지·금박 빛으로 책등을 칠한다. 양장은 가죽 빛 바탕에 금박(대비 4.5 가 안 되면 양피지 빛 글자), 한지 선장은 한지 바탕에 그 책의 실 빛, 죽간은 대나무에 그 책의 끈 빛. 높이는 제목 길이에서 정하고, 펼친 책 그림에 width/height 를 준다
- lib/bookshelf.css — 책등 제목이 잘리거나("프랑켄슈타이") 두 단으로 갈리던 것을 고쳤다. 제목 칸 높이(100cqh)를 글자 수로 나눠 글자 크기를 줄이고 한 줄로 둔다. 긴 제목은 문양을 뺀다
- index.html — lib/book-frame.js 를 싣는다
- tests/bookshelf-screen.cjs — 책등 빛 = 그 책의 COVER(양장 바탕·한지 실·죽간 끈), 책마다 다른 빛, 다섯 크기에서 제목이 한 줄로 칸 안에 드는지 본다

## 2026-10-20 · claude · 결투 크게 보기·절정 대화상자 접근성

- duel.html — 크게 보기·절정이 서가의 Zoom 처럼 연다: 닫기 단추로 포커스, 뒤쪽 판은 inert, Esc 로 닫기, Tab 은 안에서만, 닫으면 연 자리로 포커스. aria-modal 을 달았다. 절정은 2.2초 뒤 저절로 닫히던 것을 없애고 누르거나 Esc 로 닫게 했다(그동안 상대 차례도 기다린다). 움직임 줄이기면 나타나는 움직임을 끈다
- tests/duel-screen.cjs — 두 대화상자의 포커스·inert·Tab·Esc·포커스 되돌림, 절정이 3초 뒤에도 남는지 본다. 상대 절정이 뜨면 닫고 차례를 기다린다

## 2026-10-20 · claude · 화면 다듬기 스킬 둘

- .claude/skills/frontend-design/ — 화면을 새로 만들거나 손볼 때 흔한 기본값을 피하고 주제에 맞는 색·서체·배치를 정하게 하는 지침. anthropics/skills 의 것을 그대로(Apache 2.0, LICENSE.txt 같이)
- .claude/skills/web-design-guidelines/ — "UI 검토해 줘" 에 화면 코드를 Vercel Web Interface Guidelines(접근성·포커스·터치 자리·대비)로 검사. 쓸 때마다 지침 원문을 GitHub 에서 받는다. vercel-labs/agent-skills 의 것을 그대로

## 2026-10-20 · claude · find-skills 스킬

- .claude/skills/find-skills/SKILL.md — "이런 일 하는 스킬 있나" 를 물으면 공개 스킬 모음(skills.sh, `npx skills find`)에서 찾아 설치까지 돕는 스킬. vercel-labs/skills v1.7.4 의 것을 그대로(MIT)

## 2026-10-20 · gpt · 회전 진열대를 책장과 펼친 책으로
- index.html · lib/bookshelf.js · lib/bookshelf.css — 자동 회전을 없애고 책등이 꽂힌 목제 책장으로 바꿨다. 책을 누르면 앞으로 나와 펼쳐지고, 왼쪽 인물 그림·오른쪽 소개에서 개방 보기와 서가 상세로 이어진다. 좁은 세로 화면은 그림과 소개를 위아래로 읽는다.
- 책장 — 공간별 진열 목록을 유지하고 기본 책 순서를 고정했다. 두께·색·문양·한지/죽간 장정을 구분하며, 포인터와 키보드로 표지를 미리 볼 수 있다. 세 공간은 목재 색과 기존 배경을 공유한다.
- 펼친 책 — 닫기·Esc·바깥 누르기, 포커스 가두기와 원래 책등으로 복귀, 배경 스크롤 잠금, 화면 회전 후 복귀, 동작 줄이기, 그림 없는 책의 안내를 지원한다.
- lib/workspace.css · lib/landscape.css · lib/room.css — 쓰지 않는 회전 진열대 스타일·반복 애니메이션을 제거하고 화면별 CSS 캐시 버전을 갱신했다.
- lib/words.js · AGENTS.md — 책장 문구와 현재 화면 구조·검사 목록을 갱신했다.
- tests/bookshelf-screen.cjs · tests/dex-screen.cjs · tests/landscape-screen.cjs — 새 책장 동작과 기존 진열 연동, 가로 화면 검사를 새 구조에 맞췄다.

## 2026-10-20 · gpt · 달빛 서고·고요한 서재 공간 배경
- lib/workspace-theme.js · lib/workspace.css · lib/room.css — 세 공간의 색상, 배경 경로와 모바일 축소본 경로를 분리했다. 본문은 불투명 바탕에 두며 배경 끄기가 모든 공간·화면 크기에서 우선한다.
- lib/workspace-ui.js · lib/words.js — 설정과 서재에서 공간을 고를 수 있고, 이름·소개·문양·진열 목록이 선택한 공간을 따른다. 다른 atelier의 저장값과 기존 진열 목록은 보존한다.
- index.html · dex.html · prompt.html · duel.html — 공용 자산 캐시 버전을 올렸다.
- book-atelier-img/backgrounds — 사용자가 제공한 달빛 서고·한옥 서재 이미지를 1536px WebP(약 208~236 KiB)와 800px 모바일본(약 56~61 KiB)으로 등록했다. 생성 기록은 records/backgrounds에 보관한다.
- tests/theme-screen.cjs · tests/browser-harness.cjs — 세 공간 × 네 화면 × 다섯 화면 크기에서 공간 선택·설정 저장·배경 끄기·이미지 경로·글자 대비·스크롤을 확인했다. 실제 배경을 시험할 BACKGROUND_DIR을 지원한다. 가로 화면 검사와 결투 한 판 끝까지 진행·화면 회전 검사도 통과했다.
- lib/room.css — 공간별 이미지 선택보다 배경 끄기 설정이 우선하도록 CSS 선택자의 우선순위를 수정했다.

## 2026-10-20 · gpt · 햇살의 도서관 — 공간 배경
- 기존 색상 테마 선택을 햇살의 도서관으로 새로 구성했다. 상단과 바깥 여백에는 창과 책장이 보이고, 작품·본문 뒤에는 불투명한 종이 바탕을 둔다. 서재·서가·프롬프트·결투가 같은 색을 쓴다.
- 설정에서 도서관 풍경 / 종이 바탕을 고른다. book 전용 설정 키를 사용하고, 이전에 선택한 테마의 진열 목록을 한 번 복사한다. 다른 테마의 기존 진열 목록과 공용 설정은 그대로 보존한다.
- 배경은 book-atelier-img/backgrounds에 보관한다. 1536px WebP 약 216 KiB, 모바일 800px 약 64 KiB. 배경을 못 받아도 종이 바탕이 유지되고, CSS 배경이므로 로딩 중 배치가 움직이지 않는다.
- 데스크톱·모바일·가로 화면, 글자 대비, 키보드 감상, 설정 유지와 진열 이전을 검증했다.

## 2026-10-20 · claude · 폴드 덮개 가로(882×344)도 첫 화면에
- lib/landscape.css — 서가 목록: 장르 띠·검색 조건·권 수와 크기 단추를 한 줄에(세 줄이면 덮개 가로에서 책 칸이 안 보였다), 책 칸 조금 더 좁게. 프롬프트: 책 고르기도 왼쪽 단으로 넣고 결과를 오른쪽 단 맨 위부터 붙인다(전에는 책 고르기 줄 밑에서 결과가 시작해 덮개에선 거의 안 보였다). 서재: 높이 400 아래에선 글 띠의 머리말·꼬리표를 접고 소개 두 줄.
- duel.html — 가로 낮은 화면의 덱 고르기 칸을 좁게 여럿(다섯 칸이면 그림 하나가 화면보다 높았다).
- tests/landscape-screen.cjs — 882×344 를 더하고, 크기 단추도 같은 줄인지.

## 2026-10-20 · claude · 휴대폰 가로 화면 — 서재·서가·프롬프트
- lib/landscape.css(새) — 가로이고 높이 550px 아래일 때만. 서가 목록은 안내문을 접고 장르 띠·검색 조건을 한 줄에, 책 칸을 좁게 여럿 — 첫 화면에 책 그림이 보인다(전에는 머리글·안내문·장르 단추가 첫 화면을 다 먹었다). 책 보기는 큰 그림을 남는 높이에 맞춰 왼쪽에, 글은 오른쪽. 프롬프트는 책 고르기를 한 줄로, 설정은 왼쪽·결과는 오른쪽에 붙여 둔다(설정을 내려도 결과가 보인다). 서재는 진열대를 화면 높이에, 글을 왼쪽 띠로. 세로·폴드·PC·결투는 그대로.
- index.html · dex.html · prompt.html — gallery.css 뒤에 landscape.css.
- lib/prompt-ui.js — 결과 칸에 studio-out 표시(오른쪽 단 자리).
- lib/gallery.css — 머리글 소개 문장을 한 줄(말줄임)로. 690 폭에서 프롬프트 화면만 소개가 두 줄이 되어 제목이 9px 올라가 header-layout 검사가 깨져 있었다.
- tests/landscape-screen.cjs(새) — 844×390·915×412·740×360 에서 첫 화면 책 칸·한 줄 거르기·큰 그림이 화면 안·결과 오른쪽 붙임·서재 진열대·가로 넘침 없음, 세로는 그대로.
- AGENTS.md — 새 검사.

## 2026-10-20 · claude · 결투 화면 — 가로·세로 두 배치, 크게 보기
- duel.html — 판(.duel-board)을 CSS 그리드로: 영역(bar·hint·foe·me·hand·log·extra)만 방향에 따라 다르게 놓는다. 세로는 위 상대·아래 나·손패 맨 아래, 가로(너비 600 이상)는 펼친 책 — 왼쪽 면 나(자리·손패)·오른쪽 면 상대(자리·기록), 가운데 접힌 선, 맞은편은 번호 ①②③. 발단→전개→결말은 어느 배치든 왼쪽→오른쪽. 휴대폰 가로(높이 550 이하)는 자리 그림 60×72, 손패 그림·수치 숨김, 힌트 접고 고르기 모드는 위에 띄워 844×390 한 화면에(머리 자리는 안 건드린다). 자리·손패마다 ⌕ 크게 보기(그 폼 그림·역할 수치·고유 규칙 쓰임, 화면 가득), 표적이 아닌 책은 눌러도 크게. 자리·손패는 단추 안에 단추가 안 들어가게 칸(div) + 누르기(.pick) + ⌕(.zoom). 절정·크게 보기는 가로에선 그림 왼쪽·글 오른쪽. 한 판 도중 돌려도 같은 상태를 다른 그리드에 그린다.
- lib/words.js — duel.zoom · duel.zoom.power.
- tests/duel-screen.cjs — 휴대폰 가로(844×390)·세로(390×844)·폴드 안쪽·PC 넷에서: 배치(가로는 왼쪽 나·오른쪽 상대·손패 내 면 아래·자리 번호, 세로는 위 상대·아래 나·손패 맨 아래), 발단→결말 왼쪽→오른쪽, 가로 넘침 없음, 휴대폰 가로는 한 화면, 크게 보기 화면 가득, 한 수 두고 돌려도 판·기록 그대로이고 배치만 바뀜, 끝까지 세 장.
- docs/DUEL_DESIGN.md — 2절 기준표에 '가로·세로 두 배치에 다 들어가나', 3-8절 배치.
- AGENTS.md — 결투 화면 두 배치, 검사 설명.

## 2026-10-20 · claude · 결투를 기획·지침에
- docs/GAME_CONCEPT.md — 3절을 책장 넘기기 결투로(폼 = 시간, 자리 셋·세 턴, 절정, 상성·역할·고유 규칙), 11절에 결투 완료와 다음 숙제.
- AGENTS.md — 첫 줄·문서 표·화면 표에 결투, 규칙 1 에 결투의 폼 = 장과 책을 더할 때 할 일, 검사 목록에 duel·duel-sim·duel-screen.
- README.md — 화면에 결투, 결투 문서.
- duel.html — 같은 때 올라온 문학 화보집 머리(lib/gallery.css)를 결투 화면도 두른다 — 화면 넷의 머리 자리가 같게.

## 2026-10-20 · claude · 결투 화면 — 휴대폰 세로 한 화면에서 AI 와 한 판
- duel.html — 덱 고르기(열다섯 권에서 여섯, 자동·비우기) → 대결: 위 막대(장·턴·차례·합·가져간 장·상대 손패·본 손패), 상대 자리 셋·내 자리 셋(그 폼 초상, 힘·토큰·깃발), 손패 한 줄(발단 폼 그림·역할·수치), 손패를 고르면 빈 자리가 표적·내 책을 누르면 칠 상대가 표적·절정은 내 책 고르기·고유 규칙 수(드라큘라)·넘기기·규칙 한 장, 절정이 터지면 그 폼의 개방 그림이 판 전체 장면으로, 기록 여섯 줄, 결과(세 장 합)와 다시·덱 바꾸기. 판은 매 수 localStorage(book_duel_v1)에 — 새로고침해도 이어진다. 상대 AI 는 0.65초 뒤에 둔다. 그림은 lib/img.js·data/img.json 으로, 없으면 이름표.
- lib/words.js — nav.duel · home.duel.* · duel.* (덱·막대·단추·힌트·깃발·기록·결과·규칙 다섯 줄·고유 규칙이 돈 순간 47개).
- lib/workspace-ui.js — PAGES 에 duel(머리 탭 넷, 서재의 길 하나), 부제 있는 화면.
- tests/duel-screen.cjs — 덮개 크기: 덱 고르기·저장, 자리 셋씩, 짜 둔 판으로 내기(들어오며 친다)·공격·절정 장면(단옷날 그네)·규칙·새로고침·끝까지 세 장·다시·덱 바꾸기·상대 차례. 누르는 자리 44px·가로 넘침 없음·낱말 표 열쇠.
- tests/theme-screen.cjs · tests/header-layout.cjs — 화면 넷(결투 포함).
- lib/duel.js · data/duel.json · data/book-design.json · tests/duel.cjs · tests/duel-sim.cjs · docs/DUEL_DESIGN.md — 균형 손질 둘: 춘향전 결말 반격은 맞은편 말고 다른 상대에게만(59 → 58%), 손자병법 자리 바꾸기는 형세 하나(결말 7 → 16회). 빠른 모드(--quick)는 문턱을 보고만 한다. 5절 표를 최종 수치로.

## 2026-10-20 · claude · 책 결투 시뮬레이터와 균형
- tests/duel-sim.cjs — 욕심쟁이 AI 둘이 무작위 여섯 권 덱으로 3,000판. 책별·장르별 승률, 폼별 규칙이 돈 횟수, 선공 승률, 절정 역할. 책이 40~60% 밖이거나 선공이 밖이거나 어느 폼 규칙이 한 번도 안 돌면 실패.
- lib/duel.js — 균형 손질: 프랑켄슈타인 결말은 결말에 들면 저절로 넘기고 떠난다(아군이 있을 때, 조각마다 +2), 드라큘라는 발단·전개 내내 친 책에 자국·데려온 책이 그녀 자리에 선다, 바스커빌은 상대 손패가 비면 판 위 가장 센 책을 공개, 보물섬 항해·손자병법 형세는 발단·전개 내내(자리 바꾸기는 장마다 한 번), 오만과 편견은 들어서며 판 위 상대도 판정하고 판정한 책은 내 책 모두가 +2(allyStrike 갈고리), 춘향전 절개 상한. 스스로 떠난 책(left·dawn)은 AI 값에서 패배로 안 센다(lost). 공격도 기록(t:'attack'). 한글 리터럴을 없앴다 — 폼 이름은 설계표 form_key 차례에서(stagesOf).
- data/duel.json — 바스커빌 단서 2, 드라큘라·반지·보물섬 문턱 2, 춘향전 절개 상한 2, 정찰 절정 −2.
- tests/duel.cjs — 바뀐 규칙에 맞춘 기대값, 떠남은 lost 에 안 센다, 판정은 아군 모두, 공개는 판 위도.
- docs/DUEL_DESIGN.md — 5절 균형 결과 표와 남은 숙제.

## 2026-10-20 · claude · 책 결투 엔진
- lib/duel.js — 책장 넘기기 엔진. 장 셋 × 양쪽 세 턴, 자리 셋, 내기(들어오며 맞은편을 친다)·공격·절정·넘기기, 치기 = 타격 + 상성 − 방패, 역할 여섯의 하나 더(돌파 방패 무시 · 지원 아군 힘 · 정찰 어느 자리든 · 교란 번짐), 책장을 넘기면 폼·힘이 새로, 절정 장면 효과 여섯, 첫 장 선공 보정, 열다섯 권 고유 규칙(BOOK 표 — 책 하나 = 효과 하나, 갈고리 열둘), 한 수 앞만 보는 AI 둘(욕심쟁이·무작위). 난수는 mulberry32 하나라 같은 시드 같은 판.
- data/duel.json — 수치: 역할 여섯의 힘·타격·방패, 장르 상성표(공격 → 수비), 절정 장면, 선공 보정 4(스모크 400판에서 0 이면 선공 28%, 4 면 52%), 책마다 고유 규칙의 수.
- tests/duel.cjs — 규칙 236가지: 파생·상성표 대칭·덱·시드·손패·내기·치기·역할·장·책장 넘기기·승패·선공 보정·절정 여섯·열다섯 권 규칙 하나하나·자동 넘기기·AI.

## 2026-10-20 · claude · 열다섯 권 고유 규칙을 장(章) 구조로
- data/book-design.json — rule.forms 열다섯 권을 새 결투(책장 넘기기)에 맞춰 다시 썼다: 줄(lane)·판 대신 장·자리·맞은편·내 턴마다. 원리·대응은 그대로 두되 줄 말이 든 여섯 권(앨리스 원리, 춘향전·보물섬·손자병법·드라큘라·눈물을 마시는 새 대응)만 자리 말로. 눈물을 마시는 새 결말 동행 넷→셋(자리가 셋), 보물섬 발단 이긴 판→내 턴. 바꾼 까닭은 docs/DUEL_DESIGN.md 4절.
- tools/book-design.py — 고유 규칙(원리·사용법·대응)에 옛 3줄 엔진 말(이 줄의·다른 줄로·뒷줄 …)이 있으면 걸린다. 줄기·줄어든다는 통과.
- tests/book-design.py — 줄 말이 걸리고 줄기·줄어든다는 통과하는 경우.

## 2026-10-20 · claude · 책 결투 규칙 전체
- docs/DUEL_DESIGN.md — 3절 규칙: 덱 여섯(같은 책 둘 안 됨)·손 넷 + 턴마다 한 장, 자리 셋씩, 장(章) 셋 × 양쪽 세 턴, 책장을 넘기면 폼·힘이 새로, 한 턴에 내기·공격·절정·넘기기 하나, 치기 = 타격 + 상성(+2/−1) − 방패, 역할 여섯의 수치와 개방 장면 효과, 장르 상성표(공격→수비), 장을 많이 가져간 쪽이 이김·앞 장을 잃은 쪽이 후공. 4절: 열다섯 권 고유 규칙을 장 구조로 다시 쓴 표와 바꾼 이유 셋.

## 2026-10-20 · claude · 책 결투 — 세 방향 비교와 선택
- docs/DUEL_DESIGN.md — 책장 넘기기·절정 중심·장르 충돌 세 방향을 한 판 흐름·이기는 조건·폼·개방·장르·예시 한 판으로 구체화하고 기준표 여섯으로 견줬다. 책장 넘기기(폼 = 장(章) = 시간)를 고르고, 절정의 개방 연출과 장르 충돌의 상성 배율을 들여온다. 설계표의 폼별 사용법이 이미 모은다→쓴다→터뜨린다 꼴이라 줄(lane)을 장(章)으로 풀면 규칙 문장이 거의 그대로 산다.
## 2026-10-20 · gpt · 일러스트를 먼저 만나는 문학 화보집 서가
- dex.html — 큰 작품 목록·장르 바로가기·접을 수 있는 상세 필터, 대표 그림과 인격을 먼저 보는 상세 펼침면, 일상컷과 작품 설명의 분리. 기존 검색·폼 비교·화풍·진열·책 넘기기·원본·생성기 연결은 유지.
- lib/gallery.css · index.html · prompt.html — 공통 머리와 명조 제목·종이색 바탕·얇은 구분선, 반응형 갤러리와 모바일 감상 조작. 기존 여덟 테마·밀도·단일 스크롤 영역 유지.
- dex.html · lib/words.js — 감상 창의 초점 고정·배경 inert·닫기 후 초점 복귀, 목록 복귀 시 작품에 초점, 이미지 실패 안내와 예약 비율, 감상 창 안의 장정 토글. 표시 문구는 낱말 표에만 추가.
- tests/dex-screen.cjs · tests/gallery-screen.cjs — 접힌 필터 조작을 반영하고 감상 창 키보드·비율·이미지 지연·모바일 넘침을 확인.
- tests/header-layout.cjs · tests/img-shards.cjs — 헤더 검사에서 데이터 로딩 뒤 새 화면을 기다리고, Windows CRLF에서도 이미지 제외 규칙을 읽게 했다.

## 2026-10-19 · claude · 보호 중인 책은 원작 글에서만 — 반지의 제왕·눈물을 마시는 새
- lib/prompt-book.js · lib/prompt-spec.js — 아직 보호 중인 책(생존 작가·1963년 이후 사망·해외 보호)이면 새 인물·이어가기·개방·일상컷 모두에 SOURCE ONLY 줄: 원작 글에서만 그리고 영화·드라마·게임·애니·표지의 의상·소품·디자인·문장·배색을 따라 하지 않는다. 각색 이름은 싣지 않는다. 기준 해(1962)를 `KOREA_LAST_EXPIRED_DEATH` 로.
- tools/book-design.py — 생존 작가 `alive: true`(사망 연도 대신). 보호 중인 책은 따라 하지 않을 각색 `adaptations` 를 적어야 통과. 경고에 생존 작가도.
- data/book-design.json — 세 번째 다섯 권에서 삼총사·천일야화를 빼고 반지의 제왕(모험)·눈물을 마시는 새(동화·판타지)를 넣었다. 둘 다 인용 안 함(정한 말에 더함). 재료 scaled_pages, 자세 skyward_gaze, 팔레트 teal_silver·forest_red. 빠진 두 권만 쓰던 말(en_garde·reclining_tale·lapis_saffron)은 걷었다.
- dex.html · lib/words.js — 책 정보에 생존 작가·국내 보호 중 표시, 따라 하지 않을 각색 줄.
- lib/book-frame.js — 새 팔레트 표지 빛.
- tests/prompt-book.cjs · tests/book-design.py — 보호 판정과 줄이 네 갈래에 다 실리고 만료된 책엔 없다, 각색 이름이 프롬프트에 없다, 기준 해가 검사기와 같다. 생존 작가·각색 칸 검사.
- AGENTS.md · docs/GAME_CONCEPT.md — 기준 문장, 세 번째 다섯 권 표, 후보 목록의 보호 중 줄.

## 2026-10-19 · claude · 저작권 사망 연도 검사를 경고로
- tools/book-design.py — 한국에서 아직 보호 중인 책(저자 1963년 이후 사망)을 막지 않고 `!` 경고로 알린다(`warnings()`). 개인 취미용이라. 사망 연도·작자 미상·해외 보호 여부·인용 출처 칸은 그대로 검사한다.
- tests/book-design.py — 1996년 사망 저자는 통과하되 경고가 나온다, 지금 열다섯 권은 경고가 없다.
- AGENTS.md · docs/GAME_CONCEPT.md · data/book-design.json(note) — 기준 문장. 원작 삽화와 함께 영화·게임이 만든 모습(오즈의 루비 구두 같은)도 베끼지 않는다.

## 2026-10-19 · claude · 책 다섯 권 더 — 장르 두 바퀴째
- data/book-design.json — 오만과 편견(로맨스)·드라큘라(공포)·삼총사(모험)·천일야화(동화·판타지)·걸리버 여행기(희극·풍자). 원리·폼 셋(모습·역할·자세)·개방 셋·고유 규칙과 대응·장면 카드·얼굴 계통까지. 정한 말에 재료 letter_paper, 자세 dance_turn·en_garde·reclining_tale·towering_lean, 팔레트 blush_ivory·crimson_black·lapis_saffron·sea_sand. 새 책은 시범을 두지 않는다(시범끼리 장르가 겹치면 안 된다). 설계표 검사 통과 — 열다섯 권 어느 둘도 실루엣 3+·얼굴 2+ 다르다.
- lib/prompt-spec.js — 새 말의 영어 풀이.
- lib/book-frame.js — 새 팔레트 넷의 표지 빛.
- docs/GAME_CONCEPT.md — 세 번째 다섯 권, 후보 목록에 천일야화.

## 2026-10-19 · claude · 테마 빛깔·배경을 책 재료로
- lib/workspace.css — 테마 여덟의 빛깔과 배경이 pkm·myth 와 거의 같았다. 열쇠는 그대로 두고(같은 주소의 테마 선택이 이어진다) 책 재료로: 열람실 = 줄 쳐진 종이결·창빛, 한밤의 서고 = 금빛 별자리 지도, 꽃잎 책갈피 = 눌러 말린 꽃잎, 이끼 낀 서가 = 녹색 가죽에 금박 격자, 자줏빛 장정 = 천 장정 결, 양피지 = 얼룩진 양피지, 심해 문고 = 청록 마블지, 등잔불 = 마호가니 나뭇결과 등잔빛. 그림 조각은 다 인라인 SVG. 글자 대비(AA)는 여덟 다 지킨다.
- lib/workspace-theme.js · index.html · dex.html · prompt.html — 주소창 빛(theme-color)을 새 판 빛깔로.
- lib/words.js — 테마 설명 넷을 새 배경에 맞췄다.

## 2026-10-18 · claude · 생성기 화면이 안 뜨던 것 고침
- lib/prompt-ui.js — 바로 앞 칸(얼굴 계통)에서 얼굴 설계 목록에 괄호 하나가 남아 생성기 화면 전체가 안 떴다. 화면 검사가 실패한 채로 올렸다 — 괄호를 고치고 화면 검사를 다 돌려 확인했다.

## 2026-10-18 · claude · 설계표 얼굴 계통
- data/book-design.json · tools/book-design.py — 책마다 ethnicity(생성기 외형 선택지 facial ethnicity 와 같은 열쇠). 코스모스·앨리스·프랑켄슈타인·바스커빌 European, 돈키호테 Mediterranean, 햄릿 Nordic, 춘향전 Korean, 손자병법 Chinese, 보물섬 Latin American(카리브해), 타임머신 mixed East Asian and European(먼 미래). 비워 두면 모델이 서구권 얼굴로 쏠렸다 — 그린 여섯 권 중 다섯이 유럽계. 정한 말인지 검사.
- lib/prompt-spec.js · lib/prompt-book.js — 새 인물 FACE 줄에 "broad … ancestry with individual variation, no stereotyped features". 외형에서 계통을 고르면 그쪽이 이기고, 이어가기는 첨부 그림이 정한다. 이미 그린 책은 바뀌지 않는다.
- lib/prompt-ui.js · lib/words.js — 얼굴 설계 목록에 얼굴 계통.
- tests/prompt-book.cjs — 설계표 계통·고른 계통이 이김·이어가기엔 없음.

## 2026-10-18 · claude · 이어가기 폼은 겉옷을 새로
- lib/prompt-spec.js — 이어가기 출력 줄에 "첨부 그림의 겉옷·코트·망토·안감 그림을 다시 쓰지 말고 FORM 이 말한 옷을 짓는다, 재료·팔레트만 남긴다". 바스커빌가의 개 발단·결말이 사냥개 그림 안감의 같은 긴 코트를 입어 폼 차이가 자세·배경에만 났다.
- tests/prompt-book.cjs — 이어가기에 겉옷 바꾸기 줄.

## 2026-10-18 · claude · 폼 초상에 개방 명장면을 미리 넣지 않기
- lib/prompt-spec.js · lib/prompt-book.js — 폼 초상(새 인물·이어가기)에 HOLD BACK 줄: 그 책의 개방 장면 셋을 적고, 그 괴물·사건·핵심 물건은 먼 형체·조각상·그림·비친 모습으로도 배경에 넣지 않는다. 바스커빌가의 개 폼 셋 모두 창밖·바위 위에 사냥개가 서 있어 결말 개방의 정체 드러남이 김빠졌다.
- tests/prompt-book.cjs — 새 인물·이어가기에 개방 장면 셋, 개방엔 없음.

## 2026-10-18 · claude · 일상컷 원작 시대
- lib/prompt-ui.js · lib/prompt-random.js · lib/words.js — 일상컷 장면 설정에 "시대" 칸: 현대(기본) · 원작 시대(설계표 era·region). 랜덤·잠금·기록에 같이.
- lib/prompt-spec.js · lib/prompt-book.js — 원작 시대를 고르면 ERA 줄: 같은 갈래·예시·옷·장소를 그 시대·지역 판으로, 고른 옷의 알아볼 부품 두세 개는 남기고, 그 시대에 없던 직업은 가장 가까운 것으로(경찰 → 경비대·야경꾼), 폼 의상의 재료(책장·제본·해골 같은 상징 장식)와 현대 물건은 쓰지 않는다. 햄릿 "당시 시대 경찰" 이 폼 의상 쪽으로 흘렀다.
- tests/prompt-book.cjs · tests/prompt-screen.cjs — 시대 줄의 자리·기본은 현대·폼 초상엔 없음, 화면에서 고르기·잠금·기록.

## 2026-10-18 · claude · 손 엄지 방향 · 경찰·간호사 코스튬 · 고른 옷은 제 모습대로
- lib/prompt-spec.js — 손 줄: "엄지는 그 손의 안쪽, 뒤집힌 손 없이". 햄릿 일상컷에서 탁자 짚은 오른손의 엄지가 바깥쪽에 붙어 손가락 차례가 거꾸로였다(개수만 보는 줄이라 통과했다). 경찰·간호사 예시가 금지어뿐이라 부품이 없었다 — 모자·견장 셔츠·넥타이·장식 배지·벨트 스커트(경찰), 흰 단추 원피스·접은 캡·앞치마 단(간호사)과 한 손 동작으로, "극장" 말은 빼고 코스튬 파티로(햄릿이 극장 분장실의 고딕 무대 의상으로 끌려갔다). WARDROBE: 고른 옷은 제 색·부품을 지키고, 원작은 작은 장식 하나까지 — 옷을 제 의상·장르·팔레트로 바꾸지 않는다.
- tests/prompt-book.cjs — 손 줄의 엄지 방향, 경찰·간호사 프롬프트(모자·극장 말 없음·옷 지키기).

## 2026-10-18 · claude · 새 다섯 권의 시범 폼을 발단으로
- data/book-design.json — 햄릿·바스커빌가의 개·보물섬·타임머신·손자병법의 시범(폼·개방)을 발단으로 맞췄다. 처음 다섯 권은 그대로 — 그 시범 폼으로 정본 그림이 이미 있어, 바꾸면 생성기가 다른 그림을 정본으로 첨부하라고 한다.

## 2026-10-18 · claude · 책 다섯 권 더 — 열 장르에 한 권씩
- data/book-design.json — 햄릿(비극)·바스커빌가의 개(추리)·보물섬(모험)·타임머신(SF)·손자병법(사상). 아직 없던 장르 다섯. 원리·폼 셋(모습·역할·자세)·개방 셋·고유 규칙과 대응·장면 카드까지. 정한 말에 팔레트 moss_tweed·brass_teal, 장정 bamboo(죽간). 설계표 검사 통과 — 열 권 어느 둘도 실루엣 3+·얼굴 2+ 다르고, 시범 장르가 겹치지 않는다.
- lib/prompt-spec.js — 새 팔레트 둘의 영어 풀이.
- lib/book-frame.js · lib/book-frame.css · lib/words.js — 죽간 틀: 세로로 늘어선 대나무 쪽, 위아래로 엮은 두 줄 끈. 손자병법에. 새 팔레트의 표지 빛.
- tests/dex-screen.cjs · tests/prompt-screen.cjs · tests/register-images.py — 책 수·그림 없는 책을 설계표에서 읽는다(다섯 권을 박아 두지 않는다). 죽간 틀·틀 종류마다 단추 말·틀 종류 = 설계표 장정. 없는 책 예시를 hamlet 에서 no_such_book 으로.
- docs/GAME_CONCEPT.md · IMAGE_RULES.md — 두 번째 다섯 권, 죽간 틀.

## 2026-10-18 · claude · 일상컷 예시 장면 문장 모두 채우기
- lib/prompt-spec.js — EXAMPLE_DETAIL 에 나머지 갈래(자동·운동·책 에디토리얼·홈웨어·이브닝·일상·와일드카드) 예시 115개의 장면 문장: 옷차림 + 한 가지 동작. 장면 문장이 없던 예시는 프롬프트에 영어 이름만 실려 옷이 흐렸다. 건담·포켓몬에서 온 에디토리얼 예시(분사 밑단·조종석 하네스·발광 회로 …)는 책 말(펼친 책장·책 테두리 …)로 옮겼다.
- tests/prompt-book.cjs — 모든 갈래의 예시가 장면 문장을 갖는지, 일상컷 760 낱말 안, 풀이에 건담·포켓몬 말이 없는지.

## 2026-10-18 · claude · 전통 의상 일상컷 — 고른 전통이 이긴다
- lib/prompt-spec.js — 전통 의상 갈래 풀이가 "그녀의 계통에서 온 전통복" 이라 책의 지역(라만차)이 이겼다 — 돈키호테에서 아오자이를 골랐는데 스페인 농가 옷이 나왔다. "예시에 적힌 전통이 책의 지역·겉보기 계통·첨부 그림의 옷을 이긴다, 자동만 책의 지역 옷" 으로. EXAMPLE_DETAIL: 장면 문장이 없어 이름("Áo Dài")만 실리던 전통 의상 스물넷에 짜임·여밈·실루엣을 적었다.
- lib/prompt-book.js — 예시에 장면 문장이 없으면 EXAMPLE_DETAIL 을 싣는다.
- tests/prompt-book.cjs — 아오자이 프롬프트, 전통 의상 예시마다 풀이가 있는지.

## 2026-10-18 · claude · 색 RGB 로 고르기(myth 생성기에서)
- lib/prompt-ui.js · lib/prompt.css — 머리색·눈색·다른 쪽 눈색 칸에 RGB 고르개: 색 상자·HEX 칸·R/G/B 막대와 숫자. 값은 "#rrggbb" 로 남고 고르개에 "RGB #…" 줄로 보인다. 팔레트 동그라미는 빠른 시작점으로 그대로.
- lib/prompt-book.js — RGB 값은 프롬프트에 코드와 색 이름으로("#1B2A6B (dark blue)"). 색 이름 풀이는 myth-atelier 의 lib/prompt-myth.js 와 같다. 오드아이 줄에도.
- lib/words.js — 색 상자·프롬프트에·RGB 안내·RGB 줄 말.
- tests/prompt-book.cjs · tests/prompt-screen.cjs — 머리·눈 RGB 의 프롬프트 글, HEX 칸·R 막대·자동 되돌리기.

## 2026-10-17 · claude · 일상컷 옷 갈아입히기
- lib/prompt-spec.js · lib/prompt-book.js — 일상컷에 WARDROBE 줄: 옷을 통째로 바꾸고, 첨부 그림에서는 얼굴·머리·몸만(옷·겹·허리띠·술·장신구·머리 장식·배경은 아니다), 장면 설정의 옷이 한눈에 읽히게. 춘향전에서 간호사 코스튬을 골랐는데 첨부한 한복이 그대로 나왔다 — "평상복은 장면이 정한다" 만으로는 화려한 폼 의상을 못 이겼다.
- tests/prompt-book.cjs — 일상컷에 WARDROBE 줄.

## 2026-10-17 · claude · 폼마다 기본 자세
- data/book-design.json — 다섯 권 × 폼 셋에 자세(pose)를 적었다. 춘향전 여섯 장이 모두 같은 정면 서기로 나왔다. 서 있는 카드 자세 안에서 손·시선·무게로 폼마다 다르게, 얼굴은 정면이나 3/4.
- lib/prompt-spec.js · lib/prompt-book.js — 폼 초상의 STANCE 가 그 폼의 자세를 싣는다(고른 자세·연출이 있으면 빠지고, 자세가 빈 폼은 공통 카드 자세). 손 줄은 "빈손" 대신 "STANCE 가 말한 것만".
- tools/book-design.py — 폼마다 자세가 있고 세 폼의 자세가 서로 다른지 본다.
- lib/prompt-ui.js · dex.html · lib/words.js — 생성기 설계 칸과 서가 단계 칸에 자세를 보인다.
- tests/prompt-book.cjs — 열다섯 폼의 자세 줄·손 줄, 고른 자세가 이김, 빈 자세, 개방엔 없음.

## 2026-10-17 · claude · 한복 풀이 — 한푸로 가지 않게
- lib/prompt-spec.js — 복식 구조 hanbok 이 영어 "hanbok" 한 낱말이라 춘향전 여섯 장이 중국 한푸(긴 겉옷·넓은 허리띠·겹 프릴·중국풍 관)로 나왔다. 짧은 저고리·고름·흰 동정·가슴께 여민 치마·한국 장신구(노리개·비녀·댕기, 혼례면 족두리·화관), 한푸·기모노 아님으로 풀었다. 과감 노출 한복 갈래의 "겹 소매" 를 "비치는 저고리 소매·가슴께 여민 치마" 로. STANCE 는 이어가기에 없는 SILHOUETTE 를 가리키지 않게.
- lib/prompt-book.js — 이어가기(폼 초상)에 GARMENT 줄: 폼이 의상을 바꿔도 복식 구조는 지킨다. 실루엣을 안 싣는 갈래라 폼마다 구조가 흘렀다.
- tests/prompt-book.cjs — 새 인물의 한복 풀이, 이어가기의 GARMENT 줄, 개방에는 없음.

## 2026-10-16 · claude · 서가 책 틀 — 양장·한지 선장
- lib/book-frame.js · lib/book-frame.css — 그림은 틀 없이 뽑고 서가가 그 책의 장정을 두른다. 양장은 가죽 표지(빛은 책 팔레트)·금박 두 줄·네 모서리 꽃장식, 한지는 닥나무 섬유 결 책장·사주쌍변·오른쪽 치자빛 책등에 다섯 구멍 실. 틀과 안쪽 그림 칸이 늘 2:3 이 되게 두께를 cqw 로 맞췄다. 돈키호테 시험에서 타로·양장 틀을 그림에 그려 보니 좋았지만, 개방·일상컷과 틀이 어긋나고 썸네일에서 인물이 작아졌다.
- dex.html — 큰 그림·크게 보기에 틀. "양장 틀/한지 틀" 단추로 켜고 끈다(이 브라우저에만, 기본 켬). 큰 그림 칸은 너비를 줄여 늘 2:3.
- data/book-design.json · tools/book-design.py — 책마다 binding(hardcover·hanji). 춘향전은 한지, 나머지는 양장. 정한 말인지 검사.
- lib/words.js — 틀 단추 말.
- tests/dex-screen.cjs — 양장 틀·틀과 그림 칸 2:3·끄고 켜기·남기기·한지 판별·크게 보기 틀.
- IMAGE_RULES.md — 틀은 그림에 그리지 않는다.

## 2026-10-15 · claude · 폼 초상 연출·카드 자세 줄 · 설계표 얼굴·체형 손질
- lib/prompt-spec.js · lib/prompt-book.js — 폼 초상(새 인물·이어가기)에 PRESENTATION 줄(세련되고 화려한 성인 판타지 카드 삽화, 그 얼굴 구조 안의 미형, 책 재료를 살리는 금속·금 장식, 따뜻한 역광·강한 명암)과 STANCE 줄(낮은 카메라의 서 있는 영웅 카드 자세, 달리기·돌진·도약 아님)을 노출 줄 뒤에. 자세·연출을 고르면 STANCE 는 빠진다. 실루엣의 "default pose" 는 "attitude" 로, 새 인물 출력의 "자세는 실루엣 자세를 따른다" 는 뺐다. v7 돈키호테 시범이 화풍은 맞았는데 설계표대로 돌격·칙칙한 종이 갑옷으로 나와 기준 그림의 화려함이 없었다.
- data/book-design.json — 돈키호테 체형 lanky → athletic, 자세 charging → commanding_stand, 얼굴 long·deep_set·aquiline·thin_long → diamond·narrow_upturned·straight_narrow·full_wide(늙고 여윈 원작 얼굴로 갔다). 앨리스 petite·round → slender·heart(과감 노출과 어린 인상이 겹치지 않게). 프랑켄슈타인 눈썹·코 low_heavy·broad_soft → straight_thick·straight_narrow. 설계표 검사 통과.
- tests/prompt-book.cjs — 연출·자세 줄의 자리, 이어가기에도 싣기, 자세·연출을 고르면 자세 줄 없음, 개방·일상은 없음.
- docs/ART_STYLE.md — 화려함·자세는 화풍이 아니라 연출·자세 줄이 쥔다.

## 2026-10-15 · claude · 화풍 v7 — 한 줄로 되돌리기
- data/style.json — literary_fantasy v7(지금 판) = "섬세한 선화 + 회화적 채색의 성인 판타지 삽화풍" 한 줄, 점검 줄 없음. 사용자가 원한 돈키호테가 이 한 줄로 나왔다. v2~v6 의 긴 문단이 모델의 해석을 덮어써 흔들렸다.
- tests/prompt-book.cjs · tests/prompt-screen.cjs — 지금 판 화풍은 40 낱말 이하, 점검 줄이 없는 판은 FINAL CHECK 도 없다, 화풍 줄은 한국어여도 된다, v7.
- docs/ART_STYLE.md — 화풍은 짧게, 문제는 그 문제를 맡은 줄에서 고친다.

## 2026-10-15 · claude · 체형 lanky·tall_statuesque 풀이 — 목 늘림 막기
- lib/prompt-spec.js — VOCAB_EN.body 의 lanky("lanky, long-limbed and lean")·tall_statuesque 가 목까지 늘였다(돈키호테 v6 시범). "lean and long-legged, with a natural neck length" 꼴로.

## 2026-10-15 · claude · 화풍 v6 — 그림으로 붙잡기 · 프롬프트 줄이기
- data/style.json — literary_fantasy v6(지금 판). v5 가 실사 쪽으로 갔다(반실사 얼굴·사진 노을). 사진 조명 말(cinematic·bloom·golden-hour·luminous skin)을 빼고 2.5D 삽화의 얼굴 그리는 법(보이는 윤곽선·또렷한 눈매와 속눈썹·단순한 코와 입·2~3단 피부 명암·선으로 그린 머리)을 적었다. 나이·노출 문장은 AGE·EXPOSURE 줄에 맡기고 뺐다.
- lib/prompt-spec.js — 과감 노출 세 갈래·ANATOMY 를 같은 뜻으로 줄였다(845 → 760 낱말 안쪽).
- tests/prompt-book.cjs · tests/prompt-screen.cjs — 길이 검사를 실제 폼 초상(과감 노출·점검 줄 포함) 기준 760 으로, 지금 판이 사진 조명 말을 쓰지 않고 윤곽선을 적는지, v6.
- docs/ART_STYLE.md — v6.

## 2026-10-15 · claude · 화풍 v5 — 진한 채색·노을 역광·꽉 찬 배경
- data/style.json — literary_fantasy v5(지금 판). 사용자가 고른 돈키호테(진한 채색·강한 명암·역광·공기 원근)를 기준으로. v2~v4 의 storybook·watercolor·muted·gentle contrast·no specular shine·simplified background 를 뺐다 — 옅은 수채 동화가 나왔다. 형광·반짝이·젖은 거울 바닥만 막는다. 보기용 기준 그림 pilot/style-ref-literary_fantasy-v5-don_quixote.webp(첨부 안 함).
- lib/prompt-spec.js — 새 인물 출력의 "quiet, readable backdrop" 를 "그녀의 책에서 온 풍성한 공기의 장소, 그녀와 다투지 않게" 로.
- tests/prompt-book.cjs · tests/prompt-screen.cjs — v5, 지금 판이 수채 동화 말을 쓰지 않는지.
- docs/ART_STYLE.md — v5 와 v2~v4 에서 배운 것.

## 2026-10-15 · claude · 코스모스 머리 — 긴 웨이브
- data/book-design.json — 코스모스 실루엣 머리 short_crop → long_wavy. 사용자가 시범에서 바꾼 머리(긴 갈색 웨이브)를 설계표에 맞췄다. 다섯 권 중 long_wavy 는 코스모스뿐, 실루엣·얼굴 검사 통과.

## 2026-10-15 · claude · 화풍 v4 · 나이 줄(기본 20대)
- data/style.json — literary_fantasy v4(지금 판). 얼굴은 "잉크 윤곽" 대신 "깨끗하고 적은 잉크 선, 둥근 명암". 주름·처짐은 나이를 골랐을 때만. 점검 줄에도. 코스모스를 20대로 골랐는데 팔자·웃음 주름이 선으로 그어져 30~40대로 보였다.
- lib/prompt-spec.js · lib/prompt-book.js — AGE 줄을 SUBJECT 바로 뒤에(맨 아래 외형 목록의 한 줄은 약했다). 나이가 자동이면 20대. 20대 줄은 팔자·눈가·눈밑·볼 주름 없이, 웃어도 얼굴이 접히지 않게. 이어가기·개방·일상은 첨부 그림의 나이를 지키고 주름을 더하지 않는다(AGE_KEEP). 외형 목록에서 나이는 뺀다.
- tests/prompt-book.cjs · tests/prompt-screen.cjs — 나이 줄 자리·기본 20대·고른 나이·목록 중복 없음·첨부 갈래의 나이 지키기·v4.

## 2026-10-15 · claude · 과감 노출을 의상 구조별로 · 깃은 네크라인과 같이 · 7.5등신
- lib/prompt-spec.js — 과감을 셋으로: 겉옷 폼(코트·망토·로브·갑옷·정장)은 겉옷을 양 어깨에 제대로 입고 안쪽 재단(네크라인·코르셋 허리·트임)으로만, 원피스·치마 폼은 어깨·팔·허벅지까지, 한복은 깃·동정을 지키고 목선·쇄골까지. 모든 갈래에 "깃은 네크라인을 따라 V로 열리거나 접힌다, 흘러내리거나 반쯤 벗지 않는다". GARMENT_LAYER 로 설계표 복식 구조를 잇는다. ANATOMY 에 7.5등신(머리를 줄이지 않는다). 코스모스 시범에서 코트가 한쪽 어깨만 흘러내렸고, 높은 깃 + 깊은 네크라인이 따로 놀고, 머리가 작아졌다.
- lib/prompt-book.js — 과감 줄을 그 책의 복식 구조로 고른다.
- lib/words.js — 노출 과감 설명.
- tests/prompt-book.cjs — 다섯 권의 과감 갈래, 복식 구조 정한 말마다 갈래가 있는지, 등신 줄.

## 2026-10-15 · claude · 화풍 v3 · 폼 초상 노출 칸(기본 과감) · 참고 그림 첨부 기본 끔 · 목·어깨
- data/style.json — literary_fantasy v3(지금 판). v2 에서 "costume and exposure follow the book brief" 를 빼고 노출은 생성기 칸에 맡긴다. 참고 그림은 보기용(attach false).
- lib/prompt-spec.js · lib/prompt-book.js — FORM_EXPOSURE(적게·보통·과감, 기본 과감)를 폼 초상의 FORM 줄 뒤에 싣는다. 개방은 첨부 그림의 차림 그대로라 안 싣는다. ANATOMY 에 목·어깨(머리는 어깨 가까이, 큰 키는 다리로). 큰 가슴 설명에서 "어깨를 넓히지 않고" 를 "흉곽·어깨는 자연스러운 비율" 로.
- lib/prompt-ui.js · lib/words.js — 폼 초상에 노출 칸, "참고 그림 같이 첨부" 칸(기본 끔 — 붙이면 얼굴·구도까지 따라왔다).
- tests/prompt-book.cjs · tests/prompt-screen.cjs — 노출 줄·자동이면 없음·개방엔 없음·기본 과감·텍스트만 기본·켜면 참고 그림 줄·목 줄.
- docs/ART_STYLE.md · IMAGE_RULES.md — v3 와 참고 그림 첨부 기본 끔.

## 2026-10-15 · claude · 화풍 v2 — 참고 그림·화풍 블록 앞으로·점검 줄
- data/style.json — literary_fantasy v2(지금 판). 매체를 "손으로 그린 삽화, 게임 CG 아님" 으로, 무광 바닥·표면, 배경은 인물보다 덜, 얼굴은 잉크 윤곽. 맨 끝 점검 줄(check), 참고 그림 pilot/style-ref-literary_fantasy-v2-alice.webp. v1 은 남긴다.
- lib/prompt-book.js · lib/prompt-spec.js — 화풍 블록을 책 줄 바로 뒤로(설계 줄 뒤에 묻혀 장르마다 화풍이 갈라졌다), 판의 check 를 맨 끝에 한 번 더, 참고 그림이 있으면 INPUT 에 첨부 안내 + "STYLE REFERENCE — 그리는 방식만, 얼굴·차림·노출은 따르지 않는다".
- lib/prompt-ui.js — 판을 일부러 고르지 않았으면 지금 판을 따라간다(versionPinned). 참고 그림·점검 줄을 조립부로 넘긴다.
- tests/prompt-book.cjs · tests/prompt-screen.cjs — 화풍 블록 자리·점검 줄·참고 그림 줄·지금 판.
- docs/ART_STYLE.md · IMAGE_RULES.md — 시범 세 묶음에서 배운 것, 참고 그림을 매번 같이 붙인다.

## 2026-10-15 · claude · 화면 옮기기 — 서재·서가·생성기·그림 등록
- index.html · lib/workspace-*.js · lib/workspace.css · lib/fresh.js · lib/words.js — pkm 의 껍데기(머리·항해·테마 여덟·밀도·새 판 알림·패치 기록)를 책 말로. 문양은 책 모양 여덟, 서재 진열대는 myth 신전 홀을 책장·마루로 바꿨다.
- dex.html · lib/dex-filter.js — 서가. pkm 도감 기능(거르기·나란히 보기 폼 셋/개방 셋·넘기기·책 넘기기·뒤로 가기·목록 자리) + myth(화풍 비교 띠·크게 보기·바로가기·진열) + 건담(그림 없음·빈 자리 있음·진척·생성기로 가는 길). 책의 인격·질문과 답·고유 규칙·세 폼·설계를 보인다. 시범 자리에 표.
- prompt.html · lib/prompt-spec.js · lib/prompt-book.js · lib/prompt-random.js · lib/prompt-ui.js · lib/figures.js · lib/prompt.css — 생성기. 폼 초상(새 인물·이어가기)·개방·일상컷. 설계표 줄(인격·물성·실루엣 6·얼굴 5·폼 모습·명장면)과 data/style.json 판 전문을 싣는다. pkm 의 외형 잠금·무작위·체형/머리 그림·장면 랜덤과 잠금·일상컷 갈래(포켓몬 전용 갈래는 빼고 "서고의 일상")·건담의 되돌리기·직전 책 외형·기록 내보내기·✓◐ 표시·myth 의 일상컷 번호·화풍 판.
- lib/img.js · tools/register-images.py · tools/roster.py · tools/make-thumbs.py · .github/workflows/register-images.yml · data/img.json — 그림 등록. 이름 꼴 <책>_<폼>[_open]_<화풍>_f.webp, 일상컷 <책>_<화풍>_f_casualN.webp. 그림 저장소에 썸네일 워크플로·records/·pilot/ 자리.
- data/book-design.json · tools/book-design.py — vocab.form_key(발단 begin·전개 middle·결말 end)와 책 열쇠 꼴(영문 소문자·숫자·밑줄)을 검사에 더했다.
- tests/* — register-images.py · img-shards · prompt-book · dex-screen · prompt-screen · header-layout · theme-screen · patch-screen · words. 가짜 그림은 tests/fixtures/make-art.py 가 실제 등록기로 짠다.
- IMAGE_RULES.md · docs/PORT_NOTES.md · AGENTS.md · README.md · docs/GAME_CONCEPT.md · docs/ART_STYLE.md — 그림 규칙, 가져온 것과 뺀 것, 화면·검사 목록.

## 2026-10-15 · claude · 화풍 기록 — literary_fantasy v1
- data/style.json — 공통 화풍 블록 literary_fantasy v1(전문·채택일·근거·참고 그림 자리). 판은 따로 쌓고 옛 판은 지우지 않는다. 기준 화풍은 화풍별 비교 뒤에 정한다.
- docs/ART_STYLE.md — 화풍 블록을 쓰는 법과 시험 네 장에서 확인한 것(책마다 다른 색, 금장식 강제 없음, 어두운 장면의 반실사 미끄러짐, 얼굴 닮음).
- AGENTS.md — 먼저 읽을 것에 화풍 문서를 더했다.

## 2026-10-15 · claude · 저장소 시작 — 기획·책 설계표·검사
- docs/GAME_CONCEPT.md — 대화로 정한 구조를 옮겼다: 한 책 하나의 전투 원리, 폼 = 발단·전개·결말(폼 결투의 세 줄), 개방 = 폼별 명장면, 개정판 = 외형, 장르 상성 초안(과학 포함), 책 설계표, 디자인·저작권 규칙, 장편 처리, 시범 다섯 권과 통과 기준, 예시 세 장(코스모스·삼국지·손자병법)에서 본 것.
- data/book-design.json — 책 설계표 양식과 정한 말(vocab), 시범 다섯 권(훔볼트 『코스모스』·돈키호테·이상한 나라의 앨리스·프랑켄슈타인·춘향전)을 채웠다. 다섯 권은 장르·시대·지역·실루엣 축 6이 서로 다 다르다.
- tools/book-design.py · tests/book-design.py — 칸·정한 말·실루엣 셋 이상·얼굴 둘 이상 다름·폼과 개방 셋·한 명 개방·고유 규칙의 대응·저작권(1962년 이전 사망 또는 작자 미상)·인용 출처·시범 장르 겹침을 본다.
- AGENTS.md · README.md · lib/patch.js · tests/patch.cjs — 작업 지침과 패치 기록(pkm-atelier 와 같은 모양).
