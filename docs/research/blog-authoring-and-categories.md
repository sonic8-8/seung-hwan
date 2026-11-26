# 블로그 글 작성 위치와 카테고리 조사

조사일: 2026-11-15. 버전과 화면은 이날 기준이다. 근거는 플랫폼의 공식 도움말·공지, 도구의 공식 문서·소스, 공개 페이지를 직접 연 결과만 쓴다. 각 주장 끝에 **[직접 확인]**(공식 문서나 공개 페이지를 이날 직접 읽음) 또는 **[미확인]**(공식 근거를 찾지 못함, 추정)을 붙인다. 출처 번호는 7절 목록을 가리킨다.

## 1. 요약

- **Q1 글 작성 위치**: 살펴본 공개 저장소 12곳(템플릿·예제 5곳, 운영 중인 개인 블로그 7곳)은 모두 글을 저장소 안의 MD/MDX 파일로 두고 발행한다. 11곳에는 CMS 설정 파일이 없고, 1곳(antfu.me)은 `public/admin`에 Decap CMS 설정을 두었다. 글을 어떤 화면에서 쓰는지는 저장소에 남지 않아 [미확인]이다. 작성 도구도 같은 파일을 만들 수 있다(3.1). "홈페이지에서 쓰기"를 원하면 (c) 중 운영 사이트에 로그인·서버를 두지 않는 도구(Keystatic local, Decap + `decap-server`, TinaCMS local, Front Matter)를 로컬에서만 띄우는 방법이 있다. 이들은 파일만 쓰고 커밋·push는 직접 한다(Decap `git` 모드만 로컬 커밋). 운영 사이트에서 쓰려면 GitHub OAuth나 별도 백엔드가 필요하다.
- **Q5 빈 카테고리**: 티스토리는 글 0개 카테고리도 사이드바에 `(0)`과 함께 그대로 보인다(공개 블로그 4곳 확인). 카테고리 페이지는 404가 아니다. 빈 목록에 무엇을 보일지는 스킨이 `<s_list_empty>`로 정해서 스킨마다 다르다. 공식 스킨 1곳과 다른 스킨 1곳은 목록 자리를 비워 두었고, 1곳은 "선택하신 카테고리에 해당하는 글이 없습니다."를 보였다. 빈 카테고리를 숨기는 공식 설정은 찾지 못했다. 네이버 블로그도 1곳에서 `(0)` 카테고리가 보였고 "아직 작성된 글이 없습니다."를 보였다. Velog 시리즈와 브런치 매거진은 빈 예를 찾지 못했다.
- **Q6 글 주소**: 티스토리, Velog, 네이버 블로그, 브런치는 글 주소에 카테고리(시리즈·매거진)가 들어가지 않는다. 그래서 카테고리를 옮기거나 이름을 바꿔도 글 링크는 그대로다(공식 보장 문구는 없고 주소 형식에서 추론). Medium만 출판물 이름이 주소에 들어가고, 출판물에 넣으면 주소가 바뀌지만 옛 주소도 계속 글을 가리킨다고 도움말에 적혀 있다. 티스토리는 글 주소를 "숫자"(`/81`)와 "문자"(`/entry/<제목>`) 중 고르고, 문자로 둬도 `/81`이 열린다. 카테고리 목록 주소(`/category/<이름>`)는 이름이 들어가므로 이름을 바꾸면 옛 주소는 404가 될 것으로 본다(없는 이름이 404인 것만 확인했고, 실제 이름 변경은 시험하지 못함). 카테고리가 주소에 들어가는 것은 Jekyll 기본 permalink 같은 정적 생성기 쪽이다.

## 2. 조사 범위와 한계

- 브라우저 확인은 Windows의 Aside CLI(`aside exec`)로 했다. 로그인, 설정 변경, 글·댓글 작성은 하지 않았다. Aside가 본 내용 중 결론에 쓰는 것은 WSL에서 `curl -4`로 다시 받아 문구를 대조했다(티스토리 카테고리 페이지, 공지 글, 글 번호 주소).
- 티스토리 도움말은 카카오 고객센터(`cs.kakao.com`, `cs.daum.net`)와 공지 블로그(`notice.tistory.com`)에 있다. 고객센터 FAQ는 JavaScript로 그려져 curl로는 본문이 안 나와 Aside로 읽었다. 글 주소 형식(숫자·문자)을 설명하는 현재 FAQ는 찾지 못했다. 공지 블로그의 2006·2008년 글이 그 설정을 설명하는 유일한 공식 글이다.
- 관리 화면(티스토리 블로그 관리, 네이버 블로그 관리)은 로그인해야 보여 직접 보지 않았다. 설정 항목은 공지 글에 적힌 내용만 쓴다.
- 카테고리 이름을 실제로 바꾼 뒤의 동작은 남의 블로그에서 시험할 수 없다. "옛 카테고리 주소가 404"는 존재하지 않는 카테고리 이름으로 연 결과로 추정한 것이다.
- 개발자 블로그 저장소는 12곳만 봤다. 유명한 영어권 저장소와 GitHub 검색으로 찾은 한국어 저장소가 섞여 있다. 비율을 일반 법칙으로 쓰기에는 표본이 작다.
- Hashnode, Ghost(Pro) 같은 호스팅 플랫폼 관리 화면은 열지 않았다. 표에서는 "플랫폼 계정으로 로그인해 그 플랫폼 화면에서 쓴다"는 당연한 사실만 적는다.

