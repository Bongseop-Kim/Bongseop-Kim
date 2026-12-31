[![김봉섭, 모바일·프론트엔드 개발자](./banner.png)](https://kim-bong-seop.pages.dev/about/)

되고시스템에서 산업안전 SaaS의 React Native 앱을 전담하고 웹 서비스도 함께 개발하며, 만든 모바일 웹·디자인 구조를 동료들이 이어 쓸 수 있는 공통 기반으로 확장합니다. 회사 밖에서는 맞춤 넥타이 쇼핑몰 ESSE SION을 만들어 결제부터 인프라까지 직접 운영합니다.

[블로그](https://kim-bong-seop.pages.dev) · [경력 소개](https://kim-bong-seop.pages.dev/about/) · [이메일](mailto:bong989971@gmail.com)

### 대표 프로젝트: [ESSE SION](https://essesion.com)

아버지의 넥타이 공장에서 만드는 넥타이를 파는 쇼핑몰입니다. 2026년 6월부터 실제 결제를 받고 있습니다.

- 고객이 템플릿에서 색과 로고를 바꾸면 브라우저가 넥타이 모양에 바로 합성합니다.
- 흩어진 결제와 권한 규칙을 FastAPI로 모으고 [Supabase에서 GCP로 옮겼습니다](https://kim-bong-seop.pages.dev/posts/supabase-to-gcp-migration/).
- 두 주소를 함께 운영하며 결제와 로그인을 확인한 뒤 [도메인을 이전했습니다](https://kim-bong-seop.pages.dev/posts/domain-move-dual-run-cutover/).

<img src="./tech/react.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;React &nbsp; <img src="./tech/typescript.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;TypeScript &nbsp; <img src="./tech/fastapi.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;FastAPI &nbsp; <img src="./tech/postgresql.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;PostgreSQL &nbsp; <img src="./tech/gcp.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;GCP &nbsp; <img src="./tech/cloudflare.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;Cloudflare &nbsp; <img src="./tech/opentofu.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;OpenTofu

### 회사에서 해결한 문제

- **[iPhone Safari에서만 사진 업로드가 실패했습니다.](https://kim-bong-seop.pages.dev/posts/ios-safari-http2-first-post-reset/)** 패킷을 캡처해 새 HTTP/2 연결의 첫 요청에서 끊기는 조건을 찾고 우회했습니다.
- **[모바일에서 문서를 고치면 표와 사진 서식이 사라졌습니다.](https://kim-bong-seop.pages.dev/posts/rhwp-native-expo-module-upstream/)** 오픈소스 Rust 문서 엔진을 Swift와 Kotlin 모듈로 앱에 내장했습니다.
- **[모바일 앱 로그인이 간헐적으로 풀렸습니다.](https://kim-bong-seop.pages.dev/posts/mobile-auth-session-refresh/)** 서버 방식과 맞지 않아 실패하던 토큰 갱신을 고치고, 동시 갱신을 한 번으로 합쳤습니다.
- **[반복되는 웹·백엔드 변경의 모바일 영향 수정이 쌓였습니다.](https://kim-bong-seop.pages.dev/posts/gitlab-issue-claude-routine/)** 권한 경계와 격리 검사를 둔 AI 자동 MR 루틴으로 76건을 생성하고, 직접 검토·보완해 65건을 병합했습니다.

### 오픈소스 기여

| 저장소 | 고친 문제 | 반영 |
| :--- | :--- | :--- |
| [edwardkim/rhwp](https://github.com/edwardkim/rhwp) | HTML 붙여넣기의 표 테두리와 글자 서식 오류, 삭제한 사진이 HWPX 파일에 남는 문제, 빈 문단의 커서 위치 | [#9017](https://github.com/edwardkim/rhwp/pull/9017), [#9054](https://github.com/edwardkim/rhwp/pull/9054) |
| [stablyai/orca](https://github.com/stablyai/orca) | Orca에서 설치한 Codex 플러그인이 재시작 뒤 사라지는 문제 | [#20150](https://github.com/stablyai/orca/pull/20150)<br>공동 작성 |
| [Yeachan-Heo/oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex) | cmux 터미널에서 질문 창이 뜨자마자 닫히는 문제 | [#2709](https://github.com/Yeachan-Heo/oh-my-codex/pull/2709) |

### 기술

<img src="./tech/react.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;React&nbsp;Native &nbsp; <img src="./tech/expo.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;Expo &nbsp; <img src="./tech/typescript.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;TypeScript &nbsp; <img src="./tech/nextjs.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;Next.js &nbsp; <img src="./tech/swift.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;Swift &nbsp; <img src="./tech/kotlin.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;Kotlin &nbsp; <img src="./tech/rust.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;Rust&nbsp;(C&nbsp;ABI&nbsp;·&nbsp;JNI)

회사 코드와 ESSE SION 저장소는 비공개입니다. 구현 과정은 블로그에 정리했습니다.
