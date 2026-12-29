# VFX Library — 포켓몬 그리드 카드 배틀

공격 이펙트 스프라이트 라이브러리. 전부 CC0. 게임 본체(`index.html`, `sprites-gen4.js`)는 건드리지 않았고,
전투 엔진 연결은 피카츄가 이어서 한다.

## 구성

- `manifest.json` — 통합 인덱스 (579종). 피카츄는 이것부터 읽으면 된다.
- `catalog.html` — 감상/선별용 카탈로그. 로컬 서버나 GitHub Pages에서 `pokemon-grid/assets/vfx/catalog.html` 로 연다.
  검색, 원소/형태/출처 필터, Lit/Strict 전환, 배경 전환, 배속, 일시정지, 프레임 탐색, 확대, ID 복사 지원.
  화면에 보이는 카드만 데이터 파일을 지연 로딩한다.
- `pvfx/data/*.js`, `foozle/data/*.js`, `spellspark/data/*.js`, `spellburst/data/*.js` — 스프라이트 데이터 청크.
- `licenses/` — 출처별 라이선스 원문.
- `pvfx/pack.json`, `pvfx/metadata/` — PVFX 원본 인덱스와 포맷 문서.
- `spellspark/effects.json`, `spellburst/spellburst.json` — 원본 메타데이터.

## 왜 PNG가 아니라 .js인가

GitHub 등록 경로(snapshot push)가 UTF-8 파일만 허용해서 바이너리 PNG를 직접 올릴 수 없었다.
그래서 PNG를 base64 data URI로 인코딩한 JS 파일로 등록했다. 원본 해상도와 투명 배경은 그대로다.

각 데이터 파일은 다음을 등록한다.

```js
window.VFX_DATA = window.VFX_DATA || {};
window.VFX_DATA["pvfx:fire/flamethrower"] = { lit: "data:image/png;base64,...", strict: "data:image/png;base64,..." };
```

사용법 (지연 로딩 필수 — 전체를 한꺼번에 로딩하지 말 것):

```js
const entry = manifest.effects.find(e => e.id === "pvfx:fire/flamethrower");
await loadScript("assets/vfx/" + entry.dataPath);      // entry.dataPath는 이 폴더 기준 상대 경로
const img = new Image();
img.src = window.VFX_DATA[entry.id].lit;                // 또는 .strict
// 프레임 f는 시트에서 x = (f % entry.columns) * entry.frameWidth,
// y = Math.floor(f / entry.columns) * entry.frameHeight, 크기 frameWidth×frameHeight
// pivotX/pivotY는 프레임 안 픽셀 좌표 (원점: 프레임 좌상단)
```

PNG 파일로 되돌리고 싶으면 data URI의 base64 부분을 디코딩하면 원본 PNG 바이트가 된다.

## manifest 항목

`id, name, source, family, element[], category[], tags[], description, dataPath,
strictPath, litPath (원본 아카이브 안 경로), frameWidth, frameHeight, frameCount,
columns, rows, fps, frameDurations[], impactMs, pivotX, pivotY, loop, blendMode, license`

- `impactMs`는 PVFX 원본에 있는 경우만 채워져 있고 없으면 `null`.
- `element`/`category`는 파일명·태그·패밀리 기준 자동 분류라 오분류가 있을 수 있다. 매핑 확정은 피카츄 몫.
- Foozle/Spellspark/Spellburst는 lit/strict 구분이 없어 같은 이미지를 양쪽에 넣었다.

## 출처와 라이선스 (전부 CC0, 재배포 가능)

| 출처 | 버전 | 종수 | 주소 |
|---|---|---|---|
| PVFX Foundry | 1.5.0 | 553 | https://nerijs.itch.io/pvfx-foundry |
| Foozle Pixel Magic Effects | 1.0 | 10 | https://foozlecc.itch.io/pixel-magic-sprite-effects |
| Spellspark Free | 1.0.0 | 12 | https://khurdbeen.itch.io/spellspark-free |
| Spellburst Free | 1.0 | 4 | https://callmenath.itch.io/spellburst-free |

제외한 것: PVFX packed 중복 시트, 색상 변형(variants), legacy, 엔진 임포터, Foozle Icons,
Spellburst x4 미리보기, GIF 미리보기. 필요하면 원본 아카이브에서 다시 뽑으면 된다.