## 3. Q1 글 작성 위치

### 3.1 방식별 비교

| 방식 | 예 | 운영 사이트에 로그인·서버 필요 | 로컬 전용 가능 | Next.js App Router·MDX | 카테고리 정의 방식 | 출처 |
|---|---|---|---|---|---|---|
| (a) 호스팅 플랫폼 관리 화면 | 티스토리, Velog, 네이버 블로그, 브런치, Medium, Hashnode, Ghost(Pro) | 플랫폼 계정 로그인 필요. 서버는 플랫폼 것 | 불가 | 해당 없음(글이 저장소 밖에 있음) | 플랫폼 관리 화면. 티스토리는 "콘텐츠 > 카테고리 관리"[1] | [1] [직접 확인: 티스토리만] |
| (b) 자기 사이트의 관리 화면 | WordPress, Ghost 자체 설치 | 필요. WordPress는 PHP + MySQL/MariaDB[2], Ghost는 Node.js + MySQL 8 + NGINX 서버[3] | 사실상 불가(DB가 있는 서버를 따로 운영) | 해당 없음(자체 렌더링) | 관리 화면의 카테고리·태그(DB에 저장) | [2][3] [직접 확인] |
| (c) Keystatic | `storage: { kind: 'local' }` | local 모드: 아니요. github 모드: GitHub App과 환경 변수, 서버 측 API 라우트 필요[6] | 가능. 로컬 파일에 바로 저장[4] | App Router 설치 안내 있음. `app/keystatic`, `app/api/keystatic` 라우트를 만든다[5]. `fields.mdx` 지원. 단 MDX 안의 import와 HTML 태그는 못 씀[7] | `keystatic.config.ts`의 `collection()`. 카테고리는 `fields.select`로 고정 목록[8]으로 두거나, 카테고리 컬렉션을 만들고 `fields.relationship`으로 참조[9] | [4]–[9] [직접 확인] |
| (c) Decap CMS | `local_backend: true` + `npx decap-server` | 로컬 프록시: 아니요. 운영에서 쓰려면 GitHub 로그인용 인증 서버(Netlify 등)가 필요[11] | 가능. `fs` 모드는 파일만 쓰고, `git` 모드는 바뀔 때마다 로컬 저장소에 커밋[10] | 공식 Next.js 안내는 Pages Router + webpack 로더 예제다[12]. `extension`을 임의로 줄 수 있으나 본문은 Markdown 위젯이다[13] | `config.yml`의 collection. 카테고리는 `select` 위젯 고정 목록이나 `relation` 위젯으로 다른 컬렉션 참조[14] | [10]–[14] [직접 확인]. MDX 컴포넌트 편집 지원은 [미확인] |
| (c) TinaCMS | `tinacms dev`(local 모드) | local 모드: 로그인 불필요. 운영에서 편집하려면 TinaCloud나 자체 백엔드(인증·DB·Git 모듈) 필요[15][16] | 가능. "local filesystem"에서 읽고 쓴다. 단 local 모드는 운영에서 동작하지 않는다[15] | App Router 안내 있음[17]. Markdown·MDX·JSON 지원[18] | `tina/config`의 collection과 필드 | [15]–[18] [직접 확인]. 운영 빌드에 TinaCloud 없이 `tinacms build`가 도는지는 [미확인] |
| (c) Front Matter CMS | VS Code 확장 | 아니요. "servers, websites, or APIs" 없이 VS Code 안에서 관리[19] | 가능(편집기 안에서만 동작) | Next.js 설정 안내 있음[20]. 기본 지원 파일 `md, mdx, markdown`[21] | `frontMatter.taxonomy.categories`(문자열 배열)로 미리 정의. 지금은 `.frontmatter/database/taxonomyDb.json`에 저장[21]. 분류 화면에서 추가·이름 변경·병합·삭제 시 쓰인 파일도 함께 고침[22] | [19]–[22] [직접 확인] |
| (c) Outstatic | `/outstatic` 대시보드 | 필요. GitHub OAuth 앱(또는 유료 relay)과 환경 변수[24]. 저장할 때마다 GitHub에 커밋된다[25] | 로컬에서 띄워도 GitHub API로 원격 저장소에 커밋한다. 로컬 파일만 쓰는 모드는 없다[23][25] | Next.js 앱 안에 설치. Markdown·MDX[26] | 대시보드에서 만드는 Collection("Think of them as categories")[23]. 글 안 분류는 Select·Tags 사용자 필드[27] | [23]–[27] [직접 확인] |
| (d) 편집기에서 MD/MDX + push | Hugo, Jekyll, Astro, Next.js 스타터, Gatsby | 아니요 | 가능 | 이 저장소는 이미 `@next/mdx`를 쓴다. `@next/mdx`는 frontmatter를 기본 지원하지 않는다. `export const`나 remark 플러그인을 쓴다[28] | 글 머리(frontmatter·export)의 문자열. Hugo는 `categories` 분류를 쓰는 글이 있을 때 `/categories/<이름>/` 목록을 만든다[29]. Jekyll도 front matter의 categories[30] | [28]–[30] [직접 확인] |

