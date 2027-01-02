# Changelog

## v2.0.3 — 2027-01 · Faster Blackbox engine · Smoke and Mix maps

### English
- **GI Render — faster Blackbox engine (0.4.5)** — the final render now uses Blackbox 0.4.5. On the test PC an interior renders in 6.6 s instead of 8.4 s, and small scenes take 65 – 76 % of the time they took. The brightness stays the same. The new engine prepares itself for the graphics card once more (1 – 2 minutes).
- **Smoke map** — the noise types now include Smoke of 3ds Max: a cloudy pattern with its own size, levels and exponent.
- **Mix map — layers and masks** — 16 blend modes, and up to 8 layers. Each layer can have a mask, a picture or a Smoke pattern, that decides where it shows. Transparent parts of a picture stay clear.
- **New maps of a Blackbox scene** — the Smoke and Mix maps of a `.bbscene`, and Smoke, Composite and Mix of 3ds Max, come in with their layers and masks.
- **Fixed** — the strength of Glare in Post no longer depends on the picture size · the map size was wrong on objects that share one shape · the Low value of an imported noise was lost in English, Japanese, Chinese and Spanish.

### 한국어
- **GI Render — 더 빠른 Blackbox 엔진 (0.4.5)** — 최종 렌더의 엔진을 Blackbox 0.4.5로 바꿨어요. 시험한 PC에서 실내 장면의 렌더가 8.4초에서 6.6초로, 작은 장면은 예전의 65~76% 시간으로 줄었어요. 그림의 밝기는 그대로예요. 새 엔진은 처음 한 번 그래픽 카드용 준비를 다시 해요(1~2분).
- **Smoke 맵** — Noise 종류에 3ds Max의 Smoke가 생겼어요. 연기처럼 얼룩진 무늬를 만들고 크기 · 단계 · 진하기를 조절해요.
- **Mix 맵 — 레이어와 마스크** — 섞는 방식이 16가지로 늘었고, 레이어를 8개까지 쌓을 수 있어요. 레이어마다 그림이나 Smoke 무늬를 마스크로 써서 섞일 곳을 정해요. 투명한 그림은 투명한 곳이 비쳐요.
- **Blackbox 장면의 새 맵** — `.bbscene`의 Smoke · Mix 맵과 3ds Max의 Smoke · Composite · Mix가 레이어와 마스크까지 들어와요.
- **고친 것** — Post의 Glare 세기가 그림 크기에 따라 달라지지 않아요 · 같은 모양을 나눠 쓰는 물체의 맵 크기가 틀리던 것을 고쳤어요 · 영어 · 일본어 · 중국어 · 스페인어에서 가져온 노이즈의 Low 값이 빠지던 것을 고쳤어요.

## v2.0.2 — 2027-01 · Spline Clone number boxes fixed

### English
- **Spline Clone — the number boxes work** — fixed: in 2.0.1 the number boxes of Spline Clone did nothing. Spacing, gap, offset, round corners and every number under Details now change the placement at once, typed or with the arrows.
- **Details shows only what is used** — settings the current mode does not use are hidden, and the number of pieces and faces follows every change.
- **Scene units** — with mm or m as the scene unit, all four number boxes of Spline Clone follow that unit.

### 한국어
- **Spline Clone — 숫자 칸이 동작해요** — 2.0.1에서 Spline Clone의 숫자 칸이 동작하지 않던 것을 고쳤어요. 간격 · 사이 띄우기 · 선 띄우기 · 모서리 둥글게와 자세히 설정의 모든 숫자를 입력하거나 화살표로 바꾸면 바로 배치에 반영돼요.
- **자세히 설정에는 쓰는 항목만** — 지금 방식에서 쓰지 않는 항목은 보이지 않고, 숫자를 바꾸면 조각 수와 면 수도 바로 바뀌어요.
- **장면 단위** — 장면 단위가 mm나 m일 때 Spline Clone의 네 숫자 칸이 모두 그 단위를 따라요.

## v2.0.1 — 2027-01 · Spline Clone places things for you · RailClone import

### English
- **Spline Clone places things for you** — select a line and objects, press Spline Clone, and they are placed at once. Flat objects fill the floor, long ones are joined end to end, posts and trees are spaced out. To change it, just choose another place for an object.
- **One path from several lines** — add, subtract, keep the overlap only, or cut an opening for a gate. The line can be moved in or out and its corners rounded. Edit the original lines and the placement follows.
- **Materials of the segments** — every segment shows and renders with its own material and texture, and follows its original object.
- **Import RailClone from 3ds Max** — get the script with File ▸ Save the RailClone Export Script for 3ds Max…, run it in 3ds Max to save a `.jrc` file, and open that with File ▸ Import RailClone (.jrc)… Styles, segments, splines and materials come in. Random orders can differ from RailClone.
- **Details** — for finer work, set start, end and corner segments, operators and expressions yourself, as in RailClone.
- **GI Render — faster 2x sampling, truer brightness (Blackbox engine)** — with 2x sampling the light cache is ready sooner: an interior that took 12.0 s takes 9.6 s on the test PC. Interiors lit through glass no longer come out about 5 % too dark.

### 한국어
- **Spline Clone — 고르기만 하면 배치돼요** — 선과 물체를 선택하고 Spline Clone을 누르면 바로 배치돼요. 납작한 물체는 바닥을 채우고, 길쭉한 물체는 이어 붙이고, 기둥이나 나무는 간격을 두고 세워요. 마음에 안 들면 물체마다 놓는 자리만 바꾸면 돼요.
- **선 여러 개로 경로 만들기** — 선을 더하기 · 빼기 · 겹친 곳만 · 끊기(문 자리)로 합쳐요. 선 띄우기와 모서리 둥글게도 있어요. 원래 선을 고치면 배치가 따라와요.
- **조각의 재질 그대로** — 조각마다 원래 재질과 텍스처로 보이고 렌더돼요. 원본을 고치면 같이 바뀌어요.
- **3ds Max의 RailClone 불러오기** — File ▸ 3ds Max용 RailClone 내보내기 스크립트 저장… 으로 받은 스크립트를 3ds Max에서 실행해 `.jrc` 파일로 저장하고, File ▸ RailClone 불러오기 (.jrc)… 로 열어요. 스타일 · 조각 · 스플라인 · 재질이 들어와요. 무작위 순서는 RailClone과 다르게 나올 수 있어요.
- **자세히 설정** — 더 세밀하게 만들 때는 RailClone처럼 시작 · 끝 · 코너 조각, 연산, 수식을 직접 정할 수 있어요.
- **GI Render — 2배 정밀이 빨라지고 밝기가 정확해졌어요 (Blackbox 엔진)** — 2배 정밀에서 빛을 모으는 준비가 짧아져서, 시험한 PC에서 12.0초 걸리던 실내 장면이 9.6초에 끝나요. 유리를 지난 빛이 많은 실내가 약 5% 어둡게 나오던 것도 고쳤어요.

## v2.0.0 — 2026-12 · Quad Remesh that does not freeze · automatic repair

### English
- **Quad Remesh — no more freezing on 3D AI models** — fixed: it never finished on 3D AI models with hundreds of thousands of faces. A model of 480,000 triangles now takes about 18 s, baking the texture included, to become 5,000 faces on the test PC (1.9.9 had not finished after 7 minutes). You can go on working meanwhile.
- **Repaired first, then remeshed** — loose points are welded, holes filled, shared edges and flipped faces fixed. A model with nothing to repair is remeshed directly. The panel says what was repaired.
- **Closer to the original shape** — on big models the new faces are fitted back onto the original surface, so folds and outlines come out clearer.
- **Keep Texture** — a textured model keeps its texture through Quad Remesh. New UVs are made for the new faces and the original pictures (colour, roughness, normal and so on) are baked onto them. The original material stays, and comes back when the modifier is turned off or removed.
- **New options** — Repair Automatically on / off · Largest Hole to Fill (%). Quad Remesh of Clay works the same way.

### 한국어
- **Quad Remesh — 3D AI 모델도 멈추지 않아요** — 면이 수십만 개인 3D AI 모델에서 끝나지 않던 문제를 고쳤어요. 삼각형 48만 개짜리 모델을 5,000면으로 바꾸는 데 시험한 PC에서 약 18초(텍스처를 다시 굽는 시간 포함) 걸렸어요(1.9.9는 7분을 기다려도 끝나지 않았어요). 계산하는 동안 다른 작업을 할 수 있어요.
- **자동으로 고친 뒤 계산** — 떨어진 점을 붙이고, 구멍을 메우고, 겹친 모서리와 뒤집힌 면을 바로잡은 다음 계산해요. 고칠 것이 없는 모델은 바로 계산해요. 무엇을 고쳤는지 패널에 적혀요.
- **원래 모양에 더 가깝게** — 면이 많은 모델은 계산한 면을 원래 표면에 다시 맞춰서 주름과 윤곽이 더 살아나요.
- **텍스처 유지** — 텍스처가 입혀진 모델에 Quad Remesh를 넣어도 텍스처가 깨지지 않아요. 새 면에 맞는 UV를 만들고 원래 그림(색 · Roughness · Normal 등)을 다시 구워요. 원래 재질은 그대로 남아서, 모디파이어를 끄거나 지우면 돌아와요.
- **새 옵션** — 자동으로 고치기 켜기 / 끄기 · 메울 구멍 크기 (%). Clay의 Quad Remesh도 같은 방식이에요.

## v1.9.9 — 2026-12 · Light Layers after the render · AI Render in the same place · black Safe Frame

### English
- **Light Layers — switch lights after the render** — one render keeps a picture of every light (also the sky, glowing materials and object lights). When it is finished, turn lights or whole layers on or off, or change brightness and color, and see it at once without rendering again. S shows only one light, Match Exposure evens out the brightness, and everything is saved with the scene. GI Render ▸ Lights.
- **AI Render in the same place** — the AI Render button of GI Render turns the window into the node view with your render already in it, instead of opening behind it. ‹ Render View goes back. Pressed during a render, the finished picture follows by itself. The Classic panel button is gone.
- **Black outside Safe Frame** — Ctrl+Shift+F hides everything outside the frame, and brings it back.
- **Fixed** — F9 opens the GI Render window.

### 한국어
- **Light Layers — 렌더한 뒤에 조명 켜고 끄기** — 한 번 렌더하면 조명마다(하늘 · 빛나는 재질 · 물체 조명도) 그림이 따로 남아요. 렌더가 끝난 뒤 조명이나 레이어를 켜고 끄고 밝기 · 색을 바꾸면 다시 렌더하지 않고 바로 보여요. S는 그 조명만 보기, Match Exposure는 어두워진 만큼 밝기 맞추기이고, 모두 장면과 함께 저장돼요. GI Render ▸ Lights 탭.
- **AI Render가 같은 자리에서** — GI Render의 AI Render 버튼을 누르면 창이 뒤에 가려지지 않고, 그 자리에서 렌더한 그림이 들어 있는 노드 화면으로 바뀌어요. ‹ 렌더 화면으로 돌아와요. 렌더 중에 누르면 끝난 그림이 저절로 들어와요. 클래식 패널 버튼은 없앴어요.
- **Safe Frame 바깥을 검게** — Ctrl+Shift+F로 프레임 바깥을 가리고, 다시 누르면 돌아와요.
- **고친 것** — F9로 GI Render 창이 열려요.

## v1.9.8 — 2026-12 · Tidier and faster material editor · file window like Windows · Blackbox Post

(1.9.7 was skipped.)

### English
- **Material editor — maps under their material** — each material of the scene shows its own maps below it. A click only selects; drag it into the node view to put it there. Drag the border of the list to change its width.
- **Material editor — select several nodes** — drag over empty space to select maps and materials together, then move them together or press Delete. **Panning is now the middle button or Space + drag.**
- **Select the objects of a material** — right-click a material’s name or sample sphere ▸ Select Objects with This Material.
- **Material editor — much faster** — in an exterior scene with 191 materials, adding a material froze the window for 2 – 3 s and removing one for 1.8 s; now both take less than 0.1 s, and the editor opens at once.
- **File window** — drives show the names they have on your PC (Windows program), and names are sorted as in Windows Explorer.
- **Post of a Blackbox scene** — the LUT with its amount and the denoise amount now come in as saved. A file saved without Post values opens with the defaults and says so — save it again with BLACK BOX RENDER 0.4.3.

### 한국어
- **재질 편집기 — 맵은 재질 아래에** — 장면의 재질마다 그 재질의 맵이 아래에 보여요. 클릭은 선택만 하고, 끌어다 놓으면 노드 화면에 들어가요. 목록 경계를 끌면 너비가 바뀌어요.
- **재질 편집기 — 노드 여러 개 선택** — 빈 곳을 끌어 맵과 재질을 한꺼번에 선택하고, 함께 옮기거나 Delete로 지워요. **화면 이동은 휠 버튼 또는 Space + 드래그로 바뀌었어요.**
- **재질의 물체 선택** — 재질 이름이나 샘플 구를 우클릭 ▸ 이 재질의 물체 선택.
- **재질 편집기가 훨씬 빨라졌어요** — 재질 191개인 외부 건물 장면에서 재질을 넣을 때 2~3초, 지울 때 1.8초 멈추던 것이 0.1초도 걸리지 않고, 편집기도 바로 열려요.
- **파일 창** — 드라이브가 이 PC에서 정한 이름으로 보이고(Windows 프로그램), 이름 순서가 Windows 탐색기와 같아요.
- **Blackbox 장면의 Post** — LUT와 LUT 양, 노이즈 제거 양까지 저장된 값 그대로 들어와요. Post 값 없이 저장된 파일은 기본값으로 열고 알려 줘요 — BLACK BOX RENDER 0.4.3에서 다시 저장해 보세요.

## v1.9.6 — 2026-12 · Blackbox scenes as they are, render progress bar, 2x sampling

### English
- **Blackbox scenes come in as they are** — a scene saved by BLACK BOX RENDER now renders the way it does there (measured on an exterior scene from three cameras: average brightness within 1 %). Scatter copies stay exactly where they were, and clipped shapes, full-detail proxies, displacement, noise and AO maps, glass bump and leaf translucency are carried over. The Post values and the HDRI are set too, with the HDRI shown as the background.
- **GI Render — progress bar** — while a render is being prepared a bar shows how far it is and how long it has taken.
- **GI Render — 2x sampling · Less color bleed % (Blackbox engine)** — 2x sampling computes at twice the size and halves it, so thin lines and bright edges come out clean. Less color bleed lowers how much bounced light tints its surroundings. Both follow the values of an opened Blackbox scene.
- **Right-click = default value** — right-click a Post slider or a number box with arrows to go back to its default.
- **Select the camera from its name** — in a camera view, right-click the camera’s name at the top of the viewport ▸ Select Camera. With several cameras the same menu switches between them.
- **Undo stops at the opened scene** — after opening or importing a scene into an empty program, Undo no longer goes back to the empty view.

### 한국어
- **Blackbox 장면을 그대로 불러오기** — BLACK BOX RENDER가 저장한 장면이 그쪽과 같은 모습으로 렌더돼요(외부 건물 장면을 카메라 3개로 재서 평균 밝기 차이 1% 안). 스캐터는 놓인 자리 그대로 들어오고, 잘린 모양 · 프록시의 전체 모양 · Displacement · 노이즈와 AO 맵 · 유리의 Bump · 잎의 투과색도 옮겨요. Post 값과 HDRI도 맞춰지고 HDRI는 배경으로 보여요.
- **GI Render — 진행 막대** — 렌더를 준비하는 동안 얼마나 됐는지와 걸린 시간을 막대로 보여 줘요.
- **GI Render — 2배 정밀 · 색 번짐 줄이기 % (Blackbox 엔진)** — 2배 정밀은 두 배 크기로 계산한 뒤 반으로 줄여 가는 선과 밝은 테두리가 깨끗해져요. 색 번짐 줄이기는 튄 빛이 주변을 물들이는 정도를 줄여요. Blackbox 장면을 열면 그 장면의 값으로 맞춰져요.
- **마우스 오른쪽 버튼 = 처음 값** — Post 슬라이더나 화살표가 있는 숫자 칸을 우클릭하면 처음 값으로 돌아가요.
- **카메라 이름에서 카메라 선택** — 카메라 뷰에서 화면 위의 카메라 이름을 우클릭 ▸ 카메라 선택하기. 카메라가 여러 개면 같은 메뉴에서 바꿔 볼 수 있어요.
- **Undo는 연 장면까지만** — 막 켠 프로그램에서 장면을 열거나 가져온 뒤에는 Undo가 빈 화면으로 돌아가지 않아요.

## v1.9.5 — 2026-12 · GI Render with the Blackbox engine (RTX), Post tab, Blackbox scenes

### English
- **GI Render — Blackbox engine (RTX) (Windows program + NVIDIA graphics card)** — press `▶ Render` and the final render is calculated by an RTX engine. On the test PC (RTX 4090) a kitchen scene (900×1200) finished in 6.3 s including sending the scene (noise target 15 %). The size row has **Engine** and **Noise %**: the render ends by itself once the noise is below the target. Real-time, the web version and other graphics cards use WebGL as before. **The very first time takes a few minutes to prepare** (done in the background while the program is open).
- **GI Render ▸ Post tab** — adjust exposure, tone mapping, LUT, contrast, color, curve, bloom, glare, vignette and sharpening after the render, without rendering again. Six presets + your own.
- **Import Blackbox Scene (.bbscene)** — right-click the viewport, or use the File menu. It opens scenes saved by BLACK BOX RENDER 0.4 or later with objects, groups, layers, materials, maps, lights, cameras and the HDRI.
- **Bitmap options** — tile, offset, rotation, mirror, crop, channel, color correction and levels for each map on its own (right-click a map icon). Procedural textures gain three noises that match 3ds Max and seven gradient shapes.
- **SSS (subsurface scattering)** — light really enters the surface and leaves at another point: thin parts of marble, wax and skin glow. **Scenes that already used SSS look different.**
- **The WebGL GI Render is faster too** — a heavy scene renders the same samples about 1.5 times as fast, and the first render gets ready in about half the time without freezing the window.
- **Fixed** — black and orange patches on the wall above some IES lights, and interiors that were too dark because light through window glass was lost.
- The engine cannot draw a scene with two or more Suns, or with the environment light off while the environment is the background: such scenes are rendered with WebGL automatically. Iridescence and Anisotropy of a material do not show in an engine render.
- The files are larger than before because they contain the engine.

### 한국어
- **GI Render — Blackbox 엔진(RTX) (Windows 프로그램 + NVIDIA 그래픽 카드)** — `▶ 렌더`를 누르면 최종 렌더를 RTX 엔진이 계산해요. 시험한 PC(RTX 4090)의 주방 장면(900×1200)이 장면을 보내는 시간까지 6.3초에 끝났어요(노이즈 목표 15%). 크기 줄에 **엔진**과 **노이즈 %**가 생겼고, 노이즈가 목표보다 작아지면 저절로 끝나요. Real-time · 웹 버전 · 다른 그래픽 카드는 지금처럼 WebGL이에요. **처음 한 번은 준비에 몇 분 걸려요**(프로그램을 켜 두면 뒤에서 해 둬요).
- **GI Render ▸ Post 탭** — 렌더한 뒤에 노출 · 톤 매핑 · LUT · 대비 · 색 · 곡선 · Bloom · Glare · Vignette · Sharpen을 다시 렌더하지 않고 조절해요. 프리셋 6개 + 내 프리셋.
- **Blackbox 장면 불러오기 (.bbscene)** — 화면을 우클릭하거나 File 메뉴에서 바로 열어요. BLACK BOX RENDER 0.4 이상이 저장한 장면을 물체 · 그룹 · 레이어 · 재질 · 맵 · 조명 · 카메라 · HDRI까지 열어요.
- **Bitmap 옵션** — 맵마다 반복 · 이동 · 회전 · 거울 · 자르기 · 채널 · 색 보정 · 레벨을 따로 정해요(맵 아이콘 우클릭). 절차 텍스처에 3ds Max와 같은 Noise 3가지와 Gradient 모양 7가지가 늘었어요.
- **SSS(표면 아래 산란)** — 빛이 정말 표면 안으로 들어갔다가 다른 곳으로 나와요. 대리석 · 왁스 · 피부의 얇은 곳이 비쳐 보여요. **예전에 SSS를 쓰던 장면은 모습이 달라져요.**
- **WebGL GI Render도 빨라졌어요** — 무거운 장면은 같은 샘플 수를 약 1.5배 빠르게, 첫 렌더 준비는 약 절반으로 줄고 그동안 창이 멈추지 않아요.
- **고친 것** — IES 조명 위쪽 벽에 검은색 · 주황색 얼룩이 생기던 문제, 창유리를 지난 빛이 사라져 실내가 어둡던 문제.
- Sun이 2개 이상이거나 환경 조명을 끄고 배경만 보이게 한 장면은 엔진이 그릴 수 없어 자동으로 WebGL로 그려요. 재질의 Iridescence · Anisotropy는 엔진 렌더에 나타나지 않아요.
- 엔진 파일이 들어 있어 내려받는 파일이 예전보다 커요.

## v1.9.4 — 2026-12 · A faster GI Render: GI Cache

### English
- **GI Render ▸ GI Cache** — the light that bounces between surfaces is gathered once, early in the render, into a table of small cells and reused: a light path ends at its second diffuse surface instead of bouncing on. Interiors finish the same number of samples about twice as fast and with a little less noise, at the same brightness (measured on one PC: 200 samples at 1280 px, 16 s → 7.5 s). The switch is **GI Cache** in the size row at the top of the GI Render window, on by default.
- The cache is made after the first few samples (a fraction of a second on a fast graphics card) and made again when the view or the scene changes. It is not used when Max Samples is very low, for the Mask Render, or on a graphics card without float blending.
- The per-pixel offset of the random numbers is now a formula instead of a small noise texture (the path tracer was at the limit of 16 textures). A finished render looks the same; the grain of the first samples is slightly different.

### 한국어
- **GI Render ▸ GI Cache** — 면 사이에서 튀는 빛을 렌더 초반에 한 번, 작은 칸의 표에 모아 두고 다시 써요: 빛의 경로가 계속 튀지 않고 두 번째 확산 면에서 끝나요. 실내 장면이 같은 샘플 수를 약 2배 빨리 끝내고 노이즈도 조금 적으며, 밝기는 그대로예요(PC 한 대에서 잰 값: 1280px 200샘플 16초 → 7.5초). 스위치는 GI Render 창 위쪽 크기 줄의 **GI Cache**이고 기본으로 켜져 있어요.
- 캐시는 처음 샘플 몇 개 뒤에 만들고(빠른 그래픽 카드에서는 1초가 안 걸려요), 뷰나 장면이 바뀌면 다시 만들어요. Max Samples가 아주 적을 때 · Mask Render · float 블렌딩이 없는 그래픽 카드에서는 쓰지 않아요.
- 화소마다 난수를 어긋나게 하는 값을 작은 노이즈 텍스처 대신 계산식으로 바꿨어요(패스트레이서가 텍스처 16개 한도에 닿아 있었어요). 끝난 렌더는 같아 보이고, 처음 샘플 몇 개의 알갱이 모양만 조금 달라요.

## v1.9.3 — 2026-12 · Drag long panels with the hand

### English
- **Hand-drag scrolling** — when a panel is longer than the window, hold the mouse over an empty place: the cursor becomes a hand. Press and drag up or down and the panel follows, like the command panel of 3ds Max — no need to aim at the scroll bar. Fields, buttons, lists, spinners and group titles keep working as before, and the click that ends a drag does not press anything. Works in the command panel, the property panel of the Node Material Editor, the classic Material Editor and the tabs of the GI Render window.

### 한국어
- **손바닥으로 끌어서 스크롤** — 패널이 창보다 길 때 빈 곳에 마우스를 올리면 손바닥 모양이 돼요. 누른 채 위아래로 끌면 패널이 따라 움직여요(3ds Max의 명령 패널처럼) — 스크롤 막대를 겨냥하지 않아도 돼요. 입력 칸 · 버튼 · 목록 · 스피너 · 묶음 제목은 예전처럼 동작하고, 끌기를 끝낼 때의 클릭은 아무것도 누르지 않아요. 명령 패널 · Node Material Editor의 속성 패널 · 기본 Material Editor · GI Render 창의 탭에서 돼요.

## v1.9.2 — 2026-12 · Displacement: Close seams · Make object · light layer colours · the render goes to AI Render · material help on hover · Scatter: lights and groups as sources · heavy scenes · material editor

