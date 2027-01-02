# JOYCG 3D

*예전 이름 SMART 3D — 1.7.0에서 이름을 바꿨어요*

**[English](README.md)** · 한국어

**현재 버전: 2.0.3** (2027년 1월) · [새 기능](#203-새-기능) · [변경 내역](CHANGELOG.md)

웹 기반 3D 모델링 도구 — 모델링, 애니메이션, AI 이미지·영상 렌더링을 한 프로그램에서.
설치 없이 실행되는 **Windows 프로그램(JOYCG3D.exe)** 과 브라우저에서 여는 **HTML 버전**을 무료로 제공합니다.

![JOYCG 3D 화면](docs/images/overview_ko.jpg)

## 다운로드

**[⬇ Releases 페이지에서 받기](https://github.com/xxxxskyxxx/JOYCG-3D/releases/latest)**

| 파일 | 설명 |
|---|---|
| `JOYCG3D_Setup_v2.0.3.exe` | Windows 설치 파일 — 시작 메뉴 · 바탕화면 바로가기, 설정 ▸ 앱에서 제거, 관리자 권한 필요 없음 · 자동 업데이트 |
| `JOYCG3D_v2.0.3.exe` | Windows 포터블 실행 파일 — 더블클릭으로 바로 실행 (설치 필요 없음) · 모든 언어가 한 파일에 |
| `JOYCG-3D_v2.0.3_html.zip` | 브라우저(Chrome·Edge)에서 여는 HTML 버전 + 그림 도움말(한국어 · English) |

두 파일 모두 한국어 · English · 日本語 · 简体中文 · Español 5개 언어가 들어 있어요 — 메뉴 줄 오른쪽 🌐 버튼으로 바꾸기 (exe는 처음 실행 때 Windows 언어로 시작). 1.6부터는 새 버전이 나오면 프로그램이 알아서 알려 줘요(Help ▸ 업데이트 확인…).

> **처음 실행할 때** Windows가 “PC 보호” 창을 띄우면 **추가 정보 → 실행**을 누르세요. (코드 서명 인증서가 없는 개인 배포 프로그램이라 나오는 안내입니다.)

## 2.0.3 새 기능

- **GI Render — 더 빠른 Blackbox 엔진 (0.4.5)** — 최종 렌더의 엔진을 Blackbox 0.4.5로 바꿨어요. 시험한 PC에서 실내 장면의 렌더가 8.4초에서 6.6초로, 작은 장면은 예전의 65~76% 시간으로 줄었어요. 그림의 밝기는 그대로예요. 새 엔진은 처음 한 번 그래픽 카드용 준비를 다시 해요(1~2분).
- **Smoke 맵** — Noise 종류에 3ds Max의 Smoke가 생겼어요. 연기처럼 얼룩진 무늬를 만들고 크기 · 단계 · 진하기를 조절해요.
- **Mix 맵 — 레이어와 마스크** — 섞는 방식이 16가지로 늘었고, 레이어를 8개까지 쌓을 수 있어요. 레이어마다 그림이나 Smoke 무늬를 마스크로 써서 섞일 곳을 정해요. 투명한 그림은 투명한 곳이 비쳐요.
- **Blackbox 장면의 새 맵** — `.bbscene`의 Smoke · Mix 맵과 3ds Max의 Smoke · Composite · Mix가 레이어와 마스크까지 들어와요.
- **고친 것** — Post의 Glare 세기가 그림 크기에 따라 달라지지 않아요 · 같은 모양을 나눠 쓰는 물체의 맵 크기가 틀리던 것을 고쳤어요 · 영어 · 일본어 · 중국어 · 스페인어에서 가져온 노이즈의 Low 값이 빠지던 것을 고쳤어요.

**2.0.2의 내용 (2027년 1월):**

- **Spline Clone — 숫자 칸이 동작해요** — 2.0.1에서 Spline Clone의 숫자 칸이 동작하지 않던 것을 고쳤어요. 간격 · 사이 띄우기 · 선 띄우기 · 모서리 둥글게와 자세히 설정의 모든 숫자를 입력하거나 화살표로 바꾸면 바로 배치에 반영돼요.
- **자세히 설정에는 쓰는 항목만** — 지금 방식에서 쓰지 않는 항목은 보이지 않고, 숫자를 바꾸면 조각 수와 면 수도 바로 바뀌어요.
- **장면 단위** — 장면 단위가 mm나 m일 때 Spline Clone의 네 숫자 칸이 모두 그 단위를 따라요.

**2.0.1의 내용 (2027년 1월):**

- **Spline Clone — 고르기만 하면 배치돼요** — 선과 물체를 선택하고 Spline Clone을 누르면 바로 배치돼요. 납작한 물체는 바닥을 채우고, 길쭉한 물체는 이어 붙이고, 기둥이나 나무는 간격을 두고 세워요. 마음에 안 들면 물체마다 놓는 자리만 바꾸면 돼요.
- **선 여러 개로 경로 만들기** — 선을 더하기 · 빼기 · 겹친 곳만 · 끊기(문 자리)로 합쳐요. 선 띄우기와 모서리 둥글게도 있어요. 원래 선을 고치면 배치가 따라와요.
- **조각의 재질 그대로** — 조각마다 원래 재질과 텍스처로 보이고 렌더돼요. 원본을 고치면 같이 바뀌어요.
- **3ds Max의 RailClone 불러오기** — File ▸ 3ds Max용 RailClone 내보내기 스크립트 저장… 으로 받은 스크립트를 3ds Max에서 실행해 `.jrc` 파일로 저장하고, File ▸ RailClone 불러오기 (.jrc)… 로 열어요. 스타일 · 조각 · 스플라인 · 재질이 들어와요. 무작위 순서는 RailClone과 다르게 나올 수 있어요.
- **자세히 설정** — 더 세밀하게 만들 때는 RailClone처럼 시작 · 끝 · 코너 조각, 연산, 수식을 직접 정할 수 있어요.
- **GI Render — 2배 정밀이 빨라지고 밝기가 정확해졌어요 (Blackbox 엔진)** — 2배 정밀에서 빛을 모으는 준비가 짧아져서, 시험한 PC에서 12.0초 걸리던 실내 장면이 9.6초에 끝나요. 유리를 지난 빛이 많은 실내가 약 5% 어둡게 나오던 것도 고쳤어요.

**2.0.0** — **멈추지 않는 Quad Remesh**: 면이 많은 3D AI 모델을 먼저 고친 뒤(떨어진 점 · 구멍 · 뒤집힌 면) 계산하고, **텍스처 유지**가 원래 그림을 새 면에 다시 구워요.

**1.9.9** — **렌더 뒤에 켜고 끄는 Light Layers**: 조명마다 그림을 따로 남겨서, 렌더가 끝난 뒤 조명과 레이어 · 밝기 · 색을 바꿔도 다시 렌더하지 않아요 · **AI Render**가 GI Render 창 자리에서 열림 · **Ctrl+Shift+F**로 Safe Frame 바깥을 검게

**1.9.8** — **재질 편집기**: 맵이 재질 아래에 · 노드 여러 개 선택 · 이 재질의 물체 선택 · 재질이 많은 장면에서도 멈추지 않음(**화면 이동은 휠 버튼 또는 Space + 드래그**) · **파일 창**에 드라이브 이름과 Windows 탐색기와 같은 순서 · **Blackbox 장면의 Post**가 LUT와 노이즈 제거 양까지.

**1.9.6** — **Blackbox 장면을 그대로 불러오기**(스캐터 · 잘린 모양 · 프록시 · Displacement · 노이즈와 AO 맵 · HDRI 배경) · 렌더 준비 **진행 막대** · Blackbox 엔진의 **2배 정밀**과 **색 번짐 줄이기** · Post 슬라이더와 숫자 칸 **우클릭 = 처음 값** · 화면의 카메라 이름에서 카메라 선택 · Undo는 연 장면까지만.

**1.9.5** — Windows 프로그램 + NVIDIA 그래픽 카드에서 **Blackbox 엔진(RTX)으로 GI Render**: 시험한 PC(RTX 4090)에서 주방 장면(900×1200)이 6.3초에 끝났고, 정한 **노이즈 %**에 이르면 저절로 끝나요. 처음 한 번은 준비에 몇 분 걸려요. **Post 탭**(렌더한 뒤 조절) · **Blackbox 장면 불러오기(.bbscene)** · 맵마다 **Bitmap 옵션** · 실제 **SSS**(예전에 SSS를 쓰던 장면은 모습이 달라져요) · 더 빨라진 WebGL 렌더.

**1.9.4** — **더 빠른 GI Render — GI Cache**: 면 사이에서 튀는 빛을 렌더 초반에 한 번 모아 두고 다시 써서, 실내 장면이 같은 샘플 수를 약 2배 빨리 끝내요(밝기는 그대로). 스위치는 GI Render 창 크기 줄의 **GI Cache**예요(기본 켜짐).

**1.9.3** — **긴 패널을 손바닥으로 끌어서 스크롤**: 명령 패널의 빈 곳에 마우스를 올리면 손바닥 모양이 되고, 누른 채 위아래로 끌면 패널이 따라 움직여요(3ds Max의 명령 패널처럼). 입력 칸 · 버튼 · 목록은 예전처럼 동작해요. 재질 편집기의 속성 패널과 GI Render 창의 탭에서도 돼요.

**1.9.2** — 재질 **Displacement**에 **경계 닫기**가 생겼어요: 상자 모서리나 두 면의 UV가 다른 곳에서 올라온 표면이 벌어지지 않아요(기본 켜짐, Material Editor ▸ Bump · Normal). **화면의 Displacement를 오브젝트로 만들기**를 누르면 올라온 표면이 같은 자리 · 같은 재질 · 같은 UV의 Modify Poly 물체가 돼요. **GI Render**의 Lights 탭에는 조명 레이어마다 **색 칸**이 생겼고, **AI Render** 버튼은 지금 렌더한 그림을 AI Render의 이미지로 보내요. **재질 편집기**의 항목 아래에 적혀 있던 도움말 글은 이제 항목이나 묶음 이름에 마우스를 올리면 보여요. **Scatter**는 조명과 닫힌 그룹도 Source로 받아요: 조명은 GI 렌더의 실제 조명으로, 그룹(스탠드처럼 조명이 든 그룹 포함)은 한 덩어리로 배치돼요. **무거운 장면**(물체 수백 개 · 면 백만 개 이상)에서 몇 번 작업하면 멈추던 문제를 고쳤고(Undo가 바뀐 것만 저장), **재질 편집기**는 Color Correct와 Mapping ▸ Rotate를 샘플 구에 보여 주고 노드 편집기에서 Shift+드래그로 재질을 복사해요.

**1.9.1** — **GI Render 창**을 새로 짰어요: **왼쪽에 렌더 이미지**, 오른쪽에 **탭** — **Background**(Post: Exposure · LUT · 자동 디노이즈, Environment · HDRI, Background) · **Lights** · **Channels** — 그리고 위쪽에 버튼 줄: 렌더 · **Real-time On / Off** · PNG 저장 · **Clear Render** · **AI Render** · 디노이즈, 그 아래에 크기 · 인쇄 크기 · DPI · 영역 · Bounces · Max Samples. **Lights** 탭에는 렌더에 들어간 조명이 나와요: 하나를 끄거나 밝기를 %로 바꾸면 장면은 그대로 두고 그림만 다시 렌더해요. **Channels**는 최종 그림과 디노이즈 전 그림을 바꿔 봐요. 1.9.0의 Tone Mapping 목록은 없앴어요 — 렌더는 항상 ACES Filmic이에요. GI Render에서 **면이 적은 부드러운 물체의 그림자 경계**가 면 모양대로 계단처럼 끊기던 것도 고쳤고, 새로 넣는 **Shell**은 *Spline: 점 자동 연결*이 꺼진 채로 시작해요.


**1.9.0** — **GI Render**에 **기본 LUT 5개**(Film Warm · Cinema Teal Orange · Bleach Bypass · Commercial Clean · Vlog Soft)가 생기고 **렌더가 빨라졌어요**: 시험한 PC(RTX 4090, 1280px, 200 samples)에서 같은 장면이 약 30초 → 약 7초. 스폿 조명에는 **IES 기본 프로필 5개**(Spot 15° · Downlight 36° · Flood 60° · Scallop · Wall Up · Down)가 들어갔어요. 재질 편집기는 이제 **노드 재질 편집기**로 먼저 열리고, **Displacement**에 맵을 연결하면 뷰포트와 GI Render에 바로 보여요. 재질에는 **Sheen** · **Anisotropy**와 맵 칸 **Metalness** · **Emission** · **Transmission**, 그리고 재질을 마스크로 4층까지 겹치는 **Blend**가 생겼어요. 맵 아이콘 우클릭 메뉴에 **Mix**(맵 위에 색이나 그림 섞기)가 들어갔고, **UV Random**은 같은 재질을 물체마다 다르게 보여 줘요. **Scatter**에는 패턴 8가지(Grid · Brick · Hex · Honeycomb · Zigzag · Waves · Rings · Spiral)와 Source 배치 Patches · Clouds · Stripes, 가장자리 띄우기, 선을 따라 고른 간격, **Fur and Grass — 털과 풀**(가닥 묶음)이 생겼어요. *File ▸ Import*가 Blackbox 장면(.sgs)을 읽고, GI Render가 Scatter 원본의 재질을 그대로 렌더하고, 화면은 3ds Max와 같은 중립 회색이 됐어요.

![GI Render — IES 기본 프로필 · 털과 풀](docs/images/gi190.jpg)

**1.8.2** — 믿을 수 있는 Nano Banana 3 레이어 분리: 응답의 레이어를 모두 받고, 빠진 레이어만 이어서 요청하고, 투명하지 않은 레이어는 투명하게 고치고, 모든 레이어를 원본 크기에 맞춰 겹치면 딱 맞아요. **💾 PSD**는 원본 · 레이어 분리(그룹) · 다른 결과를 포토샵 레이어로 한 파일에 — 원하면 **Mask Render** 마스크도 숨긴 그룹으로 — 저장하고, **💾 ZIP**은 PNG 파일로 저장해요 (SVG는 그룹마다 나눈 SVG도). 노드 편집기와 Mask Render 창에서도 PSD로 저장해요. AI Render 노드 화면에는 **↺ 리셋** 버튼이 생겼고(예전 노드가 다시 보일 때 새로 시작), 🍌 도구 창 같은 창이 노드 화면 위로 떠요.

![PSD 레이어](docs/images/psd_ko.jpg)

**1.8.1** — Nano Banana 3가 프롬프트를 따라가요: ‘누끼 · 스티커 · 투명 배경’을 쓰면 처음부터 **투명 배경**으로 만들고, 결과 아래 **🍌 프롬프트에 맞춘 다음 단계**가 필요한 도구를 제안해요 (8K · 포스터 → 업스케일 · 레이어 · SVG · 깊이 / 노멀 맵) · **▶ 모두 실행**은 올바른 순서로. **마스크로 고치기**가 4K · 8K 이미지에서도 돼요 — 칠한 곳만 고쳐 원본 해상도 그대로 합쳐요. 노드 편집기에 다시 실행할 수 있는 체인용 **🍌 NB3 도구 노드**, 참고 이미지는 **14장**까지.

![Nano Banana 3 노드 체인](docs/images/nb3node_ko.jpg)

**1.8.0** — AI Render에 **Nano Banana 3**: Google Gemini 키로는 기본 이미지 모델(gemini-nano-banana-3)이 되고, 8K · 새 비율 4:1 · 1:4 · 8:1 · 1:8 · 투명 배경 · 생각 수준 · 웹 / 이미지 검색 참고를 쓸 수 있어요. 새 **🍌 NB3 도구**는 어떤 AI 결과에도 써요: 2K · 4K · 8K 업스케일 · 배경 지우기 · 레이어 분리 · SVG 레이어 · 깊이 / 노멀 맵 · 칠한 곳만 고치는 마스크 편집. Higgsfield 로그인에서도 Nano Banana 3가 기본 이미지 모델이에요.

![Nano Banana 3 도구](docs/images/nb3_ko.jpg)

<details>
<summary><b>이전 버전 — 1.7.9 ~ 1.5</b></summary>

**1.7.9** — FloorGen의 UV 옵션이 UV 그룹으로 묶이고, 전체 화면에서 패턴을 바꿔도 명령 패널 폭이 그대로예요 · Mask Render 결과 Ctrl+클릭 = 크게 보기 · AI가 대상과 함께 만든 카메라가 대상을 바라봐요 · 도움말 그림을 모두 지금 버전 화면으로 새로 찍었어요. 릴리스에는 이제 JOYCG3D 파일만 올라가요: 아직 **SMART 3D 1.6**을 쓰는 사람은 업데이트 창 맨 위의 안내를 보고 *다운로드 페이지 열기*로 JOYCG 3D를 받아요 (설치하면 SMART 3D를 대신하고 설정 · 장면은 그대로).

**1.7.8** — 앱을 열자마자 **Create ▸ Geometry**에 **Gravity** · **Particles** 버튼이 보여요 (예전엔 뷰포트를 한 번 클릭해야 나타났어요).

**1.7.7** — **Mask Render** 경계: 물체와 그림자를 함께 켜면 둘이 닿는 곳이 끊김 없는 흰색으로 이어지고, 검은 배경과의 경계가 렌더 이미지처럼 부드러워요(2 ~ 3배 슈퍼샘플링, 샘플 수 그대로) · 그림자 속 구멍도 없어졌어요.

**1.7.6** — **Mask Render** 그림자 마스크를 조명의 직접광만으로 계산해 근처 물체가 희미한 점으로 섞여 나오지 않고, **샘플 슬라이더**(픽셀마다 16 ~ 4096, 빠름 · 보통 · 높음 · 최종)로 최종 품질까지 뽑을 수 있어요.

**1.7.5** — **Mask Render**: 툴바 **Mask**로 마스크 레이어(물체 · 재질로 Mask1, Mask2 …)를 만들고 레이어마다 흰 물체 · 검은 배경 이미지를 한 번에 렌더해요 — 물체 · 그림자 · 반사 · 굴절 옵션. 그리고 Slice의 **Free Slice**(두 점 클릭으로 자르기, Shift = 각도 스냅) · **Cap**, FloorGen **U / V Offset**, Node 재질 편집기의 **Color Correct** 노드(반전 · 밝기 · 대비 · 감마 · 채도 · 색상 · 커브), **Reset XForm**, Shift+Ctrl+드래그 폴리곤 복사, 면이 걸리는 Crossing 선택, **Space = 선택 잠금**(재생은 **/**), SmartUV 매핑을 이어받는 Chamfer.

**1.7.4** — **Spline Surface 하위 단계**: 스택의 Spline Surface 아래 **Vertex** · **Spline**(숫자키 1 · 2)에서 원래 스플라인과 점이 곡면 위에 주황색으로 보여요. 점이나 스플라인 전체를 골라(Ctrl · 박스, 선택한 것은 빨간색) 기즈모나 X · Y · Z 입력으로 이동 · 회전 · 크기를 바꾸면 곡면이 바로 따라와요. **＋ 단면 추가**로 뷰포트의 스플라인 물체를 클릭해 그 자리 그대로 넣고, Delete로 고른 점 · 스플라인을 지워요.

**1.7.3** — **Modify ▸ Spline Surface**: 열린 · 닫힌 스플라인을 이을 순서대로 고르면 그 사이로 곡면 하나가 생겨요. **단면 잇기**는 단면 순서(▲ ▼) · 방향(⇄)을 바꾸고, 점 개수가 달라도 모양을 따라 다시 놓아 맞추고, 닫힌 단면의 시작점을 맞추고, 끝을 막고, 부드럽기 0(최소 형태)부터 Sub-D처럼 나눠요. **점 맞추기**를 누르면 단면 스플라인이 베지어 조절점이 되어 Vertex에서 점 · 핸들로 곡면을 다듬어요. **교차 영역 채우기**는 스플라인 3 · 4 · 5개 이상이 교차하거나 닿아 막힌 공간만 찾아 곡면으로 채워요(Coons · N변 패치, 영역마다 켜고 끄기).

**1.7.2** — AI 연결 수정: 새 Claude 데스크톱(스토어 버전 · 2026)은 설정을 `AppData\Local\Claude-Data`에 두어요. 이제 그 파일에 `joycg3d`를 등록해서 Claude를 다시 시작하면 도구가 보여요.

**1.7.1** — **AI 연결 (MCP)**: Claude Code · Claude 데스크톱(Cowork) · ChatGPT 데스크톱 · Codex가 JOYCG 3D의 기능을 도구로 직접 써요 — “JOYCG 3D로 원목 식탁 의자 만들어줘”처럼 말로 시키면 열린 장면에서 모델을 만들고 고치고, 화면을 캡처해 스스로 확인하고, 내보내기까지 해요. exe가 PC에 설치된 AI 앱을 찾아 연결을 자동으로 등록하고, AI가 도구를 쓰면 JOYCG 3D가 저절로 켜지며, AI가 한 작업은 하나하나 Ctrl+Z로 되돌릴 수 있어요. 도구 28개: build_model(Claude 3D 계획) · 물체 · 메시 · 스플라인 · 모디파이어 · 재질 · 뷰 · 캡처 · 파일 · 앱 명령 전체.

**1.7.0** — **SMART 3D의 새 이름이 JOYCG 3D예요**: 같은 프로그램이고 이름만 바뀌었어요. 설정 · 단축키 · 내 라이브러리 · 작업 중이던 장면은 처음 실행할 때 그대로 옮겨 오고, 설치 버전은 업데이트하면서 예전 SMART 3D 설치를 정리해요. 예전 다운로드 주소로 들어와도 여기로 넘어와요.

**1.6.4** — **Windows 설치 파일**(`JOYCG3D_Setup_v2.0.3.exe`: 시작 메뉴 · 바탕화면 바로가기, 설정에서 제거, 관리자 권한 없이 설치, 자동 업데이트), **IES 크기**(배광 모양이 조명 옆에 작게), 조명 색을 만드는 **Texture**, 물체가 Normal 방향으로 빛나는 **Object 조명**(GI 렌더). **Scatter**는 스플라인 · 표면 배치가 다시 보이고 **Exclude**에 3D 물체 · 다른 Scatter를 넣어 피해서 배치(간격 조절), **위치 고정**으로 자리가 바뀌지 않게, 소스는 **피벗** 기준, 배치된 물체도 Edges · Wireframe 표시, **Quad Align**은 3D Scale · 배열 물체만 Detach, 소스는 드래그로 여러 개, 파일 창은 바탕 화면 · 내 PC 드라이브가 바로 보이고, **Create ▸ Geometry**는 명령이 이어져 계속 만들 수 있고 버튼 우클릭이면 하나 만든 뒤 Modify로.

**1.6.3** — 뷰포트 Clay 버튼 옆 **Clay 색 상자**, 두께와 색을 고를 수 있는 또렷한 Show Edges · Wireframe 선 **Sharp Edges (선명한 선)**(Edge 설정…), **◉ 캡처 우클릭 메뉴**: 캡처 영상 보기 · 캡처 위치 열기 / 바꾸기 — exe는 캡처를 자동 저장해요.

**1.6.2** — PC에 설치된 글꼴로 쓰는 **Shapes ▸ Text**(크기 · 자간 · 행간 · 왼쪽 / 가운데 / 오른쪽 정렬, 여러 줄, 바로 Extrude할 수 있는 스플라인 윤곽, 모서리에서도 같은 굵기로 이어지는 두께), **Modify ▸ Bend**(축 · 각도 · 방향 · 기준 · 제한, 옮길 수 있는 Gizmo 중심, 매끈하게 휘도록 축 방향으로 필요한 만큼만 면을 자르는 스마트 분할), **Modify Poly ▸ Repoly**(윤곽이 겹쳐도 면이 형태 밖으로 생기지 않게), 알파벳 순 모디파이어 목록과 **My Set** 버튼, **Sun ▸ HDRI와 맞추기**: GI Render에 불러온 HDRI의 태양 방향으로 Sun 조명을 옮기고, HDRI Rotation을 돌리면 함께 돌아요(그림자가 늘 하늘의 해와 맞음).

**1.6.1** — 더 단순해진 **편집 UI**(Modify Poly · Spline 명령은 버튼만 · 옵션은 마우스 옆 창 · Edit Geometry를 각 레벨 창 안으로 · 스플라인 Dot Select · Weld), Left · Back · Bottom 뷰에서도 그 평면에 그리기, 스플라인 Extrude · Shell의 **Axis**(Auto = 그린 뷰 방향), **Boolean 나누기** — 두께 없는 면으로 물체를, 열린 스플라인으로 닫힌 스플라인을 나누기, Smart Loop Ctrl+Alt, 늘 보이는 **Edit Pivot** 축, 각진 모양을 지키는 Projection Spline, 삼각형 크기를 바꿔도 모양을 이어 가고 오목한 외곽도 그대로, 겹친 천은 두께만큼 띄우는 **Cloth**, 표준 척도의 **도면 용지** A4–A0. 전체 목록: [릴리스 노트](https://github.com/xxxxskyxxx/JOYCG-3D/releases/latest).

**1.6** — exe 하나에 5개 언어, 메뉴 줄 오른쪽 🌐 버튼으로 한국어 · English · 日本語 · 简体中文 · Español을 바로 바꾸는 **언어 전환**(하던 장면 그대로), GitHub에서 새 버전을 확인하고 exe가 직접 받아 SHA-256 검사 후 실행까지 해 주는 **자동 업데이트**, 사각 · 원 · 구 이미터와 소스 물체(뷰포트 표시 Box / Simple / Full) · 회전 · 충돌을 갖춘 간단한 **Particles**, 스피너 ▲▼ 우클릭 = 기본값, 등각 투상도 치수를 물체 밖으로 빼고 투상도마다 선 / 셰이드+선을 고르는 **도면**, IES 파일의 배광 모양 · 세기 · 색온도를 그대로 쓰는 **IES 조명**. 전체 목록: [릴리스 노트](https://github.com/xxxxskyxxx/JOYCG-3D/releases/latest).

**1.5** — 한국 도로 규칙 **Road** 도구(차로 · 교차로 · 횡단보도 · 노면표시 · 지형 위 도로), **Clay+**(새 브러시 · 스트로크 · 알파 · 방사 대칭 · 레이어 · 부드러운 영역 · 동적 분할 · 자르기), 패턴 13종과 깨끗한 절단의 **FloorGen**, Seam · Pelt · 자동 Stitch · Cut / Stitch · Loop / Split UV · Arrange · 변환 상자와 정렬 아이콘이 있는 UV 에디터의 **SmartUV**, 하드 · 소프트 물체 **Gravity** 시뮬레이션, 태양 고도를 따르는 **Sun 하늘**, 종류별 조명까지 만드는 **Claude 3D**(이미지 → 모델), 평면 핸들과 Shift+Scale 새 면의 Scale 기즈모, 박스나 소스 물체로 채우는 **Voxel** 모디파이어, **AI · SVG 가져오기**와 가장 적은 점으로 정리하는 **Optimize Shape**, 이미지를 스플라인으로 만드는 **VectorGen**, 두께 없는 면을 정리하는 Polygon Shift+드래그. 전체 목록: [릴리스 노트](https://github.com/xxxxskyxxx/JOYCG-3D/releases/latest) · [CHANGELOG](CHANGELOG.md)

</details>

버전별 모든 변경 내용: [CHANGELOG.md](CHANGELOG.md)

## 주요 기능

- **모델링** — 기본 도형·스플라인, PC에 설치된 글꼴로 쓰는 **Shapes ▸ Text**, Modify Poly / Modify Spline 편집(Extrude, Inset, Bevel, Chamfer, Bridge, Connect, Trim 등), 모디파이어 스택(Spline Surface(단면 잇기 · 교차 영역 채우기 · Vertex / Spline 하위 단계 · 단면 추가), Slice(Cap · Free Slice), Bend, FloorGen(U / V Offset), Reset XForm, Multi Select, Projection Spline, Pattern 표면 타일링(삼각·사각·육각), Shell, Noise …), Boolean, Mirror, Mask 물체, SMART Utils ▸ Drop Surface. **SmartGrid**로 표면 위에 바로 만들기, 만들기 버튼은 같은 물체를 계속 만들어요(버튼 우클릭 ↪ = 하나 만들고 Modify로)
- **선택** — Select Similar(크기가 달라도 구성이 같은 물체 · 같은 요소), Dot Select(줄을 따라 N개씩 건너뛰기, 선택한 여러 곳에 한 번에), View Select(뷰를 향하는 폴리곤을 각도로 선택, 드래그하면 바로 반영), 스무딩 그룹 번호 더블클릭으로 그 면 선택
- **언어 · 업데이트** — 메뉴 줄 🌐 버튼: 한국어 · English · 日本語 · 简体中文 · Español, 고른 언어는 기억하고 바꿔도 장면은 그대로. 시작할 때 자동으로 새 버전 확인(Help ▸ 업데이트 확인… · 시작할 때 업데이트 확인), exe는 새 버전을 같은 폴더에 받아 SHA-256 검사 후 장면을 이어서 열고 이전 exe도 지울 수 있어요
- **Particles** — Create ▸ Geometry ▸ Particles: 사각 · 원(0–180°) · 구(0–360°) 이미터, 개수 · 수명 · 속도 · 중력 · 공기 저항, 기본 모양 또는 소스 물체 여러 개, 크기 · 회전 랜덤과 회전 속도, 바닥 · 선택 물체와 충돌(튕기기 · 붙기 · 사라지기), 프레임을 Modify Poly로 굳히기
- **Road** — 한국 도로 규칙으로 중앙선을 그려 도로 만들기: 차로 수 · 폭, 중앙선 종류, 갓길, 고속도로 중앙분리대, 버스전용차로, 둥근 모서리의 교차로 · 3거리 · ㄱ자, 교통섬, 횡단보도 · 정지선 자동, 구간별 차로(자연스러운 변이), 차로마다 조합하는 노면표시, 지형 위 도로 · 높이 있는 도로
- **Clay Modeling** — 물체를 점토처럼 조형(쌓기 · 부풀리기 · 부드럽게 · 당기기 · 평평하게 · 홈 · 모으기 · 마스크 · 부분 분할, 대칭, 펜 압력), 쌓아올리기 · 그리기 · 깎기 · 다듬기 · 층 · 새기기 · 자르기 브러시, 스트로크 · 알파, 방사 대칭, 사각 · 올가미 마스크, 조형 레이어, 부드러운 영역, 동적 분할, 분할 되돌리기
- **FloorGen** — 평평한 면이나 닫힌 스플라인에 바닥재: 일자 · 헤링본 · 쉐브런 · 더블 헤링본 · 브릭 · 스택 · 체커보드 · 모자이크 · 샹티이 · 바스켓 위브 · 더블 바스켓 · 베르사유 · 육각형, 구멍 · Segment Plane도 깨끗하게 절단, 판마다 랜덤 재질 ID · UV · Rotate
- **Claude 3D** — JOYCG 3D 로고를 휠 버튼으로 클릭(숨겨진 기능): 이미지나 여러 각도 시트(+ 선택 프롬프트)로 내 Claude Code(Claude 구독 · Windows exe 전용)를 통해 실제 제작을 고려한 모델을 JOYCG 3D 부품으로 생성, 실제 크기 UV · 내 PBR 텍스처 폴더 재질 · 제품 모서리 Chamfer 1.5mm(수정 가능) · 종류별 조명(제품 = 스윕 배경 + 소프트박스 사진 스튜디오, 인테리어 = 계획의 조명 그대로, 건축 = Sun + Sky / HDRI)
- **Gravity** — Create ▸ Geometry ▸ Gravity: Grid 바닥 위 하드 · 소프트 물체 시뮬레이션. 클릭 · 드래그로 물체 추가, 하드 프리셋이 무게를 정함(나무 · 플라스틱 · 강철 · 알루미늄 · 유리 · 돌 · 고무 · 스티로폼), 소프트 프리셋 젤리 · 고무 · 스펀지 · 쿠션 · 점토 + 부드러움, 복잡한 물체도 가벼운 가상 입자로 계산
- **Sun 하늘** — Sun 조명이 있으면 환경이 태양 고도를 따르는 하늘(파란 낮 · 낮은 해 · 노을 · 밤)이 되어 GI 렌더와 뷰포트에 쓰여요. HDRI가 있으면 HDRI 우선
- **SmartUV** — 어떤 물체에도 올리는 SmartUV 모디파이어(올리면 UV 에디터 자동, Modify Poly 선택 · Hard 엣지가 그대로 넘어옴): Seam 지정 후 Pelt(자동 Relax · 크기 맞춤 · 자동 Stitch), Quick Peel, Loop UV(루프를 직선으로), Split UV(FloorGen 판을 줄 맞춰 배치), Pack · Texel · 방향 맞추기, 물체 위에서 텍스처 이동 · 회전 · 엣지 기준 정렬, 엣지 · 선택 경계로 Cut, 면 선택 Stitch로 이웃 섬 자동 이어붙이기, Vertex · Edge · Polygon · Element 선택 UV 에디터, 크기 · 회전 변환 상자, 정렬 아이콘, 체커 맵
- **Quad Remesh** — 형태를 유지하며 고른 사각형으로 다시 만들기, 데스크톱 앱은 AutoRemesher 1.2.0 엔진 사용
- **Cloth** — 실시간 천 시뮬레이션: 원단 Preset, 바람, 충돌, 재봉, 고정핀, 선택 Freeze. 고정된 부분을 움직이거나 다른 물체를 따라가게
- **Instance · Proxy · Group** — Clone이 Instance로 복사, Full / Low Poly / Box / Wire Box 표시, Scatter는 GPU Instance, Proxy로 저장(.s3dproxy), Group 메뉴(Ctrl+G · Open · Close · Add · Detach · Explode), 조명 · 카메라 Layer 자동 분리
- **복사** — Shift+드래그 후 개수 지정: 원본과 복사본 사이 채우기 / 같은 간격으로 더 만들기
- **재질** — 재질 편집기(M)와 **노드 재질 편집기**(Shift+M): PBR 프리셋(무광 · 광택 · 금속 · 거울 · 유리 · 발광), Diffuse에서 색을 바꿀 수 있는 금속 종류, **코팅**(전체 적용 %, 색상, 광택 Roughness), 빛 투과, **SSS**, **Displacement**, Roughness / Bump / Normal / Opacity 맵, 절차 텍스처 **Noise · Gradient · Cell Pattern**, **Dirt** · **Distance** 맵, 재질 ID를 쓰는 Multi 재질, 나의 재질 라이브러리, 실제 렌더 미리보기, Random 매핑, Color correct
- **Mapping 모디파이어** — Box · Box Blur(경계 부드럽게) · Plane(Bend · Lattice) · Cylinder · Sphere · Spline
- **뷰포트 표시** — **Sharp Edges (선명한 선)**: 두께와 색을 고를 수 있는 또렷한 Show Edges · Wireframe 선(Edge 설정…), 색을 고르는 Clay 보기
- **GI 렌더**(F9) — GPU 패스트레이싱: 부드러운 그림자 · 간접광 · 반사 · 굴절 · HDRI 환경 · AI 디노이즈 · LUT · 4K와 인쇄 크기(A4~A0, DPI) · **조명**: Rect · Disk · Sphere · Spot(IES)
- **카메라** — Perspective / Orthographic, Camera Clipping(Near / Far), 실내·실외·제품 프리셋, 2점 투시(수직 보정), Safe Frame 비율
- **애니메이션** — 타임라인, ● REC 자동 키, 이동·회전·크기·파라미터·카메라 키, Modify Poly 형태 키, 키 드래그 다중 선택·이동·복사, RAM 미리보기
- **단위** — 길이 입력 · 변형 · 그리드를 m / cm / mm로
- **가져오기 · 내보내기** — File ▸ Import… / Export… 창에서 형식 선택: GLB(애니메이션 포함) · FBX · OBJ · STL · PLY, AI · SVG 벡터 가져오기, 영상(MP4/WebM) · PNG 시퀀스, 폴더 북마크가 있는 파일 선택 창
- **Auto Dim · 도면** — 3D 물체에 CAD식 치수(⚡ 자동 · 수정 가능 · PNG / PDF), 정렬된 정투상도 도면 시트(KS 3각법 · 1각법), 숨은선 · 중심선, 자동 등각 투상도, 치수 스냅
- **Mask Render** — 툴바 **Mask**: 물체 · 재질로 마스크 레이어(Mask1, Mask2 …)를 만들고 레이어마다 흰 물체 · 검은 배경 이미지로 렌더 — 물체 · 그림자 · 반사 · 굴절 옵션, PNG · ZIP · PSD 레이어로 저장
- **AI Render (노드)**(F10) — 뷰 캡처 · GI 렌더 · 불러온 이미지 · 참고(재질 · 분위기 · 오브젝트 · 인물) · 프롬프트 · 이미지 / 영상 생성 노드를 캔버스에서 연결, 결과를 나란히 A / B 비교, 타임라인 ◉ 캡처로 뷰 움직임을 영상 소스로, **↺ 리셋**으로 그래프를 지우고 이미지 템플릿에서 다시 시작
- **AI Render** — 이미지와 영상을 한 창에서
  - Google Gemini(이미지) · **Google Veo(영상)**
  - **Higgsfield 로그인**(구독 크레딧, exe 전용) — 모델 목록 자동 로드
  - **Nano Banana 3**(Google 키 · Higgsfield 로그인) — 8K, 프롬프트에 맞춘 투명 배경, 생각 수준, 웹 / 이미지 검색 참고, 참고 이미지 14장까지
  - **🍌 NB3 도구**(결과 아래 창 또는 노드) — 업스케일 2K · 4K · 8K, 배경 지우기, 레이어 분리, SVG 레이어, 깊이 / 노멀 맵, 마스크로 고치기, 프롬프트에 맞춘 다음 단계 제안 (업스케일 · 레이어 분리는 Google 키 필요)
  - **💾 PSD / ZIP** — 원본 · 레이어 분리(그룹) · 다른 결과를 포토샵 레이어로 한 파일에, Mask Render 마스크는 숨긴 그룹으로
  - 애니메이션 캡처(첫·끝 프레임 + 참고 영상)로 AI 영상 만들기, 전/후 비교, 뷰포트 겹쳐 보기, 수정 표시, 한 번에 1–4장
- **AI 연결 (MCP)** — Claude Code · Claude 데스크톱 · ChatGPT 데스크톱 · Codex가 JOYCG 3D의 도구로 모델을 만들고 확인 (exe 전용 · 아래 참고)

| 노드 재질 편집기 | Clay Modeling |
|---|---|
| ![노드 재질 편집기](docs/images/nodes_ko.jpg) | ![Clay Modeling](docs/images/clay_ko.jpg) |
| **애니메이션** | **AI Render (노드)** |
| ![애니메이션](docs/images/anim_ko.jpg) | ![AI Render](docs/images/aivid_ko.jpg) |
| **Road** | **FloorGen** |
| ![Road](docs/images/road_ko.jpg) | ![FloorGen](docs/images/floorgen_ko.jpg) |
| **SmartUV** | **Gravity** |
| ![SmartUV](docs/images/smartuv_ko.jpg) | ![Gravity](docs/images/gravity_ko.jpg) |


## AI 연결 (MCP) — Claude Code · Claude 데스크톱 · ChatGPT 데스크톱 · Codex

1. **JOYCG3D_v2.0.3.exe**(또는 설치 버전)를 한 번 실행해요. 이 PC의 Claude Code · Claude 데스크톱 · ChatGPT 데스크톱 / Codex를 찾아 `joycg3d` MCP 서버를 등록해요 (Windows PowerShell로 연결 — 따로 설치할 것 없음).
2. Claude 데스크톱 · ChatGPT 데스크톱은 완전히 끄고 다시 켜요 (Claude Code는 새 대화부터).
3. 이렇게 말해 보세요: *“JOYCG 3D로 미드센추리 라운지 의자 만들고 정면 · 측면으로 확인해 줘.”*

AI는 JOYCG 모델링 방식(`get_guide`)을 읽고 `build_model`로 만든 뒤 `capture_view`로 화면을 보고 고쳐요. 모든 변경은 JOYCG 3D의 Undo 한 단계예요. **Help ▸ AI 연결**(또는 메뉴 막대의 **● AI** 버튼)에서 연결 상태 · 연결 / 해제 · 최근 호출을 봐요. 서버는 `127.0.0.1:47317`에서만 열리고, HTML 버전에는 AI 연결이 없어요.
## 도움말

- 프로그램 안: **Help ▸ 기능 가이드 (그림 도움말)** · 단축키 목록 **F1**
- 따로 보기: [docs/JOYCG3D_도움말.html](docs/JOYCG3D_도움말.html) (다운로드 후 브라우저로 열기)

## 시스템 요구 사항

- **exe**: Windows 10 / 11 (64비트)
- **HTML**: 최신 Chrome 또는 Edge (WebGL 2)
- AI 기능은 인터넷 연결과 각 서비스의 본인 계정·API 키가 필요합니다.

## AI 서비스 이용 안내

- API 키와 로그인 정보는 **사용자 PC에만 저장**되며 JOYCG 3D 개발자에게 전송되지 않습니다.
- 생성 비용(크레딧)과 이용 조건은 각 서비스(Google, Higgsfield)의 약관을 따릅니다.
- Higgsfield 계정 로그인(higgsfield.ai)은 **exe 버전에서만** 됩니다.

## 라이선스

**프리웨어** — 개인·상업 작업 모두 무료로 사용할 수 있습니다. 프로그램으로 만든 결과물은 사용자의 것입니다.
프로그램 자체의 판매, 수정·재배포, 역설계는 허용되지 않습니다. 자세한 내용은 [LICENSE.md](LICENSE.md)를 보세요.

사용한 오픈소스: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) (three.js, three-bvh-csg, three-mesh-bvh, three-gpu-pathtracer, oidn-web, Electron, AutoRemesher — MIT)

3ds Max는 Autodesk, Inc.의 상표이며, JOYCG 3D는 Autodesk와 관계없는 독립 제품입니다. Google, Gemini, Veo, Higgsfield, Claude(Anthropic)는 각 소유자의 상표입니다.

## 만든 이야기

JOYCG 3D는 제가 3D 모델링 작업과 AI 렌더링에 직접 쓰려고, AI 코딩 도구인 Claude(Anthropic)와 함께 만든 개인 프로젝트입니다. 기획과 테스트는 제가 하고, 코드는 Claude와 대화하며 만들었습니다. JOYCG 3D는 Anthropic과 관계없는 독립 프로그램입니다.

## 만든 사람

**xxxsky** · YouTube [joycg](https://youtube.com/joycg) · [네이버 카페](https://cafe.naver.com/xxxsky)