표에서 읽을 점:

- (c) 도구 중 운영 사이트에 로그인 화면을 두지 않고 "화면에서 쓰기"가 되는 것은 Keystatic local, Decap + `decap-server`, TinaCMS local, Front Matter 네 가지다. 모두 개발 PC에서만 띄운다. 결과는 저장소 안의 파일이고, 커밋·push는 직접 한다(Decap `git` 모드만 로컬 커밋까지 한다)[4][10][15][19]. [직접 확인]
- Keystatic은 local 모드여도 `/keystatic` 라우트가 운영 빌드에 함께 실린다. 공식 레시피는 `NODE_ENV`가 development가 아닐 때 `notFound()`를 돌려 막는 방법을 안내한다[31]. Docker `output: "standalone"`으로 배포하는 이 사이트에서도 같은 처리가 필요하다. [직접 확인(레시피), 이 사이트 적용은 미확인]
- Decap·Keystatic·TinaCMS·Front Matter는 YAML frontmatter를 쓴다. 이 저장소의 `@next/mdx`는 frontmatter를 기본으로 읽지 않는다[28]. 이 도구들을 붙이면 `remark-mdx-frontmatter` 같은 플러그인이나 직접 읽는 코드가 더 필요하다. [직접 확인(Next.js 문서), 적용 비용은 미확인]
- "카테고리를 먼저 만들어 두기"에 맞는 정의 방식은 세 갈래다. 고정 목록(Keystatic `select`, Decap `select`, Front Matter `taxonomy.categories`), 카테고리를 별도 컬렉션·파일로 두고 참조(Keystatic `relationship`, Decap `relation`), 글에 쓰인 값에서 목록을 만듦(Hugo, 대부분의 스타터). 마지막 방식은 빈 카테고리가 생기지 않는다[29]. Keystatic `relationship`은 참조 대상의 slug가 바뀌면 저장된 값이 갱신되지 않아 연결이 끊긴다[9]. [직접 확인]

### 3.2 공개 저장소의 파일 기반 발행 예

GitHub API로 각 저장소의 파일 트리와 `package.json`을 읽었다. CMS 설정 파일(`admin/`, `keystatic.config.*`, `tina/`, `frontmatter.json`, `.frontmatter/`, `outstatic/`)이 있는지와 글 파일이 어디 있는지를 봤다. [직접 확인]

이 표는 글을 파일로 두고 발행하는 예다. 저장소에는 글을 쓴 화면이 남지 않는다. 그래서 "쓰는 화면" 칸은 모두 [미확인]이다. 템플릿·예제는 남이 복사해 쓰는 틀이라 운영자의 작성 과정을 보여 주지 않는다. 종류는 각 저장소의 README와 GitHub 저장소 정보(설명·홈페이지 주소)로 2026-11-26에 확인했다. [직접 확인]

