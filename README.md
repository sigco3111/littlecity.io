# Little City 한국어 우선 정적판

[게임 시작](https://sigco3111.github.io/littlecity.io/) · [건물과 사건 도감](https://sigco3111.github.io/littlecity.io/guide/) · [게임 소개](https://sigco3111.github.io/littlecity.io/about/)

Little City는 작은 섬에 블록을 놓아 마을을 만드는 손그림 도시 건설 게임입니다. 건물이 놓이는 자리에 따라 집이 예배당이나 등대로 바뀌고, 주민과 배가 오가며 낮과 밤이 바뀝니다. 이 포크는 Derek Yao와 기여자들의 [원작](https://github.com/yaoderek/littlecity.io)에 들어 있는 한국어 번역을 기본으로 두고, 별도 서버 없이 GitHub Pages에서 동작하도록 구성했습니다.

## 시작하기

- **마을 키우기 → 새 섬에서**: 항구 · 대리석 · 성 · 장터 · 강변 · 농촌 · 언덕 · 정원 중에서 선택하거나 무작위로 시작합니다. 고정된 마을을 불러오는 대신, 선택한 유형과 지형에 맞춰 새 마을을 만듭니다.
- **새 섬**: 평원 · 언덕 · 산 · 강 골짜기 · 군도 가운데 빈 섬을 골라 직접 건물을 놓습니다.
- **내 마을**: 만든 마을은 이 브라우저에 저장됩니다. 다른 기기로 옮기거나 브라우저 데이터를 지우기 전에는 메뉴에서 **마을을 파일로 저장**을 선택하세요. 기존 원작 사이트의 저장도 파일로 내보낸 뒤 이 버전의 **마을 파일 열기**로 가져올 수 있습니다.
- **링크 공유**: 마을이 너무 크지 않으면 마을 데이터가 포함된 링크를 만듭니다. 게시판에 올리거나 서버에 저장하지 않습니다. 큰 마을은 파일로 공유할 수 있습니다.

## 플레이 화면

아래는 이 포크의 정적 빌드를 렌더링한 화면입니다.

![자동 생성한 항구 마을](little-city-harbour.png)

![한국어 마을 선택 메뉴, 8개 유형과 무작위](little-city-town-types.png)

## 정적판에서 달라진 점

| 남는 기능 | 이 버전에서 꺼진 기능 |
| --- | --- |
| 직접 짓기, 자동 생성, 비행 보기, 도감 | 지구촌 게시물, 좋아요, 댓글, 게시물 미리보기 |
| 내 마을, 파일 저장과 불러오기, 공유 링크 | 커뮤니티 서버, 이용 분석 전송 |

처음 접속할 때는 브라우저가 정적 파일을 받아야 합니다. 네트워크를 끈 뒤에도 항상 새로 열 수 있다는 뜻은 아닙니다. 마을 저장은 브라우저의 저장소를 쓰므로 원작 사이트나 다른 기기와 자동으로 동기화되지 않습니다.

## 빌드

이 포크의 변경 사항은 [`STATIC-EDITION.patch`](STATIC-EDITION.patch)에 있습니다. 패치를 작업용 복제본에 한 번 적용한 뒤 Node.js 22.12 이상에서 빌드합니다.

```sh
git clone https://github.com/sigco3111/littlecity.io.git
cd littlecity.io
git apply STATIC-EDITION.patch
npm ci --ignore-scripts
node tools/build-static.mjs
```

Vite가 TypeScript와 Three.js 클라이언트를 빌드하고, 소개·도감 페이지를 HTML로 생성합니다. `dist/`를 `/littlecity.io/` 하위 경로에서 제공하면 됩니다. 메뉴의 언어 선택은 유지되며, 한국어 글꼴은 외부 CDN 대신 배포본 안에서 가져옵니다. 이 저장소의 GitHub Pages 워크플로가 같은 과정을 실행합니다.

## 제작과 라이선스

원작: [Derek Yao](https://github.com/yaoderek)와 기여자들. [원작 사이트](https://littlecity.io/) · [원문 README](README.en.md) · [MIT 라이선스](LICENSE)

한국어 글꼴: Noto Sans KR, SIL Open Font License 1.1. 글꼴 라이선스는 배포 파일의 `fonts/noto-sans-kr/LICENSE`에 포함됩니다.