### English
- **Material ▸ Displacement ▸ Close seams** — the displaced surface no longer opens at the edges of a box or where the UVs of two faces differ: the faces that meet there use the average height, and the points along an edge are the same on both sides. On by default (also in older scenes); untick it in Material Editor ▸ Bump · Normal to keep the old shape.
- **Material ▸ Displacement ▸ Make an object from the displacement on screen** — the displaced surface becomes a *Modify Poly* object at the same place with the same material and UVs. The original is hidden (Unhide All shows it again), and the material does not displace the new object a second time.
- **GI Render ▸ Lights tab ▸ colour** — every light layer has a colour box next to its brightness. The render uses that colour; the colours of the lights in the scene stay. Reset All puts the colours back too.
- **AI Render button** — opens AI Render with the picture just rendered as its image: the picture is put into a *Render image (GI)* node and connected to the image input of the Generate node (in place of the view capture). Pressing it again updates the same node. Without a render it only opens AI Render.
- **Material editor ▸ help on hover** — the explanations printed under the controls are gone; each one is now the tooltip of the controls it is about and of the group name.
- **Scatter ▸ lights and groups as sources** — *+ Pick* also takes a light (not a Sun) and a closed group. A light becomes a real light of the GI render at every placement (a yellow marker in the viewport). A closed group — also one that holds lights, such as a stand with a bulb — is placed as one piece; with the group open, a click adds the single object as before. In GI Render ▸ Lights the lights a Scatter placed are one layer. Bake makes light objects and a new group per placement. Click a name in the Source list to see which object it is: a light-blue box marks it in the scene while the Scatter stays selected.
- **Heavy scenes** — in a scene of hundreds of objects and over a million faces (an import from Rhino, for example) the view went blank and the program stopped after a few steps such as assigning materials or adding SmartUV: every Undo step stored the whole scene. An Undo step now keeps only the objects that changed, and Undo / Redo rebuild only those (830 objects: 13 s → under 1 s on one PC). A heavy scene also remembers fewer Undo steps (80 → 30 · 15 · 8 by the scene's size) to keep memory free. The first automatic unwrap of SmartUV on a big object uses the result so far after 3 seconds.
- **Material editor** — a Color Correct shows its bitmap on the node and on the material's sample ball as soon as it is connected, and its sliders use a small picture while they move (full size on release). *Mapping ▸ Rotate* shows on the sample ball. In the Node Material Editor, **Shift+drag** a material node for a copy that keeps the same map connections. Changing only a map's picture no longer recalculates the UVs of every object that uses the material.

### 한국어
- **재질 ▸ Displacement ▸ 경계 닫기** — 상자 모서리나 두 면의 UV가 다른 곳에서 올라온 표면이 벌어지지 않아요: 거기서 만나는 면들이 높이의 평균을 쓰고, 가장자리 점도 양쪽이 똑같아요. 기본으로 켜져 있어요(예전 장면도). 예전 모양 그대로 두려면 Material Editor ▸ Bump · Normal에서 체크를 푸세요.
- **재질 ▸ Displacement ▸ 화면의 Displacement를 오브젝트로 만들기** — 올라온 표면이 같은 자리 · 같은 재질 · 같은 UV의 *Modify Poly* 물체가 돼요. 원본은 숨겨지고(Unhide All로 다시 보임), 새 물체에는 재질의 Displacement가 다시 적용되지 않아요.
- **GI Render ▸ Lights 탭 ▸ 색** — 조명 레이어마다 밝기 옆에 색 칸이 생겼어요. 렌더만 그 색을 쓰고 장면의 조명 색은 그대로예요. Reset All이 색도 되돌려요.
- **AI Render 버튼** — 지금 렌더한 그림을 이미지로 넣어 AI Render를 열어요: 그림이 *렌더 이미지 (GI)* 노드에 담기고 이미지 생성 노드의 이미지 입력에 연결돼요(뷰 캡처 대신). 다시 누르면 같은 노드의 그림이 바뀌어요. 렌더한 그림이 없으면 AI Render만 열려요.
- **재질 편집기 ▸ 도움말은 마우스를 올리면** — 항목 아래에 적혀 있던 설명 글을 뺐어요. 이제 그 설명은 해당 항목과 묶음 이름에 마우스를 올리면 보여요.
- **Scatter ▸ 조명과 그룹을 Source로** — *+ Pick*으로 조명(Sun 제외)과 닫힌 그룹도 고를 수 있어요. 조명은 배치된 자리마다 GI 렌더의 실제 조명이 되고(뷰포트에는 노란 표시), 닫힌 그룹은 — 스탠드 + 전구처럼 조명이 든 그룹도 — 한 덩어리로 배치돼요. 그룹을 열어 둔 상태에서 클릭하면 전처럼 그 물체 하나만 들어가요. GI Render ▸ Lights에서는 Scatter가 놓은 조명이 한 레이어로 묶이고, Bake는 조명 물체와 자리마다 새 그룹을 만들어요. Source 목록에서 이름을 클릭하면 그 물체가 장면에 하늘색 상자로 표시돼요(Scatter는 선택된 채로).
- **무거운 장면** — 물체 수백 개 · 면 백만 개가 넘는 장면(Rhino에서 가져온 장면 등)에서 재질 지정이나 SmartUV 같은 작업을 몇 번 하면 화면이 사라지며 멈췄어요: Undo 한 단계마다 장면 전체를 저장했기 때문이에요. 이제 바뀐 물체만 저장하고, Undo / Redo도 바뀐 물체만 다시 만들어요 (물체 830개: 13초 → 1초 안쪽, 한 PC에서 잰 값). 무거운 장면은 기억하는 Undo 단계도 줄여(장면 크기에 따라 80 → 30 · 15 · 8) 메모리를 확보해요. 큰 물체에 SmartUV를 넣을 때 처음 자동 펼치기는 3초가 넘으면 그때까지의 결과를 써요.
- **재질 편집기** — Color Correct에 비트맵을 연결하면 노드와 재질 샘플 구에 바로 보이고, 슬라이더를 움직이는 동안은 작은 그림을 써서 가볍게 움직여요(놓으면 원래 크기). *Mapping ▸ Rotate*가 샘플 구에도 보여요. Node Material Editor에서 재질 노드를 **Shift+드래그**하면 맵 연결을 그대로 둔 복사본이 생겨요. 맵의 그림만 바뀔 때는 그 재질을 쓰는 물체들의 UV를 다시 계산하지 않아요.

## v1.9.1 — 2026-12 · GI Render window laid out again · light layers · smooth shadow boundary · Shell default

### English
- **GI Render window** — the picture is on the left and the options are in tabs on the right. Buttons on top: Render · Real-time On / Off (the old “render again when the scene changes” tick) · Save PNG · Clear Render · AI Render (opens the AI Render window) · Denoise · the status text. The row below: size · print size · DPI · region · Bounces · Max Samples. The picture fits the left area when the window is resized.
- **Background tab** — Post (Exposure · LUT button, stock LUT list and Strength · automatic denoise), Environment · HDRI (load · environment off · Exposure (EV) · Gamma · Rotation) and Background (kind · colour) in one place.
- **Tone Mapping list removed** — the render is always drawn with ACES Filmic, as before 1.9.0. A tone chosen in 1.9.0 is put back to ACES Filmic.
- **Lights tab (light layers)** — the lights of the render by name, each with a tick and a brightness in % (0 – 2000). A change renders again; the lights of the scene keep their values. Reset All puts all back to 100 %. It is not a light mix after the render: every change renders again.
- **Channels tab** — Final Image · Raw render (the picture before denoising). Other channels (albedo, normal, depth, masks) are not made.
- **GI Render ▸ smooth shadow boundary** — on a smooth-shaded object with few faces the light / dark boundary followed the triangles. Shadow and bounce rays now start on the curved surface the vertex normals describe, and “is the light above the surface” is tested against the smooth normal (the method of Hanika, “Hacking the Shadow Terminator”, Ray Tracing Gems II — the “geometry offset” of Blender Cycles). Only for opaque, smooth-shaded front faces. Measured on one PC, the render speed is the same.
- **Shell** — *Spline: auto-connect points (quad faces)* is off in a new Shell. Scenes saved before keep what they had.
- **New icon** — the dark cube: the program, both exe files, the window and the browser tab. The installer shows the same picture on a new welcome page, on the finish page and in the header of the other pages.

### 한국어
- **GI Render 창** — 그림이 왼쪽, 옵션이 오른쪽 탭에 있어요. 위쪽 버튼 줄: 렌더 · Real-time On / Off(예전의 ‘장면이 바뀌면 다시 렌더’ 체크) · PNG 저장 · Clear Render · AI Render(AI Render 창 열기) · 디노이즈 · 상태 글자. 그 아래 줄: 크기 · 인쇄 크기 · DPI · 영역 · Bounces · Max Samples. 창 크기를 바꾸면 그림이 왼쪽 칸에 맞춰져요.
- **Background 탭** — Post(Exposure · LUT 버튼, 기본 LUT 목록과 강도 · 자동 디노이즈), Environment · HDRI(불러오기 · 환경광 끄기 · Exposure (EV) · Gamma · Rotation), Background(종류 · 색)를 한곳에 모았어요.
- **Tone Mapping 목록을 없앴어요** — 렌더는 1.9.0 전처럼 항상 ACES Filmic으로 그려요. 1.9.0에서 골라 둔 값은 ACES Filmic으로 돌아가요.
- **Lights 탭(조명 레이어)** — 렌더에 들어간 조명이 이름대로 나오고, 조명마다 체크와 밝기 %(0 ~ 2000)가 있어요. 바꾸면 다시 렌더하고, 장면의 조명 값은 그대로예요. Reset All로 모두 100 %로 돌려요. 렌더가 끝난 뒤에 섞는 라이트 믹스는 아니에요 — 바꿀 때마다 다시 렌더해요.
- **Channels 탭** — Final Image · Raw render(디노이즈 전 그림). 다른 채널(albedo · normal · depth · 마스크)은 만들지 않아요.
- **GI Render ▸ 부드러운 그림자 경계** — 면이 적은 부드러운 물체에서 밝고 어두운 경계가 삼각형 모양대로 끊겼어요. 이제 그림자 · 반사 광선이 꼭짓점 노멀이 그리는 곡면 위에서 출발하고, ‘빛이 표면 위에 있는가’를 부드러운 노멀로 판정해요 (Hanika의 “Hacking the Shadow Terminator”, Ray Tracing Gems II — Blender Cycles의 geometry offset과 같은 방식). 불투명 · 부드러운 셰이딩 · 앞면에만 적용해요. PC 한 대에서 잰 렌더 속도는 그대로였어요.
- **Shell** — 새로 넣는 Shell은 *Spline: 점 자동 연결 (4각형 면)*이 꺼져 있어요. 전에 저장한 장면은 그대로예요.
- **새 아이콘** — 검은 상자: 프로그램 · exe 두 개 · 창 · 브라우저 탭. 설치 파일은 새 환영 화면과 완료 화면, 다른 화면의 머리 부분에 같은 그림을 보여 줘요.

## v1.9.0 — 2026-12 · GI Render tone mapping · stock LUTs · faster rendering · stock IES profiles · material options · map mixing · Scatter patterns · 3ds Max screen colours

### English
- **GI Render ▸ Tone Mapping** — ACES Filmic (default, the same picture as before) · AgX · Reinhard · Filmic (Cineon) · Linear, in the Camera · Background group. It is applied when the picture is drawn, so it changes without rendering again; PNG saving and the denoised view use it too. The choice is remembered.
- **GI Render ▸ stock LUTs** — a list under the Load LUT button with Film Warm · Cinema Teal Orange · Bleach Bypass · Commercial Clean · Vlog Soft (made by formula, 17 steps). Choosing one works like loading a .cube file: Strength %, ✕ and remembering it for the next time.
- **GI Render is faster** — the render loop computed one tile per screen frame, so a fast graphics card waited most of the time. It now computes as many tiles per frame as the card keeps up with and draws the picture once per frame. Measured on one PC (RTX 4090, 1280 × 1280 px, 200 samples, 20 objects in a room): about 30 s → about 7 s (6.7 → 28.7 samples per second). At 3840 px the gain was small (4.2 → 4.8 samples per second): there one tile already fills a frame. The Windows program also asks for the fast graphics card on PCs with two and keeps full speed while its window is covered.
- **Spot light ▸ stock IES profiles** — a list under the IES button: Spot 15° · Downlight 36° · Flood 60° · Scallop · Wall Up · Down. Choosing one sets the profile like a loaded .ies file (one Undo step).
- **The material editor opens as the Node Material Editor** (M, the toolbar button, the menu). Choosing *Classic editor* in the node editor is remembered.
- **Displacement shows at once** — connecting a map to the Displacement slot of a material with Displacement at 0 sets it to 2 cm, so the surface is moved in the viewport and in GI Render right away (it used to stay flat until the amount was typed in).
- **Material options** — Sheen (colour · roughness) and Anisotropy (strength · direction) in the material editor. Sheen and Coating show in the viewport and GI Render; Anisotropy in the viewport.
- **Map slots** — Metalness, Emission and Transmission, in the material editor and the node material editor. Connecting a Metalness map to a non-metal makes it a metal; an Emission map turns Strength on; a Transmission map sets Transmission to 1 (white = see-through).
- **Blend (layered materials)** — up to 4 other materials over a material, each with an Amount and a mask map. The viewport and GI Render show colour, roughness and metalness mixed into one picture (transmission, coating, emission and bump come from the base material).
- **Mix** — in the right-click menu of a map icon, next to Noise · Gradient · Cell Pattern: a colour or an image over the current map with Mix · Multiply · Add · Screen · Overlay and an Amount. The result is an image, so every renderer shows the same; *Remove Mix* gives the original map back.
- **UV Random** — a material fold (U / V offset range, rotation, scale min / max): every object that uses the material shows its maps at a different place, turn and size. A Scatter counts as one object.
- **Scatter patterns** — Grid · Brick · Hex · Honeycomb · Zigzag · Waves · Rings · Spiral with spacing X / Y, jitter and rotation (up to 5000 places) next to Random · Even · Cluster · Noise. **Source placement** Patches · Clouds · Stripes with a soft group border. **Edge distance / fade** keeps the scatter away from the outline of a closed spline or the outer edge of a surface. A pattern on an open line places the sources at even spacing along it.
- **Scatter ▸ Fur and Grass** — *Make strand tufts* makes a few tuft objects (strand length, root thickness, taper, gravity, lean, curl, variation, segments, flat blades or round strands, strands per tuft, tuft radius, number of shapes), adds them to Source and hides them; changing a value reshapes them. Placement, patterns, slope, transform and both renderers work as with any source.
- **GI Render** renders a Scatter with the materials of its sources (it used to be one colour).
- **File ▸ Import — Blackbox scene (.sgs)** — meshes (one object per instance, identical ones made instances), materials with their maps (up to 1024 px), Blend layers, lights (rectangle · disk · sphere · spot · sun), cameras and the environment image. Editing information that a render scene does not hold (modifiers, scatter settings, map node graphs) is not there; instances beyond 3000 are skipped with a note.
- **Screen colours** — the blue-greys of the interface are now the neutral greys of 3ds Max (background #444444, buttons #646464, highlight #5f8ac1). Colours of the scene itself (materials, drawings, render background) are untouched.

### 한국어
- **GI Render ▸ Tone Mapping** — 카메라 · 배경 묶음에서 ACES Filmic(기본, 예전과 같은 그림) · AgX · Reinhard · Filmic (Cineon) · Linear. 그림을 화면에 그릴 때 적용하므로 다시 렌더하지 않아도 바로 바뀌고, PNG 저장과 디노이즈 화면에도 같은 값이 쓰여요. 고른 값은 기억돼요.
- **GI Render ▸ 기본 LUT** — LUT 불러오기 버튼 아래 목록에 Film Warm · Cinema Teal Orange · Bleach Bypass · Commercial Clean · Vlog Soft (공식으로 만든 17단계 표). 고르면 .cube 파일을 불러온 것과 같아요: 강도 % · ✕ · 다음에 열 때 기억.
- **GI Render가 빨라졌어요** — 렌더 반복이 화면 한 프레임에 조각 하나만 계산해서 빠른 그래픽 카드가 대부분 쉬고 있었어요. 이제 한 프레임에 그래픽 카드가 따라오는 만큼 계산하고 그림은 프레임마다 한 번 그려요. 한 PC에서 잰 값(RTX 4090, 1280 × 1280px, 200 samples, 방 안의 물체 20개): 약 30초 → 약 7초 (초당 6.7 → 28.7 samples). 3840px에서는 차이가 작았어요(초당 4.2 → 4.8 samples): 조각 하나가 이미 한 프레임을 채워요. Windows 프로그램은 그래픽 카드가 둘인 PC에서 빠른 쪽을 요청하고, 창이 가려져도 속도를 유지해요.
- **스폿 조명 ▸ IES 기본 프로필** — IES 버튼 아래 목록: Spot 15° · Downlight 36° · Flood 60° · Scallop · Wall Up · Down. 고르면 .ies 파일을 불러온 것처럼 들어가요 (Ctrl+Z 한 번).
- **재질 편집기가 노드 재질 편집기로 먼저 열려요** (M 키 · 도구 막대 버튼 · 메뉴). 노드 화면에서 *기본 편집기*를 고르면 그 선택이 기억돼요.
- **Displacement가 바로 보여요** — Displacement가 0인 재질의 Displacement 칸에 맵을 연결하면 2cm로 켜져서 뷰포트와 GI Render에서 표면이 바로 올라와요 (전에는 값을 넣을 때까지 평평했어요).
- **재질 항목** — 재질 편집기에 Sheen(색 · 거칠기) · Anisotropy(세기 · 방향). Sheen과 Coating은 뷰포트와 GI Render에, Anisotropy는 뷰포트에 보여요.
- **맵 칸** — Metalness · Emission · Transmission (재질 편집기와 노드 재질 편집기). 금속이 아닌 재질에 Metalness 맵을 연결하면 금속으로 바뀌고, Emission 맵은 Strength를 켜고, Transmission 맵은 Transmission을 1로 해요(흰 곳 = 투명).
- **Blend (재질 겹치기)** — 재질 위에 다른 재질을 4층까지, 층마다 Amount와 마스크 맵. 뷰포트와 GI Render는 색 · 거칠기 · 금속을 한 그림으로 섞어 보여 줘요(투과 · 코팅 · 발광 · 범프는 바탕 재질 것).
- **Mix** — 맵 아이콘 우클릭 메뉴(Noise · Gradient · Cell Pattern 옆): 지금 맵 위에 색이나 그림을 Mix · Multiply · Add · Screen · Overlay와 양으로 섞어요. 결과가 그림이라 모든 렌더러에 똑같이 나오고, *Mix 빼기*로 원래 맵으로 돌아가요.
- **UV Random** — 재질의 묶음(U / V 이동 폭 · 회전 · 크기 최소 / 최대): 같은 재질을 쓰는 물체마다 맵의 위치 · 회전 · 크기가 달라져요. Scatter는 전체가 한 물체로 계산돼요.
- **Scatter 패턴** — Random · Even · Cluster · Noise 옆에 Grid · Brick · Hex · Honeycomb · Zigzag · Waves · Rings · Spiral (간격 X / Y · 흔들림 · 회전, 최대 5000자리). **Source 배치** Patches · Clouds · Stripes와 무리 경계 흐림. **가장자리 띄우기 / 흐림**은 닫힌 선의 테두리나 표면의 바깥 변에서 떨어뜨려요. 열린 선에 패턴을 쓰면 선을 따라 고른 간격으로 놓아요.
- **Scatter ▸ Fur and Grass — 털과 풀** — *가닥 묶음 만들기*가 가닥 묶음 물체 몇 개를 만들어(가닥 길이 · 뿌리 굵기 · 끝 가늘기 · 처짐 · 흐트러짐 · 곱슬 · 가닥마다 차이 · 마디 수 · 납작한 잎 / 둥근 가닥 · 묶음당 가닥 수 · 묶음 반지름 · 모양 수) Source에 넣고 숨겨요. 값을 바꾸면 묶음 모양이 바로 바뀌어요. 배치 · 패턴 · Slope · Transform과 두 렌더러는 다른 Source와 똑같이 써요.
- **GI Render**가 Scatter를 원본의 재질 그대로 렌더해요 (전에는 한 가지 색이었어요).
- **File ▸ Import — Blackbox 장면 (.sgs)** — 메시(인스턴스마다 물체 하나, 같은 것은 인스턴스로 묶음) · 재질과 맵(1024px 이하) · Blend 층 · 조명(사각 · 원판 · 구 · 스폿 · 해) · 카메라 · 환경 그림. 렌더용 장면에 없는 편집 정보(수정자 · Scatter 설정 · 맵 노드 그래프)는 들어오지 않고, 3000개를 넘는 인스턴스는 건너뛰고 알려 줘요.
- **화면 색** — 푸른 회색이던 화면을 3ds Max와 같은 중립 회색으로 바꿨어요 (배경 #444444 · 버튼 #646464 · 강조 #5f8ac1). 장면의 색(재질 · 도면 · 렌더 배경)은 그대로예요.

## v1.8.2 — 2026-12 · 🍌 reliable layer split · PSD / ZIP saving · Mask Render masks in the PSD

### English
- **Layer split (Google · Nano Banana 3)** — every image layer in the reply is kept (thought images skipped). When fewer layers come back than asked for, only the missing ones are requested again, one at a time: the clean background plate with `background: OPAQUE`, foreground layers with `background: TRANSPARENT` and the layers already made attached so they don't repeat. It stops when nothing is left to split, and a reply that draws all layers on one sheet is left out. The status shows e.g. *Layers 4/4 · follow-up requests 1 · transparency fixed 2*.
- **Transparency fix · same size** — a foreground layer that comes back opaque (white background, a drawn checkerboard, JPEG) gets its flat or two-colour border keyed out from the edges in; if that fails, one remove-background request. Every layer is scaled to the source size so the layers stack pixel for pixel; duplicate layers are dropped.
- **💾 PSD** (🍌 tools window · 🍌 NB3 node) — one Photoshop file (8-bit RGB, version 1): the original, each layer split as an open group (background at the bottom), the other results as layers (depth · normal · SVG preview hidden), transparency per layer (RLE, trimmed to what shows), Unicode layer names (`luni`), groups (`lsct`) and a flattened image.
- **Include Mask Render** (option, on by default) — the masks rendered with Mask Render (Mask1 · Mask2 …) go into a hidden *Mask Render* group of the PSD as layers, and into the ZIP as a *Mask Render* folder; a note appears when their ratio differs from the image.
- **💾 ZIP** — the same results as PNG files (UTF-8 names): the original, a folder per layer split, an SVG as its .svg plus one SVG per top-level group.
- **Mask Render window** — 💾 PSD next to *Save all PNG (.zip)*: the masks as layers of one PSD.
- Checked with psd-tools, ag-psd and ImageMagick (layer pixels, group structure, hidden flags, composite); 4K with 8 layers is written in about 1.5 s, 8K with 6 layers in about 6 s.
- **AI Render node window — ↺ Reset** *(1.8.2 rebuilt 2026-12-13, same version)* — a toolbar button for when the nodes of earlier work show up again: every node and link is removed and the view starts from the image template. It asks first, stops a generation in progress and replaces the saved graph, so the old nodes do not return; the results list and saved files stay.
- **Windows above the node window** — the 🍌 Nano Banana 3 tools window, the classic panel, Mask Render and other dialogs no longer open behind the node window.
- **AI connection** — the Higgsfield API (key) button is hidden; Google and Higgsfield login stay. If that connection was the chosen one it switches to Google, and the saved key is not deleted.

### 한국어
- **레이어 분리 (Google · Nano Banana 3)** — 응답에 온 레이어 이미지를 모두 받아요 (생각 중간 그림은 빼요). 요청한 장수보다 적게 오면 빠진 레이어만 한 장씩 이어서 요청해요: 배경판은 `background: OPAQUE`, 앞쪽 레이어는 `background: TRANSPARENT`로, 이미 만든 레이어를 함께 보내 겹치지 않게. 더 나눌 물체가 없으면 거기서 끝내고, 레이어를 한 장에 모아 그린 그림은 빼요. 상태 줄에 *레이어 4/4 · 이어 요청 1 · 투명 보정 2*처럼 보여 줘요.
- **투명 보정 · 크기 맞춤** — 투명하지 않게 온 앞쪽 레이어(흰 배경 · 그려진 체크무늬 · JPEG)는 가장자리의 단색 · 두 색 무늬를 바깥에서부터 지워 투명하게 고치고, 안 되면 배경 지우기를 한 번 요청해요. 모든 레이어를 원본 크기에 맞춰 픽셀 단위로 겹치고, 같은 레이어는 빼요.
- **💾 PSD** (🍌 도구 창 · 🍌 NB3 노드) — 포토샵 파일 하나(8비트 RGB · 버전 1): 원본 · 레이어 분리마다 열린 그룹(배경이 맨 아래) · 다른 결과는 각각 레이어(깊이 · 노멀 · SVG 미리보기는 숨김) · 레이어마다 투명도(RLE · 보이는 부분만) · 한글 레이어 이름(`luni`) · 그룹(`lsct`) · 합친 이미지.
- **마스크 렌더 포함** (옵션 · 기본 켜짐) — Mask Render로 렌더한 마스크(Mask1 · Mask2 …)가 PSD의 숨긴 *Mask Render* 그룹에 레이어로, ZIP에는 *Mask Render* 폴더로 들어가요 · 비율이 이미지와 다르면 알려 줘요.
- **💾 ZIP** — 같은 결과를 PNG 파일로 (UTF-8 이름): 원본 · 레이어 분리마다 폴더 · SVG는 .svg와 맨 위 그룹마다 나눈 SVG.
- **Mask Render 창** — *PNG 모두 저장 (.zip)* 옆 💾 PSD: 마스크들을 레이어로 한 PSD 한 파일.
- psd-tools · ag-psd · ImageMagick으로 확인 (레이어 픽셀 · 그룹 구조 · 숨김 · 합친 이미지) · 4K 레이어 8장은 약 1.5초, 8K 레이어 6장은 약 6초에 저장돼요.
- **AI Render 노드 화면 — ↺ 리셋** *(1.8.2 다시 빌드 2026-12-13 · 버전 그대로)* — 예전 작업의 노드가 다시 보일 때 쓰는 도구줄 버튼: 노드와 연결을 모두 지우고 이미지 템플릿으로 시작해요. 먼저 물어보고, 진행 중인 생성을 멈추고, 저장된 그래프도 바꿔서 예전 노드가 돌아오지 않아요 · 생성 결과 목록과 저장한 파일은 그대로예요.
- **창이 노드 화면 위로** — 🍌 Nano Banana 3 도구 · 클래식 패널 · Mask Render 같은 창이 노드 화면 뒤에 가려지지 않아요.
- **AI 연결** — Higgsfield API(키) 버튼을 숨겼어요 · Google과 Higgsfield 로그인은 그대로예요. 그 연결을 골라 두었다면 Google로 바뀌고, 저장해 둔 키는 지우지 않아요.

## v1.8.1 — 2026-12 · Nano Banana 3 steps from the prompt · mask edit on big pictures · 🍌 NB3 node · 14 references

### English
- **Transparent background from the prompt** — words such as cut-out · transparent background · sticker · no background make Nano Banana 3 generate with `background: TRANSPARENT` from the start (Google and Higgsfield, no extra request). Option *Transparent background from the prompt* (on by default); the result says which word switched it on.
- **🍌 Next steps for this prompt** — under the AI Render result (and on result nodes) the prompt is read and the needed NB3 tools are suggested: 8K · 4K · poster · print → upscale, layers → split layers, SVG · vector · logo → layered SVG, depth map, normal map, and remove background when a transparent picture still has one. **▶ Run all** runs them in order — remove background first, then upscale that cut-out. An upscale the picture already reaches is skipped.
- **Run follow-up steps automatically** (option, off by default) — the suggested steps run right after the generation (more requests cost more).
- **Mask edit on big pictures** — on pictures over 2K (4K · 8K) only the area around the paint is cropped (≤ 2K, with margin), sent as `BASE_IMAGE` + `MASK`, and the edit is blended back into the original at full resolution; unpainted pixels stay exactly the same.
- **🍌 NB3 tools node** (node editor ▸ Generate) — upscale 2K · 4K · 8K · remove background · split layers · layered SVG · depth · normal · fix with a mask (paint the mask in a window, it is saved in the node) as a node with an image input and result nodes as output. Chain 🍌 nodes and run them again; **▶ Continue with nodes** on a result node creates the suggested steps as linked nodes and runs them in order.
- **14 reference images** — with Nano Banana 3 (Google · Higgsfield) AI Render takes up to 14 references (4 people · 10 other); extra ones are left out with a note. Other models keep 6.

### 한국어
- **프롬프트에 맞춘 투명 배경** — 누끼 · 투명 배경 · 스티커 · 배경 없이 같은 말이 있으면 Nano Banana 3가 처음부터 `background: TRANSPARENT`로 만들어요 (Google · Higgsfield, 추가 요청 없음). 옵션 *프롬프트에 맞춰 투명 배경*(기본 켜짐) · 결과에 어떤 말로 켜졌는지 보여 줘요.
- **🍌 프롬프트에 맞춘 다음 단계** — AI Render 결과 아래(결과 노드에도) 프롬프트를 보고 필요한 NB3 도구를 제안해요: 8K · 4K · 포스터 · 인쇄 → 업스케일, 레이어 → 레이어 분리, SVG · 벡터 · 로고 → SVG 레이어, 깊이 맵, 노멀 맵, 투명을 원했는데 배경이 남았으면 배경 지우기. **▶ 모두 실행**은 순서대로 — 배경 지우기 먼저, 그 결과를 업스케일. 이미 그 크기 이상이면 업스케일은 건너뛰어요.
- **후처리 자동 실행** (옵션 · 기본 꺼짐) — 생성이 끝나면 제안한 단계를 바로 이어서 실행해요 (요청이 늘어 요금이 더 들어요).
- **큰 이미지 마스크 편집** — 2K보다 큰 이미지(4K · 8K)는 칠한 곳 주변만 여유를 두고 잘라(2K 이하) `BASE_IMAGE` + `MASK`로 보내고, 고친 부분을 원본 해상도 그대로 부드럽게 합쳐요 · 칠하지 않은 픽셀은 그대로예요.
- **🍌 NB3 도구 노드** (노드 편집기 ▸ 생성) — 업스케일 2K · 4K · 8K · 배경 지우기 · 레이어 분리 · SVG 레이어 · 깊이 · 노멀 · 마스크로 고치기(창에서 마스크를 칠해 노드에 저장)를 이미지 입력 → 결과 노드로. 🍌 노드끼리 체인으로 잇고 다시 실행 · 결과 노드의 **▶ 노드로 이어서 실행** = 제안 단계를 연결된 노드로 만들고 차례로 실행.
- **참고 이미지 14장** — Nano Banana 3(Google · Higgsfield)에서는 참고 이미지를 14장까지 (인물 4 · 그 밖 10) · 넘치면 알려 주고 빼서 보내요. 다른 모델은 그대로 6장.

## v1.8.0 — 2026-12 · Nano Banana 3 in AI Render (Google Gemini API · Higgsfield) · 🍌 NB3 tools

### English
- **Default image model** — with a Google Gemini key, AI Render uses **Nano Banana 3** (`gemini-nano-banana-3`) by default, in the AI Render window and on new image generation nodes. A model picked before is switched to Nano Banana 3 once, the first time 1.8.0 opens; any other model can still be picked from the list. If a key's model list doesn't show it yet, Nano Banana 3 is added to the list anyway.
- **Nano Banana 3 options** — 8K resolution · new ratios 4:1 · 1:4 · 8:1 · 1:8 · background auto / opaque / transparent PNG (`imageConfig.background`) · thinking fast / normal / deep (`thinkingConfig.thinkingLevel` minimal / medium / high) · web search and image search grounding (`googleSearch.searchTypes`). In the AI Render window and per node in the node editor (F10); shown only while the model is Nano Banana 3.
- **🍌 NB3 tools** (button under the AI Render result · 🍌 on a result node) — upscale 2K · 4K · 8K (`task: UPSCALE`; a 1K source goes through 2K for 8K) · remove background (transparent PNG) · split into 3–6 full-canvas layers · layered SVG (`task: SVG_LAYERING`, saved as .svg with live text) · depth map · normal map · fix with a mask (paint, erase, invert; `BASE_IMAGE` + `MASK` PNG). Results can be saved, used as the next source, sent to the AI Render results or to a Load node.
- **Higgsfield login** — the default image model is `nano_banana_3` (new nodes too); its options (resolution up to 8k · png / jpg / webp / svg · background · thinking level · web / image search) show as model options. The 🍌 tools remove background · SVG · depth · normal · mask also run on Higgsfield (upscale and layers need a Google key).
- **More robust requests** — interim thought images of a thinking model are never taken as the result; an option a key or model doesn't accept (8K, search types, background, thinking level) is dropped or softened and the request is sent again.
- Nano Banana 3 has no free usage — about $0.034 (1K) to $0.34 (8K) per image (Google AI Studio billing).

### 한국어
- **기본 이미지 모델** — Google Gemini 키로 AI Render를 쓰면 **Nano Banana 3**(`gemini-nano-banana-3`)가 기본이에요 (AI Render 창 · 새 이미지 생성 노드). 예전에 고른 모델은 1.8.0을 처음 열 때 한 번 Nano Banana 3로 바꾸고, 다른 모델은 목록에서 그대로 고를 수 있어요. 키의 모델 목록에 아직 안 보여도 Nano Banana 3를 목록에 넣어 둬요.
- **Nano Banana 3 옵션** — 해상도 8K · 새 비율 4:1 · 1:4 · 8:1 · 1:8 · 배경 자동 / 불투명 / 투명 PNG(`imageConfig.background`) · 생각 빠르게 / 보통 / 깊게(`thinkingConfig.thinkingLevel` minimal / medium / high) · 웹 검색 · 이미지 검색 참고(`googleSearch.searchTypes`). AI Render 창과 노드 편집기(F10)의 노드마다 · 모델이 Nano Banana 3일 때만 보여요.
- **🍌 NB3 도구** (AI Render 결과 아래 버튼 · 결과 노드의 🍌) — 업스케일 2K · 4K · 8K(`task: UPSCALE`, 1K 소스를 8K로 하면 2K를 거쳐요) · 배경 지우기(투명 PNG) · 레이어 분리 3–6장 · SVG 레이어(`task: SVG_LAYERING`, 글자가 살아 있는 .svg로 저장) · 깊이 맵 · 노멀 맵 · 마스크로 고치기(칠하기 · 지우기 · 반전, `BASE_IMAGE` + `MASK` PNG). 결과는 저장 · 다음 소스로 · AI Render 결과로 · 불러오기 노드로.
- **Higgsfield 로그인** — 이미지 모델 기본값이 `nano_banana_3`예요 (새 노드도). 모델 옵션에 해상도 8k까지 · png / jpg / webp / svg · 배경 · 생각 수준 · 웹 / 이미지 검색이 보여요. 🍌 도구의 배경 지우기 · SVG · 깊이 · 노멀 · 마스크는 Higgsfield로도 돼요 (업스케일 · 레이어 분리는 Google 키 필요).
- **더 튼튼한 요청** — 생각하는 모델의 중간 그림은 결과로 쓰지 않고, 키나 모델이 받지 않는 옵션(8K · 검색 종류 · 배경 · 생각 수준)은 빼거나 낮춰서 다시 요청해요.
- Nano Banana 3는 무료 사용량이 없어요 — 1장 약 $0.034(1K) ~ $0.34(8K) (Google AI Studio 결제).

## v1.7.9 — 2026-12 · FloorGen panel · Mask Render preview · AI cameras · JOYCG3D-only releases · help refreshed

### English
- **Command panel** — the room for the scroll bar is always kept (`scrollbar-gutter: stable`), so when the panel grows past the window height — in full screen FloorGen ▸ Straight / Chevron show a couple more rows — the scroll bar no longer appears out of nowhere and squeezes every row and button sideways.
- **FloorGen ▸ pattern buttons** — in English and the other languages the long pattern names (Double Herringbone, Double Basket Weave …) wrap inside their buttons; they used to widen the panel past its right edge.
- **FloorGen ▸ UV group** — random UV position per board · Rotate ±° · real-world UV · UV Size sit in a foldable **UV** group; the long explanations of their names moved to the tooltip.
- **Mask Render ▸ Ctrl+click a result = view large** — fit to window ↔ actual size (click), ◀ ▶ / ← → for the other masks, Save PNG, Esc / ✕ / click outside to close; a plain click still saves the PNG.
- **AI connection ▸ cameras** — `create_object` with a camera and a `target` aimed the camera the way a light is aimed, so it looked up into the sky and the camera view was empty; it is now aimed like the Camera tool does (towards the target, Target Distance = that distance).
- **Releases carry only the JOYCG3D files** — `JOYCG3D_Setup_v1.7.9.exe` · `JOYCG3D_v1.7.9.exe` · `JOYCG-3D_v1.7.9_html.zip` · `update.json`; the `SMART3D_…` copies are no longer attached.
- **SMART 3D 1.6 users** — their app finds no file of its own in the release, so its update window offers *Open download page*. The first line of `update.json` tells them that SMART 3D is now JOYCG 3D and which file to get there (the installer replaces SMART 3D; settings, hotkeys, library and the open scene come along).
- JOYCG 3D (1.7.9 and later) leaves that line out of its own update window.
- **Help** — every picture was taken again from the current version (Korean and English), in the help files, in the app's Help ▸ Feature guide and in the README (docs/images), and the text was checked against the current features, menus and shortcuts.

### 한국어
- **명령 패널** — 스크롤 막대 자리를 늘 비워 둬요(`scrollbar-gutter: stable`). 전체 화면에서 FloorGen ▸ 일자 / 쉐브런처럼 줄이 몇 개 늘어 패널이 창보다 길어져도 스크롤 막대가 갑자기 생기며 모든 줄과 버튼을 옆으로 밀던 문제가 없어졌어요.
- **FloorGen ▸ 패턴 버튼** — 영어 등 다른 언어에서 긴 패턴 이름(Double Herringbone, Double Basket Weave …)이 버튼 안에서 줄바꿈돼요. 전에는 패널을 오른쪽 끝 너머로 넓혔어요.
- **FloorGen ▸ UV 그룹** — 판마다 UV 랜덤 위치 · 회전 ±° · 실제 크기 UV · UV Size를 접을 수 있는 **UV** 그룹으로, 이름의 긴 설명은 툴팁으로 옮겼어요.
- **Mask Render ▸ 결과 Ctrl+클릭 = 크게 보기** — 화면에 맞춤 ↔ 실제 크기(클릭), ◀ ▶ / ← → 로 다른 마스크, PNG 저장, Esc / ✕ / 바깥 클릭 = 닫기 · 그냥 클릭은 지금처럼 PNG 저장.
- **AI 연결 ▸ 카메라** — `create_object`로 카메라를 `target`과 함께 만들면 조명처럼 방향을 잡아 하늘을 보고 카메라 뷰가 비어 있었어요. 이제 Camera 도구처럼 대상을 향하고 Target Distance도 그 거리로 맞춰요.
- **릴리스는 JOYCG3D 파일만** — `JOYCG3D_Setup_v1.7.9.exe` · `JOYCG3D_v1.7.9.exe` · `JOYCG-3D_v1.7.9_html.zip` · `update.json`, `SMART3D_…` 사본은 더 이상 올리지 않아요.
- **SMART 3D 1.6 사용자** — 앱이 릴리스에서 자기 파일을 찾지 못해 업데이트 창에 *다운로드 페이지 열기*가 나와요. `update.json` 첫 줄이 SMART 3D가 JOYCG 3D가 되었다는 것과 거기서 받을 파일을 알려 줘요 (설치하면 SMART 3D를 대신하고 설정 · 단축키 · 라이브러리 · 작업 중이던 장면을 가져와요).
- JOYCG 3D(1.7.9부터)의 업데이트 창에는 그 줄이 나오지 않아요.
- **도움말** — 도움말 파일 · 앱 안의 Help ▸ 기능 가이드 · README(docs/images)의 그림을 모두 지금 버전 화면으로 새로 찍고(한국어 · 영어), 설명을 지금 기능 · 메뉴 · 단축키와 맞춰 확인했어요.

## v1.7.8 — 2026-12 · Create panel: Gravity · Particles buttons from the start

### English
- **Create ▸ Geometry** — the command panel is first drawn while the page script is still loading, before the later modules have registered **Gravity** and **Particles**, so their buttons were missing until the next redraw (the first click in a viewport). The panel is now drawn once more as soon as every module has loaded, so both buttons are there from the start.

### 한국어
- **Create ▸ Geometry** — 명령 패널이 페이지 스크립트를 읽는 도중, 뒤쪽 모듈이 **Gravity** · **Particles**를 등록하기 전에 처음 그려져서 두 버튼이 다음 갱신(뷰포트를 처음 클릭할 때)까지 빠져 있었어요. 이제 모든 모듈을 읽은 직후 패널을 한 번 더 그려 처음부터 두 버튼이 보여요.

## v1.7.7 — 2026-12 · Mask Render: smoother edges

### English
- **Object over its effects** — the object mask is laid over the shadow · reflection · refraction mask (object + (1 − object) × effect) instead of taking the brighter of the two, so with Object and Shadow both on the object and its shadow join as one unbroken white shape where they touch (there used to be a grey line along the contact).
- **Anti-aliased edges** — every pass is rendered 2 – 3× larger (the factor drops for very large sizes to keep GPU memory in check) with the samples divided among the sub-pixels and box-filtered down, so the edge against the black background is as smooth as in the render. Shadows are the ratio of the filtered passes, so the supersampling adds no noise; the total samples and the time stay about the same.
- **No holes in shadows** — the shadow passes allow 10 surface crossings for a light ray (they allowed 2), so light passing through several layers of a mask object (a teapot spout and body …) no longer leaves black holes in the shadow.
- The faint tail of a shadow fades out smoothly instead of being cut at 3 %.

### 한국어
- **물체를 효과 위에** — 물체 마스크를 그림자 · 반사 · 굴절 마스크 위에 얹어(물체 + (1 − 물체) × 효과) 합쳐요 (예전엔 둘 중 밝은 값). 물체와 그림자를 함께 켜면 둘이 닿는 곳이 끊김 없는 흰색으로 이어져요 (예전엔 경계에 회색 선).
- **부드러운 경계** — 모든 패스를 2 ~ 3배 크기로 렌더하고(아주 큰 크기에선 GPU 메모리를 위해 배율이 줄어요) 샘플을 하위 픽셀에 나눈 뒤 평균으로 줄여, 검은 배경과의 경계가 렌더 이미지처럼 부드러워요. 그림자는 줄인 패스끼리의 비율이라 노이즈가 늘지 않고, 전체 샘플 수와 시간은 거의 그대로예요.
- **그림자 속 구멍 없음** — 그림자 패스에서 빛이 지날 수 있는 면을 2개 → 10개로 늘려, 빛이 마스크 물체를 여러 겹 지나는 곳(주전자 주둥이와 몸통 등)에 검은 구멍이 생기지 않아요.
- 그림자의 옅은 끝부분이 3 %에서 뚝 끊기지 않고 부드럽게 사라져요.

## v1.7.6 — 2026-12 · Mask Render: cleaner shadow masks · samples slider

### English
- **Shadow masks from direct light only** — the shadow pair is rendered with the light sampled once at the surface the camera sees and no bounce light, so A ÷ B changes only where the mask objects block a light. Nearby objects (behind or beside the mask object) no longer show up faintly as speckles; the mask also converges much faster.
- With lights in the scene the mask holds the shadows those lights cast (the sky is left out); with only a sky (HDR) and no lights, the shadows of the sky light. Where only one of two lights is blocked the mask is grey — the share of light blocked.
- **Samples slider** (16 – 4096 per pixel) with **Fast 32 · Medium 128 · High 512 · Final 2048** presets — more samples make shadow edges, soft shadows and the rims of reflections · refractions smoother; the setting is remembered.

### 한국어
- **그림자 마스크를 직접광만으로** — 그림자 한 쌍을 카메라가 보는 면에서 조명을 한 번 샘플링하고 반사광 없이 렌더해, A ÷ B가 마스크 물체가 조명을 가리는 곳에서만 달라져요. 마스크 물체 뒤나 옆의 다른 물체가 희미한 점으로 섞여 나오지 않고, 훨씬 빨리 깨끗해져요.
- 장면에 조명이 있으면 그 조명들이 만든 그림자만(하늘빛 제외), 조명 없이 하늘(HDR)만 있으면 하늘빛의 그림자를 담아요. 두 조명 중 하나만 가리면 회색 — 가린 빛의 비율이에요.
- **샘플 슬라이더**(픽셀마다 16 ~ 4096)와 **빠름 32 · 보통 128 · 높음 512 · 최종 2048** 버튼 — 높일수록 그림자 경계 · 부드러운 그림자 · 반사 · 굴절 가장자리가 매끈해져요. 설정은 기억돼요.

## v1.7.5 — 2026-12 · Mask Render · Free Slice · Color Correct node · Reset XForm · fixes

### English
- **Mask Render** — main toolbar **Mask** (or Rendering ▸ Mask Render…): ＋ Object mask / ＋ Material mask make layers Mask1, Mask2 …; pick a layer and add the selected objects, Delete takes picked items out, double-click renames, the eye leaves a layer out. Options per layer: **Object · Shadow · Reflect · Refract** (combined in white). **▶ Render masks** renders every layer with its objects white and the rest and background black, using the GI Render camera · size · area; quality Fast / Medium / High; click a thumbnail to save a PNG or save all as .zip. Layers are kept in the scene file and Undo.
- The original spline line now shows at the Line / Modify Spline ▸ Vertex · Segment · Spline levels even with Spline Surface · Extrude above it.
- **FloorGen ▸ U Offset · V Offset** move the board layout along the board length / width (every pattern).
- **Slice ▸ Cap** closes the cut with faces when splitting or removing a side (holes stay open); **✂ Free Slice** cuts along the line through two clicked viewport points (Shift after the first point = Angle Snap angles; Esc / right-click cancels); the plane goes into Rotate · Offset so the Slice Plane gizmo keeps working.
- **Modify Poly**: a crossing (dashed) drag at Polygon · Element picks faces the box touches or lies inside, even with no corner in the box; **Shift+Ctrl+drag** the gizmo copies the picked polygons (UV · material IDs kept).
- **Space = Selection Lock** (as in 3ds Max); animation play / stop moved to **/**.
- **SmartUV**: converting to Modify Poly closes the UV editor; the **Chamfer** modifier and Modify Poly ▸ Edge ▸ Chamfer keep UVs and material IDs.
- **Node Material Editor**: new **Color Correct** map (Invert · Brightness · Contrast · Gamma · Saturation · Hue · Curves) between a bitmap and a material input, ＋ Insert Color Correct on a picked wire; the editor stays Node for M · toolbar once opened as Node until the classic button is pressed; resize from every edge and corner.
- **Classic material editor**: Shift+drag a map slot onto another map slot or a material → Instance or Copy.
- **Hierarchy ▸ Reset XForm** moves rotation · scale into an XForm modifier (axes match the world, scale 100%, shape unchanged).
- Drawings: the front view is the side seen in the Front viewport · Scatter · Spline Clone · Gravity · Particles icons are picked by a drag box that touches them, and Particles by a click.

### 한국어
- **Mask Render** — 메인 툴바 **Mask** (또는 Rendering ▸ Mask Render…): ＋ 물체 마스크 / ＋ 재질 마스크로 Mask1, Mask2 … 레이어를 만들고, 레이어를 골라 선택한 물체를 넣어요 · Delete = 고른 항목 빼기 · 더블클릭 = 이름 바꾸기 · 눈 = 렌더에서 빼기. 레이어마다 **물체 · 그림자 · 반사 · 굴절** 옵션(켠 것을 합쳐 흰색). **▶ 마스크 렌더**가 레이어마다 그 물체는 흰색, 나머지와 배경은 검은색인 이미지를 GI Render의 카메라 · 크기 · 영역으로 한 번에 렌더해요 · 품질 빠름 / 보통 / 높음 · 썸네일 클릭 = PNG 저장, 모두 .zip 저장 · 레이어는 장면 파일 · Undo와 함께 저장.
- Spline Surface · Extrude가 위에 있어도 Line / Modify Spline ▸ Vertex · Segment · Spline 단계에서 원래 스플라인 선이 보여요.
- **FloorGen ▸ U Offset · V Offset** — 판 배열을 판 길이 / 폭 방향으로 옮겨요 (모든 패턴).
- **Slice ▸ Cap** — Split · 한쪽 지우기로 잘린 단면을 면으로 막아요 (구멍은 그대로) · **✂ Free Slice** — 뷰포트에서 두 점을 클릭한 선으로 잘라요 (첫 점 뒤 Shift = Angle Snap 각도, Esc / 우클릭 = 취소) · 평면은 Rotate · Offset 값으로 들어가 Slice Plane 기즈모로 계속 다듬어요.
- **Modify Poly** — Polygon · Element에서 Crossing(점선) 드래그가 꼭짓점이 상자 밖이어도 걸리거나 상자를 품은 면을 선택해요 · 고른 폴리곤을 **Shift+Ctrl+드래그**(기즈모) = 복사 (UV · 재질 ID 유지).
- **Space = 선택 잠금** (3ds Max와 같이) · 애니메이션 재생 / 정지는 **/** 키.
- **SmartUV** — Modify Poly로 바꾸면 UV 에디터가 닫혀요 · **Chamfer** 모디파이어와 Modify Poly ▸ Edge ▸ Chamfer가 UV와 재질 ID를 이어받아요.
- **Node 재질 편집기** — 새 **Color Correct** 맵(반전 · 밝기 · 대비 · 감마 · 채도 · 색상 · 커브)을 비트맵과 재질 입력 사이에 · 연결선을 고르고 ＋ Color Correct 끼우기 · 한 번 Node로 열면 기본 편집기 버튼을 누를 때까지 M · 툴바로도 Node로 열려요 · 네 변 · 네 모서리에서 크기 조절.
- **기본 재질 편집기** — 맵 칸을 Shift+드래그해 다른 맵 칸이나 재질에 놓으면 Instance / Copy.
- **Hierarchy ▸ Reset XForm** — 회전 · 크기를 XForm 모디파이어로 옮겨 축은 월드와 같게, 크기는 100% (모양 그대로).
- 도면: 정면도 = Front 뷰에서 보이는 면 · Scatter · Spline Clone · Gravity · Particles 아이콘은 드래그 상자에 걸리면 선택, Particles는 클릭으로도.

## v1.7.4 — 2026-12 · Spline Surface: sub-object levels · add sections

### English
- **Sub-object levels Vertex · Spline** under Spline Surface in the modifier stack (keys 1 · 2, or *Edit points (1)* · *Edit splines (2)* in the panel). The original splines and their points are drawn in orange over the surface (start points a lighter yellow); picked points or splines turn red, hovered ones white.
- Pick with a click (Ctrl = add / remove), drag on empty space for a box, Ctrl+A = all. Change **position, rotation and size** with the gizmo of the Move · Rotate · Scale tools (W · E · R) — around the centre of the picked items, or the world origin with Transform Coordinate Center — or type into the X · Y · Z boxes of the status bar; with the Select or Move tool a picked item can also be dragged straight across the view. The surface follows while you drag; every change is one Undo step and Undo keeps you in the level.
- **Delete** removes the picked points or splines (the section order and flips follow the splines that stay); **Esc** or the same number key leaves the level.
- **＋ Add section** (＋ Add spline in *Fill closed regions*): press it and click spline objects in the viewport — their splines join the surface right where they are and the picked object goes into it; keep clicking, Esc or right-click ends it.
- Clicking a name in the *Section order* list picks that spline; the old *Edit points (Vertex)* button is replaced by the two levels (Bezier handles can still be shaped in Modify Spline ▸ Vertex below in the stack).

### 한국어
- 모디파이어 스택의 Spline Surface 아래에 **하위 단계 Vertex · Spline** (숫자키 1 · 2, 패널의 *점 편집 (1)* · *스플라인 편집 (2)*). 원래 스플라인과 점이 곡면 위에 주황색으로 보이고(시작점은 밝은 노란색), 고른 점 · 스플라인은 빨간색, 마우스를 올린 것은 흰색이에요.
- 클릭으로 고르고(Ctrl = 추가 / 빼기), 빈 곳을 드래그하면 박스 선택, Ctrl+A = 모두. 이동 · 회전 · 크기 도구(W · E · R)의 기즈모로 **위치 · 회전 · 크기**를 바꿔요 — 고른 것들의 가운데 기준(Transform Coordinate Center면 월드 원점) — 상태 표시줄의 X · Y · Z에 숫자로 넣어도 되고, 선택 · 이동 도구로는 고른 것을 바로 끌어도 돼요. 끄는 동안 곡면이 따라오고, 바꿀 때마다 Undo 한 단계 · Undo 해도 하위 단계에 그대로 있어요.
- **Delete** = 고른 점 · 스플라인 삭제 (단면 순서 · 방향은 남은 스플라인을 따라가요) · **Esc** 또는 같은 숫자키 = 하위 단계 끝.
- **＋ 단면 추가** (*교차 영역 채우기*에서는 ＋ 스플라인 추가): 누른 뒤 뷰포트에서 스플라인 물체를 클릭하면 그 자리 그대로 곡면에 들어오고 원래 물체는 합쳐져요 · 계속 클릭할 수 있고 Esc · 우클릭으로 끝.
- *단면 순서* 목록에서 이름을 누르면 그 스플라인이 선택돼요 · 예전 *점 편집 (Vertex)* 버튼은 두 하위 단계로 바뀌었어요 (베지어 핸들은 스택 아래 Modify Spline ▸ Vertex에서 그대로 다듬어요).

## v1.7.3 — 2026-12 · Spline Surface

### English
- **Modify ▸ Spline Surface** — a modifier that makes a surface from splines. Select several spline objects in the order to join them and add it: they become one object (open and closed splines both work; splines already in one object are joined in their order).
- **Loft sections** — the *Section order* list reorders sections (▲ ▼) and flips them (⇄). Different point counts are matched automatically: the points between start and end are placed again along the original shape by length (*Points* 0 = auto, or a fixed count; the minimum is the start and end point). Closed sections line up their start points so the surface does not twist; cap the first / last section; join the last section to the first; flip faces.
- **Smoothness** — 0 is the plain shape with straight lines between the points; each step splits every span in two, like Sub-D (centripetal Catmull-Rom across the sections, the spline curve along them).
- **Match points (Bezier controls)** → **Edit points (Vertex)** — rebuilds the section splines with the matched number of Bezier points and opens Vertex of Modify Spline; moving points and handles reshapes the surface, which passes through the points.
- **Fill closed regions** — finds the spaces closed off where 3 · 4 · 5 or more splines cross each other or touch at their ends and fills only those: 4 sides with a Coons patch, 3 · 5 · N sides with a patch split at its centre (evened out). The *Closed regions* list turns each region on or off; *Tol.* sets how close lines must be to count as crossing (0 = auto).
- Every change is one Undo step; the AI connection uses it too (`add_modifier` · `splsurf`). Help section 51.

### 한국어
- **Modify ▸ Spline Surface** — 스플라인으로 곡면을 만드는 모디파이어. 스플라인 물체 여러 개를 이을 순서대로 선택하고 추가하면 한 물체로 합쳐져요 (열린 · 닫힌 스플라인 모두 · 한 물체 안의 스플라인은 그 순서대로).
- **단면 잇기** — *단면 순서* 목록에서 순서(▲ ▼)와 방향(⇄)을 바꿔요. 점 개수가 달라도 시작점과 끝점 사이를 원래 모양대로 길이에 맞춰 다시 놓아 자동으로 맞춰요 (*점 개수* 0 = 자동, 숫자 = 그 개수 · 최소는 시작점과 끝점). 닫힌 단면은 시작점을 맞춰 꼬이지 않게 · 시작 / 끝 단면 막기 · 마지막 단면을 첫 단면에 잇기 · 면 방향 뒤집기.
- **부드럽기** — 0은 점끼리 직선으로 이은 최소 형태, 한 단계마다 구간이 2배로 나뉘어 Sub-D처럼 매끈해져요 (단면 사이는 centripetal Catmull-Rom, 단면 방향은 스플라인 곡선 그대로).
- **점 맞추기 (베지어 조절점)** → **점 편집 (Vertex)** — 단면 스플라인을 맞춰진 개수의 베지어 점으로 다시 만들고 Modify Spline의 Vertex로 가요. 점 · 핸들을 움직이면 곡면이 그 점을 지나며 바로 바뀌어요.
- **교차 영역 채우기** — 스플라인 3 · 4 · 5개 이상이 서로 교차하거나 끝점이 닿아 막힌 공간만 찾아 곡면으로 채워요: 4변 = Coons 패치, 3 · 5 · N변 = 가운데에서 나눈 패치(고르게 정리). *막힌 영역* 목록에서 영역마다 켜고 끄고, *허용 거리*로 교차로 볼 거리를 정해요 (0 = 자동).
- 바꿀 때마다 Undo 한 단계 · AI 연결에서도 써요 (`add_modifier` · `splsurf`) · 도움말 51번.

## v1.7.2 — 2026-12 · Claude Desktop connection fix

### English
- **AI connection · Claude Desktop**: the Claude Desktop Store build (v18, 2026) moved its settings to `%LOCALAPPDATA%\Claude-Data\<package>\claude_desktop_config.json` and leaves a `.user-data-left.*` marker in the old `%APPDATA%\Claude` (MSIX `LocalCache`) folder. JOYCG 3D now registers `joycg3d` in the new file (other servers kept) and skips the old places, so the tools appear after Claude restarts. Found and checked on a real Windows PC: the bridge answered `initialize` and `tools/list` under Windows PowerShell 5.1.
- The AI connection window shows the status of the file Claude really reads (hover the status to see its path); a 1.7.1 install that registered in the old place registers again by itself on the first start of 1.7.2.

### 한국어
- **AI 연결 · Claude 데스크톱**: Claude 데스크톱 스토어 버전(v18, 2026)이 설정을 `%LOCALAPPDATA%\Claude-Data\<패키지>\claude_desktop_config.json`으로 옮기고, 예전 `%APPDATA%\Claude`(MSIX `LocalCache`) 폴더에는 `.user-data-left.*` 표시만 남겨요. 이제 새 파일에 `joycg3d`를 등록하고(다른 서버는 그대로) 예전 위치는 건너뛰어서, Claude를 다시 시작하면 도구가 보여요. 실제 Windows PC에서 원인을 찾아 확인했어요: Windows PowerShell 5.1에서 브리지가 `initialize` · `tools/list`에 응답.
- AI 연결 창의 상태는 Claude가 실제로 읽는 파일 기준(상태에 마우스를 올리면 경로) · 1.7.1이 예전 위치에 등록했던 경우 1.7.2를 처음 실행할 때 저절로 다시 등록해요.

## v1.7.1 — 2026-12 · AI connection (MCP)

### English
- **AI connection (MCP)**: while JOYCG 3D runs it serves the Model Context Protocol on `http://127.0.0.1:47317/mcp` (Streamable HTTP) and through a stdio bridge (`%APPDATA%\JOYCG 3D\mcp\joycg3d-mcp.ps1`, Windows PowerShell — no Node or Python needed).
- **Installs itself**: on start the exe registers the `joycg3d` server in Claude Code (`claude mcp add -s user`), Claude Desktop / Cowork (`claude_desktop_config.json`, Store version included) and ChatGPT desktop / Codex (`~/.codex/config.toml`, its own marked block). Other servers and settings in those files are kept; the first change makes a `.joycg3d-backup`. An app you disconnect is not registered again.
- **28 tools** working in the open scene: `get_guide` (the JOYCG modeling method + plan schema + every object type and modifier with parameters) · `get_scene` · `get_object` · `build_model` (the Claude 3D plan: panel · cushion · subd · lathe · tube · ring · extrude …) · `create_object` · `create_mesh` · `create_spline` · `modify_object` · `delete_objects` · `select_objects` · `clone_objects` · `add_modifier` · `set_modifier` · `remove_modifier` · `set_material` · `list_materials` · `set_view` · `capture_view` (pictures for the AI to check its work) · `undo` · `redo` · `new_scene` · `save_scene` · `open_scene` · `import_file` · `export_file` · `list_commands` · `run_command` (every hotkey-editor command) · `execute_js`.
- Every AI change is one Undo step (“AI · …”); a toast shows which AI used which tool; calls run one at a time.
- When an AI calls a tool while JOYCG 3D is closed, the bridge starts JOYCG 3D (the exe path is kept in `bridge.json`).
- **Help ▸ AI connection** and the **● AI** button in the menu bar: status of each app · connect / reconnect / disconnect · automatic connection at start on / off · recent calls · the connection files folder.
- Security: only `127.0.0.1`, requests from web pages (Origin) and forwarded requests are refused, `application/json` only.

### 한국어
- **AI 연결 (MCP)**: JOYCG 3D가 실행 중이면 `http://127.0.0.1:47317/mcp`(Streamable HTTP)와 stdio 브리지(`%APPDATA%\JOYCG 3D\mcp\joycg3d-mcp.ps1`, Windows PowerShell — Node · Python 필요 없음)로 MCP 서버를 열어요.
- **자동 설치**: exe를 실행하면 Claude Code(`claude mcp add -s user`) · Claude 데스크톱 / Cowork(`claude_desktop_config.json`, 스토어 버전 포함) · ChatGPT 데스크톱 / Codex(`~/.codex/config.toml`, 표시된 블록)에 `joycg3d` 서버를 등록해요. 그 파일의 다른 서버와 설정은 그대로, 처음 바꿀 때 `.joycg3d-backup`을 남겨요. 해제한 앱은 다시 등록하지 않아요.
- 열린 장면에서 쓰는 **도구 28개**: 가이드(JOYCG 모델링 방식 + 계획 형식 + 물체 종류 · 모디파이어와 파라미터) · 장면 · 물체 정보 · build_model(Claude 3D 계획) · 물체 · 메시 · 스플라인 만들기 · 수정 · 삭제 · 선택 · 복제 · 모디파이어 추가 · 수정 · 제거 · 재질 · 재질 목록 · 뷰 · 화면 캡처 · Undo · Redo · 새 장면 · 장면 저장 · 열기 · 가져오기 · 내보내기 · 명령 목록 · 명령 실행(단축키 편집기의 모든 명령) · 스크립트.
- AI가 한 변경은 하나하나 Undo 단계(“AI · …”) · 어떤 AI가 어떤 도구를 썼는지 토스트로 보여요 · 호출은 하나씩 차례로 실행돼요.
- JOYCG 3D가 꺼져 있을 때 AI가 도구를 쓰면 브리지가 JOYCG 3D를 켜요(exe 경로는 `bridge.json`).
- **Help ▸ AI 연결** · 메뉴 막대 **● AI** 버튼: 앱별 상태 · 연결 / 다시 연결 / 해제 · 시작할 때 자동 연결 켜기 / 끄기 · 최근 호출 · 연결 파일 폴더.
- 보안: `127.0.0.1`에서만, 웹 페이지(Origin)와 전달된 요청은 거절, `application/json`만 받아요.

## v1.7.0 — 2026-11 · new name: JOYCG 3D

### English
- **SMART 3D is now JOYCG 3D** — same program, new name: window title, logo and icon, About, help, file names and the GitHub address (github.com/xxxxskyxxx/JOYCG-3D; the old address forwards).
- **Your data comes along**: on the first start the app copies the old app data (settings, hotkeys, My Library, AI keys, the scene being worked on) from `%APPDATA%\SMART 3D` to `%APPDATA%\JOYCG 3D`; caches are left behind. Scenes, library items and FBX files saved before open as they are.
- **Installer**: `JOYCG3D_Setup_v1.7.0.exe` installs to `%LOCALAPPDATA%\Programs\JOYCG 3D` and removes an old SMART 3D install with its own uninstaller (shortcuts included); the update inside the app does this silently.
- **Files**: `JOYCG3D_v1.7.0.exe` (portable) · `JOYCG3D_Setup_v1.7.0.exe` (installer) · `JOYCG-3D_v1.7.0_html.zip` (`joycg3d.html` · `joycg3d_en.html` · `JOYCG3D_도움말.html` · `JOYCG3D_Help_EN.html`). Exports are named `joycg-3d…` / `JOYCG3D_…`, captures go to *Videos ▸ JOYCG3D Captures*.
- **Updates from 1.6.x**: the release also carries the same two exes under the old names (`SMART3D_v1.7.0.exe`, `SMART3D_Setup_v1.7.0.exe`) so 1.6.x can update itself; from 1.7.0 the updater looks for `JOYCG3D_…` first.
- **Help**: new section 49 New name: JOYCG 3D.

### 한국어
- **SMART 3D의 새 이름은 JOYCG 3D** — 같은 프로그램, 새 이름: 창 제목 · 로고와 아이콘 · 정보 · 도움말 · 파일 이름 · GitHub 주소(github.com/xxxxskyxxx/JOYCG-3D, 예전 주소는 자동으로 넘어가요).
- **데이터는 그대로**: 처음 실행할 때 예전 앱 데이터(설정 · 단축키 · 내 라이브러리 · AI 키 · 작업 중이던 장면)를 `%APPDATA%\SMART 3D`에서 `%APPDATA%\JOYCG 3D`로 복사해요(캐시는 빼고). 예전에 저장한 장면 · 라이브러리 · FBX도 그대로 열려요.
- **설치 파일**: `JOYCG3D_Setup_v1.7.0.exe`는 `%LOCALAPPDATA%\Programs\JOYCG 3D`에 설치하고, 예전 SMART 3D 설치는 그 제거 프로그램으로 지워요(바로가기 포함) · 앱 안 업데이트는 이 과정을 조용히 해요.
- **파일**: `JOYCG3D_v1.7.0.exe`(포터블) · `JOYCG3D_Setup_v1.7.0.exe`(설치) · `JOYCG-3D_v1.7.0_html.zip`(`joycg3d.html` · `joycg3d_en.html` · `JOYCG3D_도움말.html` · `JOYCG3D_Help_EN.html`) · 내보내기 이름은 `joycg-3d…` / `JOYCG3D_…`, 캡처는 *동영상 ▸ JOYCG3D Captures*.
- **1.6.x에서 업데이트**: 1.6.x가 스스로 업데이트할 수 있게 릴리스에 같은 exe 2개를 예전 이름(`SMART3D_v1.7.0.exe`, `SMART3D_Setup_v1.7.0.exe`)으로도 올려요 · 1.7.0부터 업데이트는 `JOYCG3D_…`를 먼저 찾아요.
- **도움말**: 49번 새 이름 JOYCG 3D 추가.

## v1.6.4 — 2026-11

### English
- **Windows installer**: `JOYCG3D_Setup_v1.6.4.exe` installs JOYCG 3D for the current user without admin rights (default `%LOCALAPPDATA%\Programs\JOYCG 3D`, folder can be changed), adds Start menu and desktop shortcuts, registers an uninstaller in Windows Settings ▸ Apps and speaks the Windows language (한국어 · English · 日本語 · 简体中文 · Español). The portable `JOYCG3D_v1.6.4.exe` stays; both share scenes and settings, and uninstalling keeps them.
- **Automatic update for the installed app**: it downloads `JOYCG3D_Setup_v<ver>.exe` from the release, checks its SHA-256, installs it quietly in place and starts the new version with your scene; the portable exe keeps updating itself as before (1.6.3 portable users get the portable 1.6.4).
- **IES size**: the IES light curve is drawn small right at the light (10 cm by default) with only the aim line to the target; Spot ▸ IES Size sets it.
- **Light texture**: a Texture button next to the light Color — the image’s average colour (normalised) × Color becomes the light colour in GI; right-click / ✕ removes it.
- **Object light**: Create ▸ Lights ▸ Object turns the selected (or clicked) object into a light — in GI its faces emit along their normals (one-sided by default) and the surface glows; Color · Intensity · Texture follow the light options; Pick object switches the object; the light icon follows the object.
- **Scatter display fix**: placing on a spline (Circle …) or a surface showed “Placed: N” but drew nothing — a later feature re-declared the instancing geometry cache (`SGC`) as a click timer, so the GPU-instance display was cleared; the timer is renamed and Scatter draws again.
- **Scatter ▸ Exclude objects**: Exclude now takes 3D objects and other Scatters besides closed splines. A 3D object keeps placements off spots that would overlap or touch it, and from under or inside it (size and height of the placed object are taken into account; hidden objects work as invisible blockers); another Scatter keeps placements clear of every object it placed and follows when it changes. New **Gap to objects**. The placement surface itself and objects that use this Scatter can’t be picked (no loops).
- **Scatter ▸ Lock positions** (Distribution): the placed spots are stored (target-relative position · normal and each spot’s random values) and kept — changing Count · Scale · Rotate · Source % · Exclude no longer reshuffles the other objects, only size · rotation · source change in place. More Count adds new spots (locked too), less drops the last ones; Include · Exclude · Max Slope leave a spot empty; spots follow a moved target; a new Seed picks and locks new spots; saved with the scene.
- **Scatter ▸ Anchor** (Transform): source objects are placed by their own pivot (axis) and axes — new Scatters default to **Object pivot**; **Lowest point** sits them on the ground as before (scenes from before 1.6.4 keep their saved setting).
- **Scatter display**: the placed objects follow the view like other objects — Show Edges · Wireframe (face outlines in the object colour instead of triangle wires) · Sharp Edges thickness and colours · Clay · Facets (GPU-instanced edge lines; skipped above 3 million lines).
- **Quad Align ▸ 3D Scale %**: the placed objects grow or shrink keeping their proportions (width · depth · height together, around each quad’s centre).
- **Quad Align ▸ Detach placed objects only**: moves just the placed objects into a new object (name_Array); the original keeps its other faces and **Place again** brings them back.
- **Pick Source by dragging** (Quad Align · Scatter Source / Surface / Include / Exclude): click = that object, drag = every object in the box (left→right fully inside, right→left touching); objects already used are skipped.
- **File dialog**: Places (Desktop · Documents · Downloads · Pictures · Home) and This PC drives (Local Disk C: · D: · removable · network) are listed at once and it starts in Desktop; the drive list comes from Windows without touching the drives, so an offline network drive no longer leaves the dialog empty (exe: new drive listing in the main process). HTML version: Desktop… · Documents… open the browser’s folder picker there.
- **Claude 3D ▸ JOYCG modeling method**: every request — through Claude Code on the PC or an API key, whoever’s account it is — carries the method: reference & scale (measured vs estimated sizes in “dims”), big forms first, one method per part (box/extrude · lathe · tube · soft goods · organic), geometry for every detail that changes silhouette / section / shadow, real thickness, flush contacts · clearances · hidden insertions computed from coordinates, real edge radii, curve divisions, materials and grain, a self-review (“checks”). Up to 400 parts.
- **Claude 3D ▸ Rounded edges per part**: the plan’s per-part `edge` radius (cm) becomes an editable Chamfer modifier (capped at 40% of the part’s thickness).
- **Claude 3D ▸ Review pass** (on by default): the first build is rendered front · 3/4 · side · top and sent back with the reference and the plan; Claude returns a corrected, more detailed plan that replaces it (about 2× time/usage; on failure the first build stays, lights are added as set).
- **Claude 3D ▸ One piece = one object**: a backrest, seat pan, bent plywood or plastic shell, curved wall or headboard is built as one object instead of strips or stacked boxes, so the curve and the rounded rim run in one clean piece.
- **Claude 3D ▸ panel** (the JOYCG way for curved faces with round corners): a Plane with few segments whose outer vertices sit on the outline → Lattice 3×3×3 for the curve (`curve` / `curveV` in cm) → Shell for the real thickness with the sides in their own smoothing group → SubD Smooth 2 with Smoothing Groups on, so the corners round (`corner`), the faces stay smooth and the face / side edges stay crisp; a side-view `profile` makes L / S shells with the seat and back in one sheet.
- **Claude 3D ▸ Curved objects**: the basic form is blocked out first with a simple shape of few faces, given its thickness, only the faces that must stay crisp (sides where it folds, bottom thickness faces on the floor) get their own smoothing group, and SubD Smooth (2–3) finishes the form. A chair in one sheet from the floor to the top of the back = `panel` + `profile` (unrolled outline, `crisp` "bottom", SubD 3); free curved forms = `subd`, a simple quad cage of 8–60 points with `crispFaces`.
- **Shell ▸ Bottom thickness faces only** (new option): only the thickness faces along the lowest edge get their own smoothing group — with SubD Smooth the end on the floor stays flat and crisp while the other rims round off.
- **Shell ▸ Sides in their own smoothing group** (new option): Plane → Lattice → Shell (on) → SubD Smooth gives round corners with crisp face edges without converting to Modify Poly to set smoothing groups by hand.
- **Claude 3D ▸ Drawings followed exactly**: when a reference is a drawing, the scale is taken from its dimension lines and every line, curve, corner, hole and dimension is rebuilt as drawn (outlines point by point, arcs stay arcs, member counts and spacing kept, nothing simplified); the review pass lays the matching orthographic render over the drawing.
- **Claude 3D ▸ cushion** (Box → Swift Loop → TurboSmooth → FFD): a box cage with support edges at the `edge` distance → SubD Smooth → Lattice 3×3×3 with `crown` (top / bottom dome), `bulge` (sides) and `backWidth` (narrower at the back). The brief and the review pass now ask for these instead of chamfered boxes or strip approximations.
- **Claude 3D ▸ Progress graph**: while a model is made, a bar above Create fills step by step (prep · plan · build · renders · review · rebuild) with the overall % and elapsed time; the plan / review steps fill by how long they took last time on this PC; it ends as done / cancelled / stopped.
- **Move ▸ Alt+drag = place on a surface**: with Move (W), Alt+drag a selected object (start on it or on any gizmo arrow / plane handle, or press Alt during a gizmo drag) and it slides over the object under the cursor, its Z axis following that face's normal and its base sitting on the surface (empty space = upright on the ground grid); **Shift+Alt+drag** copies first and places the copy (the original stays, Clone mode Instance / Copy applies). Several selected objects move as one group · Esc cancels · Alt+click still deselects.
- **Create ▸ Geometry**: a click on a create button keeps the command after each object (make more of the same; the new one’s Parameters stay in the Create panel). **Right-click** the button (↪) to make one object and go straight to the Modify panel; right-click again or another button = off.
- **Help**: new sections 39 Lights (IES size · texture colour · Object light), 40 Installer · automatic update, 41 Scatter (display fix · Exclude objects), 42 Create (keep creating · right-click = Modify) , 43 Scatter (Lock positions · pivot anchor · view display), 44 Quad Align (3D Scale · Detach · drag to pick), 45 File dialog (Desktop · This PC) , 46 Claude 3D (JOYCG method · edges · review pass) , 47 Claude 3D curved objects · panels · cushions · drawings and 48 Move ▸ place on a surface (KO · EN, with pictures), in-app help 1.6.4 (also 日本語 · 简体中文 · Español).

### 한국어
- **Windows 설치 파일**: `JOYCG3D_Setup_v1.6.4.exe` — 관리자 권한 없이 내 사용자 폴더(기본 `%LOCALAPPDATA%\Programs\JOYCG 3D`, 폴더 변경 가능)에 설치하고, 시작 메뉴 · 바탕화면 바로가기와 Windows 설정 ▸ 앱의 제거 항목을 만들어요. 설치 화면은 Windows 언어(한국어 · English · 日本語 · 简体中文 · Español)로 나와요. 설치 없이 쓰는 `JOYCG3D_v1.6.4.exe`(포터블)도 그대로 — 두 버전은 장면 · 설정을 같이 쓰고, 제거해도 남아요.
- **설치 버전 자동 업데이트**: 릴리스의 `JOYCG3D_Setup_v<버전>.exe`를 받아 SHA-256을 확인하고 그 자리에 조용히 설치한 뒤 하던 장면과 함께 새 버전을 시작해요. 포터블은 지금처럼 새 exe를 받아요(1.6.3 포터블은 포터블 1.6.4로).
- **IES 크기**: IES 배광 모양이 조명 바로 옆에 작게(기본 10cm) 보이고 타겟까지는 선만 이어져요 · Spot ▸ IES 크기로 조절.
- **조명 텍스처**: 조명 Color 옆 Texture 버튼 — 이미지의 평균 색(정규화) × Color가 GI 조명 색이 돼요 · 우클릭 / ✕ = 지우기.
- **Object 조명**: Create ▸ Lights ▸ Object — 선택한(또는 클릭한) 물체가 조명이 돼요. GI에서 면의 Normal 방향으로 빛나고(기본 한쪽 면) 표면도 빛나 보이며, Color · Intensity · Texture는 조명 옵션을 따라요 · 물체 고르기로 바꾸기 · 조명 아이콘은 물체를 따라다녀요.
- **Scatter 표시 수정**: 스플라인(Circle 등) · 표면에 배치하면 “배치됨: N개”는 나오는데 아무것도 안 보이던 문제 — 나중에 들어간 기능이 Instance 표시용 캐시 이름(`SGC`)을 클릭 타이머로 다시 써서 GPU Instance 표시가 지워지고 있었어요. 이름을 바꿔 다시 보여요.
- **Scatter ▸ Exclude 물체**: Exclude에 닫힌 스플라인 외에 3D 물체 · 다른 Scatter도 넣을 수 있어요. 3D 물체는 그 물체와 겹치거나 닿는 자리, 물체 아래 · 안쪽을 피하고(배치될 물체의 크기 · 높이까지 판단, 숨긴 물체는 보이지 않는 막는 상자로), 다른 Scatter는 그 Scatter가 배치한 물체 하나하나를 피하며 바뀌면 따라서 다시 배치돼요. **물체와 간격** 추가. 배치할 표면 자신 · 이 Scatter를 쓰는 물체는 고를 수 없어요(순환 방지).
- **Scatter ▸ 위치 고정**(Distribution): 배치된 자리(표면 기준 위치 · 노말과 자리마다의 무작위 값)를 저장해 그대로 둬요 — Count · Scale · Rotate · Source 비율 · Exclude를 바꿔도 다른 물체가 불규칙하게 옮겨 가지 않고 크기 · 회전 · 소스만 그 자리에서 바뀌어요. Count를 늘리면 새 자리만 더하고(새 자리도 고정) 줄이면 뒤에서부터 빠져요 · Include · Exclude · Max Slope에 걸린 자리는 비워요 · 표면을 옮기면 따라가요 · Seed를 바꾸면 새로 뽑아 다시 고정 · 장면에 저장돼요.
- **Scatter ▸ 기준점**(Transform): 소스 물체를 자기 축(피벗)과 축 방향 기준으로 놓아요 — 새 Scatter는 **물체 축(피벗)**이 기본, **가장 낮은 점**은 예전처럼 바닥에 앉히기(1.6.4 전 장면은 저장된 설정 그대로).
- **Scatter 표시**: 배치된 물체도 다른 물체처럼 뷰 설정을 따라요 — Show Edges · Wireframe(삼각형 대각선 대신 면 테두리, 물체 색) · Sharp Edges 두께 · 색 · Clay · Facets (GPU Instance 선, 300만 개가 넘으면 생략).
- **Quad Align ▸ 3D Scale %**: 배열된 물체를 비율 그대로 키우거나 줄여요 (사각형 가운데 기준으로 가로 · 세로 · 높이 함께).
- **Quad Align ▸ 배열 물체만 Detach**: 배열된 물체만 새 물체(이름_Array)로 떼어내요 · 원래 물체에는 나머지 면이 남고 **다시 배열**로 되돌릴 수 있어요.
- **드래그로 소스 고르기** (Quad Align · Scatter Source / Surface / Include / Exclude): 클릭 = 그 물체, 드래그 = 상자 안의 물체 모두 (왼→오른쪽 완전히 들어간 것, 오른→왼쪽 걸친 것도) · 이미 쓰는 물체는 빼요.
- **파일 창**: 위치(바탕 화면 · 문서 · 다운로드 · 사진 · 홈)와 내 PC 드라이브(로컬 디스크 C: · D: · 이동식 · 네트워크)가 바로 보이고 바탕 화면에서 시작해요 · 드라이브 목록은 드라이브를 건드리지 않고 Windows에서 받아 와서, 연결이 끊긴 네트워크 드라이브가 있어도 창이 비지 않아요 (exe 메인 프로세스 수정) · HTML 버전은 바탕 화면… · 문서… 를 누르면 브라우저 폴더 창이 그 위치에서 열려요.
- **Claude 3D ▸ JOYCG 모델링 방식**: PC의 Claude Code든 API 키든, 누구의 계정이든 모든 요청에 방식이 들어가요 — 기준 · 스케일(실측과 추정을 “dims”에), 큰 형태 먼저, 부품별 제작 방식(box/extrude · lathe · tube · 쿠션 · 자연물), 실루엣 · 단면 · 그림자를 바꾸는 디테일은 형상으로, 실제 두께, 밀착 · 유격 · 숨은 삽입을 좌표로 계산, 실제 모서리 반경, 곡면 분할, 재질과 결, 스스로 검수(“checks”). 부품 최대 400개.
- **Claude 3D ▸ 부품별 둥근 모서리**: 계획의 부품별 `edge` 반경(cm)이 수정 가능한 Chamfer 모디파이어로 들어가요 (부품 두께의 40%까지).
- **Claude 3D ▸ 검수 패스**(기본 켬): 1단계 모델을 정면 · 투시 · 측면 · 윗면으로 찍어 레퍼런스 · 계획과 함께 다시 보내면 Claude가 고치고 더 세밀하게 한 계획을 돌려주고, 그걸로 다시 만들어요 (시간 · 사용량 약 2배 · 실패하면 1단계 결과와 설정한 조명을 그대로).
- **Claude 3D ▸ 한 덩어리 = 한 물체**: 등받이 · 좌판 · 휘어진 합판 · 플라스틱 셸 · 곡면 벽 · 헤드보드를 조각이나 여러 박스가 아니라 한 물체로 만들어 곡면과 둥근 모서리가 한 번에 매끈하게 이어져요.
- **Claude 3D ▸ panel** (면이 휘고 모서리가 둥근 부품의 JOYCG 방식): 바깥 점이 외곽선 위에 있는 적은 분할의 Plane → Lattice 3×3×3로 휘기(`curve` / `curveV`, cm) → Shell로 실제 두께, 측면은 따로 스무딩 그룹 → SubD Smooth 2(Smoothing Groups 켬) — 모서리는 둥글게(`corner`), 면은 매끈하게, 앞 · 뒤 면과 측면 경계는 선명하게 · 옆 단면선 `profile`로 좌판과 등받이가 한 장인 L · S 셸.
- **Claude 3D ▸ 곡면 물체**: 간단한 형태와 적은 면으로 기본 형태를 먼저 잡고 → 두께 → 선명해야 할 면(꺾이는 측면 · 바닥에 닿는 아래쪽 두께면)만 스무딩 그룹을 다르게 → SubD Smooth(2–3)로 형태를 완성해요. 바닥부터 등받이 끝까지 한 장인 의자 = `panel` + `profile`(펼친 외곽선, `crisp` "bottom", SubD 3) · 자유 곡면 = `subd`(점 8–60개 · 사각 면의 간단한 케이지 + `crispFaces`).
- **Shell ▸ 아래쪽 두께면만 분리**(새 옵션): 가장 낮은 끝의 두께면만 따로 스무딩 그룹 — SubD Smooth에서 바닥에 닿는 끝은 평평하고 선명, 나머지 테두리는 둥글게.
- **Shell ▸ 측면 스무딩 그룹 분리**(새 옵션): Plane → Lattice → Shell(켬) → SubD Smooth만 쌓으면 Modify Poly로 바꿔 스무딩 그룹을 직접 주지 않아도 모서리는 둥글고 면 경계는 선명해요.
- **Claude 3D ▸ 도면 그대로**: 레퍼런스가 도면이면 치수선으로 스케일을 잡고 모든 선 · 곡선 · 모서리 · 구멍 · 치수를 그대로 다시 만들어요(외곽선은 선을 따라 점으로, 호는 호, 부재 개수 · 간격 그대로, 단순화 없음) · 검수 패스는 같은 방향 정투상 렌더를 도면에 겹쳐 맞춰요.
- **Claude 3D ▸ cushion** (Box → Swift Loop → TurboSmooth → FFD): `edge` 거리에 받침 엣지가 들어간 상자 케이지 → SubD Smooth → Lattice 3×3×3(`crown` 윗면 · 아랫면 볼록, `bulge` 옆면 부풂, `backWidth` 뒤가 좁게). 요청 방식과 검수 패스도 Chamfer 상자 · 조각 근사 대신 이 방식을 쓰게 해요.
- **Claude 3D ▸ 진행 그래프**: 모델을 만드는 동안 Create 위 막대에 단계(준비 · 계획 · 만들기 · 촬영 · 검수 · 다시 만들기)가 채워지고 전체 % · 경과 시간이 나와요 · 계획 · 검수 단계는 이 PC에서 지난번 걸린 시간 기준 · 끝나면 완료 / 취소 / 멈춤으로 남아요.
- **Move ▸ Alt+드래그 = 표면에 놓기**: 이동(W) 상태에서 선택한 물체를 Alt를 누른 채 드래그하면(물체 위나 기즈모 화살표 · 평면 핸들에서 시작, 끌던 중 Alt를 눌러도 됨) 커서 아래 물체의 표면을 따라 움직이고, 물체의 Z축이 그 면의 노말(법선)을 따라 서며 바닥이 표면에 닿아요(빈 곳 = 바닥 그리드에 똑바로). **Shift+Alt+드래그**는 복사한 뒤 복사본을 표면에 놓아요(원본은 그대로 · 복사 방식 Instance / Copy를 따름). 여러 개 선택은 한 덩어리로 · Esc = 취소 · Alt+클릭은 지금처럼 선택 해제.
- **Create ▸ Geometry**: 만들기 버튼을 클릭하면 하나 만든 뒤에도 명령이 이어져 같은 물체를 계속 만들어요(방금 만든 물체의 Parameters는 Create 패널에). 버튼을 **우클릭**(↪)하면 하나 만들고 바로 Modify 패널로 넘어가요 · 다시 우클릭 / 다른 버튼 = 해제.
- **도움말**: 39번 조명(IES 크기 · 텍스처 색 · Object 조명), 40번 설치 버전 · 자동 업데이트, 41번 Scatter(표시 수정 · Exclude 물체), 42번 Create(계속 만들기 · 우클릭 = Modify), 43번 Scatter(위치 고정 · 피벗 기준 · 뷰 표시), 44번 Quad Align(3D Scale · Detach · 드래그로 소스), 45번 파일 창(바탕 화면 · 내 PC), 46번 Claude 3D(JOYCG 방식 · 모서리 · 검수 패스), 47번 Claude 3D 곡면 물체 · 패널 · 쿠션 · 도면 그대로, 48번 Move ▸ 표면에 놓기(한/영, 그림 포함), 프로그램 안 도움말 1.6.4(日本語 · 简体中文 · Español 포함).

## v1.6.3 — 2026-11

### English
- **Viewport Clay colour**: with Clay picked in the display button (Shaded ▾) a round colour box appears to its right — the chosen colour paints every object in the Clay view at once; right-click = default colour; saved on this PC (materials, GI render and export are unchanged).
- **Sharp edges**: display button ▸ **Sharp Edges** (on by default) draws the Show Edges · Wireframe lines as screen-space lines at an exact pixel thickness, pulled in front of their faces, so they no longer look faint, broken or dotted. **Edge Settings…** = Thickness 0.5–6 px · Line colour (objects not selected) · Selected object lines · Default, saved on this PC. Wireframe keeps each object’s colour; sub-object picking keeps the thin lines; switching Sharp Edges off restores the old lines.
- **◉ Capture right-click menu**: View captured videos… (list · player · Save… · Show in folder) · Open capture folder · Change capture folder… · Start capture. In the exe every finished capture is saved automatically to the capture folder (default Videos ▸ JOYCG3D Captures) as `JOYCG3D_capture_date_time.mp4`, and the videos in that folder are listed too; the HTML version keeps the session’s captures and saves them with Save….
- **exe**: new IPC to open the capture folder in Explorer (folders only) and to show a saved capture in its folder; version 1.6.3.
- **Help**: new sections 36 Viewport Clay colour, 37 Sharp edges · Edge Settings, 38 ◉ Capture menu (KO · EN, with pictures), in-app help 1.6.3 (also 日本語 · 简体中文 · Español).

### 한국어
- **뷰포트 Clay 색**: 보기 버튼(Shaded ▾)에서 Clay를 고르면 오른쪽에 동그란 색 상자가 나타나요 — 고른 색으로 Clay 보기의 모든 물체가 바로 칠해지고, 우클릭 = 기본색, 이 PC에 저장(재질 · GI 렌더 · 내보내기는 그대로).
- **선명한 선**: 보기 버튼 ▸ **Sharp Edges (선명한 선)**(기본 켬) — Show Edges · Wireframe의 선을 화면 픽셀 두께의 선으로 면보다 앞에 그려서 흐리거나 끊기거나 점선처럼 보이지 않아요. **Edge 설정…** = 두께 0.5–6px · 선 색(선택 안 한 물체) · 선택한 물체 선 색 · 기본값, 이 PC에 저장. Wireframe은 물체 색 그대로, 점 · 엣지 · 면 고르는 동안은 원래 얇은 선, Sharp Edges를 끄면 예전 선으로.
- **◉ 캡처 우클릭 메뉴**: 캡처 영상 보기…(목록 · 재생 · 저장… · 폴더에서 보기) · 캡처 위치 열기 · 캡처 위치 바꾸기… · 캡처 시작. exe는 캡처가 끝날 때마다 캡처 폴더(기본: 동영상 ▸ JOYCG3D Captures)에 `JOYCG3D_capture_날짜_시간.mp4`로 자동 저장하고 그 폴더의 영상도 목록에 보여줘요. HTML 버전은 이번 작업의 캡처를 저장…으로 내려받아요.
- **exe**: 캡처 폴더를 탐색기로 여는 기능(폴더만) · 저장된 캡처를 폴더에서 보여주는 기능 추가, 버전 1.6.3.
- **도움말**: 36번 뷰포트 Clay 색, 37번 선명한 선 · Edge 설정, 38번 ◉ 캡처 메뉴(한/영, 그림 포함), 프로그램 안 도움말 1.6.3(日本語 · 简体中文 · Español 포함).

## v1.6.2 — 2026-11

### English
- **Shapes ▸ Text**: Create ▸ Shapes ▸ Text (or the Create menu) — one click places a text block (the click point is its centre) and opens the Modify panel with the cursor in the text box. Font and style come from the fonts installed on the PC (the exe reads the Windows font folders; Chrome · Edge use the browser's local-font access after one permission prompt; File… opens a .ttf · .otf · .ttc · .woff directly, collections included). Size · Tracking · Leading · Align left / centre / right, multi-line text, kerning from the font, characters missing from the chosen font taken from a default font (Malgun Gothic …). The result is a spline (TrueType quadratic curves become exact Béziers), so Extrude · Shell · Bend · To Modify Spline work on it; the outlines are saved with the scene, so it opens unchanged where the font is missing. New texts remember the last font · size · alignment. Font parsing: opentype.js 1.3.4 (MIT).
- **Spline Rendering (thickness) corners**: the tube keeps its cross-section through every corner — the ring sits in the bisector plane and is stretched by 1/cos(turn/2), so both straight parts keep their full thickness and meet in one clean mitered seam (before, rings at corners were neither turned nor stretched, so letters with Rendering on pinched and spiked at their corners); corners sharper than 120° (and every corner with the new Round corners option) sweep the ring round the corner point. Frames are carried along the path by minimal rotation (closed loops close without a twist). Works on every spline — Line · Circle · Text … **Round corners ▸ Radius · Segments**: with Round on, Radius turns every corner of the path into an arc of that radius (shortened where neighbouring segments are short; 0 = round elbow right at the corner point) and Segments sets the rings per 90° — in the Rendering rollout of Text, Modify Spline and every shape.
- **Modify ▸ A–Z list · My Set**: the ＋ Add Modifier… list is sorted A–Z. My Set puts the modifiers you use most as buttons under it (one click adds the modifier to the selection, the one selected in the stack is highlighted, ▾ shows / hides them). ⚙ or Modifiers ▸ My Set settings… opens the editor: Buttons 1–48 · Columns 1–4, pick a slot and click (or drag) a command from the A–Z list, drag slots to swap, right-click to empty, Sort A–Z, several named sets (New set · Name · Delete). Sets are saved on this PC.
- **Modify Poly ▸ Repoly**: shapes whose outlines overlap or cross themselves (fonts drawn with overlapping strokes, traced pictures, self-crossing splines) used to be capped as if every inner outline were a hole, so faces spanned outside the drawing. Repoly rebuilds the filled region first (polygon union of overlapping outlines, real holes cut — Text follows the font's winding) and reconnects the points inside it (ladder quads, or a constrained triangulation merged into quads). Clean shapes are left exactly as before; a cap whose faces cover more than the outlines enclose is rebuilt too. On by default in new Modify Poly modifiers; Convert to Modify Poly applies the same repair to crossing outlines.
- **Modify ▸ Bend**: bends along the Bend Axis (X · Y · Z, local) by the Angle, Direction turns the bending side around the axis, Center = Pivot · Min · Mid · Max, Limit (Upper / Lower) bends only that part and continues the rest straight along the tangent. Smart slices: the bending part is cut along the axis (auto = one slice per 5°, or a minimum count) — complete edge loops already in the mesh are kept as breakpoints and only longer gaps are filled; concave n-gons are split along the cut line; flat faces split into hidden triangles inside (letter faces from Text ▸ Modify Poly …) are joined back into one clean face per slice, and the points those diagonals left on the cut lines are removed (no stray lines or points); material IDs · smoothing groups · UVs carry over and the mesh stays closed. On splines (Text too) every segment is split exactly (de Casteljau) and bent. The panel shows the added slices · bend length · radius. **Slices** always shows the count in use (with Auto, the count fitted to the angle); typing or dragging another number fixes it and switches Auto off. **Gizmo**: Bend ▸ Gizmo in the stack (key 1) or ✥ Move Gizmo moves the bend center with the viewport gizmo — along the axis it moves where the bend starts, across the axis the neutral line; Reset center goes back.
- **Sun ▸ Match HDRI**: with an HDRI loaded in GI Render and a Sun light selected, Modify ▸ HDRI Sun ▸ ☀ Match HDRI finds the HDRI's sun (brightest spot, luminance-weighted centre) and turns the Sun to that direction, keeping its distance to the Target. The direction uses the same mapping and rotation as the GI renderer (checked with rendered shadows).
- **Follows the HDRI Rotation**: once matched, turning GI Render ▸ Rotation ° turns the Sun with it; loading another HDRI moves the Sun to the new sun; moving the Target keeps the direction. Moving the Sun by hand or switching on the time-based sun position unlinks it (tick Follow HDRI Rotate to relink). The panel shows the HDRI sun's elevation · azimuth and the current Rotation.
- **Help**: new sections 31 Sun · match the HDRI sun, 32 Shapes ▸ Text, 33 Modify ▸ Bend, 34 Modify Poly ▸ Repoly, 35 Modify ▸ A–Z list · My Set (KO · EN, with pictures), in-app help 1.6.2 (also 日本語 · 简体中文 · Español).

### 한국어
- **Shapes ▸ Text**: Create ▸ Shapes ▸ Text(또는 Create 메뉴) — 한 번 클릭하면 그 자리(글 상자의 가운데)에 글자가 놓이고 Modify 패널의 입력 상자로 바로 넘어가요. 글꼴 · 스타일은 PC에 설치된 글꼴에서 골라요(exe는 Windows 글꼴 폴더를 읽고, Chrome · Edge는 한 번 허용하면 브라우저의 글꼴 목록을 써요. 파일…로 .ttf · .otf · .ttc · .woff를 직접 열 수도 있어요). 크기 · 자간 · 행간 · 왼쪽 / 가운데 / 오른쪽 정렬, 여러 줄, 글꼴의 커닝, 고른 글꼴에 없는 글자는 기본 글꼴(맑은 고딕 등)로 채움. 결과는 스플라인(TrueType 곡선을 정확한 베지어로)이라 Extrude · Shell · Bend · To Modify Spline을 그대로 쓰고, 글자 모양이 장면에 저장돼 글꼴이 없는 PC에서도 그대로 열려요. 새 Text는 마지막 글꼴 · 크기 · 정렬을 기억해요. 글꼴 읽기: opentype.js 1.3.4 (MIT).
- **스플라인 Rendering(두께) 모서리**: 관(tube)이 모서리에서도 같은 단면을 지켜요 — 꺾인 곳의 링을 두 방향의 가운데 평면에 놓고 1/cos(꺾인 각/2)만큼 늘려, 양쪽 곧은 부분이 같은 굵기로 한 줄의 이음매(Miter)에서 만나요(예전에는 모서리 링을 돌리거나 늘리지 않아 두께를 켠 글자의 모서리가 가늘어지고 뾰족하게 튀어나왔어요). 120°보다 날카롭게 꺾인 곳(새 옵션 둥근 모서리를 켜면 모든 모서리)은 링을 모서리 둘레로 돌려 둥글게 이어요. 단면 방향은 최소 회전으로 이어 가서 닫힌 선도 비틀림 없이 닫혀요. Line · Circle · Text 등 모든 스플라인에 적용. **둥근 모서리 ▸ 반경 · 분할**: 둥근 모서리를 켜면 반경으로 모든 꺾인 곳을 그 반지름의 호로 바꾸고(이웃 구간이 짧으면 줄여서, 0 = 꺾인 점에서 바로 둥글게), 분할로 90°당 링 수를 정해요 — Text · Modify Spline 등 모든 도형의 Rendering 창.
- **Modify ▸ 알파벳 순 목록 · My Set**: ＋ Add Modifier… 목록이 알파벳 순으로 보여요. My Set은 자주 쓰는 모디파이어를 그 아래 버튼으로 놓아요(클릭 한 번으로 선택한 물체에 추가, 스택에서 고른 것은 강조, ▾ = 보이기/숨기기). ⚙ 또는 Modifiers ▸ My Set 설정…에서 버튼 수 1–48 · 열 1–4를 정하고 칸을 고른 뒤 알파벳 순 목록에서 명령을 클릭(또는 끌어다 놓기), 칸끼리 끌면 자리 바꿈, 우클릭 = 비우기, 알파벳 순 정렬, 이름 붙인 세트 여러 개(새 세트 · 이름 · 삭제). 세트는 이 PC에 저장돼요.
- **Modify Poly ▸ Repoly**: 윤곽선이 서로 겹치거나 스스로 꼬인 형태(겹친 획으로 만든 글꼴, 트레이스한 그림, 꼬인 스플라인)는 안쪽 윤곽을 모두 구멍으로 보고 면을 만들어 면이 그림 밖으로 생겼어요. Repoly는 채울 영역을 먼저 다시 만들고(겹친 윤곽은 합치고 진짜 구멍은 뚫음 — Text는 글꼴의 윤곽 방향을 따름) 점을 그 안에서만 다시 이어요(사다리 4각형 면, 또는 제약 삼각분할을 4각형으로 합침). 깨끗한 형태는 예전과 똑같고, 면이 윤곽보다 넓게 덮인 경우도 다시 만들어요. 새 Modify Poly는 기본으로 켜져 있고, Convert to Modify Poly도 겹친 윤곽을 같은 방법으로 정리해요.
- **Modify ▸ Bend**: Bend Axis(X · Y · Z, 로컬) 방향으로 Angle만큼 굽히고, Direction으로 굽는 쪽을 축 둘레로 돌려요. 기준 = Pivot · − 끝 · 중앙 · + 끝, Limit(Upper / Lower)를 켜면 그 구간만 굽고 나머지는 접선 방향으로 곧게. 스마트 분할: 굽는 구간을 축 방향으로 잘라요(자동 = 5°마다 한 칸, 또는 최소 칸 수) — 이미 있는 완전한 엣지 루프는 그대로 쓰고 더 긴 틈만 채워요. 오목한 면도 자르는 선을 따라 나누고, 안이 숨은 삼각형으로 나뉜 평평한 면(Text ▸ Modify Poly의 글자 면 등)은 칸마다 한 면으로 다시 합쳐 그 대각선이 자른 선에 남긴 점도 지워요(쓸데없는 선 · 점 없음). 재질 ID · 스무딩 그룹 · UV가 이어지며 메시는 닫힌 채로. 스플라인(Text 포함)은 세그먼트를 정확히 나눠(de Casteljau) 휘어요. 패널에 추가된 분할 수 · 굽힘 길이 · 반지름 표시. **Slices**에 지금 쓰는 칸 수가 늘 보이고(자동이면 각도에 맞춘 수), 다른 수를 넣거나 드래그하면 그 수로 고정되고 자동이 꺼져요. **Gizmo**: 스택의 Bend ▸ Gizmo(숫자키 1) 또는 ✥ Gizmo 이동으로 뷰포트 기즈모로 굽힘 중심을 옮겨요 — 축 방향은 굽기 시작하는 자리, 축과 수직은 굽는 반지름 안쪽/바깥쪽, 중심 되돌리기로 처음 자리.
- **Sun ▸ HDRI와 맞추기**: GI Render에 HDRI를 불러오고 Sun을 선택한 뒤 Modify ▸ HDRI 태양 ▸ ☀ HDRI와 맞추기 — HDRI의 태양(가장 밝은 곳, 밝기 가중 중심)을 찾아 Sun을 그 방향으로, Target과의 거리는 그대로. GI 렌더러와 같은 방향 · 회전 규칙을 써요(렌더 그림자로 확인).
- **HDRI Rotation 따라가기**: 맞춘 뒤 GI Render ▸ Rotation °을 돌리면 Sun도 함께 돌고, 다른 HDRI를 불러오면 새 태양 자리로, Target을 옮기면 같은 방향을 지켜요. Sun을 직접 옮기거나 시간으로 태양 위치 정하기를 켜면 연결이 꺼져요(HDRI Rotate를 따라 돌기를 다시 체크하면 연결). 패널에 HDRI 태양의 고도 · 방위와 지금 Rotation 표시.
- **도움말**: 31번 Sun · HDRI 태양 맞추기, 32번 Shapes ▸ Text, 33번 Modify ▸ Bend, 34번 Modify Poly ▸ Repoly, 35번 Modify ▸ 알파벳 순 목록 · My Set(한/영, 그림 포함), 프로그램 안 도움말 1.6.2(日本語 · 简体中文 · Español 포함).

## v1.6.1 — 2026-11

### English
- **Drawing planes**: the Left · Back · Bottom views had a left-handed drawing frame, so lines and shapes drawn there went backwards and down; every ortho view now draws on its own plane exactly where you click (objects made in those views also face the right way).
- **Line — close at the start point**: while drawing a Line, moving the mouse near the first point snaps the line end onto it (snap marker) and shows **Close**; a click finishes a closed spline.
- **Extrude · Shell on splines ▸ Axis**: Auto (default for new modifiers) = perpendicular to the plane the spline lies in — the Z of the view it was drawn in — or local X · Y · Z; the panel shows the direction in use. Splines that are not at local Z = 0 get their caps in the right place. Older scenes keep their result.
- **Projection Spline**: Weld no longer moves corners — a point is only slid onto the projected line when all of its faces lie in one plane (boxes and other hard-edged objects keep their exact shape; flat grids still get clean topology).
- **Modify Spline ▸ Edit Vertex ▸ Weld**: merges the selected vertices within the Threshold into one point (option box next to the mouse, live preview, Enter / Esc). Open ends are joined into one spline, the first and last vertex of one spline close it, neighbouring vertices are merged, others meet at their average.
- **Edit Pivot**: the pivot axes (X red · Y green · Z blue, with letters) stay on screen at a constant size while Edit Pivot is on, and follow live as you move or rotate the pivot.
- **3D Boolean ▸ Subtract with a zero-thickness object** (a Plane, an open or wavy mesh): the solid is split into separate pieces along that surface and every cut face has the surface’s exact shape (the sheet is thickened by a hair for the cut, then the cut faces are snapped back onto it; slivers with no volume are removed). Union · Intersect with open meshes still imprint.
- **2D Boolean ▸ Subtract with an open spline**: a closed spline is split along the line into separate closed splines (both line ends should go past the outline); together with closed operands the holes are cut first. When the line does not cross, nothing changes and a message says so.
- **Smart Loop + Ctrl+Alt**: adds a loop shaped like the end edge loop nearer the mouse — every ring edge is cut at the same distance from that side (50% of the hovered edge) instead of the same %; sky-blue preview, hint in the viewport.
- **Cloth — triangle size**: changing the triangle size (or Use original mesh) maps the current simulated shape onto the new triangles, running or stopped — no jump back to the start and no bounce.
- **Cloth — concave shapes**: a cloth made from a concave face (a closed Line turned into Modify Poly …) keeps its outline — faces are triangulated properly (with Delaunay flips for even triangles) instead of the fan that filled in the notches.
- **Cloth — thickness**: Cloth thickness stays a simulation value (nothing is drawn thicker); overlapping cloth and objects keep that distance and self collision is checked more often, so the back does not push through the front.
- **Drawing paper**: Paper in the drawing bar — Screen (free) · A4 · A3 · A2 · A1 · A0, landscape / portrait. The sheet becomes that paper and the views are refitted at a standard scale (1:1 · 1:2 · 1:5 · 1:10 …); the title block shows paper and scale; wheel zoom · middle-drag pan · ⤢ Fit; PDF with the real paper size, PNG at print resolution (A4 300 dpi · A0 120 dpi).
- **Drawing — shade colour**: Shade + Lines views are painted in the object’s own colour — its material colour if it has one (per face for Multi materials), otherwise the object colour; the mono export stays grey.
- **Help**: new section 1.6.1 (KO · EN) with pictures, the drawing paper in Auto Dim · Drawing, in-app help 1.6.1 (also 日本語 · 简体中文 · Español).
- **Modify Poly panel — buttons only, options next to the mouse**: Edge ▸ Edit Edges has Chamfer · Connect · Bridge · Extend · Add Edge · Remove · Split · Circle; Border ▸ Edit Borders: Extend · Bridge · Circle · Cap · Delete; Polygon ▸ Edit Polygons: Extrude · Inset · Bevel · Bridge · Circle · Flip · Detach · Delete. The value boxes are gone from the panel: pressing a command opens its option box right next to the mouse (type a value or drag up/down in the viewport, drag the box by its title, Enter = apply · Esc = cancel). Hotkeys and the right-click menu open it next to the mouse as well. Chamfer’s Min Angle moved into its box.
- **Modify Spline panel**: Geometry is now Edit Vertex (Attach · Refine · Trim · Fillet · Connect · Break · Close · Delete, + Vertex Type rollout) · Edit Segment (Attach · Refine · Trim · Divide · Detach · Delete) · Edit Spline (Attach · Trim · Outline · Reverse · Close · Detach · Delete). Fillet · Divide · Outline use the same option box (live preview, Enter / Esc).
- **Modify Poly · Edit Geometry merged**: Attach · Cap All Holes · Collapse · Smart Loop now sit inside each level’s Edit rollout (Edit Vertices · Edges · Borders · Polygons · Elements); the Edit Geometry rollout shows only at the object level.
- **Modify Spline · Dot Select**: the Selection rollout gets Dot + Dot Select — in Vertex · Segment it selects every (Dot+1)-th vertex / segment along each spline, counted from the first one picked (once around a closed spline; disabled at the Spline level). Edit ▸ Dot Select works on splines too.
- **View Split divider**: with two views, hover the border between them for a ↔ cursor and drag to resize (double-click = half and half; the size is remembered).
- **Transform center**: the toolbar default is now Pivot Center (축 중심).
- **Mirror3D · R Clone Gizmo**: Gizmo in the stack (key 1) or ✥ Move Gizmo moves the mirror center / rotation center with the viewport gizmo; orange lines show the mirror plane / rotation axis; Reset center goes back to the Pivot. Undo / redo keeps the gizmo mode on the right object.
- **Fix — Spline Trim**: crossing points are now exact, so a cut end sits exactly on the other line, and a line end that touches a line (T junction) counts as a cutting point — trimming the line a cut piece ends on no longer runs past that point to the corner.
- **Viewport hint** moved under the view / shading buttons so they no longer overlap.

### 한국어
- **그리기 평면**: Left · Back · Bottom 뷰의 그리기 좌표가 왼손 좌표라 Line · 도형이 뒤 · 아래로 그려지던 문제 — 모든 평면 뷰가 그 뷰의 평면에, 클릭한 자리에 그대로 그려요(그 뷰에서 만든 물체 방향도 바르게).
- **Line — 시작점에서 닫기**: Line을 그리다 마우스가 첫 점 가까이 가면 선 끝이 첫 점에 붙고(스냅 표시) **Close**가 보여요 — 클릭하면 닫힌 스플라인으로 끝나요.
- **Extrude · Shell (스플라인) ▸ Axis**: Auto(새 모디파이어 기본) = 스플라인이 놓인 평면에 수직 — 그린 뷰의 Z 방향, 또는 로컬 X · Y · Z. 패널에 지금 쓰는 방향 표시, 로컬 Z = 0에 있지 않은 스플라인도 뚜껑 위치가 맞아요. 예전 장면은 결과 그대로.
- **Projection Spline**: Weld가 모서리를 옮기지 않아요 — 점이 붙은 면이 모두 한 평면일 때만 투영선 위로 밀어요(박스처럼 각진 물체는 모양 그대로, 평평한 격자는 깔끔한 토폴로지).
- **Modify Spline ▸ Edit Vertex ▸ Weld**: 선택한 점 중 Threshold 거리 안의 점을 한 점으로(마우스 옆 옵션 창 · 바로 미리보기 · Enter / Esc). 열린 끝점끼리는 한 선으로 잇고, 같은 선의 처음 · 끝은 닫고, 이웃한 점은 합치고, 나머지는 평균 위치로 모아요.
- **Edit Pivot**: Edit Pivot을 켜면 축(X 빨강 · Y 초록 · Z 파랑, 글자 포함)이 화면에서 같은 크기로 계속 보이고, 축을 옮기거나 돌리면 바로 따라와요.
- **3D Boolean ▸ Subtract (두께 없는 물체)**: Plane · 열린 메시 · 물결 면을 빼면 물체가 그 면을 따라 여러 조각으로 나뉘고, 잘린 면은 그 면 모양 그대로(자를 때만 아주 얇게 두께를 준 뒤 잘린 면을 원래 면 위로 붙이고, 부피 없는 조각은 지움). Union · Intersect는 전처럼 자국만 새겨요.
- **2D Boolean ▸ Subtract (열린 스플라인)**: 닫힌 스플라인을 그 선을 따라 닫힌 스플라인 여러 개로 나눠요(선의 양 끝이 경계 밖까지). 닫힌 스플라인과 함께 빼면 구멍을 먼저 뚫고 나눠요. 선이 가로지르지 않으면 바꾸지 않고 안내.
- **Smart Loop + Ctrl+Alt**: 마우스에 가까운 쪽 끝 엣지 루프와 같은 모양으로 루프 추가 — 링의 엣지마다 같은 %가 아니라 그쪽에서 같은 거리(가리킨 엣지의 50%)에서 잘라요, 하늘색 미리보기 · 뷰포트 안내.
- **Cloth — 삼각형 크기**: 삼각형 크기(또는 원래 메시 쓰기)를 바꾸면 지금 시뮬레이션 모양을 새 삼각형에 옮겨 그대로 이어져요 — 실행 중 · 멈춘 상태 모두, 처음으로 튕기거나 되돌아가지 않음.
- **Cloth — 오목한 모양**: 오목한 면(닫힌 Line → Modify Poly 등)으로 만든 천이 원래 외곽 그대로 — 면을 부채꼴로 나눠 오목한 곳이 채워지던 문제를 바른 삼각 분할(Delaunay 뒤집기로 고른 삼각형)로 수정.
- **Cloth — 천 두께**: 천 두께는 시뮬레이션 값(실제로 두껍게 그리지 않음) — 겹친 천 · 물체와 그 거리만큼 떨어지고 자기 충돌을 더 자주 계산해 뒷면이 앞면으로 파고들지 않아요.
- **도면 용지**: 도면 막대의 용지 — 화면(자유) · A4 · A3 · A2 · A1 · A0, 가로 / 세로. 고르면 시트가 그 용지가 되고 투상도를 표준 척도(1:1 · 1:2 · 1:5 · 1:10 …)로 다시 맞춤, 표제란에 용지 · 척도, 휠 확대 · 가운데 드래그 이동 · ⤢ 맞춤, PDF = 실제 용지 크기, PNG = 인쇄 해상도(A4 300 dpi · A0 120 dpi).
- **도면 — 셰이드 색**: 셰이드+선 투상도를 물체의 색으로 — 재질이 있으면 재질 색(Multi 재질은 면마다), 없으면 물체 색. 흑백 저장은 회색 그대로.
- **도움말**: 1.6.1 항목(한/영, 그림 포함), Auto Dim · 도면에 용지, 프로그램 안 도움말 1.6.1(日本語 · 简体中文 · Español 포함).
- **Modify Poly 패널 — 명령은 버튼만, 옵션은 마우스 옆 창**: Edge ▸ Edit Edges에 Chamfer · Connect · Bridge · Extend · Add Edge · Remove · Split · Circle, Border ▸ Edit Borders: Extend · Bridge · Circle · Cap · Delete, Polygon ▸ Edit Polygons: Extrude · Inset · Bevel · Bridge · Circle · Flip · Detach · Delete. 패널의 숫자 칸을 없애고, 명령을 누르면 마우스 바로 옆에 옵션 창(값 입력 · 뷰포트 위/아래 드래그 · 머리줄 드래그로 이동 · Enter = 적용 · Esc = 취소). 단축키 · 우클릭 메뉴로 실행해도 마우스 옆에 떠요. Chamfer의 Min Angle은 옵션 창으로.
- **Modify Spline 패널**: Geometry → Edit Vertex(Attach · Refine · Trim · Fillet · Connect · Break · Close · Delete, + Vertex Type 롤아웃) · Edit Segment(Attach · Refine · Trim · Divide · Detach · Delete) · Edit Spline(Attach · Trim · Outline · Reverse · Close · Detach · Delete). Fillet · Divide · Outline도 같은 옵션 창(바로 미리보기, Enter / Esc).
- **Modify Poly · Edit Geometry 합치기**: Attach · Cap All Holes · Collapse · Smart Loop를 각 레벨의 Edit 창(Edit Vertices · Edges · Borders · Polygons · Elements) 안으로, Edit Geometry 창은 물체 레벨에서만.
- **Modify Spline · Dot Select**: Selection 칸에 Dot + Dot Select — Vertex · Segment에서 먼저 고른 점 · 세그먼트부터 선을 따라 Dot 개수만큼 건너뛰며 선택(닫힌 선은 한 바퀴, Spline 레벨은 비활성). Edit ▸ Dot Select 명령도 스플라인에서 동작.
- **뷰 나누기 경계**: 뷰가 2개일 때 가운데 경계에 마우스를 올리면 ↔ 화살표, 드래그로 좌우 크기 조절(더블클릭 = 반반, 크기 기억).
- **기준점**: 툴바 기본값을 축 중심(Pivot)으로.
- **Mirror3D · R Clone Gizmo**: 스택의 Gizmo(숫자키 1)나 ✥ Gizmo 이동 버튼으로 대칭 중심 · 회전 중심을 뷰포트 기즈모로 이동, 주황 선 = 대칭 평면 / 회전 축, 중심 되돌리기 = Pivot. 되돌리기 · 다시 하기 후에도 Gizmo 모드가 같은 물체를 따라가요.
- **수정 — Spline Trim**: 교차점을 정확히 계산해 잘린 끝이 상대 선 위에 정확히 놓이고, 다른 선의 끝이 닿은 곳(T자)도 자르는 기준이 돼요 — 잘린 선이 닿아 있는 선을 다시 Trim할 때 그 점을 지나 모서리까지 지워지던 문제 해결.
- **뷰포트 안내 문구**를 뷰 · 표시 버튼 아래로 옮겨 겹치지 않게.

## v1.6 — 2026-11

### English
- **One exe**: JOYCG3D_v1.6.exe holds every language (the first start follows the Windows language, then the language picked with 🌐); the HTML version is one zip with both html files and both help files.
- **Particles viewport display**: Box (a box per particle) · Simple (the source with fewer faces) · Full; ‘Auto Simple when there are many faces’ (on) shows heavy sources as Simple above 60,000 faces and as Boxes when Simple is still too heavy. GI render · export · convert · bake always use the Full shapes. Changing the display does not re-simulate.
- **VectorGen · Optimize Shape curves**: with ‘Lines straight · curves with the fewest points’ (on for VectorGen) a curve gets points only where it meets a line and where its direction is exactly horizontal / vertical — the round middle of an arc, the 4 points of a circle or oval — and each piece is one cubic with level / upright handles. The gently bowed side of an oval is no longer taken for a line, and a line stops where the curve really leaves it. Normal mode: the even point spacing for curves works again (the end tangent pointed the wrong way), so curves get fewer points.
- **Claude 3D**: desktop exe only, through your own Claude Code (Claude subscription) — the API key button is gone; in the HTML version the feature is hidden (a claude.ai login cannot be used by a web page).
- **Spinners**: right-click the ▲▼ arrows of a number box → the default value (object · modifier · keyboard-entry · Road · SmartUV · Particles · Gravity values); Segs · Sides → their minimum. A right-button press no longer steps the value first.
- **Fix**: releasing a gizmo drag threw an error (the 1.5 scale-plane handles have no shaft), which stopped the mouse-up handling — the Shift+drag clone options appear again.
- **Fix (English build)**: road and clay layer names were escaped with the wrong function.
- **Help**: all pictures retaken on the 1.6 screen (KO · EN), new sections Language · automatic update and Particles; in-app help gets Particles display and Language · update · spinners.
- **Languages**: a 🌐 button at the right of the menu bar (and Help ▸ Language…) switches between 한국어 · English · 日本語 · 简体中文 · Español. Korean ↔ the others moves between joycg3d.html and joycg3d_en.html and carries the open scene over; 日本語 · 简体中文 · Español are translated live over the English UI (menus, panels, dialogs, messages). The choice is remembered. Both html files are in every download and inside both exes.
- **Automatic update**: 6 s after start the app checks the latest GitHub release (switch: Help ▸ Check for Updates at Start; manual: Help ▸ Check for Updates…); a ⬆ badge and a window show the new version and its notes. In the exe, Update now downloads the matching exe next to the current one, verifies its size and SHA-256 (update.json), saves the scene, starts the new version, reopens the scene and can delete the old exe. The HTML version opens the download page. Skip this version · Later.
- **Particles** (Create ▸ Geometry ▸ Particles): a simple particle system that follows the timeline — Rect · Circle (spread 0–180°) · Sphere (emit range 0–360°) emitters; count · start / end frame · life · seed; speed · gravity · air drag · random start position; box · sphere · tetra · plane or several source objects (mixed at random) with size + random size and shrink at the end of life; random start rotation · spin · align to flight direction; collisions with the Grid floor and picked objects along the face normal (bounce · stick · die); bake the current frame into a Modify Poly.
- **Drawing**: isometric dimensions are pushed outside the object with extension lines that start outside it; every view gets **Lines | Shade + Lines** buttons under its name (PNG · PDF save keeps the shading).
- **IES lights**: loading an IES file applies its light shape with vertical and horizontal angles in GI renders (candela values are no longer squared), its intensity (peak candela ÷ 100 = Intensity) and its colour temperature (Color); the light icon shows the photometric curve.

### 한국어
- **exe 하나**: JOYCG3D_v1.6.exe 하나에 모든 언어(처음 실행은 Windows 언어, 그 뒤에는 🌐로 고른 언어), HTML 버전도 html 두 개 · 도움말 두 개가 든 zip 하나.
- **Particles 뷰포트 표시**: Box(입자마다 크기 상자) · Simple(면을 줄인 소스) · Full, ‘면이 많으면 자동으로 Simple’(켜짐) = 면 6만 개 초과 시 Simple, 그래도 많으면 Box. GI 렌더 · 내보내기 · 변환 · 굳히기는 언제나 Full, 표시를 바꿔도 다시 시뮬레이션하지 않음.
- **VectorGen · Optimize Shape 곡선**: ‘직선은 직선만 · 곡선은 꼭 필요한 점만’(VectorGen은 켜짐)에서 곡선은 직선과 만나는 곳과 방향이 정확히 가로 · 세로가 되는 곳(둥근 부분의 가운데 · 원과 타원의 4점)에만 점, 그 사이는 가로 · 세로 핸들의 곡선 하나. 타원의 완만한 옆면을 직선으로 잘못 보던 문제 · 직선이 곡선 안쪽까지 들어가 곡선이 부풀던 문제 수정. 일반 모드: 곡선의 고른 점 배치가 다시 동작(끝 방향이 반대로 들어가던 오류) — 점이 더 줄어요.
- **Claude 3D**: 데스크톱 exe 전용 — 내 Claude Code(Claude 구독)로만 연결, API 키 버튼 없앰. HTML 버전에서는 기능을 숨김(웹페이지는 claude.ai 로그인을 쓸 수 없음).
- **스피너**: 숫자 칸 ▲▼ 우클릭 = 기본값(물체 · 모디파이어 · Keyboard Entry · Road · SmartUV · Particles · Gravity 값), Segs · Sides = 최소값. 오른쪽 버튼을 누를 때 값이 한 칸 바뀌던 동작 없앰.
- **수정**: 기즈모 드래그를 놓을 때 오류(1.5 Scale 평면 핸들)로 마우스 놓기 처리가 멈추던 문제 — Shift+드래그 복사 옵션 창이 다시 떠요.
- **수정(영어판)**: Road · Clay 레이어 이름 표시에 잘못된 함수가 쓰이던 문제.
- **도움말**: 모든 그림을 1.6 화면으로 다시 촬영(한/영), 언어 · 자동 업데이트와 Particles 항목 추가, 프로그램 안 도움말에 Particles 표시 · 언어 · 업데이트 · 스피너 추가.
- **언어 전환**: 메뉴 줄 오른쪽 🌐 버튼(Help ▸ 언어 · Language…)으로 한국어 · English · 日本語 · 简体中文 · Español 전환. 한국어 ↔ 다른 언어는 joycg3d.html ↔ joycg3d_en.html 이동 + 열린 장면 그대로 이어서 열기, 日本語 · 简体中文 · Español은 영어 화면 위에 실시간 번역(메뉴 · 패널 · 창 · 메시지), 고른 언어 기억. 모든 다운로드와 두 exe에 html 두 개 모두 포함.
- **자동 업데이트**: 시작 6초 뒤 GitHub 최신 릴리스 확인(끄기: Help ▸ 시작할 때 업데이트 확인 · 직접: Help ▸ 업데이트 확인…), 새 버전이면 ⬆ 표시와 새 기능 창. exe는 지금 업데이트 = 같은 폴더에 새 exe 받기 → 크기 · SHA-256 검사(update.json) → 장면 저장 → 새 버전 실행 → 장면 이어서 열기 → 이전 exe 지우기(선택). HTML 버전은 다운로드 페이지 열기. 이 버전 건너뛰기 · 나중에.
- **Particles** (Create ▸ Geometry ▸ Particles): 타임라인을 따라 움직이는 간단한 파티클 — 사각 · 원(퍼짐 0–180°) · 구(방출 범위 0–360°) 이미터, 개수 · 시작 / 끝 프레임 · 수명 · 시드, 속도 · 중력 · 공기 저항 · 시작 위치 랜덤, 상자 · 구 · 사면체 · 판 또는 소스 물체 여러 개(랜덤 섞기)와 크기 · 크기 랜덤 · 수명 끝 축소, 시작 회전 랜덤 · 회전 속도 · 진행 방향 정렬, Grid 바닥과 선택 물체의 면 노말 기준 충돌(튕기기 · 붙기 · 사라지기), 지금 프레임을 Modify Poly로 굳히기.
- **도면**: 등각 투상도 치수를 물체 밖으로, 지지선은 물체 밖에서 시작 · 투상도마다 이름 아래 **선 | 셰이드+선** 버튼(PNG · PDF 저장에도 셰이드 적용).
- **IES 조명**: IES 파일의 배광 모양(세로 · 가로 각도 모두, 칸델라 제곱 오류 수정) · 세기(최대 칸델라 ÷ 100 = Intensity) · 색온도(Color)를 그대로 적용, 조명 아이콘에 배광 곡선 표시.

## v1.5 — 2026-11

### English
- **Road** (toolbar ▸ Road) — roads with Korean road rules. Draw the centre line (orange dashes) with a preset (2 · 4 · 6 · 8 lanes, one-way 2, highway 4 · 6); set left / right lane counts, lane width, design speed (lane dashes 3 m/5 m or 10 m/10 m), shoulders and edge lines, bus lanes (blue) and highways (median + 0.5 m side strip + white line).
- Road **centre lines**: double · single · dashed · solid+dashed · U-turn zone · none, per section from a picked point to the next.
- Road **junctions**: crossings, T and L joins are built automatically with rounded corners, edge lines that follow the curves, traffic islands (15 cm kerb) or hatched safety zones, island crossings, crosswalks and stop lines; the junction surface is an even grid with a smooth centre point, so it never tears when heights change. Drag a crosswalk to move it.
- **Lanes per segment**: add points with Refine, pick segments and add / remove left or right lanes — the road widens and narrows smoothly over the lane change length and lane dashes run to the narrowing point.
- **Road marks**: combine Straight · Left · Right · U-turn · No entry · Square (e.g. straight+left, left+U-turn) or use single marks (crosswalk ahead, yield, diagonal arrows, speed). Hover a lane to preview, click to place one per lane; click a placed mark to change it, drag to move, right-click / Delete to remove (the selected mark is shown in translucent sky blue).
- **Roads on terrain**: the Surface tool sets every connected road onto the clicked terrain at once (offset, no poke-through, sample spacing) and new roads follow the same surface; or keep the line height for overpasses and ramps (raise, road thickness). Connected roads are edited together.
- **Draw crosswalks**: two points across a road — stripes fit the road, stop lines on both sides, centre line and lanes are cut.
- **Clay+**: new brushes Clay Buildup · Draw · Scrape (Alt = fill) · Polish · Layer · Carve · Clip on a 2-column brush bar; strokes Free (spacing, lazy mouse) · Stamp · Drag size · Line; 6 alphas that turn with the stroke; radial symmetry (2–32) with a clear Off for every symmetry; box / lasso masks with grow · shrink · blur · sharpen · cavity; sculpt layers with 0–300 % strength (saved with the scene); Smooth all.
- Clay **Soft area**: set how far in from the brush edge the force fades; the cursor shows a sky-blue dashed ring for full strength and an orange gradient for the fade.
- Clay **Dynamic detail**: stretched faces are split while you sculpt, so pulled-out shapes keep an even density.
- Clay **Detail −** (or Alt+click) merges subdivided faces back, newest level first; “Undo subdivision” steps back everywhere.
- Clay **Clip**: no brush circle — click the start, a dashed line follows the mouse, click the end; the arrow side is cut flat (Alt = other side, Esc = cancel). Box / lasso mask outlines are visible again while dragging.
- Clay panel: buttons that cannot act right now are hidden (e.g. mask edits before a mask exists).
- **FloorGen**: 10 new patterns — Double Herringbone · Brick · Stack · Checkerboard · Mosaic · Chantilly · Basket Weave · Double Basket · Versailles · Hexagon — with pattern icons and matching board proportions.
- FloorGen now works like the 3ds Max FloorGen: every flat region is covered, holes · L-shapes · curved outlines · segmented planes are cut into clean single boards (no stray lines, points or inner walls); per-board random Material IDs, Random UV on/off, Rotate ±°, Real-World UV + UV Size, Max Boards and a board count.
- **Modify Poly ▸ Polygon Shift+drag**: pushed into existing faces, the parts left with no thickness disappear on both sides and only faces that still have thickness stay (half way down = half-height box, onto another box = joined solid); points welded, T-junctions closed, inside-out shells fixed, one undo step.
- **Claude 3D** (hidden: middle-click the JOYCG 3D logo): drop images or a multi-view sheet, add an optional prompt and press Create — Claude (through the Claude Code installed and logged in on your PC, or an Anthropic API key) writes a fabrication-minded parts plan in cm and JOYCG 3D builds it as Modify Poly parts for architecture · interiors · furniture · products. Options: real-world SmartUV per part, materials, lights, GI render; products get an editable 1.5 mm edge chamfer modifier; "fix the previous result" rebuilds from a follow-up prompt; pick a texture folder and Claude assigns your PBR texture sets to the materials at real-world size.
- **Sun Sky**: creating a Sun light turns the Environment into a sky whose colour follows the sun elevation (blue day · warm low sun · sunset · night, with a sun glow); it lights GI renders, shows as their background and as the viewport background. A loaded HDRI always takes priority. Switches under GI Render ▸ Environment · HDRI.
- Claude 3D **lighting by category**: products · furniture · props get a product photo studio (seamless sweep backdrop floor + key · fill · rim · top softboxes aimed at the object); interiors keep the interior / exterior lights in the plan (or add an outside Sun + Sky when there are none); architecture renders with Sun + Sky or your HDRI. Ring and bent tubes are built as one welded tube with UVs unrolled straight along the length.
- **AI · SVG import** (File ▸ Import ▸ AI · SVG, or drop on the viewport): Illustrator .ai (PDF-compatible or old PostScript) and .svg paths come in at real size as one Modify Spline object.
- **Optimize Shape** (modifier: Add Modifier ▸ Optimize Shape · Modifiers ▸ Optimize Shape): rebuilds splines with the fewest points — corners and the ends of straight lines are kept, curves are re-fitted as clean beziers; Precision and Corner angle settings. Traced / pixel-step outlines (thousands of tiny stair steps) are smoothed first, so they also become clean curves.
- **VectorGen** (Create ▸ Shapes ▸ VectorGen): opens an image (logo · artwork · photo) straight away, traces the outlines of its colour areas and makes real-size spline objects — presets, colours, precision, corner angle, specks, blur, resolution, leave out background, one object per colour, fewer points.
- **Optimize Shape ▸ Lines straight · curves 1–3 points** (new option, on for VectorGen objects): straight parts of traced, slightly wobbly outlines become single lines with no points in between; curves get 1–3 evenly spaced points. The Optimize Shape block in the Modify Spline panel was removed — use the modifier.
- **Optimize Shape**: curves (arcs) get evenly spread points (one in the middle · two evenly spaced …) so the original curve is kept; small pieces such as letters are judged at their own size; new **Remove overlaps · join ends** option.
- **File ▸ Import… / Export…** open the open / save file window straight away; the format is picked in the window's file type list (Export: 'Selected only').
- **Voxel modifier** (Modifiers ▸ Voxel): fills a 3D object with equal boxes — Divisions (cells along the longest side), Box Size % (gaps), Fill Inside; pick a Source object and turn Box Mode off to place that object in every box, fitted to its size (updates when the source changes).
- **Scale gizmo planes**: drag the XY · YZ · ZX bands to scale two axes together; **Shift+Scale** on Modify Poly edges / polygons builds new faces first and then scales them (an in-plane shrink works like Inset). Right-click menu: Display moved above Transform, display modes (Full · Low Poly · Box · Wire Box) in a ‘Display mode ▸’ submenu; Clone · Mirror · RTransform · Rnd Color · Drop Z0 · Delete left the right-click menu (they are on the toolbar / keyboard).
- **Gravity** (Create ▸ Geometry ▸ Gravity — a helper icon in the scene): rigid and soft body simulation on the Grid floor. Put objects in the Soft / Hard lists (+ Add, then click them or drag a box in the viewport) or leave both empty to simulate every scene object as hard; hard presets wood · plastic · steel · aluminium · glass · stone · hard rubber · styrofoam set the weight, soft presets jelly · rubber · sponge · cushion · clay plus a softness slider set how they squash and wobble. Complex objects are simulated through a light particle proxy of their surface; objects not listed can act as fixed colliders; Stop keeps the result, ⟲ Reset goes back.
- **SmartUV modifier** (Modifiers ▸ SmartUV, works on any 3D object; the UV editor opens by itself): pick vertices · edges · faces · Elements in the viewport or the UV editor, mark seams on edges (Mark / Clear, Auto Seam by angle and material ID, UV borders→Seam, orange seam lines) and **Pelt** along them — LSCM unfold, automatic ARAP relax, equal texel size, upright orientation and packing in one click; closed parts and tubes are cut automatically, and islands that join without stretching are **auto-stitched** (seams you mark are always kept).
- **Modify Poly selection passes up the stack** (like 3ds Max): picked vertices · edges · faces drive the modifiers above — e.g. Noise only on the picked faces, SmartUV pelts along the picked edges.
- **Modify Poly ▸ Edge ▸ Hard**: selects every edge between faces with different smoothing groups.
- SmartUV mapping: **Quick Peel** · Flatten · Planar · Relax · Rectify (quad grids into clean rectangles) · Stitch · **Loop UV** (pick one edge — the faces along its loop are laid out straight) · **Split UV** (FloorGen boards and other repeated objects: every flat face unfolded, long side horizontal or vertical, rows with even gaps in a square).
- SmartUV **Arrange**: Pack · Pack Together · Match texel · Orient (auto / horizontal / vertical / world up) · Stack same islands · Random layout · gap · optional 90° turns · Real-world UV.
- SmartUV **texture on the object**: move · rotate · scale · flip buttons, **align to edge** (the picked edge runs along texture U / V), world up, and 🖐 drag the texture right on the object (Shift = rotate, Ctrl = scale).
- SmartUV **UV Editor**: Vertex · Edge · Polygon · Element (UV island split by seams, double-click) selection shared with the viewport, mark / clear seams, box select, drag to move, rotate / flip / Align U-V / edge→horizontal / Stitch / Relax / Pack, zoom and pan; plus a numbered **checker map** to check stretching and direction.
- SmartUV **Cut**: split the UVs along the selected edges or the border edges of the selected faces (stays in place as its own island); **Stitch with faces selected** joins every island that meets the selection border automatically (best-fit turn · scale · move, then welded).
- SmartUV editor **align icons**: left · centre · right · top · middle · bottom · centre — whole islands keep their shape; several islands align to each other, one island to the 0–1 tile.
- SmartUV editor **transform box**: selected UVs get a box with corner / side handles to scale (Shift = keep ratio, Alt = from centre) and a top handle to rotate (Shift = 15° steps); edges picked for edge alignment show as thick red lines in the viewport.
- **Modify Poly ▸ Vertex ▸ Vertex Clean**: removes selected vertices that sit on a straight edge with no other edge attached (points left in the middle of an edge) — the shape stays the same.
- The command panel keeps its scroll position while you sculpt or edit (no more creeping down after every stroke).
- Help: new Road, SmartUV and Claude 3D chapters, Clay 1.5 and FloorGen / Shift+drag notes.

### 한국어
- **AI · SVG 가져오기** (File ▸ Import ▸ AI · SVG, 또는 뷰포트에 끌어다 놓기): 일러스트레이터 .ai(PDF 호환 · 옛 PostScript)와 .svg의 선을 실제 크기의 Modify Spline 물체 하나로.
- **Optimize Shape** (수정자: Add Modifier ▸ Optimize Shape · Modifiers ▸ Optimize Shape): 모서리와 직선의 끝점은 지키고 곡선은 깨끗한 베지어로 다시 맞춰 가장 적은 점의 스플라인으로 — 정밀도 · 모서리 각도 설정. 이미지 트레이스처럼 작은 계단 모양으로 된 선(수천 개의 점)도 먼저 매끈하게 정리해서 깨끗한 곡선으로 바꿉니다.
- **VectorGen** (Create ▸ Shapes ▸ VectorGen): 이미지(로고 · 그림 · 사진)를 바로 열어 색 영역의 윤곽을 따라 실제 크기의 스플라인 물체로 — 프리셋 · 색 수 · 정밀도 · 모서리 각도 · 잡티 · 흐림 · 해상도 · 배경 색 빼기 · 색마다 따로 · 점 줄이기.
- **Optimize Shape ▸ 직선은 직선만 · 곡선은 점 1~3개** (새 옵션 · VectorGen 물체에는 켜진 채로): 따라 그린 조금 울퉁불퉁한 윤곽도 곧은 부분은 중간 점 없이 하나의 직선, 곡선은 고른 간격의 점 1~3개로. Modify Spline 패널의 Optimize Shape 칸은 없애고 수정자로 통일.
- **Optimize Shape**: 곡선(호)은 가운데 점 1개 · 고른 간격 2개처럼 점을 고르게 두어 원래 곡선을 지키고, 글자처럼 작은 조각은 그 크기에 맞춰 판단 · 새 옵션 **겹친 선 지우기 · 끝점 잇기**.
- **File ▸ Import… / Export…**: 형식 고르는 창 없이 바로 파일 열기 · 저장 창 — 형식은 창의 파일 형식 목록에서 (Export: '선택만').
- **Voxel 모디파이어** (Modifiers ▸ Voxel): 3D 물체를 같은 크기의 박스로 채우기 — 분할 수(긴 변) · 박스 크기 %(틈) · 속 채우기. Source 물체를 Pick하고 박스 모드를 끄면 박스마다 그 물체가 박스 크기에 맞춰 놓여요(소스를 고치면 함께 바뀜).
- **Scale 기즈모 평면**: XY · YZ · ZX 띠를 끌면 두 축을 함께 크기 조절. Modify Poly Edge / Polygon에서 **Shift+Scale** = 새 면을 만들면서 크기 조절(평면에서 줄이면 Inset처럼). 오른쪽 클릭 메뉴: Display를 Transform 위로, 표시 모드(Full · Low Poly · Box · Wire Box)는 ‘표시 모드 ▸’ 하위 메뉴로. Clone · Mirror · RTransform · Rnd Color · Drop Z0 · Delete는 오른쪽 클릭 메뉴에서 빠짐(툴바 · 키보드로 사용).
- **Gravity** (Create ▸ Geometry ▸ Gravity — 장면에 놓는 아이콘): Grid 바닥 위 하드 · 소프트 물체 시뮬레이션. Soft / Hard 목록에 물체를 넣거나(+ Add 후 뷰포트에서 클릭 · 드래그) 목록을 비우면 장면의 모든 물체를 하드로 계산. 하드 프리셋 나무 · 플라스틱 · 강철 · 알루미늄 · 유리 · 돌 · 단단한 고무 · 스티로폼(무게), 소프트 프리셋 젤리 · 고무 · 스펀지 · 쿠션 · 점토 + 부드러움으로 눌림 · 출렁임. 복잡한 물체는 표면을 단순화한 가상 입자로 가볍게 계산, 목록에 없는 물체는 고정 충돌체, 멈추면 결과 유지 · ⟲ 처음으로.
- **Road**(툴바 ▸ Road) — 한국 도로 규칙 도로. 프리셋(2 · 4 · 6 · 8차로, 일방 2, 고속 4 · 6)으로 중앙선(주황 점선)을 그리고 왼쪽 / 오른쪽 차로 수, 차로 폭, 설계속도(차선 점선 3m/5m · 10m/10m), 갓길 · 경계 실선, 버스전용차로(청색), 고속도로(중앙분리대 + 측대 0.5m + 백색 실선)를 설정해요.
- 도로 **중앙선**: 2줄 · 1줄 · 점선 · 실선+점선 · 유턴구역선 · 없음 — 고른 점부터 다음 지정 점까지 구간별로.
- 도로 **교차로**: 가로지르기 · 3거리 · ㄱ자가 자동으로 — 둥근 모서리, 곡선을 따라가는 바깥 실선, 교통섬(연석 15cm) · 빗금 안전지대, 섬 보행선, 횡단보도 · 정지선. 교차로 면은 고른 격자 + 중심 smooth 점이라 높이를 바꿔도 찢어지지 않아요. 횡단보도는 드래그로 이동.
- **구간별 차로**: Refine으로 점을 넣고 구간을 골라 왼쪽 / 오른쪽 차로 추가 · 제거 — 차로 변이 구간만큼 자연스럽게 넓어지고 좁아지며 차선 점선은 좁아지는 곳까지.
- **노면표시**: 직진 · 좌 · 우 · 유턴 · 금지 · 직각을 조합(직진+좌, 좌+유턴 …)하거나 단일 표시(횡단보도 예고, 양보, 비스듬 화살표, 속도). 차로에 마우스 = 미리보기, 클릭 = 차로마다 배치, 놓인 표시 클릭 = 종류 바꾸기 · 드래그 = 이동 · 우클릭 / Delete = 삭제(선택한 표시는 반투명 하늘색).
- **지형 위 도로**: Surface 도구로 지형을 클릭하면 이어진 도로 전체가 한 번에 앉아요(간격 · 관통 방지 · 샘플 간격), 새 도로도 같은 Surface 위에. 선 높이 그대로(고가 · 경사로, 높이 올리기 · 도로 두께)도 가능. 연결된 도로는 함께 수정.
- **횡단보도 그리기**: 도로를 가로질러 두 점 — 줄무늬가 도로에 맞고 양쪽 정지선, 중앙선 · 차선이 끊겨요.
- **Clay+**: 새 브러시 쌓아올리기 · 그리기 · 깎기(Alt = 채우기) · 다듬기 · 층 · 새기기 · 자르기(2열 브러시 바), 스트로크 자유(간격 · 손떨림 보정) · 도장 · 끌어 크기 · 직선, 진행 방향을 따라 도는 알파 6종, 방사 대칭(2~32)과 모든 대칭을 끄는 끄기, 사각 / 올가미 마스크와 넓히기 · 좁히기 · 흐리게 · 선명하게 · 오목한 곳, 조형 레이어(세기 0~300%, 장면에 저장), 전체 부드럽게.
- Clay **부드러운 영역**: 브러시 끝에서 안쪽으로 힘이 줄어드는 폭 — 커서에 100% 힘은 하늘색 점선, 줄어드는 곳은 주황 그러데이션.
- Clay **동적 분할**: 조형하며 늘어난 면을 바로 나눠 끌어낸 형태도 고른 밀도로.
- Clay **Detail −**(또는 Alt+클릭)은 나눈 면을 최근 단계부터 다시 합치고, “분할 되돌리기”는 전체에서 한 단계.
- Clay **자르기**: 브러시 원 없이 시작점 클릭 → 점선이 마우스를 따라오고 → 끝점 클릭, 화살표 쪽이 평평하게 잘려요(Alt = 반대쪽, Esc = 취소). 사각 / 올가미 마스크 점선도 다시 보여요.
- Clay 패널: 지금 쓸 수 없는 버튼은 숨겨요(예: 마스크가 없을 때 마스크 편집).
- **FloorGen**: 새 패턴 10종 — 더블 헤링본 · 브릭 · 스택 · 체커보드 · 모자이크 · 샹티이 · 바스켓 위브 · 더블 바스켓 · 베르사유 · 육각형(패턴 아이콘, 패턴에 맞는 판 비율).
- FloorGen이 3ds Max FloorGen과 같은 방식: 평평한 영역을 모두 덮고 구멍 · ㄱ자 · 곡선 외곽 · Segment Plane에서도 판이 깨끗한 한 장으로(불필요한 선 · 점 · 안쪽 벽 없음). 판마다 랜덤 재질 ID, UV 랜덤 켜기/끄기, Rotate ±°, 실제 크기 UV + UV Size, Max Boards, 판 개수 표시.
- **Modify Poly ▸ Polygon Shift+드래그**: 면이 있는 쪽으로 밀면 두께가 없어진 부분은 양쪽 다 지워지고 두께가 있는 면만 남아요(반만 밀면 반 높이 상자, 옆 상자에 닿으면 하나로). 점 합치기 · T자 모서리 잇기 · 뒤집힌 면 바로잡기, 실행 취소 한 번.
- **Claude 3D** (숨겨진 기능: JOYCG 3D 로고를 휠 버튼으로 클릭): 이미지나 여러 각도 시트를 넣고(프롬프트는 선택) Create — Claude(내 PC에 설치 · 로그인한 Claude Code 또는 Anthropic API 키)가 실제 제작을 고려한 cm 단위 부품 계획을 만들고 JOYCG 3D가 Modify Poly 부품으로 만들어요 (건축 · 인테리어 · 가구 · 제품). 옵션: 부품마다 실제 크기 SmartUV · 재질 · 조명 · GI 렌더, 제품은 모서리 Chamfer 1.5mm 모디파이어(수정 가능), "이전 결과 고치기"로 이어서 수정, 텍스처 폴더를 고르면 Claude가 내 PBR 텍스처 세트를 재질마다 실제 크기로 적용.
- **Sun 하늘(Sky)**: Sun 조명을 만들면 Environment가 태양 고도에 따라 색이 바뀌는 하늘이 돼요(파란 낮 · 따뜻한 낮은 해 · 노을 · 밤, 해 빛무리). GI 렌더의 빛 · 배경과 뷰포트 배경에 쓰이고, HDRI를 불러오면 HDRI가 우선이에요. GI 렌더 ▸ 환경 · HDRI에서 켜고 끄기.
- Claude 3D **종류별 조명**: 제품 · 가구 · 소품은 제품 사진 스튜디오(이음새 없는 스윕 배경 바닥 + 물체를 향한 키 · 필 · 림 · 탑 소프트박스), 인테리어는 계획의 실내 · 외부 조명을 그대로(없으면 외부 Sun + Sky), 건축은 Sun + Sky 또는 HDRI로 렌더. 링 · 휜 파이프는 점이 모두 이어진 하나의 관으로 만들고 UV를 길이 방향으로 곧게 펴요.
- **SmartUV 모디파이어** (Modifiers ▸ SmartUV, 모든 3D 물체에 사용 · 올리면 UV 에디터 자동 열림): 뷰포트나 UV 에디터에서 점 · 엣지 · 면 · Element 선택, 엣지에 Seam 지정(지정 / 해제, 각도 · 재질 ID로 Auto Seam, UV 경계→Seam, 주황 Seam 선) 후 **Pelt** — LSCM 펼치기 · 자동 ARAP Relax · 같은 Texel 크기 · 바로 선 방향 · 배치까지 한 번에. 닫힌 곳 · 통 모양은 자동으로 자르고, 늘어나지 않게 붙는 섬은 **자동 Stitch** (직접 지정한 Seam은 그대로).
- **Modify Poly 선택이 위 모디파이어로 전달** (3ds Max처럼): 고른 점 · 엣지 · 면에만 적용 — 예: 고른 면에만 Noise, 고른 엣지로 SmartUV Pelt.
- **Modify Poly ▸ Edge ▸ Hard**: 스무딩 그룹이 서로 다른 면 사이 엣지를 한 번에 선택.
- SmartUV 매핑: **Quick Peel** · Flatten · Planar · Relax · Rectify(사각 격자를 반듯한 직사각형으로) · Stitch · **Loop UV**(엣지 하나를 고르면 그 루프의 면들을 직선으로) · **Split UV**(FloorGen 판 같은 반복 물체: 평평한 면을 각각 펼쳐 길이 방향을 가로 / 세로로, 일정 간격 줄 맞춤으로 정사각 영역에).
- SmartUV **Arrange**: Pack · Pack Together · Texel 맞추기 · 방향 맞추기(자동 / 가로 / 세로 / 월드 위쪽) · 같은 섬 겹치기 · 랜덤 배치 · 간격 · 90° 회전 선택 · 실제 크기 UV.
- SmartUV **물체 위 텍스처**: 이동 · 회전 · 크기 · 뒤집기 버튼, **엣지 기준 정렬**(고른 엣지를 텍스처 가로 / 세로에), 월드 위쪽, 🖐 물체 위에서 텍스처 직접 끌기(Shift = 회전, Ctrl = 크기).
- SmartUV **UV 에디터**: 뷰포트와 같은 Vertex · Edge · Polygon · Element(Seam으로 나뉜 섬, 더블클릭) 선택, Seam 지정 / 해제, 박스 선택, 드래그 이동, 회전 / 뒤집기 / 정렬 U·V / 엣지→가로 / Stitch / Relax / Pack, 확대 · 이동 + 번호 **체커 맵**으로 늘어남 · 방향 확인.
- SmartUV **Cut**: 선택한 엣지 또는 선택한 면의 경계 엣지를 따라 UV를 잘라 분리 (자리는 그대로, 따로 움직이는 섬). **면을 선택하고 Stitch**하면 그 경계 엣지에 맞닿은 섬들이 회전 · 크기 · 위치를 맞춰 자동으로 이어붙어요.
- SmartUV 에디터 **정렬 아이콘**: 왼쪽 · 가로 가운데 · 오른쪽 · 위 · 세로 가운데 · 아래 · 가운데 — UV 모양은 그대로 섬을 통째로, 여러 섬은 서로, 섬 하나는 0–1 영역 기준.
- SmartUV 에디터 **변환 상자**: UV를 선택하면 모서리 · 변 핸들로 크기(Shift = 비율 유지, Alt = 가운데 기준), 위 핸들로 회전(Shift = 15°). 엣지 기준 정렬용으로 고른 엣지는 뷰포트에 굵은 빨간 선으로 보여요.
- **Modify Poly ▸ Vertex ▸ Vertex Clean**: 선택한 점 중 직선 엣지 위에 다른 엣지 연결 없이 놓인 점(모서리 중간에 남은 점)을 지워요 — 모양은 그대로.
- 조형 · 편집 중에도 오른쪽 패널의 스크롤 위치가 그대로 유지돼요(브러시마다 아래로 밀리던 문제 수정).
- 도움말: Road · SmartUV · Claude 3D 장 추가, Clay 1.5 · FloorGen · Shift+드래그 설명.

## v1.4 — 2026-11

### English
- Feature guide (Help) updated for 1.4: new pages for Instances · Proxy · Group, Selection tools, Clay Modeling · Quad Remesh, Cloth and the Node Material Editor, new pictures, and the 1.4 material / camera / animation features.
- Dot Select works on every selected part at once (each pair of neighbouring polygons / vertices sets its own direction).
- View Select: the View Angle spinner updates the selection live while dragging.
- GI: with “Environment light off” the HDRI background stays visible (it no longer goes black).
- Material Coating: clear glossy coat layer with overall amount %, coat colour and gloss roughness (viewport + GI).
- Metal presets (Gold, Silver, Copper …) now put their base colour into Diffuse; change the Diffuse colour to tint the metal.
- Modify Poly › Polygon: View Select — selects polygons facing the current view within the given angle (Ctrl = add, Alt = remove).
- Smoothing Groups: double-click a group number to select its faces (Ctrl = add).
- Right-click a Geometry create button for continuous create (∞): the command stays active and does not switch to Modify. Left-click or right-click again to leave it.
- Closing the Node Material Editor now closes the material editor completely (no fallback to the classic editor).
- Creating a geometry object ends the create command and switches to the Modify panel automatically.
- Distance map objects: an editable list — ＋ Add selected, − Remove selected, ✕ per object, Clear (empty = every object)
- Node Material Editor: opening it closes the floating classic material editor (its options appear docked on the right); materials of the selected objects show a red bar before the name
- Node Material Editor: Dirt / Distance maps can also plug into the material Diffuse input; Distance objects: Selection · Add sel. · Remove sel. · All; a texture button next to each Near / Far (Outer / Inner) colour; scene objects can be deleted (Delete) while the node editor is open
- Node Material Editor: materials used by the selected objects get a red outline on their name bar (and a red mark in the scene material list)
- **Dirt** and **Distance** are now map nodes in the Node Material Editor map list (connect to the material Dirt / Distance inputs; textures plug into their outer · inner / near · far inputs); Distance can use only chosen objects (checkbox list, “Use selection”, empty = all); the classic material editor keeps SSS. Node material previews fit the square exactly. Gradient: the colour picker stays open while you pick
- **Node Material Editor** update: drag materials and maps from the left list onto the canvas, tabs for separate views (＋ adds a tab, double-click renames, right-click deletes), the right panel shows the full material options (Preset, Light, Reflection, Bump, Opacity, Color Correct, Mapping, Dirt · Distance · SSS …) and map options (Noise / Gradient / Cell settings right away), connected maps show a thumbnail on the material input, square node previews, resizable window; the left list shows Physical Material, new maps, scene maps and scene materials with preview spheres
- **Node Material Editor** (Render ▸ Node Material Editor…, Shift+M, or the “Nodes” button in the material editor): a Slate-style node view of the same materials — material nodes with Diffuse · Roughness · Bump · Normal · Opacity · Displacement · Dirt · Distance inputs, Bitmap / Noise / Gradient / Cell Pattern map nodes; drag a map output to an input to connect (one map can feed several inputs), drag it away to disconnect, properties on the right; the classic editor stays and both stay in sync
- **Procedural textures** (right-click any texture icon in the material editor): **Noise** (Perlin, turbulence, ridged, marble), **Gradient** (linear / radial, click the bar to add colours, drag to move, mirror, invert, whole-object Diffuse gradient) and **Cell Pattern** (Voronoi, stones, cracks, bricks, tiles, hexagons, dots, checker, stripes with edge width and softness); seamless, live while editing
- **Dirt map**: outer (convex) and inner (concave) edges get their own colour or texture within a radius, with softness and edge angle; **Distance map**: colour or texture near other objects (default red) and elsewhere (default white), with softness — both in the viewport and the GI render
- **SSS** material option: light soaks into the surface (amount, depth, scatter colour) in the GI render, soft glow in the viewport
- Create panel: the Keyboard Entry rollout is removed
- **Camera Type**: Perspective or Orthographic (parallel projection without perspective distortion) in the camera's Modify panel; the camera view, picking and GI render follow the type
- **Camera Clipping**: Enable + Near / Far (scene units) — everything closer than Near or farther than Far is cut away in the camera view and in the GI render (e.g. look into a room through its wall); Show in viewport draws the clip planes on the camera
- **Displacement** (Material Editor ▸ Bump · Normal): link a grey height texture and set Displacement (scene units, + or −), Mid level (grey that stays put; brighter goes out, darker goes in) and Detail (subdivision size, 0 = automatic); the surface is really subdivided and moved in the viewport and in the GI render
- **Cloth ▸ Freeze transform**: “Transform Frozen” puts the gizmo on the frozen part — move (W), rotate (E) or scale (R) it and the cloth follows in the simulation (it starts by itself); Reset Transform puts it back. **Link to** another object: the frozen part follows that object's move, rotation and scale (each can be switched off), also while the object is animated or moved later
- **SmartGrid**: the Create panel option “Build on surfaces” (formerly AutoGrid) is now called SmartGrid
- **Group menu**: Group (Ctrl+G) puts the selection into a group — clicking any member selects the whole group; Open lets you pick and edit objects inside (pink bounding box), Close closes it again, Add adds selected objects to the open group (or click a group to add them to), Detach takes objects out of an open group, Explode (Ctrl+Shift+G) ungroups. Hotkeys can be set in the Hotkey Editor; the Modify panel shows the group name (rename), Open/Close and Explode. Cloning a whole group makes a new group
- **Select Similar** (right-click, hotkey assignable): objects with the same vertex count and structure, whatever their size or rotation; in Modify Poly it selects vertices (same valence · edge length), edges / borders (same length · angle), polygons (same sides · area · perimeter) and elements (same face count · area)
- **Dot Select** (Modify Poly ▸ Similar · Dot Select): selects every N-th along a line, skipping the Dot value — vertices and polygons follow the direction of the last two selected, edges follow the edge loop
- **Compact panels**: the long descriptions in the command panel are hidden — hover the ⓘ next to a rollout title to read them, buttons show only a short hint (e.g. Add Objects ▸ + Add “Register scene objects”, Delete “Delete checked items”) (Settings ▸ Always show panel descriptions brings them back)
- **Instances**: Clone (Quad menu / Shift+drag) makes instances by default — copies share the shape, parameters and modifiers and one geometry in memory, so editing one changes all; lights clone as instances too (power, colour … change together). Settings ▸ Clone mode switches between Instance and Copy. Quad menu ▸ **Make Instance** links selected objects with the same shape (Modify Poly meshes are matched even when moved / rotated / scaled into the mesh — the transform is moved onto the object), **Make Unique** splits one off again; the Modify panel shows the instance count. Files and undo steps store an instance's shape only once
- **Display modes** Full / Low Poly / Box / Wire Box (Quad menu, Modify panel buttons, Shift+B = Wire Box): apply to a whole instance group, stay through modifier edits and are used by Scatter; rendering and export always use the full object
- **Scatter instancing**: Scatter draws its objects as GPU instances of one source (no merged copy, no 600k face limit); GI render, export and To Modify Poly still get the full merged mesh. Turn it off with “Instanced display” in Modify
- **Proxy**: Quad menu ▸ Save as Proxy… writes the object to a .s3dproxy file and the scene stores only a light, shape-keeping proxy mesh (instances share it). Display **Full** shows the real object (with its edges, also used by GI render) from this PC's proxy cache — on another PC use “Link original file”; **Low** shows the proxy. Load Proxy Original… turns it back into the full object, Import Proxy File… adds a proxy file to the scene
- **Low Poly** display and proxies use quadric edge-collapse simplification, so faces and silhouettes keep their shape
- **Layers**: new lights go to a **Lights** layer and cameras to a **Cameras** layer automatically (created when needed); objects you move to another layer stay there
- **Big scenes**: undo keeps the newest steps within about 600 MB (it used to keep 80 full scene copies — a 100 MB scene filled the memory after a few edits), no browser autosave copy for scenes over 4 MB, a scene file is parsed once when opened, shape-key snapshots are only taken for keyed objects / REC; the desktop app may use up to 8 GB for the scene
- **Fast navigation** in heavy scenes (over 400k triangles): while orbiting, panning or zooming the edge lines are hidden and the view draws at a lower resolution, then returns to full quality as soon as the view stops
- **Box display** (Shift+B, Quad menu): selected objects are drawn as their bounding box (still selectable, kept in the file); Shift+B again shows the real shape
- **Settings ▸ Scene units** (m / cm / mm): length values in the command panel (object parameters, modifiers, Cloth …) and the transform X / Y / Z boxes show and accept the chosen unit (label shows the unit); the grid follows — 1 m / 10 cm / 10 mm — and the status bar shows Grid in that unit; the choice is remembered (internally the scene stays in cm, so files and exports are unchanged)
- AI Render: edit marks (✎) on a result / image-to-edit node connected to an image generator are applied automatically — no prompt needed; the photo preset and composition lock no longer tell the model to keep everything as it is when marks are present, and every mark (lines, arrows, text) is removed from the result
- AI Render ▸ Image generator: **1–4 images per run** (count menu beside the ratio); each image becomes its own result node (v1, v2 …)
- AI Render node graph label 1.4; the version is shown next to the app name (menu bar and window title)
- **Clay Modeling** (toolbar ▸ Clay): brush bar on the left (Clay, Inflate, Smooth, Move, Flatten, Crease, Pinch, Mask, Detail — keys 1–9), settings in Modify (add/subtract, size, strength, falloff, XYZ symmetry, front only, pen pressure, mask invert/clear, subdivide / smooth subdivide); any object is converted to Modify Poly; live viewport update while sculpting; Shift = Smooth, Ctrl = Mask, Alt = invert, [ ] size, X symmetry, Esc
- **Quad Remesh ▸ AutoRemesher 1.2.0** (desktop app): Clay Modeling ▸ Quad Remesh and the Quad Remesh modifier run the AutoRemesher engine on this PC (target faces, curvature adaptivity, sharp edge angle, direction adaptivity); built-in field remesher as the other engine and in the browser
- Version 1.4

### 한국어
- 기능 가이드(도움말) 1.4 업데이트: Instance · Proxy · Group, 선택 도구, Clay Modeling · Quad Remesh, Cloth, 노드 재질 편집기 페이지 추가, 새 그림, 1.4 재질 · 카메라 · 애니메이션 기능 설명.
- Dot Select: 여러 곳이 선택돼 있어도 선택된 부분마다 모두 적용 (이웃한 폴리곤 · 점 2개씩이 각자의 방향).
- View Select: View Angle 값을 드래그하면 선택이 바로 바뀌어 보임.
- GI: '환경광 끄기'를 켜도 배경 HDRI는 보이게 (검게 나오지 않음).
- 재질 코팅(Coating): 표면 위 투명 광택층 — 전체 적용 %, 코팅 색상, 광택 Roughness 조절 (뷰포트 + GI).
- 금속 프리셋(Gold · Silver · Copper …)을 고르면 기본 색이 Diffuse에 들어가고, Diffuse 색을 바꾸면 금속 색이 바뀝니다.
- Modify Poly › Polygon: View Select — 현재 뷰를 향하는 폴리곤을 입력 각도 범위 안에서 선택 (Ctrl = 추가, Alt = 빼기).
- Smoothing Groups: 그룹 번호를 더블클릭하면 그 그룹의 면이 선택됩니다 (Ctrl = 추가).
- Geometry 만들기 버튼을 오른쪽 클릭하면 연속 만들기(∞): Modify로 넘어가지 않고 같은 물체를 계속 만듭니다. 다시 오른쪽 클릭하거나 다른 버튼을 왼쪽 클릭하면 해제됩니다.
- 노드 재질 편집기를 닫으면 기본 재질 편집기로 돌아가지 않고 재질 편집기가 완전히 닫힙니다.
- Geometry에서 물체를 만들면 만들기 명령이 끝나고 자동으로 Modify 패널로 이동합니다.
- Distance 맵 기준 물체: 편집 목록 — ＋ 선택 물체 추가, − 선택 물체 삭제, 항목별 ✕, 비우기(비우면 모든 물체 기준)
- Node Material Editor: 열면 떠 있던 기본 재질 편집기는 자동으로 닫힘(옵션은 오른쪽에 붙어서 표시), 선택한 물체의 재질은 노드 이름 앞에 빨간 막대
- Node Material Editor: Dirt · Distance 맵을 재질의 Diffuse 입력에도 연결 가능, Distance 기준 물체 ‘선택만 · 선택 추가 · 선택 빼기 · 모두’, 가까운 곳 · 먼 곳(바깥 · 안쪽) 색 옆에 텍스처 버튼, 노드 창이 떠 있어도 장면 물체 Delete로 삭제 가능
- Node Material Editor: 선택한 물체에 적용된 재질은 노드 이름 막대에 빨간 테두리(장면의 재질 목록에도 빨간 표시)
- **Dirt** · **Distance**를 Node Material Editor의 맵 목록으로 이동(재질의 Dirt · Distance 입력에 연결, 바깥 · 안쪽 / 가까운 곳 · 먼 곳 입력에 텍스처 연결), Distance는 기준 물체 선택 가능(체크 목록 · ‘선택한 물체로’ · 비우면 전체); 기본 재질 편집기에는 SSS만 남김. 노드 재질 샘플이 정사각형에 딱 맞게. Gradient 색 선택 창이 고르는 동안 꺼지지 않게
- **Node Material Editor** 개선: 왼쪽 목록의 재질 · 맵을 드래그해서 추가, 탭으로 화면 구분(＋ = 새 탭, 더블클릭 = 이름, 우클릭 = 삭제), 오른쪽에 기본 재질 옵션 전체(Preset · Light · Reflection · Bump · Opacity · Color Correct · Mapping · Dirt · Distance · SSS 등)와 맵 옵션(Noise · Gradient · Cell 설정 바로 표시), 연결된 맵은 재질 입력 오른쪽에 썸네일, 노드 샘플 정사각형, 창 크기 조절; 왼쪽 목록은 Physical Material · 맵 만들기 · 장면의 맵 · 장면의 재질(샘플구)
- **Node Material Editor**(Render ▸ Node Material Editor…, Shift+M, 재질 편집기의 ‘노드’ 버튼): Slate처럼 같은 재질을 노드로 — 재질 노드(Diffuse · Roughness · Bump · Normal · Opacity · Displacement · Dirt · Distance 입력), Bitmap / Noise / Gradient / Cell Pattern 맵 노드; 맵 출력을 입력으로 드래그하면 연결(한 맵을 여러 곳에), 끌어내면 해제, 오른쪽에 속성; 기본 편집기는 그대로이고 서로 함께 바뀜
- **절차 텍스처**(재질 편집기의 텍스처 아이콘 우클릭): **Noise**(Perlin · Turbulence · Ridged · Marble), **Gradient**(직선 / 원형, 막대 클릭으로 색 추가 · 드래그로 위치, 왕복 · 반전, Diffuse 옆 물체 전체 Gradient 포함), **Cell Pattern**(Voronoi · 돌 · 갈라짐 · 벽돌 · 타일 · 육각형 · 점 · 체커 · 줄무늬, 경계 두께 · 부드럽기); 끊김 없이 반복, 편집하면 바로 반영
- **Dirt map**: 바깥(볼록) · 안쪽(오목) 모서리에서 Radius 안쪽을 각각 색 / 텍스처로(부드럽기 · 모서리 각도); **Distance map**: 다른 물체와 가까운 곳(기본 빨강)과 먼 곳(기본 흰색)을 색 / 텍스처로, 부드럽기 — 뷰포트와 GI 렌더 모두
- **SSS** 재질 옵션: 빛이 표면 안으로 스며드는 표현(양 · 깊이 · 산란 색) — GI 렌더, 뷰포트는 부드러운 광택
- 만들기 패널의 Keyboard Entry 롤아웃 삭제
- **Camera Type**: 카메라 Modify 패널에서 Perspective / Orthographic(원근 왜곡 없는 평행 투영) 선택 — 카메라 뷰 · 선택 · GI 렌더가 함께 따름
- **Camera Clipping**: Enable + Near / Far(장면 단위) — Near보다 가깝거나 Far보다 먼 부분은 카메라 뷰와 GI 렌더에서 잘라서 보여줌(벽 너머 실내 보기 등), Show in viewport로 카메라에 클리핑 면 표시
- **Displacement**(재질 편집기 ▸ Bump · Normal): 흑백 높이 텍스처를 연결하고 Displacement(장면 단위, + / −), Mid level(움직이지 않는 회색 — 밝으면 +, 어두우면 −), Detail(분할 크기, 0 = 자동) 설정 — 뷰포트와 GI 렌더에서 표면을 실제로 분할해서 밀고 당김
- **Cloth ▸ Freeze 변형**: ‘Freeze 변형’을 누르면 고정된 부분에 기즈모가 생겨 이동(W) · 회전(E) · 크기(R) 조절, 천이 시뮬레이션으로 따라옴(시뮬레이션 자동 시작); ‘변형 초기화’로 원래 위치. **연결 물체**를 고르면 고정 부분이 그 물체의 이동 · 회전 · 크기를 따라감(각각 끄기 가능), 나중에 그 물체를 움직이거나 애니메이션해도 따라감
- **SmartGrid**: 만들기 패널의 ‘표면에 맞춰 만들기’(예전 AutoGrid) 이름을 SmartGrid로 변경
- **Group 메뉴**: Group(Ctrl+G)으로 선택 물체를 하나의 그룹으로 — 그룹의 물체를 클릭하면 그룹 전체 선택; Open은 그룹 안의 물체를 따로 선택 · 수정(분홍 바운딩 박스), Close로 다시 닫기, Add는 선택 물체를 열린 그룹에 추가(또는 추가할 그룹을 클릭), Detach는 열린 그룹에서 물체 빼기, Explode(Ctrl+Shift+G)는 그룹 해제. 단축키는 단축키 편집기에서 지정, Modify 패널에 그룹 이름(변경 가능) · Open/Close · Explode 표시. 그룹 전체를 복사하면 새 그룹으로
- **Select Similar**(우클릭 메뉴, 단축키 지정 가능): 점 개수와 구성 규칙이 같은 물체 선택(크기 · 회전 무관); Modify Poly에서는 점(연결 엣지 수 · 엣지 길이), 엣지 · 보더(길이 · 각도), 폴리곤(변 수 · 면적 · 둘레), Element(면 수 · 면적)가 같은 요소 선택
- **Dot Select**(Modify Poly ▸ Similar · Dot Select): Dot 값만큼 건너뛰며 선택 — 점 · 폴리곤은 마지막에 고른 2개의 방향으로, 엣지는 엣지 루프 방향으로
- **간결한 패널**: 명령 패널의 긴 설명은 숨기고 롤아웃 제목 옆 ⓘ에 마우스를 올리면 표시, 버튼에는 짧은 설명만 (예: Add Objects ▸ + Add ‘장면 물체를 등록’, Delete ‘선택 목록 삭제’) (Settings ▸ 패널 설명 항상 보이기로 다시 표시)
- **Instance**: Clone(Quad 메뉴 · Shift+드래그)이 기본으로 Instance — 복사본이 모양 · 파라미터 · Modifier와 메모리의 지오메트리 1개를 함께 써서 하나를 고치면 모두 바뀜; 조명도 Instance로 복사(밝기 · 색 등이 함께 바뀜). Settings ▸ 복사 방식에서 Instance / Copy 선택. Quad 메뉴 ▸ **Instance로 만들기**는 같은 모양의 선택 물체를 연결(Modify Poly는 이동 · 회전 · 크기가 메시에 굳어 있어도 찾아서 그 변형을 물체 Transform으로 옮김), **Instance 해제**로 다시 독립; Modify 패널에 Instance 개수 표시. 파일과 실행 취소 단계에는 Instance 모양을 한 번만 저장
- **표시 방식** Full / Low Poly / Box / Wire Box(Quad 메뉴, Modify 패널 버튼, Shift+B = Wire Box): Instance 그룹 전체에 함께 적용, Modifier를 바꿔도 유지, Scatter에도 적용; 렌더 · 내보내기는 항상 원래 물체로
- **Scatter Instance**: Scatter가 Source 1개를 GPU Instance로 그려서 합친 복사본이 없음(60만 면 제한 없음); GI 렌더 · 내보내기 · To Modify Poly는 그대로 전체 메시 사용. Modify의 ‘Instance 표시’로 끄기 가능
- **Proxy**: Quad 메뉴 ▸ Proxy로 저장…은 물체를 .s3dproxy 파일로 저장하고 장면에는 형태를 살린 가벼운 Proxy 메시만 저장(Instance끼리 공유). 표시 **Full** = 이 PC의 Proxy 캐시에서 원래 모양을 엣지까지 그대로 표시(GI 렌더도 원래 모양), 다른 PC에서는 ‘원본 파일 연결’; **Low** = Proxy 메시. Proxy 원본 불러오기…로 원래 물체로 되돌리기, Proxy 파일 불러오기…로 Proxy 파일을 장면에 추가
- **Low Poly** 표시와 Proxy는 Quadric Edge Collapse 방식으로 줄여서 얼굴 · 실루엣 형태가 유지됨
- **Layer**: 새 조명은 **Lights** Layer, 카메라는 **Cameras** Layer로 자동 분리(없으면 생성); 다른 Layer로 옮긴 물체는 그대로 유지
- **큰 장면**: 실행 취소는 약 600 MB 안에서 최근 단계만 보관 (예전엔 장면 전체 복사본 80개를 보관해서 100 MB 장면은 몇 번 편집하면 메모리가 가득 참), 4 MB가 넘는 장면은 브라우저 자동 저장 복사본을 만들지 않음, 장면 파일은 열 때 한 번만 읽음, 형태 키 스냅샷은 키가 있는 물체 / REC일 때만; 데스크톱 앱은 장면에 최대 8 GB 메모리 사용 가능
- **빠른 뷰 이동**(삼각형 40만 개 이상인 장면): 회전 · 이동 · 확대하는 동안 엣지 선을 숨기고 낮은 해상도로 그린 뒤, 멈추면 바로 원래 품질로
- **Box 표시**(Shift+B, Quad 메뉴): 선택한 물체를 바운딩 박스로 표시 (선택 가능, 파일에도 저장), Shift+B를 다시 누르면 원래 모양
- **Settings ▸ 장면 단위**(m / cm / mm): 명령 패널의 길이 값(물체 파라미터 · 모디파이어 · Cloth …)과 변형 X / Y / Z 입력이 고른 단위로 표시 · 입력됨(라벨에 단위 표시); 그리드도 1 m / 10 cm / 10 mm로 바뀌고 상태 표시줄 Grid가 그 단위로 표시; 선택은 기억됨 (내부는 cm 그대로라 파일 · 내보내기는 같음)
- AI Render: 이미지 생성에 연결된 결과 / 수정할 이미지 노드의 수정 표시(✎)를 자동으로 적용 — 프롬프트가 없어도 됨; 표시가 있으면 사진 연출 · 구도 고정이 '모두 그대로 유지'를 지시하지 않고, 결과에서 표시(선 · 화살표 · 글자)는 모두 지워짐
- AI Render ▸ 이미지 생성: **한 번에 1–4장** (비율 옆 개수 메뉴), 장마다 결과 노드(v1, v2 …)가 생김
- AI Render 노드 표시 1.4, 앱 이름 옆에 버전 표시(메뉴 막대 · 창 제목)
- **Clay Modeling**(툴바 ▸ Clay): 왼쪽 브러시 바(쌓기 · 부풀리기 · 부드럽게 · 당기기 · 평평하게 · 홈 · 모으기 · 마스크 · 부분 분할 — 1–9), 설정은 Modify(더하기/빼기, 크기, 강도, 경계, XYZ 대칭, 앞쪽만, 펜 압력, 마스크 반전/해제, 면 분할 / 매끈하게 분할); 어떤 물체든 Modify Poly로 바꿔 조형, 조형 중 화면 즉시 갱신; Shift = Smooth, Ctrl = 마스크, Alt = 반대로, [ ] 크기, X 대칭, Esc
- **Quad Remesh ▸ AutoRemesher 1.2.0**(데스크톱 앱): Clay Modeling ▸ Quad Remesh와 Quad Remesh 모디파이어가 AutoRemesher 엔진을 이 PC에서 실행(목표 면, 곡률 적응도, 모서리 각도, 면 방향 적응도); 내장 흐름 정렬은 다른 엔진 옵션 · 브라우저용
- 버전 1.4

## v1.3 — 2026-10

### English
- Path3D: closing the section at the path ends is now the **Caps — close the ends** option, off by default (open tube); turn it on for capped ends
- Cloth: sewn cloths share one triangle size — changing Triangle size / Fine / Normal / Keep original mesh on one applies to every cloth sewn to it, so both sides of a seam get the same triangles
- **Modify Poly shape keys** (Modify Poly ▸ Animation): ◆ Shape key stores the mesh at the current frame; between keys vertices move and new faces (Extrude, Bevel …) grow out of the original surface (deleted parts shrink into it); Linear / Smooth / Ease / Step follow the timeline interpolation; REC keys shape edits automatically; delete / clear shape keys
- Modify Poly ▸ Element: Shift+Drag (move) now only copies the selected elements — the copy is selected and moves, no connecting faces
- Cloth: Shift+Space starts / stops the simulation while a Cloth panel is open or simulating (editable in Hotkey Editor; otherwise Shift+Space is still Selection Lock); the whole-object “freeze” checkbox is gone (use element Freeze) — it only shows on old files that had it on
- Fix: Cloth / Quad Remesh no longer fall back to the old shape after rotating an element in Modify Poly below them (the shape check now sees every vertex)
- Cloth **self collision rebuilt**: every cloth point is checked against nearby cloth triangles (not just other points), keeping the side it came from, so folds and stacked cloths stay one **Thickness** apart instead of passing front-through-back; on by default for new Cloth; about the same speed as before
- Cloth: the Vertex · Edge · Border · Polygon · Element picking (icons, Loop, by angle) moved into the Freeze section — **Freeze selected / Unfreeze** act on that selection (or on the Modify Poly selection when nothing is picked); notes removed
- Cloth ▸ **Pin by selection**: pick Vertex · Edge · Border · Polygon · Element on the mesh as it was before Cloth (shown as a guide) — click / Ctrl+click add / Alt+click remove / drag box, double-click an edge = loop, Loop button (edges, two neighbouring vertices or polygons), Border takes the whole rim, Polygon by angle; then Pin selection / Unpin selection (shows how many cloth points will be pinned)
- **Quad Remesh — field-aligned flow**: Quads mode now builds a 4-way direction field (aligned to sharp edges and the surface) and a matching lattice, so quads run in clean rows along the form like AutoRemesher — box 99% regular vertices · ~1° angle error, sphere / cylinder ~95% (before 86–94% · 15–18°); edge rows snap onto sharp edges, folded faces across edges are cut; models with very thin parts automatically use the basic method; the panel shows the method and the share of regular vertices
- Create panel: **SmartGrid** (Build on surfaces) checkbox moved to the top of Objects, above Box; the separate On Surface rollout and its note removed
- **Quad Remesh** modifier (Modify ▸ Quad Remesh): rebuilds the mesh with even, mostly square faces while keeping the shape — modes Quad / Quad-dominant / Triangle, target face count (quick 500 · 1.5k · 5k · 15k), sharp-edge angle (feature edges and corners kept), iterations and smoothing; shows the result face count (quads · tris · vertices), the original count and time
- Cloth sewing keeps going: after each seam the next border A can be picked right away until right-click / Esc (no quad menu pops up).
- Cloth seams close tightly (stiffer iterated seam solve, also after collisions).
- Cloth triangle size down to 0.5 cm; the Fine / Normal buttons use editable values, plus “Keep the original mesh”; particle limit raised to 24,000 per object.
- Cloth pins can be selected and dragged (the cloth follows; the simulation starts if needed); Delete removes the selected pin.
- Cloth: flat parts lying on the floor no longer lose their faces / edge lines after the simulation stops (all cloth triangles stay visible).
- Cloth: while simulating, objects can be selected again (clicks only grab the cloth when its Cloth panel is open; picking uses the moving shape), a floating bar above the viewport shows the simulation with “Select cloth” and ■ Stop, and timeline playback stops the simulation (shape kept).
- Cloth: freeze part of the cloth — Ctrl+Shift+click freezes / unfreezes the clicked cloth piece (any sewn cloth object), or freeze / unfreeze the faces · elements · vertices selected in Modify Poly; frozen parts get no gravity or simulation, stay put and the sewn cloth keeps moving (light-blue dots).
- New Cloth modifier (Add Modifier ▸ Cloth): any scene object (Plane, closed Line, mesh) becomes a cloth pattern; real-time simulation in the viewport with every cloth object together. Fabric presets (cotton, linen, silk, denim, wool, knit, leather, rubber), stretch / bend / weight / damping / friction / thickness, triangle size (re-mesh), gravity, wind + gusts, balloon pressure, floor and scene-object collision, optional cloth-cloth collision, accuracy. Sewing in the Modify panel (click border A → border B, across objects or inside one, Flip / delete), pins with Ctrl+click / Ctrl+Alt+click, pin radius, pin selected Modify Poly vertices, freeze, drag to grab the cloth while simulating, ■ Stop keeps the shape (Undo / To Modify Poly bakes it).
- AI Render ▸ View capture node: 💾 saves the captured video (.webm/.mp4) to a chosen folder through the file dialog, with its own “Videos” bookmarks / ★ start folder.
- Higgsfield (login) generation: real job ids are preferred; if Higgsfield answers with a preset suggestion instead of starting a job it is declined and the request resubmitted; ids that come back as "lookup_failed" are dropped, and if no job was created the server's own answer is shown (an older video is never picked up).
- AI render auto-save (desktop app): the save folder is kept as a path and files are written directly — no save dialog; with no folder set they go to Downloads silently. Browser: folder permission is asked on the Generate click.
- AI Render: after an image is generated, "Video template" keeps the graph and adds a Video node next to the result — the generated image is wired as the first frame and the video ratio follows that image (selected result, or the newest one).
- AI Render window: resize from the left, right and bottom edges and both bottom corners (visible grip); size and position are remembered.
- Object Align: while picking, dashed lines run from the selected objects' pivots to the cursor; over a valid target a + marker, the target name and its outline appear.
- Hierarchy ▸ Adjust Pivot: Center Bottom (pivot to the object's XY center and lowest Z), hotkey Ctrl+Alt+Shift+Z (editable in Hotkey settings).
- Object Align… (Quad menu / Tools menu / hotkey list): pick a target, then per axis X/Y/Z align the current object's − side / Center / + side to the target's − side / Center / + side, World or Local axes, live preview, Apply / OK / Cancel.
- Command panel: no horizontal scrollbar — rows shrink to fit the panel width.
- Spline Clone: Gap accepts negative values (path and area); Corner rollout moved right below Objects.
- New in-app file dialog for Import, Export/Save and Material Editor textures: bookmark folders (☆/★), remove bookmarks, ★ = the folder the dialog always opens first (separate bookmarks for models and textures), thumbnail view for textures, OBJ import automatically brings its .mtl and textures, "System dialog…" fallback.
- Modify Spline ▸ Segment: Shift+Ctrl+Drag copies the segments and connects every vertex to its copy with straight lines.
- Modify Spline ▸ Segment: Shift+Drag copies the selected segments and connects the copy to the original points with lines.
- Modify Spline: Vertex ▸ Connect (join two end points / close / link any two vertices with a new line); Segment ▸ Detach with Copy option.
- Modify Spline ▸ Outline: the width stays even along curves (it used to swell or pinch between vertices on long bends) — the offset side keeps the same vertices as the original; its handles are fitted to the exact offset curve
- Spline Clone Area: a **× count** beside each source — how many of it in a row before the next (e.g. #1 ×2, #2 ×1 → 1·1·2 repeated); Include / Exclude now sit below the sources
- **Spline Clone** — the panel is split into **Path** and **Area** modes. **Area**: fills the inside of a closed spline (XY plane) with the sources in order along X, the row repeated along Y; **Include** / **Exclude** splines add or cut out area; X / Y gap, X shift every other row, count per row / rows (0 = fill), layout rotation, start X / Y, height; pieces crossing the border are cut along the spline with closed cut faces (thick sources stay solid). **Path**: a **Corner** object on every sharp turn — its X axis along the incoming direction, flipped automatically for turns the other way, with Mirror and Rotate
- GI Render: applying a material with a texture while rendering restarts the render so the texture (and its UVs) shows right away; the result image zooms with the mouse wheel around the cursor (up to 1600 %, pixels shown sharp from 300 %), drag = pan, double-click = fit
- GI Render fixes: pressing ▶ Render again after Stop (or after a texture change) no longer leaves the render stopped at 0 samples until the view is moved — the old GPU context closing no longer stops the new render; a texture applied while rendering shows as soon as its image has loaded
- **GI Render**: sizes up to **3840 (4K UHD) · 4096 (4K DCI)**; **Print size A4–A0** at 150 / 300 DPI (the long edge fits the paper, shown as the pixel size; PNG saves the DPI so it prints at that size, with the paper in the file name); large sizes render in more tiles. The render no longer starts by itself when the window opens — press ▶ Render. Background "Dark" removed (an old Dark setting becomes the same dark background colour). New **LUT** (.cube 3D LUT) under Camera · Background with a **Strength %** — applied to the progressive render, the denoised image and the PNG, remembered on this computer
- **Parameter dimensions** (new ⟷ toolbar icon, off by default): making or selecting a Box · Plane · Cylinder · Sphere · QuadSphere · Teapot · Hareubang · Circle · NGon · Rectangle shows a dimension line per direction (extension lines run along the object's X / Y / Z axes) with its parameters (e.g. W:60 / WSeg:1, L:45 / LSeg:1, H:20 / HSeg:1); click a value to type a new one (Tab = next, Enter = apply, Esc = cancel) or scroll on it — the object rebuilds at once (undoable); not for Line, Scatter, Spline Clone or Mask
- **Line drawing**: the rubber segment shows its **length** (cm) and **angle** (grid +X = 0°, counter-clockwise); **Shift** now snaps the angle to the Angle Snap step (default 5°, was horizontal / vertical only); type a number for the length, Tab for the angle, Enter places the vertex
- **Modify Spline ▸ Trim**: hover a piece (shown red) and click — it is deleted up to the nearest crossings on both sides (an end piece up to the line's end); the object's other splines and every other visible shape are cutting edges; curves stay exact
- **Mask object** (Create ▸ Geometry ▸ Mask): select a closed object (Box · Sphere …) and make it a Mask — Include = only the picked objects are cut, Exclude = every object except the picked ones; whatever lies inside the Mask is cut away and the cut is **capped** (solid, not hollow); the cut faces use the **Mask object's material** by default (or the object's own when the Mask has none, or any chosen **cut face material**) and each flat cut face gets its own smoothing group (no shading smears across the corners); pick objects by clicking in the viewport (click again = remove); non-destructive — the objects keep their geometry, the cut shows in the viewport, GI Render and GLB · FBX · OBJ · STL export and follows moves, undo and animation; the Mask itself shows as a see-through orange shell and never renders
- **AI Render 1.3 — node graph** (F10): sources (view capture · GI render image · load image · image to edit · view capture video · reference video), references (material · mood · object · person, each with “which part” and “where”), prompt and image / video generator nodes on a pannable, zoomable canvas; nodes move, resize, select and delete; drag between ports to connect (many references on one input), drop on empty space for a search menu; every run adds a result node (v1, v2…); right panel: AI connection, results gallery with A / B compare, save folder; ✎ edit marks on any image; short prompts get the photographic AI Render direction automatically; the classic panel stays available
- Timeline **◉ Capture**: records the current view at the set ratio · frame count while you orbit / zoom — a video source for the video generator
- **Build on surfaces (AutoGrid)** — creating a 3D object, 2D shape or Line with the mouse over an object's surface aligns it to that face's normal; a 2×2 grid icon aligned to the object's axes shows the face grid and grid Snap snaps to its cells; empty space uses the view grid as before (Create panel ▸ On Surface)
- AI Render nodes: each result node stays linked to the generator that made it; right-click empty canvas = ＋ node menu (no search box)
- AI Render nodes: double-click a node = it and everything linked below it selected; left drag on empty canvas = box select; wheel (middle) drag = pan
- GI Render: objects render in **Wireframe** display too (before, only the selected ones showed — an empty scene when nothing was selected); light and emissive materials now pass through **many layers of glass** (several panes / stacked glass no longer turn black); an object set to **Hide in Render** right behind glass stays hidden through the glass (a hidden front mirror behind a glass pane turned the whole view black)
- Material: **Multi material** — sample ball right-click ▸ Make Multi material (use the current one as #1? how many?) → a numbered list; Modify Poly polygons / elements get a **Material ID** (Set ID · Select ID) and that number's material goes on them — viewport, GI render, GLB · FBX · OBJ; Shell gets an **Edge (thickness) Material ID** (a glass Multi makes #2 a darker, less glossy glass edge automatically — no extra preset button)
- Material: sub-materials made inside a Multi (＋ add, new, the Multi's own) stay inside the Multi's list instead of filling the sample balls; deleting a Multi takes its own sub-materials with it
- Right-click menus open above every window (the sample ball menu was behind the Material Editor)
- Material: **My Materials** — sample ball right-click ▸ Add to My Materials (named, with textures, kept on this computer); the My Materials button beside Reset All shows them as sample balls, double-click adds one to the scene
- Material: **IOR up to 20** — raise it above real glass (1.5) for a stronger surface reflection; the emission section is now **Light** (preset Light = Strength 1)
- Material: **AO** moved to a button beside the Diffuse colour / gradient — a small popover with use · Radius · Strength (the separate AO section is gone)
- Material: **Mirror** metal type and a 거울 / Mirror preset — a sharp silver-backed mirror (Roughness 0)
- View capture video: **Match timeline** (default) records exactly the timeline's start–end frames at its fps (key animation plays along) — the clip is frames ÷ fps long, no more drift; turn it off to set frames · fps (12–60) yourself; the node gets a player (▶ / ❚❚, frame slider, time, ⟲ loop)
- Help (F1 guide + docs): updated for v1.3 — new pictures and steps for AutoGrid, Auto Dim · Drawing, AI Render nodes and the video node / ◉ Capture
- Version 1.3
- **Auto Dim** (Views ▸ Auto Dim) — CAD-style dimensions on 3D objects: ⚡ automatic overall sizes, steps, slope lengths, hole positions, n-Ø hole callouts and centre lines (holes found exactly, also in boolean results); add your own (2-point X / Y / Z / aligned, edge, Ø, angle); click + Delete to remove, double-click to change a value, drag to move; cm / mm with truncated decimals; save the view as PNG / PDF (black · white · as on screen, hidden lines removed)
- Auto Dim rules: overall sizes + big form changes only, baseline dimensions stacked outward from one datum face and kept off the part, repeated forms once + pitch (3×20), R on curved surfaces (smoothing groups) per size (4-R8); 2-point dimensions join the existing dimension line height on that side; Auto Dim in the viewport right-click menu
- Auto Dim placement: each dimension goes to the outside next to the edge / face it measures instead of all below; overlapping ones on a side step outward; hole positions on the hole's own face
- Drawing: a selected dimension gets end handles — drag along the dimension axis with snap (end point · midpoint · centre · quadrant), dimension lines snap into line with each other; three views → an automatic isometric view in the free corner with the key outer sizes
- **Drawing sheet** (📐 Drawing) — drag a box for the front view, drag out of it for aligned projected views (up to 3, KS 3rd angle default · 1st angle option); hidden lines dashed, centre lines chain; right-click → "Create dimensions?" → 2D dimensions per the Auto Dim rules (each size once, holes located where they are circles, n-Ø · n-R); edit / move / delete dimensions; save as PNG · PDF (colour · black & white)
- Auto Dim: dimensions start on the visible faces (no more extension lines from the back face); faceted cylinders / holes without smoothing are recognised as circles — Ø plus centre distances from the outer edges, no facet-corner dimensions
- Boolean cleanup: flat faces cut by a boolean no longer show split lines or stray points — bridge edges around holes are hidden (still shown faintly in sub-object edit), leftover in-line vertices are removed and coplanar pieces merge more reliably
- Auto Dim: dimensions you add (2-point X / Y / Z, aligned, edge) sit at the **same height** as the object's existing dimensions and on the side they already use; a new one on top of an existing one moves out one tier

### 한국어
- Path3D: 단면 끝을 면으로 닫는 것은 **Caps — 단면 끝 닫기** 옵션으로, 기본은 꺼짐(열린 관) — 켜면 끝이 막혀요
- Cloth: 재봉된 천은 삼각형 크기를 함께 써요 — 한쪽에서 삼각형 크기 · 정밀 / 보통 · 원래 메시 그대로를 바꾸면 재봉된 모든 천에 같이 적용돼 이음매 양쪽 삼각형이 같아짐
- **Modify Poly 형태 키** (Modify Poly ▸ 애니메이션): ◆ 형태 키로 지금 프레임의 모양을 저장 — 키 사이에서 점이 움직이고 Extrude · Bevel 같은 새 면은 원래 표면에서 자라나요 (지운 부분은 표면으로 줄어듦); 보간은 타임라인 설정(Linear / Smooth / Ease / Step), REC를 켜면 편집할 때 자동 키, 키 삭제 / 모두 지우기
- Modify Poly ▸ Element: Shift+드래그(이동) = 선택한 요소를 복사만 — 복사본이 선택되어 움직이고 연결 면은 생기지 않음
- Cloth: Cloth 패널이 열려 있거나 시뮬레이션 중일 때 Shift+Space = 시뮬레이션 시작 / 멈춤 (Hotkey Editor에서 변경 가능, 그 외엔 기존처럼 Selection Lock); 물체 전체 '형태 그대로 얼리기' 체크 제거 (요소 Freeze 사용) — 예전 파일에서 켜져 있을 때만 보임
- 수정: Modify Poly에서 요소를 회전한 뒤 Cloth · Quad Remesh가 예전 모양으로 돌아가던 문제 (모든 점을 보고 변경을 확인)
- Cloth **자기 충돌 새로 구현**: 천의 점끼리만이 아니라 점과 주변 천 삼각형을 검사하고 원래 있던 쪽을 유지해서, 주름·겹친 천이 앞뒤로 통과하지 않고 **두께**만큼 떨어져요; 새 Cloth는 기본으로 켜짐, 속도는 이전과 비슷
- Cloth: 점 · 엣지 · 경계 · 폴리곤 · 요소 선택(아이콘, Loop, 각도 선택)을 Freeze 영역으로 이동 — **선택 Freeze / 선택 Freeze 해제**가 그 선택에 적용(선택이 없으면 Modify Poly 선택), 설명 문구 삭제
- Cloth ▸ **선택해서 고정**: Cloth 적용 전 메시를 가이드로 보여주고 점 · 엣지 · 경계 · 폴리곤 · 요소를 선택 — 클릭 / Ctrl+클릭 추가 / Alt+클릭 빼기 / 드래그 영역, 엣지 더블클릭 = Loop, Loop 버튼 (엣지 · 이웃한 점 2개 · 이웃한 폴리곤 2개), 경계는 테두리 전체, 폴리곤은 각도로 선택; 선택 부분 고정 / 핀 해제 (고정될 천 점 개수 표시)
- **Quad Remesh — 흐름 정렬**: 사각형 모드가 날카로운 모서리·표면을 따르는 4방향 흐름장과 격자를 만들어, AutoRemesher처럼 면이 형태를 따라 가지런히 줄지어요 — 박스 규칙 점 99% · 각도 오차 약 1°, 구·원기둥 약 95% (이전 86–94% · 15–18°); 모서리 줄은 날카로운 모서리에 붙고, 모서리를 가로질러 접힌 면은 잘라 정리; 아주 얇은 부분이 있는 모델은 자동으로 기본 방식 사용; 패널에 방식과 규칙 점 비율 표시
- Create 패널: **SmartGrid**(표면에 맞춰 만들기) 체크를 Objects의 Box 위로 이동, 별도 On Surface 항목과 설명 삭제
- **Quad Remesh** 모디파이어 (Modify ▸ Quad Remesh): 형태를 유지하면서 고르고 대부분 사각형인 면으로 메쉬를 다시 만듦 — 사각형 / 사각 위주 / 삼각형 모드, 목표 면 개수 (빠른 선택 500 · 1.5k · 5k · 15k), 날카로운 모서리 각도 (경계·모서리·꼭짓점 유지), 반복·스무딩; 결과 면 개수 (사각 · 삼각 · 점)와 원래 면 개수·계산 시간 표시
- Cloth 재봉 연속 모드: 재봉 하나를 만들면 바로 다음 경계 A를 고를 수 있고 우클릭 · Esc로 끝 (Quad 메뉴 안 뜸).
- Cloth 재봉 경계가 벌어지지 않고 딱 붙도록 (재봉 계산 강화, 충돌 뒤에도 한 번 더).
- Cloth 삼각형 크기 최소 0.5cm, 정밀 · 보통 버튼 값을 수치로 조절, ‘원래 메시 그대로’ 옵션, 물체당 입자 한도 24,000개.
- Cloth 고정핀을 선택해서 드래그로 이동 (천이 따라옴, 필요하면 시뮬레이션 자동 시작), 선택한 핀 Delete로 지우기.
- Cloth: 시뮬레이션을 멈춘 뒤 바닥에 평평하게 닿은 부분의 면 · 선이 사라지던 문제 수정 (천의 모든 삼각형 표시).
- Cloth: 시뮬레이션 중에도 물체 선택 가능 (천 드래그는 Cloth 패널이 열려 있을 때만, 움직이는 천도 클릭으로 선택), 뷰 위에 시뮬레이션 표시줄(‘Cloth 선택’ · ■ 정지), 타임라인 재생하면 시뮬레이션 정지 (형태 저장).
- Cloth: 천 일부 고정(Freeze) — Ctrl+Shift+클릭으로 클릭한 천 조각 고정/해제(재봉된 다른 물체 천도 가능), Modify Poly에서 고른 면 · 요소 · 점 고정/해제, 고정된 부분은 중력 · 시뮬레이션에서 빠지고 그대로 있으며 재봉된 나머지 천만 움직임(하늘색 점).
- 새 Cloth 모디파이어 (Add Modifier ▸ Cloth): 장면의 물체(Plane · 닫힌 Line · 메시)를 그대로 천 패턴으로 사용, 뷰포트에서 모든 천을 함께 실시간 시뮬레이션. 원단 프리셋(면 · 리넨 · 실크 · 데님 · 울 · 니트 · 가죽 · 고무), 늘어남 · 휘어짐 저항 · 무게 · 감쇠 · 마찰 · 두께, 삼각형 크기(재분할), 중력 · 바람 · 흔들림 · 풍선 압력, 바닥 · 장면 물체 충돌, 천끼리 충돌, 계산 정밀도. Modify 패널에서 재봉(경계 A → B 클릭, 다른 물체끼리 · 같은 물체 안, Flip · 삭제), Ctrl+클릭 고정핀 / Ctrl+Alt+클릭 지우기, 핀 반경, Modify Poly 선택 정점 고정, 얼리기, 시뮬레이션 중 드래그로 천 잡기, ■ 정지하면 형태 저장 (Undo · To Modify Poly로 굳히기).
- AI Render ▸ 뷰 캡쳐 노드: 💾 버튼으로 캡쳐 영상(.webm/.mp4)을 원하는 폴더에 저장 — 파일 선택 창에 ‘영상’ 전용 북마크 / ★ 시작 폴더.
- Higgsfield(로그인) 생성: 실제 작업 ID를 우선 사용, 작업 대신 추천 프리셋을 돌려주면 거절하고 다시 요청, ‘lookup_failed’ ID는 빼고, 작업이 만들어지지 않았으면 서버 응답을 그대로 표시 (예전 영상을 가져오지 않음).
- AI 렌더 자동 저장(데스크톱 앱): 저장 폴더를 경로로 기억해 저장 창 없이 바로 저장, 폴더가 없으면 다운로드 폴더에 조용히 저장. 브라우저는 ‘생성’을 누를 때 폴더 권한을 미리 확인.
- AI Render: 이미지 생성 후 ‘영상 템플릿’을 누르면 기존 그래프는 그대로 두고 결과 옆에 영상 생성 노드를 추가 — 생성된 이미지가 첫 프레임으로 자동 연결되고 영상 비율도 그 이미지와 같게 (선택한 결과, 없으면 가장 최근 결과).
- AI Render 창: 왼쪽 · 오른쪽 · 아래 가장자리와 아래 양쪽 모서리로 크기 조절 (보이는 손잡이), 크기 · 위치 기억.
- Object Align: 대상 고르는 동안 선택 물체의 축에서 커서까지 점선이 나오고, 대상 물체 위에서는 + 표시 · 물체 이름 · 외곽 박스가 보임.
- Hierarchy ▸ Adjust Pivot: Center Bottom (축을 물체 가운데 XY · 가장 아랫면 Z로), 단축키 Ctrl+Alt+Shift+Z (단축키 설정에서 변경 가능).
- Object Align… (Quad 메뉴 · Tools 메뉴 · 단축키 목록): 대상 물체를 클릭하고 X/Y/Z 축마다 현재 물체의 −면/Center/+면을 대상의 −면/Center/+면에 맞춤, World/Local 축, 실시간 미리보기, 적용/확인/취소.
- 명령 패널: 좌우 스크롤바 없이 패널 폭에 맞게 정리.
- Spline Clone: Gap에 − 값 사용 가능 (경로·영역), Corner 롤아웃을 Objects 바로 아래로 이동.
- 새 파일 선택 창 (Import · Export/저장 · 재질 편집기 텍스처): 폴더 북마크 추가/지우기, ★ = 창을 열면 항상 먼저 보이는 폴더 (모델·텍스처 북마크 따로), 텍스처 썸네일 보기, OBJ를 고르면 .mtl·텍스처 자동 포함, ‘시스템 창…’으로 기존 창도 사용 가능.
- Modify Spline ▸ Segment: Shift+Ctrl+드래그하면 세그먼트를 복사하면서 모든 점을 복사된 점과 직선으로 연결.
- Modify Spline ▸ Segment: Shift+드래그하면 선택한 세그먼트가 복사되고 원래 점과 선으로 연결.
- Modify Spline: Vertex ▸ Connect(두 끝점 연결·닫기·임의의 두 점을 새 선으로 연결), Segment ▸ Detach(선택 세그먼트 떼어내기, Copy 옵션으로 복사하며 떼어내기).
- Modify Spline ▸ Outline: 곡선에서도 폭이 일정하게(긴 곡선 구간에서 점 사이 두께가 넓어지거나 좁아지던 문제) — 바깥쪽 선은 원래 선과 같은 점만 쓰고, 핸들을 실제 일정 거리 곡선에 맞춰 계산
- Spline Clone 영역: 소스마다 **× 개수** — 다음 소스로 넘어가기 전에 몇 개를 연속으로 놓을지(예: 1번 ×2, 2번 ×1 → 1·1·2 반복); Include · Exclude를 소스 아래로 옮김
- **Spline Clone** — 패널을 **경로(Path)** · **영역(Area)** 모드로 나눔. **영역**: 닫힌 Spline 안쪽(XY 평면)을 소스 순서대로 X로 배열하고 그 줄을 Y로 반복해 채움; **Include** · **Exclude** Spline으로 영역 더하기 · 빼기; X · Y 간격, 줄마다 X 엇갈림, 줄당 개수 · 줄 수(0 = 채움), 배열 회전, 시작 X · Y, 높이; 경계에 걸친 조각은 Spline 모양으로 잘리고 잘린 면이 막힘(두께 있는 소스는 속이 차 있게). **경로**: 꺾이는 점마다 **Corner** 물체 — X축이 들어오는 방향, 반대로 꺾이면 자동으로 뒤집기, Mirror · Rotate
- GI Render: 렌더 중에 텍스처가 있는 재질을 적용하면 렌더를 다시 시작해서 텍스처(UV 포함)가 바로 표시; 결과 이미지를 마우스 휠로 커서 위치 기준 확대/축소(최대 1600%, 300%부터 픽셀 선명하게), 드래그 = 이동, 더블클릭 = 맞춤
- GI Render 수정: 정지 후(또는 텍스처를 바꾼 뒤) ▶ 렌더를 다시 누르면 0 샘플에서 멈춰 뷰를 움직여야 다시 되던 문제 — 이전 GPU 컨텍스트가 닫히는 신호가 새 렌더를 멈추던 것을 막음; 렌더 중에 적용한 텍스처는 이미지가 불러와지는 즉시 반영
- **GI Render**: 크기에 **3840 (4K UHD) · 4096 (4K DCI)** 추가; **인쇄 크기 A4~A0**(150 / 300 DPI, 긴 변을 용지에 맞춤, 픽셀 크기 표시, PNG에 DPI가 저장되어 그 크기로 인쇄 · 파일 이름에 용지 표시), 큰 크기는 타일을 늘려 렌더; 창을 열어도 렌더가 저절로 시작되지 않고 ▶ 렌더를 눌러야 시작; 배경 "어둡게" 삭제(기존 설정은 같은 어두운 배경색으로); 카메라 · 배경 아래 **LUT**(.cube 3D LUT) 불러오기와 **강도 %** — 렌더 · 디노이즈 · PNG에 적용, 이 컴퓨터에 기억
- **치수 표시**(툴바 ⟷ 아이콘, 기본 꺼짐): Box · Plane · Cylinder · Sphere · QuadSphere · Teapot · 하르방 · Circle · NGon · Rectangle을 만들거나 선택하면 방향마다 치수선(지시선은 물체의 X · Y · Z축 방향)과 수치(예: W:60 / WSeg:1, L:45 / LSeg:1, H:20 / HSeg:1) 표시; 수치를 클릭해서 입력(Tab = 다음, Enter = 적용, Esc = 취소)하거나 휠로 조절하면 바로 형태가 바뀜(되돌리기 가능); Line · Scatter · Spline Clone · Mask는 제외
- **Line 그리기**: 그리는 선 옆에 **길이**(cm)와 **각도**(그리드 +X = 0°, 반시계 방향) 표시; **Shift** = Angle Snap 각도(기본 5°)마다 꺾임(전에는 수평/수직만); 숫자를 치면 길이, Tab = 각도, Enter = 그 값으로 점 찍기
- **Modify Spline ▸ Trim**: 지울 부분에 마우스를 올리면 빨갛게 보이고, 클릭하면 양쪽 가장 가까운 교차점까지 지워짐(끝 부분은 선 끝까지); 같은 물체의 다른 선과 화면의 다른 선들이 기준; 곡선 모양 그대로 유지
- **Mask 물체**(Create ▸ Geometry ▸ Mask): 닫힌 물체(Box · Sphere 등)를 선택해 Mask로 — Include = 고른 물체만 잘림, Exclude = 고른 물체만 빼고 모두 잘림; Mask 안에 들어간 부분이 잘려 나가고 잘린 자리는 **막힌 면**(속이 비지 않음); 잘린 면은 기본으로 **Mask 물체의 재질**(없으면 물체 재질) 또는 고른 **잘린 면 재질**로, 평평한 잘린 면은 면마다 다른 스무딩 그룹이라 모서리에 얼룩이 없음; 뷰포트에서 물체를 클릭해 넣고(다시 클릭 = 빼기); 원본은 그대로 — 뷰포트 · GI 렌더 · GLB · FBX · OBJ · STL 내보내기에 적용되고 이동 · 되돌리기 · 애니메이션을 따라감; Mask 자체는 반투명 주황 테두리로 보이고 렌더되지 않음
- **AI Render 1.3 — 노드 그래프**(F10): 소스(뷰 캡처 · GI 렌더 이미지 · 이미지 불러오기 · 수정할 이미지 · 뷰 캡처 영상 · 참고 영상), 참고(재질 · 분위기 · 오브젝트 · 인물 — 참고할 부분 · 적용할 곳), 프롬프트, 이미지 / 영상 생성 노드를 이동 · 확대되는 캔버스에서 연결. 노드 이동 · 크기 조절 · 선택 · 삭제, 포트끼리 끌어 연결(한 입력에 참고 여러 개), 빈 곳에 놓으면 검색 메뉴, 생성할 때마다 결과 노드(v1, v2…). 오른쪽: AI 연결 · 생성 결과 갤러리 A / B 비교 · 저장 폴더. 모든 이미지에 ✎ 수정 표시, 짧은 프롬프트도 AI Render 사진 연출로 자동 보강, 클래식 패널 유지
- 타임라인 **◉ 캡처**: 정해진 비율 · 프레임으로 지금 뷰를 녹화 — 녹화 중에 뷰를 돌리고 확대 · 축소한 움직임이 영상 생성의 소스
- **표면에 맞춰 만들기(AutoGrid)** — 마우스가 물체 표면 위에 있으면 3D 물체 · 2D 도형 · Line을 그 면의 노멀 방향으로, 물체 축에 맞춘 2×2 그리드 아이콘이 면 그리드를 보여 주고 Snap(그리드)은 그 칸에 맞춰요, 빈 곳은 기존처럼 뷰 그리드에 (Create 패널 ▸ On Surface)
- AI Render 노드: 결과 노드가 만든 생성 노드와 선으로 이어져요, 빈 곳 우클릭 = ＋ 노드 메뉴(검색 칸 없음)
- AI Render 노드: 노드 더블클릭 = 그 노드와 아래로 연결된 노드 모두 선택, 빈 곳 왼쪽 드래그 = 선택 상자, 휠 드래그 = 화면 이동
- GI Render: 뷰포트가 **Wireframe**이어도 모든 물체를 렌더(전에는 선택한 물체만 — 선택이 없으면 빈 화면), 조명 · 발광 재질 빛이 **유리 여러 겹**을 끝까지 통과(창유리 여러 장 · 겹친 유리 안쪽이 검게 나오던 문제), 유리 바로 뒤의 **Render에 숨기기** 물체가 유리 너머에서도 숨겨짐(유리 뒤 숨긴 거울에 막혀 화면 전체가 검게 나오던 문제)
- 재질: **Multi 재질** — 샘플구 우클릭 ▸ Multi 재질로 만들기(현재 재질을 1번으로? 몇 개?) → 번호 순서 목록, Modify Poly의 Polygon · Element에 **재질 ID**(ID 설정 · ID로 선택)를 주면 그 번호의 재질이 들어감 — 뷰포트 · GI 렌더 · GLB · FBX · OBJ, Shell에 **측면(두께) 재질 ID** (유리 Multi는 2번을 조금 어둡고 덜 매끈한 유리 측면으로 자동 — Preset 버튼은 없음)
- 재질: Multi 안에서 추가한 재질(＋ 재질 추가 · 새 재질 · Multi가 만든 재질)은 위 샘플구 목록에 따로 생기지 않고 Multi 목록에만, Multi를 지우면 그 재질들도 함께 지움
- 우클릭 메뉴가 항상 창 위에 (샘플구 우클릭 메뉴가 재질 편집기 뒤에 가려지던 문제)
- 재질: **나의 재질** — 샘플구 우클릭 ▸ 내 재질에 추가(이름 · 텍스처 포함, 이 컴퓨터에 저장), 전체 Reset 옆 나의 재질 버튼에서 샘플구로 보고 더블클릭으로 장면에 추가
- 재질: **IOR 20까지** — 실제 유리(1.5)보다 높여 면 반사를 더 강하게, 발광은 **조명**으로 이름 변경(조명 Preset = Strength 1)
- 재질: **AO**를 Diffuse 색 · 그라데이션 옆 버튼으로 — 작은 창에서 사용 · Radius · Strength 조절 (따로 있던 AO 섹션은 없앰)
- 재질: 금속 종류에 **Mirror(거울)** 추가 + 거울 Preset — 은 코팅 거울처럼 선명한 반사(Roughness 0)
- 뷰 캡처 영상: **타임라인과 같게**(기본) — 타임라인 시작~끝 프레임 수와 fps 그대로 정확히 캡처(키 애니메이션도 함께 재생), 영상 길이 = 프레임 ÷ fps로 어긋나지 않음, 끄면 프레임 · fps(12–60) 직접 지정, 노드에 플레이어(▶ / ❚❚ · 프레임 슬라이더 · 시간 · ⟲ 반복)
- 도움말(기능 가이드 + 문서) v1.3 최신화 — AutoGrid, Auto Dim · 도면, AI Render 노드, 영상 노드 · ◉ 캡처의 새 그림과 설명
- 버전 1.3
- **Auto Dim**(Views ▸ Auto Dim) — 3D 물체에 CAD식 치수: ⚡ 자동으로 전체 크기 · 단차 · 경사 길이 · 구멍 위치 · n-Ø 구멍 표기 · 중심선(불리언 결과도 구멍을 정확히 인식), 직접 추가(2점 X / Y / Z / 정렬 · Edge · Ø · 각도), 클릭 + Delete로 삭제 · 더블클릭으로 값 수정 · 드래그로 이동, cm / mm 단위와 소수 버림, PNG / PDF 저장(검은 배경 · 흰 배경 · 화면 그대로, 숨은선 제거)
- Auto Dim 규칙: 전체 크기 + 크게 바뀌는 형태만, 한 기준면에서 바깥쪽으로 단계별 누적 치수(물체 위를 지나지 않게), 반복 형태는 하나 + 피치(3×20), 곡면(스무딩 그룹)은 크기별 R(4-R8), 2점 치수는 그쪽 기존 치수선 높이에 맞춤, 뷰포트 우클릭 메뉴에 Auto Dim
- Auto Dim 배치: 모든 치수를 아래로 몰지 않고 재는 모서리 · 면에 가까운 바깥쪽에, 같은 쪽에서 겹칠 때만 한 단 바깥으로, 구멍 위치는 구멍이 있는 면 위에서
- 도면: 선택한 치수의 끝 핸들을 치수 방향으로 끌어 스냅(끝점 · 중점 · 중심 · 사분점), 치수선끼리 정렬 스냅, 투상도 3개가 되면 빈 곳에 등각 투상도 자동 생성 + 꼭 필요한 외형 치수
- **도면 시트**(📐 도면) — 드래그로 정면도, 정면도에서 끌어내면 정렬된 투상도(최대 3개, KS 3각법 기본 · 1각법 선택), 숨은선 파선 · 중심선 1점 쇄선, 우클릭 → "치수를 생성할까요?" → Auto Dim 규칙의 2D 치수(각 치수 한 번, 구멍은 원으로 보이는 뷰에서 위치, n-Ø · n-R), 치수 수정 · 이동 · 삭제, PNG · PDF 저장(컬러 · 흑백)
- Auto Dim: 치수는 보이는 면에서 시작(뒤쪽 면 기준 보조선 없음), 스무딩 없는 각진 원기둥 · 구멍도 원으로 인식 — 꺾인 점 치수 대신 Ø + 바깥 모서리에서 원 중심까지의 거리
- Boolean 정리: 불리언으로 잘린 평면에 분할선 · 불필요한 점이 보이지 않아요 — 구멍 둘레의 연결 엣지는 숨김 처리(하위 객체 편집 중에는 흐리게 표시), 일직선 위의 남는 점 제거, 같은 평면 조각 병합 강화
- Auto Dim: 직접 추가한 치수(2점 X / Y / Z · 정렬 · Edge)도 기존 치수와 **같은 높이**, 같은 쪽에 놓여요 — 기존 치수와 겹치면 한 단 바깥으로

## v1.2 — 2026-10

### English
- Modify Poly **Vertex Loop** — select a vertex, then Ctrl+double-click the vertex right next to it
- **Command panel icons** — vertical icon tabs on the left of the panel (Create · Modify · Hierarchy · Display · SMART Utils) and quick icons at the bottom: RTransform · Object Edge Align · Rnd Color · Drop Z0; panel slightly narrower
- **PBR materials** — Material Editor presets (Matte · Glossy · Metal · Glass · Light), Roughness · IOR · Specular, metal types with measured reflectance (Gold · Silver · Copper · Aluminum · Chrome · Iron · Brass · Titanium), Opacity · Transmission · Thickness · thin glass, emission (Light), Roughness · Normal · Bump · Opacity maps; kept in GLB export / import
- **GI Render** (Render ▸ GI Render…, F9) — progressive GPU path tracing of the current view: soft shadows, bounced light, reflections, refraction; exposure · bounces · sky light · Safe Frame · PNG save
- **Lights** (Create ▸ Lights) — Rect · Disk · Sphere · Spot with IES files; materials with Light (emission) light the scene too
- Material Editor: rendered previews (checker floor, hidden lights — reflection, roughness, IOR refraction), texture buttons beside Diffuse · Roughness · Bump · Normal · Opacity (🔗 = linked, click to replace / remove), Bump strength
- **Mapping** modifier — Box · **Box Blur** (soft seams, also in the GI render) · Plane (Bend · Segments · Lattice) · Cylinder · Sphere · Spline (ribbon / tube along a picked spline); the material uses its UVs automatically
- GI: Rect · Disk lights can be shown to the camera and / or in reflections; material **GI saturation** tones down colour bleeding
- GI **AI denoise** — Intel Open Image Denoise (WebGPU) cleans the render while keeping shapes, edges and textures (auto at Max Samples, ◐ raw / denoised compare); edge-preserving filter fallback without WebGPU
- GI **Live** — orbiting the view or changing materials, lights, sky or objects updates the render right away; Exposure is instant
- Material Editor: Color Correct · Mapping sections fold (closed by default)
- GI: **Background colour** option (objects keep their lighting, background in the exact colour) · **transparent shadows** for glass / see-through materials (Material ▸ Transparent shadow) · Rect / Disk lights shown to the camera are visible from the back too
- Lights: created on the grid at the mouse, then the height is set with the mouse (like a Box) · Rect / Disk **Spread** angle gathers the light into a beam · glass Transmission no longer rebuilds the panel while adjusting
- GI: **HDRI** environment (.hdr / .exr) with Exposure (EV) · Gamma · Rotation; options regrouped (Render · Environment · Camera / Background)
- Material Editor: Remove / Apply buttons next to the sample sphere; a default-named material takes the object's name when applied
- Material Editor: **🗂 Texture set at once** — pick Diffuse · Normal · Roughness · Bump (Height) · Opacity images together and each goes to its slot by file name · GI saturation is automatic (colourful Diffuse texture → 0.4)
- GI Render button on the toolbar (next to AI) · the render picture no longer overlaps the options
- GI: **Normal and Bump maps now show in the render** (tangents are generated, Bump is baked into the normal map) · ▶ Render always starts clean (GPU memory freed) · fixed a black render after closing and reopening the window or after a lost GPU context · invalid samples (NaN) no longer turn the whole picture black
- Roughness map: the Roughness value locks to the map; click the map icon to adjust it with **Gamma · Exposure · Invert** · Gloss / Glossiness maps are inverted automatically
- **Hide in Render** (View Menu / Display panel) — the object still casts shadows, lights the scene and shows in reflections and refraction, but the GI render camera does not see it
- Material **Gradient Diffuse** — two colours, vertical or horizontal, in the viewport, the sample sphere and the GI render (off = the Diffuse colour)
- Material Light (emission) uses the Diffuse colour · texture · gradient (no separate light colour) and sits right under Preset
- Material Editor: materials of the selected objects are marked with a red line under their slot
- Mapping modifier: **Gizmo** sub-object (stack ▸ Gizmo / key 1 / ✥ Edit Gizmo) — move · rotate · scale the mapping with the viewport gizmo (position / rotate fields removed)
- GI: Bounces now count after the first hit, so glossy reflections show even at Bounces 1 · spinner ▼ arrows work (and step 0.05 on 0–1 values)
- GI: fixed mesh-pattern artifacts after switching a gradient material from Metal to Matte / Glossy (live) · a fully rough surface (Roughness → 1) now reads as matte (specular sheen fades out above 0.7)
- GI: **Environment light off** option — without an HDRI the built-in sky lights the scene; switch it off to light with lights and emissive materials only
- GI Render window resizes from its bottom-right **or top-right** corner — the picture grows, the options stay at the bottom with their width
- Spot (IES) lights get a **Target** — move the target and the light always points at it (Select Target / Free Light / Target 만들기)
- Gradient Diffuse works on flat objects (a Plane runs along Y) and follows a Mapping modifier's U / V
- Mapping / Lattice gizmo wires show only while the modifier is open in Modify
- **Diffuse texture adjustment** — click the Diffuse map icon for **Hue · Tint (colour + strength)** · Saturation · Gamma · Exposure (viewport, sample sphere and GI render; GI saturation follows it) · adjusted Diffuse / Roughness maps now show in the viewport and on the sample sphere for any image size
- Material **AO (Ambient Occlusion)** on the Diffuse — Radius · Strength: corners, gaps and contact areas darken (viewport per vertex, GI render per pixel; re-baked after objects move)
- Material Editor: selecting an object in the scene opens its material right away (slot scrolled into view) · the sample-sphere list can be resized taller / shorter from its bottom edge (remembered)
- **Ctrl+A** in a sub-object level (Modify Poly / Modify Spline) selects every vertex / edge / border / polygon / element of that level; outside a level it selects all objects as before
- **Sun light** (Create ▸ Lights ▸ Sun) — press on the ground below the sun and drag to the Target it shines on · Intensity · Color (Midday · Afternoon · Sunset) · **Sun Size** 0–30° (pink circle at the sun in the viewport; soft shadow edges in the GI render) · N / E / S / W **compass** on the Target (North °)
- Sun **by time** — pick a city (Korea, Japan, China, US, Europe … 27 cities), a date and a **Korea time (KST)**: the sun moves to the real altitude / azimuth seen from the Target, with the city's local time shown (Now · Local noon; off at night)
- **Right-click cancels a running command** — during a Move · Rotate · Scale drag (Shift clone / extrude undone too), a create drag, a live drag (Chamfer …) or a selection box; Esc cancels a transform drag too
- Status bar shows the unit: **Grid = 10 cm** (1 unit = 1 cm; also m / mm for large / small grids)
- FBX import: **Up axis defaults to Y-up** (the file's own up-axis flag was often wrong and models came in lying down) — switch to Z-up in the dialog or with ↻ after import
- AI Render **✎ Edit marks** — draw on a result (pen · arrow · box · circle · text, colour and width) and the clean original is the fixed source (images change only the marked parts, videos start from it) and the marked copy goes along as an Edit reference; no lines or text remain in the result
- Path3D (3D object, no Stretch): copies are placed by the object's **pivot** (Use Pivot is now the default and follows Edit Pivot); the side that touches the path spans a chord with both ends on the spline, so **Spacing is measured where the copies touch the path — exact on curves too**
- **Edit Pivot + Snap**: dragging a gizmo axis slides the pivot along that axis onto the vertex / edge centre under the mouse, including the object's own points
- A spline with Path3D keeps showing its path in **red** under the result (hidden in AI Render captures)
- Path3D on a shape with **several splines** (e.g. under a Clone modifier): every spline gets its own copies / sweep, from its first point to its last, following its own shape
- Path3D **Rotate °** (with 0 · 90 · 180 · 270 buttons): turns every copy / the sweep section around the path axis — e.g. make the copies face down
- **FloorGen patterns** — Straight · **Herringbone** · **Chevron**, picked from icons; each shows only its own options (Row / Random Offset for Straight, Chevron Angle for Chevron); any closed outline is clipped exactly
- Modify Poly **Extrude** keeps a constant thickness at corners (like Shell): with several polygons selected every face moves out exactly the Extrude height, corners no longer shrink along the diagonal
- **Shift+Rotate / Shift+Scale copy** — the same copy options as Shift+Move (fill between / repeat, or just one copy); rotated copies follow the arc around the rotation axis
- **Shade Selected** (right-click ▸ Display, and the display-style menu) — in Wireframe the selected objects stay shaded
- **Physically based glass** — clear surfaces with Fresnel; the Diffuse colour is absorbed inside the object (Beer–Lambert), so thick parts look deeper and edges stay clear · Thickness = colour density · the Glass preset starts clear white · more refraction steps inside glass (no more dark interiors)
- **Thin glass** is now a real thin film (window pane, soap bubble) — light goes straight through with surface reflections only · new **Iridescence** option and **Soap Bubble** preset
- GI: lights set to *Visible in render* now show over a flat Background colour too, and glass shows the background colour through it correctly
- Help (F1 / Help ▸ 기능 가이드) and the picture guides updated for v1.2: toolbar GI button, Material Editor (texture set, map adjustments, AO, glass), GI Render · HDRI · Lights, FloorGen patterns, Ctrl+A / Extrude / Shade Selected, scene file contents
- New app icon (metal cube)

### 한국어
- Modify Poly **점 루프 선택** — 점 하나를 고르고 바로 옆 점을 Ctrl+더블클릭
- **명령 패널 아이콘** — 패널 왼쪽 세로 아이콘 탭(Create · Modify · Hierarchy · Display · SMART Utils), 아래쪽 바로 실행 아이콘: RTransform · Object Edge Align · Rnd Color · Drop Z0 / 패널 폭 약간 줄임
- **PBR 재질** — 재질 편집기 Preset(무광 · 광택 · 금속 · 유리 · 발광), Roughness · IOR · Specular, 실제 반사값 기반 금속 종류(Gold · Silver · Copper · Aluminum · Chrome · Iron · Brass · Titanium), Opacity · 빛 투과 · Thickness · 얇은 유리, 발광(Light), Roughness · Normal · Bump · Opacity 맵 / GLB 내보내기·가져오기에도 유지
- **GI 렌더** (Render ▸ GI Render…, F9) — 지금 뷰를 GPU 패스트레이싱으로 점점 선명하게: 부드러운 그림자 · 간접광 · 반사 · 굴절 / Exposure · Bounces · 하늘 조명 · Safe Frame · PNG 저장
- **조명** (Create ▸ Lights) — Rect · Disk · Sphere · Spot(IES 파일), Light(발광) 재질도 조명으로
- 재질 편집기: 실제 렌더 미리보기(체크 바닥 · 숨은 조명 — 반사 · 거칠기 · IOR 굴절), Diffuse · Roughness · Bump · Normal · Opacity 옆 텍스처 버튼(🔗 = 연결됨, 클릭해서 교체/제거), Bump 세기
- **Mapping** 모디파이어 — Box · **Box Blur**(경계 부드럽게, GI 렌더도) · Plane(Bend · Segments · Lattice) · Cylinder · Sphere · Spline(고른 스플라인을 따라 띠 / 관), 재질이 UV를 자동으로 사용
- GI: Rect · Disk 조명을 카메라 / 반사에 보이게 따로 설정, 재질 **GI 채도**로 색 번짐 줄이기
- GI **AI 디노이즈** — Intel Open Image Denoise(WebGPU)가 형태·모서리·텍스처는 지키고 노이즈만 지워요 (Max Samples에서 자동, ◐ 원본/디노이즈 비교). WebGPU가 없으면 모서리 보존 필터
- GI **실시간 반영(Live)** — 뷰를 돌리거나 재질·조명·하늘·물체를 바꾸면 렌더가 바로 따라와요. Exposure는 즉시
- 재질 편집기: Color Correct · Mapping 접기/펴기 (기본 접힘)
- GI: **배경색** 옵션 (물체 조명은 그대로, 배경만 정확한 색) · 유리·반투명 재질의 **투명 그림자** (재질 ▸ 투명 그림자) · 렌더에 보이는 Rect·Disk 조명은 뒷면도 보임
- 조명: 바닥의 마우스 위치에 만들고 마우스로 높이 지정 (Box처럼) · Rect·Disk **Spread** 각도로 빛을 모으기 · 유리 빛 투과 조절 시 패널이 바뀌던 문제 수정
- GI: **HDRI** 환경(.hdr / .exr) + Exposure(EV) · Gamma · Rotation, 옵션을 렌더 · 환경 · 카메라/배경으로 정리
- 재질 편집기: 재질 제거 / 선택에 적용 버튼을 샘플구 옆으로, 기본 이름 재질은 적용한 물체 이름으로
- 재질 편집기: **🗂 텍스처 세트 한번에** — Diffuse · Normal · Roughness · Bump(Height) · Opacity 이미지를 함께 고르면 파일 이름으로 알맞은 칸에 연결 · GI 채도 자동 (채도 높은 Diffuse 텍스처 → 0.4)
- 툴바에 GI Render 버튼 (AI 옆) · GI 창의 렌더 그림이 옵션을 덮던 문제 수정
- GI: **Normal · Bump 맵이 렌더에 보임** (탄젠트 자동 생성, Bump는 노멀맵으로 합성) · ▶ 렌더는 항상 메모리를 비우고 새로 시작 · 창을 닫았다 다시 열거나 GPU 컨텍스트를 잃은 뒤 검게 나오던 문제 수정 · 잘못된 샘플(NaN)이 그림 전체를 검게 만들지 않음
- Roughness 맵: 연결하면 Roughness 수치는 잠기고, 맵 아이콘을 눌러 **Gamma · Exposure · 반전**으로 조절 · Gloss(Glossiness) 맵은 자동 반전
- **Render에 숨기기** (View Menu / Display 패널) — 그림자 · 빛 · 반사 · 굴절에는 그대로 남고 GI 렌더 화면에서만 안 보임
- 재질 **그라데이션 Diffuse** — 두 색 · 세로 / 가로, 뷰포트 · 샘플구 · GI 렌더 모두 (끄면 Diffuse 색)
- 재질 Light(발광)는 Diffuse 색 · 텍스처 · 그라데이션을 그대로 사용 (따로 정하는 빛 색 없음), Preset 바로 아래로
- 재질 편집기: 선택한 물체의 재질 칸 아래에 빨간 줄 표시
- Mapping 모디파이어: **Gizmo** 하위 객체 (스택 ▸ Gizmo / 숫자키 1 / ✥ Gizmo 편집) — 뷰포트 기즈모로 매핑 이동 · 회전 · 크기 (위치 · Rotate 입력칸 삭제)
- GI: Bounces를 첫 충돌 이후부터 세서 Bounces 1에서도 광택 반사가 보임 · 수치 칸의 ▼ 화살표가 동작 (0~1 값은 0.05 단위)
- GI: 그라데이션 재질을 금속 → 무광/광택으로 바꿀 때 메쉬 무늬가 보이던 문제 수정 · Roughness가 1에 가까우면 반사광이 줄어 완전 무광으로 보임 (0.7부터 서서히)
- GI: **환경광 끄기** 옵션 — HDRI가 없으면 기본 하늘이 장면을 비추는데, 끄면 조명과 발광 재질만으로 렌더
- GI 렌더 창을 오른쪽 아래 **또는 오른쪽 위** 모서리로 크기 조절 — 렌더 그림만 커지고 옵션은 아래에 같은 폭으로 유지
- Spot(IES) 조명에 **Target** — 타깃을 옮기면 조명이 항상 그쪽을 바라봄 (Select Target / Free Light / Target 만들기)
- 그라데이션 Diffuse가 평평한 물체(Plane은 Y 방향)와 Mapping 모디파이어의 U / V를 따라 적용
- Mapping · Lattice 기즈모 선은 Modify에서 그 모디파이어를 열었을 때만 표시
- **Diffuse 텍스처 조절** — Diffuse 맵 아이콘에서 **Hue · Tint(색 + 강도)** · Saturation · Gamma · Exposure (뷰포트 · 샘플구 · GI 렌더에 적용, 자동 GI 채도도 따라감) · 큰 이미지에서도 조절된 Diffuse / Roughness 맵이 뷰포트와 샘플구에 바로 보임
- 재질 **AO (Ambient Occlusion)** — Diffuse에 적용, Radius · Strength: 모서리 · 틈 · 맞닿은 곳이 어두워짐 (뷰포트는 꼭짓점 단위, GI 렌더는 픽셀 단위 · 물체를 옮기면 다시 계산)
- 재질 편집기: 장면에서 물체를 선택하면 그 재질이 바로 열림(샘플 위치로 스크롤) · 샘플구 목록 영역을 아래 모서리로 늘리고 줄일 수 있음(기억됨)
- 서브 레벨(Modify Poly / Modify Spline)에서 **Ctrl+A** = 그 레벨의 점 · 엣지 · 보더 · 면 · 엘리먼트 모두 선택, 레벨이 아니면 지금처럼 장면의 물체 모두 선택
- **Sun 조명** (Create ▸ Lights ▸ Sun) — 바닥에서 태양 아래 지점을 누르고 비출 Target까지 드래그 · Intensity · Color(한낮 · 오후 · 노을) · **Sun Size** 0–30°(뷰포트에서 태양에 분홍 원으로 크기 표시, GI 렌더에서 부드러운 그림자) · Target에 동서남북 **나침반**(North °)
- Sun **시간 위치** — 나라·도시(한국 · 일본 · 중국 · 미국 · 유럽 등 27곳) · 날짜 · **한국 시간(KST)**을 고르면 Target에서 본 실제 태양 고도 · 방위로 옮기고 현지 시간도 보여 줘요 (지금 · 현지 정오, 밤이면 꺼짐)
- **명령 실행 중 우클릭 = 취소** — 이동 · 회전 · 크기 드래그(Shift 복사 · 돌출도 되돌림), 만들기 드래그, 라이브 드래그(Chamfer 등), 선택 박스 중에 / 변형 드래그 중 Esc도 취소
- 상태 표시줄에 단위 표시: **Grid = 10 cm** (1 단위 = 1 cm, 큰 격자는 m · 작은 격자는 mm도 함께)
- FBX 가져오기: **위쪽 축 기본값 = Y-up** (파일 정보가 틀려 눕혀져 들어오는 경우가 있어서) — 대화상자 또는 가져온 뒤 ↻ 버튼으로 Z-up 전환
- AI Render **✎ 수정 표시** — 결과 위에 펜 · 화살표 · 사각형 · 원 · 텍스트(색상 · 두께)로 고칠 곳을 표시해 깨끗한 원본이 고정 소스(이미지는 표시한 곳만 고침, 영상은 원본이 시작 화면), 표시된 그림은 '수정' 참고 이미지로 함께 전송 — 결과에 선·글자는 남지 않아요
- Path3D(3D 물체, Stretch 끔): 물체의 **피벗 기준**으로 배치(Use Pivot 기본 켜짐, Edit Pivot 반영) — 선에 닿는 변의 양 끝이 선 위에 놓여 **곡선에서도 닿는 부분끼리 Spacing 간격이 정확**해요
- **Edit Pivot + Snap**: 기즈모 축을 잡고 끌면 마우스 아래의 점 · 엣지 중앙으로 그 축 방향만 움직여 붙어요 (물체 자신의 점도 대상)
- Path3D가 적용된 스플라인도 경로 선이 결과 아래에 **빨간색**으로 계속 보여요 (AI Render 캡처에서는 숨김)
- Path3D에 **여러 개의 스플라인**(Clone 모디파이어 등): 스플라인마다 첫 점에서 끝 점까지 그 형태를 따라 각각 배치 · 스윕돼요
- Path3D **Rotate °**(0 · 90 · 180 · 270 버튼): 경로 축을 기준으로 모든 복사본 · 스윕 단면을 돌려요 — 예: 아래를 바라보게
- **FloorGen 패턴** — 일자 · **헤링본** · **쉐브런**을 아이콘으로 선택, 고른 패턴의 옵션만 표시 (일자: Row / Random Offset, 쉐브런: Chevron Angle) · 어떤 닫힌 외곽선이든 정확히 잘라 깔림
- Modify Poly **Extrude**가 모서리에서도 같은 두께 (Shell처럼): 여러 면을 선택해도 모든 면이 정확히 Extrude 높이만큼 나와서 모서리만 얇아지지 않음
- **Shift+회전 / Shift+크기 복사** — Shift+이동과 같은 복사 옵션(사이에 채우기 / 같은 간격으로 더, 또는 1개만) · 회전 복사는 회전축을 따라 원형으로 배치
- **Shade Selected** (우클릭 ▸ Display, 화면 표시 메뉴) — Wireframe 모드에서도 선택한 물체는 면(쉐이딩)으로 표시
- **물리 기반 유리** — 면은 맑게(Fresnel 반사), Diffuse 색은 물체 속에서 흡수(Beer–Lambert): 두꺼운 곳은 진하고 가장자리는 맑게 · Thickness = 색 농도 · 유리 Preset은 맑은 흰색으로 시작 · 유리 속 굴절 횟수 증가 (속이 검게 보이던 문제 해결)
- **얇은 유리**가 진짜 얇은 막(창유리 · 비눗방울)으로 — 빛이 휘지 않고 곧게 지나며 면 반사만 · **무지개 막(Iridescence)** 옵션과 **비눗방울** Preset 추가
- GI: *렌더에 보이기* 조명이 배경색 모드에서도 보이고, 유리 너머로 배경색이 제대로 비침
- 도움말(기능 가이드)과 그림 도움말을 v1.2에 맞게 업데이트: 툴바 GI 버튼, 재질 편집기(텍스처 세트 · 맵 조절 · AO · 유리), GI 렌더 · HDRI · 조명, FloorGen 패턴, Ctrl+A · Extrude · Shade Selected, 장면 파일 내용
- 새 앱 아이콘 (금속 큐브)

## v1.1 — 2026-10

### English
- **Animation** — timeline, ● REC auto key, ＋ Key (K), Space to play, keys for move · rotate · scale · object/modifier parameters · cameras, Smooth/Linear/Ease/Step interpolation, box-select / move (Alt copy) / delete keys, RAM preview
- **Export** — video (MP4/WebM), PNG sequence (.zip), GLB transform animation
- **Unified AI Render** — [Image | Video] × [Google | Higgsfield API | Higgsfield Login], Google Veo video, Higgsfield account login (plan credits, exe only), automatic model lists and options, animation capture as first/last frame and reference clip, continue from the last frame
- **Copy options** — after Shift+drag: “Fill between / More at same spacing” with a count
- **Help** — Help ▸ Feature guide (with pictures), separate HTML help
- **Windows executable** — JOYCG3D.exe that runs without installation (Korean / English)
- **Speed Attach** (View menu) — splines become one Modify Spline, 3D objects one Modify Poly
- **Modify Poly modifier** — works on closed splines (Selection ▸ auto-connect points)
- **Projection Spline** — points at spline-to-spline crossings + Delete (inside · outside / A · B pieces); corner-point Weld when projecting onto 3D (no new points on edges)
- **Import / Export windows** — File ▸ Import… / Export… pick a format in one window (several files sorted automatically), **PLY** import · export added
- **Pattern ▸ Surface tiling** — plane · cylinder (+ caps) · sphere · box surfaces divided into same-size triangle · quad (uniform / zig-zag) · hexagon cells, each filled with a panel or the picked object (ratio kept)
- Pattern **Conform to quad corners** — on quad faces / quad cells the pattern corners sit on the corners (no gaps); fixed missing cells on spheres
- AI Render — newer Google image models such as **Nano Banana 2.1** (gemini-nano-banana-2.1) appear in the list automatically; the newest is the default; a newly opened window starts clean (capture · results · history · references · extra notes reset, settings kept)
- **Quad Align** — while re-picking polygons, faces of other Selects show 50% red with their Select number, the current Select orange with its number; the same source can be picked again for another Select
- **FloorGen** — works on closed splines (outline = floor)
- Lathe modifier removed from the menus (old scenes still open)
- Camera create — the tool ends after one camera; switching to Geometry / Shapes or another panel cancels it
- **On Surface** modifier — lay an object onto a picked surface along X / Y / Z or the surface normal: All points · Keep volume · Select only with Falloff, Edge Blend
- **R Clone** modifier — radial copies around X / Y / Z (pivot or a picked object), count, angle, radius, Weld
- **Add Objects** (Create ▸ Geometry) — keep your own objects in a list; drag in the view to size them (100% = original), click or right-click = 100%
- Create: Shift = square (Box · Plane · Rectangle, cube on the Box height) / flat side down (NGon) · Ctrl = turn toward the mouse (Angle Snap steps)
- Object name shown on mouse hover
- Selection Lock moved to Shift+Space

### 한국어
- **애니메이션** — 타임라인, ● REC 자동 키, ＋ Key(K), Space 재생, 이동·회전·크기·물체/모디파이어 파라미터·카메라 키, Smooth/Linear/Ease/Step 보간, 키 드래그 다중 선택·이동(Alt 복사)·Delete, RAM 미리보기
- **내보내기** — 영상(MP4/WebM), PNG 시퀀스(.zip), GLB 트랜스폼 애니메이션
- **AI Render 통합** — [이미지 | 영상] × [Google | Higgsfield API | Higgsfield 로그인], Google Veo 영상, Higgsfield 계정 로그인(구독 크레딧, exe 전용), 모델 목록·옵션 자동 로드, 애니메이션 캡처를 첫·끝 프레임과 참고 영상으로 사용, 끝 프레임으로 이어 만들기
- **복사 옵션** — Shift+드래그 후 “사이에 채우기 / 같은 간격으로 더” 개수 지정
- **도움말** — Help ▸ 기능 가이드 (그림 도움말), 별도 HTML 도움말
- **Windows 실행 파일** — 설치 없이 실행되는 JOYCG3D.exe (한국어 / English)
- **Speed Attach** (View 메뉴) — 스플라인들은 하나의 Modify Spline, 3D 물체들은 하나의 Modify Poly로
- **Modify Poly 모디파이어** — 닫힌 스플라인에 적용 가능 (Selection ▸ 점 자동 연결)
- **Projection Spline** — 스플라인끼리 교차점에 점 만들기 + Delete(안쪽·바깥쪽 / A·B쪽 조각 지우기), 3D 투영 시 모서리 점 Weld(엣지 위 새 점 없음)
- **가져오기 · 내보내기 창** — File ▸ Import… / Export… 하나의 창에서 형식 선택(여러 파일 자동 인식), **PLY** 가져오기·내보내기 추가
- **Pattern ▸ 표면 타일링** — 평면 · 원기둥(+뚜껑) · 구 · 박스 표면을 같은 크기의 삼각 · 사각(균일/지그재그) · 육각 셀로 나눠 패널 또는 Pick한 물체를 비율 유지로 배치
- Pattern **4각 모서리에 맞춤** — 사각 면 · 사각 셀에서 패턴의 모서리를 꼭짓점에 맞춰 빈틈 없이 배치, 구 표면의 빈 셀 문제 수정
- AI Render — Google의 **Nano Banana 2.1**(gemini-nano-banana-2.1) 등 새 이미지 모델이 목록에 자동으로 보이고 가장 새 버전을 기본으로 선택, 창을 새로 열면 이전 작업(캡처 · 결과 · 기록 · 참고 이미지 · 추가 지시)이 리셋 — 설정은 유지
- **Quad Align** — 폴리곤 다시 고를 때 다른 Select의 면은 50% 빨강 + Select 번호, 지금 Select는 주황 + 번호 / 같은 소스를 다른 Select에 다시 Pick 가능
- **FloorGen** — 닫힌 스플라인에도 적용 (윤곽 = 바닥)
- Lathe 모디파이어 메뉴에서 제거 (예전 장면은 그대로 열림)
- Camera 만들기 — 하나 만들면 도구가 끝나고, Geometry/Shapes나 다른 패널로 가면 자동 취소
- **On Surface** 모디파이어 — 고른 표면에 X/Y/Z 또는 표면 노말 방향으로 붙이기: 모든 점 · 부피 유지 · 선택 영역만(Falloff), Edge Blend
- **R Clone** 모디파이어 — X/Y/Z 축(Pivot 또는 고른 물체) 기준 회전 복사, 개수 · 각도 · 반지름 · Weld
- **Add Objects** (Create ▸ Geometry) — 내 물체를 목록에 모아 두고 뷰에서 드래그로 크기 조절(100% = 원래 크기), 클릭·우클릭 = 100%
- Create: Shift = 정사각(Box·Plane·Rectangle, Box 높이에서 정육면체) / 평평한 면이 아래(NGon) · Ctrl = 마우스 방향으로 회전(Angle Snap 단위)
- 물체 위에 마우스를 올리면 이름 표시
- Selection Lock 단축키가 Shift+Space로 바뀜

## v1.0
- 첫 공개 버전 / First public version