| 저장소 | 종류 | 스택 | 글 위치 | 카테고리 | 쓰는 화면 |
|---|---|---|---|---|---|
| [leerob/next-mdx-blog](https://github.com/leerob/next-mdx-blog)(`leerob/site`에서 이동됨) | 템플릿. README "This is a blog template" | Next.js 16, `@next/mdx` | `app/n/<번호>/page.mdx` | 없음 | [미확인] |
| [rauchg/blog](https://github.com/rauchg/blog) | 운영 블로그 | Next.js, MDX | `app/(post)/<연도>/<slug>/page.mdx` | 없음(연도 폴더) | [미확인] |
| [timlrx/tailwind-nextjs-starter-blog](https://github.com/timlrx/tailwind-nextjs-starter-blog) | 템플릿. README "blogging starter template" | Next.js, Contentlayer | `data/blog/*.mdx` | 태그만. "each unique tag will be its own page" | [미확인] |
| [vercel/next.js `examples/blog-starter`](https://github.com/vercel/next.js/tree/canary/examples/blog-starter) | 프레임워크 예제 | Next.js | `_posts/*.md` | 없음 | [미확인] |
| [withastro/astro `examples/blog`](https://github.com/withastro/astro/tree/main/examples/blog) | 프레임워크 예제(starter kit) | Astro content collection | `src/content/blog/*.{md,mdx}` | 스키마에 없음 | [미확인] |
| [kentcdodds/kentcdodds.com](https://github.com/kentcdodds/kentcdodds.com) | 운영 블로그 | Remix 계열, MDX | `content/` | — | [미확인] |
| [antfu/antfu.me](https://github.com/antfu/antfu.me) | 운영 블로그 | Vite, Markdown | `pages/posts/*.md` | — | [미확인]. `public/admin/config.yml`에 Decap 형식 설정(`backend: git-gateway`) |
| [khj0426/HJ_Devlog](https://github.com/khj0426/HJ_Devlog) | 운영 블로그 | Next.js 16, `@next/mdx` | `content/posts/<번호>.mdx`, 메타데이터는 `export const post` | — | [미확인] |
| [pySoo/Next-blog](https://github.com/pySoo/Next-blog) | 운영 블로그 | Next.js, Contentlayer | `posts/**/*.mdx` | 폴더 + tags | [미확인] |
| [devHudi/hudi.blog](https://github.com/devHudi/hudi.blog) | 운영 블로그 | Gatsby | `contents/posts/**/index.md` | tags + series | [미확인] |
| [zoomkoding/zoomkoding-gatsby-blog](https://github.com/zoomkoding/zoomkoding-gatsby-blog) | 템플릿. README가 이 저장소로 자기 저장소를 만드는 법을 안내 | Gatsby 스타터 | `content/<slug>/index.md` | front matter | [미확인] |
| [Kyounghwan01/blog](https://github.com/Kyounghwan01/blog) | 운영 블로그 | VuePress | `docs/**/*.md` | 폴더 | [미확인] |

- 12곳 모두 글을 저장소의 MD/MDX 파일로 둔다. 11곳에는 위 CMS 설정 파일이 없다. antfu.me만 Decap 형식 관리 화면 설정을 함께 둔다(이 설정을 실제로 쓰는지는 [미확인]). [직접 확인]
- CMS 설정 파일이 없다고 편집기에서만 쓴다는 뜻은 아니다. 3.1의 Keystatic local이나 Front Matter 같은 작성 화면도 같은 파일을 만든다[4][19]. 몇 곳이 편집기에서 쓰는지는 이 조사로 알 수 없다. [미확인]
- 카테고리를 "먼저 만들어 두는" 구조는 한 곳도 없었다. 카테고리나 태그는 글 머리에 적은 값이거나 폴더다. [직접 확인]
- 운영 중인 개인 블로그는 7곳뿐이고, 스택도 Remix 계열, Vite, Gatsby, VuePress가 섞여 있다. 이 표로 Next.js·Astro 블로그 전체의 작성 방식을 말할 수 없다. 영어권 저장소는 유명한 것을 골랐고, 한국어 저장소는 GitHub 검색 상위에서 골랐다.

## 4. Q5 빈 카테고리

### 4.1 플랫폼별

| 플랫폼 | 글 0개 카테고리가 목록·사이드바에 보이는가 | 카테고리 페이지 내용 | 스킨·설정으로 바뀌는가 | 근거 |
|---|---|---|---|---|
| 티스토리 | 보인다. 4곳 모두 사이드바·메뉴에 `개발 (0)`처럼 0과 함께 나옴 | HTTP 200. 스킨에 따라 목록 자리가 빔, 또는 안내 문구 | 빈 목록 내용은 스킨의 `<s_list_empty>`가 정한다[32]. 글 수 표시는 카테고리 설정 "등록된 글 수 표시"[33][34]. 빈 카테고리 숨김 설정은 찾지 못함 | 4.2 [직접 확인]. 숨김 설정 없음은 [미확인] |
| 네이버 블로그 | 보인다. 카테고리 목록에 `가 족같이 모십니다 (0)` | HTTP 200. "아직 작성된 글이 없습니다." | 공식 설정 설명을 찾지 못함 | 4.3 [직접 확인]. 설정은 [미확인] |
| Velog(시리즈) | 확인 못 함 | 확인 못 함 | — | 4.3 [미확인] |
| 브런치(매거진) | 확인 못 함 | 확인 못 함 | — | 4.3 [미확인] |

### 4.2 티스토리 확인 방법과 결과

Aside 에이전트가 공개 티스토리 블로그에서 사이드바에 `(0)`이 붙은 카테고리를 찾고 그 카테고리 페이지를 열었다. 같은 주소를 `curl -4`로 받아 HTTP 상태, `(0)` 표기, 안내 문구를 다시 확인했다.

| 블로그·카테고리 주소 | 스킨 | 사이드바 | 카테고리 페이지 | 근거 |
|---|---|---|---|---|
| `https://velo1203.tistory.com/category/개발` | 바닥글 "DESIGN BY TISTORY"(공식 스킨) | 메뉴에 `개발 (0)` | 제목, "썸네일형/리스트형" 전환 버튼, 빈 목록. 안내 문구 없음. HTTP 200 | [직접 확인] |
| `https://slow-slow674.tistory.com/category/일상` | 바닥글 "Designed by wallel" | `일상 (0)` | 제목 "일상"과 빈 목록. 안내 문구 없음. HTTP 200 | [직접 확인] |
| `https://dev-gomungnam.tistory.com/category/Book/개발` | dev-roo(수정본) | 펼침 메뉴에 `Book (0)`, `개발 (0)`. 오른쪽 목록은 글 수를 숨김 | "선택하신 카테고리에 해당하는 글이 없습니다." "다른 카테고리를 선택하시거나, 검색 기능을 활용해 보세요." HTTP 200 | [직접 확인] |
| `https://notice.tistory.com/category/티스토리 사용팁/자주 묻는 질문들` | 티스토리 공지 블로그 | `자주 묻는 질문들 (0)` | 제목과 `(0)`. 정적 HTML에서 안내 문구는 찾지 못함 | Aside [직접 확인], curl로는 문구 [미확인] |

공식 문서가 말하는 것:

- 스킨 안내서의 리스트 치환자는 "카테고리, 검색, 태그의 글 리스트를 표시"한다. `<s_list_empty>`는 "리스트에 글이 없는 경우 보이는 영역"이다. 고정 문구는 정하지 않는다[32]. [직접 확인]
- dev-roo 스킨 페이지에는 태그·기간용 문구("선택하신 태그에 해당하는 글이 없습니다.", "선택하신 기간에 등록된 글이 없습니다.")도 함께 들어 있다. 스킨 작성자가 `<s_list_empty>` 안에 문구를 넣은 것으로 보인다. [직접 확인(HTML), 스킨 소스는 미확인]
- 카테고리 설정의 "'등록된 글 수 표시'에 체크하면 블로그에서 각 카테고리별로 몇 개의 글이 등록되어있는지 보여줍니다."[33]. 2017년 개편 뒤에도 "카테고리 내 글 수 … 표시 등의 기능은 유지됩니다."[34]. [직접 확인]
- 카테고리 만들기·고치기·삭제는 "PC웹 블로그관리 내부의 '콘텐츠 > 카테고리 관리'"에서 한다[1]. [직접 확인]
- 사이트맵에는 "공개 상태인 카테고리 글 목록"이 들어간다[35]. 카테고리에 공개 상태가 있다는 뜻이다. 비공개로 두면 방문자에게서 숨는지는 공식 설명을 찾지 못했다. [미확인]

정리: 티스토리 방식을 따르면 빈 카테고리는 숨기지 않고 `(0)`으로 보인다. 카테고리 페이지는 정상 페이지다. 빈 안내 문구는 스킨(사이트)이 정할 일이다.

### 4.3 다른 플랫폼

- 네이버 블로그: Aside로 공개 블로그(blog.naver.com/realnogun)의 카테고리 목록에서 `(0)`이 붙은 "가 족같이 모십니다"를 찾았다. 그 카테고리 페이지 `https://blog.naver.com/PostList.naver?blogId=realnogun&from=postList&categoryNo=291`을 curl로도 받았다. HTTP 200이고 "아직 작성된 글이 없습니다."가 들어 있다. 한 블로그만 봤다. 네이버 도움말에서 빈 카테고리 표시 설정은 찾지 못했다. [직접 확인(1곳), 설정은 미확인]
- Velog 시리즈: 글 0개 시리즈를 가진 공개 블로그를 찾지 못했다. 공개된 옛 프런트엔드 소스(velopert/velog-client)에는 시리즈가 하나도 없을 때의 "시리즈가 없습니다." 문구만 있다. 지금 velog.io가 이 소스로 돌아가는지는 모른다. [미확인]
- 브런치 매거진: 빈 매거진을 찾지 못했다. [미확인]

### 4.4 정적 생성기

- Hugo는 front matter에서 쓰인 분류 값마다 `/categories/<이름>/` 목록 페이지를 만든다[29]. 쓰인 적 없는 카테고리 페이지는 생기지 않는다(문서 문장에서 읽은 것). [직접 확인(문서), 빈 카테고리 동작 시험은 미확인]

## 5. Q6 글 주소

### 5.1 플랫폼별

| 플랫폼 | 글 주소 형식 | 카테고리가 글 주소에 들어가는가 | 카테고리 목록 주소 | 카테고리를 옮기거나 이름을 바꾸면 | 근거 |
|---|---|---|---|---|---|
| 티스토리 | 블로그 설정 "글 주소"에서 숫자(`/<번호>`)나 문자(`/entry/<제목>`) 중 선택[36][37]. 문자로 둬도 `/<번호>`가 열리고 canonical이 `/entry/…`를 가리킨다. 모바일 `/m/<번호>`도 열린다 | 아니요. `/category/<카테고리>/<번호>`는 404 | `/category/<이름>`, 하위는 `/category/<상위>/<하위>`[38] | 글 주소는 그대로(카테고리가 주소에 없음). 목록 주소는 이름이 바뀌면 옛 주소가 404가 될 것으로 본다(없는 이름은 404) | [36]–[38], 아래 확인 [직접 확인]. 이름 변경 후 동작은 [미확인] |
| Velog | `velog.io/@<작성자>/<글 slug>` | 아니요. 시리즈 안의 글도 주소에 `/series/`가 없다 | 시리즈 `velog.io/@<작성자>/series/<시리즈 slug>`. 카테고리는 없고 태그와 시리즈만 있다 | 시리즈를 바꿔도 글 주소는 그대로(시리즈가 주소에 없음). 시리즈 이름·slug 변경 후 옛 시리즈 주소는 [미확인] | Aside로 확인, 옛 소스 라우트[43] [직접 확인] |
| 네이버 블로그 | `blog.naver.com/<블로그 ID>/<글 번호>`. 목록에서 열면 `PostView.naver?blogId=…&logNo=…&categoryNo=…`처럼 카테고리 번호가 붙은 주소도 쓰인다 | 짧은 주소에는 없다. 긴 주소의 `categoryNo`는 질의 값이다 | `PostList.naver?blogId=<ID>&categoryNo=<번호>`. 이름이 아니라 번호다 | 글 주소는 번호라 그대로일 것으로 본다. 목록 주소도 번호라 이름을 바꿔도 같을 것으로 본다. 옛 `PostView…&categoryNo=` 주소가 카테고리 이동 뒤에도 열리는지는 [미확인] | Aside로 확인 [직접 확인(주소 형식)] |
| 브런치 | `brunch.co.kr/@<작성자>/<번호>` | 아니요. 매거진·브런치북 안의 글도 같은 형식 | 매거진 `/magazine/<이름>`, 브런치북 `/brunchbook/<이름>`. 없는 매거진 이름은 404 | 글 주소는 그대로일 것으로 본다(매거진이 주소에 없음). 매거진 주소 변경 동작은 [미확인] | Aside로 확인, 404는 curl [직접 확인(주소 형식)] |
| Medium | 개인 글 `<작성자>.medium.com/<제목 slug>-<글 ID>`(`medium.com/@<작성자>/…`가 여기로 넘어감). 출판물 글 `medium.com/<출판물>/<slug>-<글 ID>` | 카테고리 대신 출판물(publication)이 들어간다. 태그는 안 들어간다 | 태그 `medium.com/tag/<태그>` | 출판물에 넣으면 "Your story's URL will change to include the publication name or domain." 그리고 "Your original pre-publication URL will still point to your story."[44]. 출판물에서 뺀 뒤의 주소는 문서에 없다. 사용자 지정 링크는 발행 전에만 바꿀 수 있다[45] | [44][45] Aside로 확인 [직접 확인]. 출판물에서 뺀 뒤 동작은 [미확인] |

### 5.2 티스토리 확인 방법

- 공지 "[블로그정보] 프로필/아이콘/주소 설정하기": "글 주소 : 블로그 글의 절대주소 기본값을 문자 또는 숫자 중에 선택합니다. 선택한 내용은 각 글의 주소와 트랙백 주소에 반영됩니다."[36]. [직접 확인]
- 공지 "[글쓰기] 내 블로그에 글은 어떻게 쓰나요?": 글 주소를 "문자를 사용합니다"로 지정하면 "글의 제목이 해당 글의 주소로 설정됩니다. (예: http://블로그주소/entry/태터툴즈로-오신-것을-환영합니다)"[37]. [직접 확인]
- 같은 설정이 현재 "블로그 관리센터 → 블로그 → 주소 설정"에 있다는 것은 사이트맵 공지에서 메뉴 이름만 확인했다[35]. 형식을 바꿀 때 기존 링크가 어떻게 되는지 공식 설명은 찾지 못했다. [미확인]
- 문자 형식 블로그(gitseok.tistory.com)의 글 하나로 시험했다. `/entry/Oracle-EXECUTE-IMMEDIATE-…`와 `/81`, `/m/81`은 모두 HTTP 200이고 canonical은 `/entry/…`였다. `/entry/81`, `/category/DB/Oracle/81`(실제 카테고리), `/category/웹 개발/81`은 404였다. [직접 확인]
- 없는 카테고리 이름(`/category/zz-nonexistent-xyz`)은 "권한이 없거나 존재하지 않는 페이지입니다."와 함께 404였다. 이름을 바꾼 카테고리의 옛 주소도 이렇게 될 것으로 본다. [미확인(실제 이름 변경은 시험하지 못함)]
- 카테고리 이름 변경과 글의 카테고리 이동은 관리 화면 기능으로 있다[39][40]. 두 공지 모두 주소 변화는 말하지 않는다. [직접 확인]
- 글 번호는 다시 쓰지 않는다. "글 번호에 같은 번호를 재사용하실 수 없습니다."[41]. [직접 확인]
- 문자 형식에서 글 제목을 바꾸면 `/entry/` 주소가 바뀌는지는 확인하지 못했다. [미확인]

### 5.3 다른 플랫폼 확인 방법

- Aside로 각 플랫폼의 공개 목록과 글을 열고 주소창 값을 적었다. 확인한 주소: `https://velog.io/@velopert/series/velog-grid-view`, `https://velog.io/@velopert/bring-back-grid-view-to-velog`, `https://blog.naver.com/PostList.naver?blogId=blogpeople&categoryNo=27…`, `https://blog.naver.com/blogpeople/224475446555`, `https://brunch.co.kr/magazine/brunchupdate`, `https://brunch.co.kr/@brunch/433`, `https://brunch.co.kr/brunchbook/neungdo11`, `https://brunch.co.kr/@neungdo/1420`, `https://medium.com/airbnb-engineering/building-a-next-generation-key-value-store-at-airbnb-0de8465ba354`, `https://ev.medium.com/welcome-to-medium-9e53ca408c48`, `https://medium.com/tag/media`. [직접 확인]
- Velog의 공개된 옛 프런트엔드 소스는 `/@:username/series/:urlSlug`와 `/@:username/:urlSlug`를 따로 둔다[43]. 지금 서비스 코드는 공개되어 있지 않아 실제 주소로 확인했다. [직접 확인]
- Medium 도움말은 curl과 WebFetch에 403을 돌려 Aside로만 읽었다. 글을 출판물에서 빼는 옛 도움말(115004848968)은 404였다. [직접 확인]
- Velog, 네이버 블로그, 브런치의 공식 도움말에서 카테고리·시리즈를 바꿀 때의 주소 동작 설명은 찾지 못했다. 위 표의 "그대로일 것"은 주소에 카테고리가 없다는 관찰에서 추론한 것이다. [미확인]

### 5.4 정적 생성기 참고

- Jekyll 기본 permalink 스타일은 모두 `:categories`로 시작한다(예: `date` = `/:categories/:year/:month/:day/:title:output_ext`)[42]. 이 방식은 글의 카테고리를 바꾸면 글 주소가 바뀐다. 위 플랫폼들과 반대다. [직접 확인(문서), 주소 변화는 템플릿에서 읽은 것]

## 6. 이 사이트 설계에 넘길 것

- 글 주소에 카테고리를 넣지 않는 것이 조사한 플랫폼 5곳 중 4곳의 공통점이다. Medium만 출판물 이름을 넣고, 그때 옛 주소가 계속 글을 가리키게 한다[44]. 카테고리를 넣으면 Jekyll처럼 카테고리를 옮길 때 글 주소가 바뀐다.
- 카테고리 목록 주소에 이름을 쓰면 이름을 바꿀 때 옛 주소가 깨진다(티스토리는 그렇게 둔다). 바꾸지 않을 짧은 slug를 쓰거나 옛 주소를 넘겨주는 처리가 필요하다. 네이버 블로그는 번호(`categoryNo`)를 쓴다(5.3).
- 빈 카테고리는 티스토리처럼 `(0)`으로 보이게 둘 수도 있고, Hugo처럼 글이 생길 때까지 만들지 않을 수도 있다. 보인다면 빈 목록 안내 문구는 사이트가 정한다.
- "홈페이지에서 쓰기"를 원하면 운영 사이트에 로그인 화면을 두지 않는 로컬 전용 (c) 도구가 맞다. 운영 사이트에 관리 화면을 두면 GitHub OAuth나 별도 백엔드가 생긴다. 이 사이트에는 지금 DB도 로그인도 없다.

## 7. 출처 목록

1. 카카오 고객센터, 티스토리 FAQ "카테고리를 설정하고 싶습니다." https://cs.daum.net/faq/service/2036/category/60784/detail/39674
2. WordPress Requirements. https://wordpress.org/about/requirements/
3. Ghost, How to install Ghost on Ubuntu (Prerequisites). https://ghost.org/docs/install/ubuntu/
4. Keystatic, Local mode. https://keystatic.com/docs/local-mode
5. Keystatic, Installing Keystatic with Next.js. https://keystatic.com/docs/installation-next-js
6. Keystatic, GitHub mode. https://keystatic.com/docs/github-mode
7. Keystatic, MDX field. https://keystatic.com/docs/fields/mdx
8. Keystatic, Select field. https://keystatic.com/docs/fields/select
9. Keystatic, Relationship field. https://keystatic.com/docs/fields/relationship
10. Decap CMS, Decap Proxy: Work With a Local Repository. https://decapcms.org/docs/decap-proxy/
11. Decap CMS, GitHub backend. https://decapcms.org/docs/github-backend/
12. Decap CMS, NextJS. https://decapcms.org/docs/nextjs/
13. Decap CMS, Configuration Options(extension and format). https://decapcms.org/docs/configuration-options/
14. Decap CMS, Widgets(Select, Relation). https://decapcms.org/docs/widgets/
15. TinaCMS, FAQ(local mode). https://tina.io/docs/faq
16. TinaCMS, Self-hosted overview. https://tina.io/docs/self-hosted/overview
17. TinaCMS, NextJS (App Router). https://tina.io/docs/frameworks/next/app-router
18. TinaCMS, llms.txt(문서 목록과 소개). https://tina.io/llms.txt
19. Front Matter CMS, Introduction. https://frontmatter.codes/docs/
20. Front Matter CMS, Next.js Configuration. https://frontmatter.codes/docs/ssg-and-frameworks/nextjs-configuration/
21. Front Matter CMS, Settings overview(`supportedFileTypes`, `taxonomy.categories`). https://frontmatter.codes/docs/settings/overview/
22. Front Matter CMS, Taxonomy view. https://frontmatter.codes/docs/dashboard/taxonomy-view/
23. Outstatic, What is Outstatic? https://outstatic.com/docs/introduction
24. Outstatic, Environment Variables. https://outstatic.com/docs/environment-variables
25. Outstatic, FAQs. https://outstatic.com/docs/faqs
26. Outstatic, Getting started. https://outstatic.com/docs/getting-started
27. Outstatic, Custom Fields. https://outstatic.com/docs/custom-fields
28. Next.js 16.4.3 문서, MDX 가이드 Frontmatter 절. 저장소의 `node_modules/next/dist/docs/01-app/02-guides/mdx.md`
29. Hugo, Taxonomies. https://gohugo.io/content-management/taxonomies/
30. Jekyll, Posts(Tags and Categories). https://jekyllrb.com/docs/posts/
31. Keystatic, Next.js: Disable Admin UI Routes in Production. https://keystatic.com/docs/recipes/nextjs-disable-admin-ui-in-production
32. 티스토리 스킨 가이드, 리스트. https://tistory.github.io/document-tistory-skin/list/list.html
33. 티스토리 공지, [카테고리 설정] 글 카테고리 설정하기(2008). https://notice.tistory.com/1772
34. 티스토리 공지, [업데이트] 새로워진 티스토리 주요 기능 소개(2017). https://notice.tistory.com/2399
35. 티스토리 공지, [안내] 블로그 사이트맵이 자동으로 생성됩니다. https://notice.tistory.com/2537
36. 티스토리 공지, [블로그정보] 프로필/아이콘/주소 설정하기(2008). https://notice.tistory.com/42
37. 티스토리 공지, [글쓰기] 내 블로그에 글은 어떻게 쓰나요?(2006). https://notice.tistory.com/589
38. 티스토리 공지, 글 발행 방식 및 글 환경 … 개선 안내("/, /category/카테고리명"). https://notice.tistory.com/2324
39. 티스토리 공지, 카테고리 관리 방법 안내. https://notice.tistory.com/601
40. 티스토리 공지, [게시글] 내가 쓴 글 관리하기. https://notice.tistory.com/1796
41. 카카오 고객센터, 티스토리 FAQ "콘텐츠 삭제 후에 재등록해도 글 번호가 증가하는데 동일한 번호로 설정할 수 없나요". https://cs.daum.net/faq/service/2036/category/60784/detail/39678
42. Jekyll, Permalinks(Built-in formats). https://jekyllrb.com/docs/permalinks/
43. velopert/velog-client, `src/pages/velog/VelogPage.tsx`(라우트). https://github.com/velopert/velog-client/blob/master/src/pages/velog/VelogPage.tsx
44. Medium Help Center, How to submit a story to a publication. https://help.medium.com/hc/en-us/articles/213904978-How-to-submit-a-story-to-a-publication
45. Medium Help Center, Set a custom link. https://help.medium.com/hc/en-us/articles/360039393374-Set-a-custom-link
