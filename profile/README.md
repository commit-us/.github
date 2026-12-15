# P Join

**팀 프로젝트에 함께할 사람을 찾고, 협업을 시작하는 곳**

[![P Join 배너](./img/banner.png)](https://p-join.hajun.dev)

> 배운 기술을 실제 프로젝트에 써 보고 싶어도, 관심사와 기술 스택이 맞는 팀을 찾기는 쉽지 않습니다. 함께할 사람을 모집하는 쪽에서도 프로젝트를 소개하고, 지원자를 검토하고, 합류 여부를 전달해야 합니다.
>
> P Join은 이 두 흐름을 연결하는 팀 프로젝트 모집 서비스입니다. 참여자는 관심 있는 프로젝트를 찾아 지원하고, 모집자는 프로젝트를 소개하고 함께할 팀원을 결정할 수 있습니다. **Commit Us**는 함께 만들고 싶은 아이디어가 실제 팀 프로젝트로 이어지도록 P Join을 개발합니다.

## 1. 주요 기능 및 화면

### 프로젝트 탐색

이름·기술 스택·모집 상태로 공고를 찾고, 관심 공고를 북마크에 저장합니다.

<!-- 이미지 영역: 프로젝트 목록과 상세 화면 -->

### 지원 및 참여 현황

프로젝트에 지원하고, 내 대시보드에서 지원 결과와 참여 중인 프로젝트를 확인합니다.

<!-- 이미지 영역: 지원 화면과 내 대시보드 -->

### 팀원 모집

모집 공고를 등록하고 지원자를 검토해 승인하거나 거절합니다.

<!-- 이미지 영역: 프로젝트 등록과 지원자 관리 화면 -->

## 2. 서비스 아키텍처

```mermaid
%%{init: {"themeVariables": {"fontSize": "14px"}, "flowchart": {"padding": 24}}}%%
flowchart LR
    browser["브라우저"]

    subgraph app["P Join · npm workspaces"]
        web["Next.js · React<br/>웹 화면<br/>/api 요청 전달  "]
        api["Express · Node.js  <br/>인증 · 비즈니스 로직  "]
        prisma["Prisma<br/>데이터베이스 접근"]
    end

    db[("PostgreSQL")]

    browser -->|"웹 페이지 · /api 요청  "| web
    web -->|"API_INTERNAL_URL"| api
    api --> prisma
    prisma --> db

    classDef client fill:#f1f5f9,stroke:#64748b,color:#0f172a;
    classDef service fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a;
    classDef database fill:#f0fdf4,stroke:#22c55e,color:#14532d;
    class browser client;
    class web,api,prisma service;
    class db database;
```

브라우저는 웹과 같은 출처의 `/api`로 요청하고, Next.js가 서버 전용 `API_INTERNAL_URL`에 지정된 Express API로 전달합니다. API는 Prisma를 통해 PostgreSQL에 접근합니다.

[앱 구조 및 실행 방법](https://github.com/commit-us/p-join-app#readme)

## 3. 기술 스택

| 영역 | 기술 |
| --- | --- |
| 프런트엔드 | ![Next.js App Router](https://img.shields.io/badge/Next.js%20App%20Router-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white) |
| 백엔드 | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) |
| 데이터베이스 | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) |
| 개발 환경 | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![npm workspaces](https://img.shields.io/badge/npm%20workspaces-CB3837?style=flat-square&logo=npm&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white) |


## 4. 팀 소개

**Commit Us** · P Join을 만드는 팀

| 이름 | R&R | 대표 PR | GitHub |
| --- | --- | --- | --- |
| 강교진 |  |  | [GitHub](https://github.com/kj37kang) |
| 고민선 |  |  | [GitHub](https://github.com/min8808) |
| 김리온 |  |  | [GitHub](https://github.com/onlyrion-dotcom) |
| 송정현 |  |  | [GitHub](https://github.com/git-hyo) |
| 정선우 |  |  | [GitHub](https://github.com/wjdtjsdn1994-boop) |
| 정하준 |  |  | [GitHub](https://github.com/dev-hajun) |

## 5. 저장소 및 프로젝트 문서

| 링크 | 내용 |
| --- | --- |
| [p-join-app](https://github.com/commit-us/p-join-app) | P Join 웹과 API 소스 코드 |
| [p-join-docs](https://github.com/commit-us/p-join-docs) | 제품 요구사항, 화면 설계, 사용자 흐름, API 명세, 데이터베이스 설계 |