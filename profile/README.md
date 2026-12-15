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

### Frontend

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Next.js App Router 16.4.6](https://img.shields.io/badge/Next.js%20App%20Router%2016.4.6-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React 19.3.1](https://img.shields.io/badge/React%2019.3.1-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TanStack Query 5.108.6](https://img.shields.io/badge/TanStack%20Query%205.108.6-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![React Markdown 10.1.0](https://img.shields.io/badge/React%20Markdown%2010.1.0-000000?style=for-the-badge&logo=markdown&logoColor=white)

### Backend

![Node.js 24.22.3](https://img.shields.io/badge/Node.js%2024.22.3-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express 5.3.0](https://img.shields.io/badge/Express%205.3.0-000000?style=for-the-badge&logo=express&logoColor=white)
![Argon2 0.45.2](https://img.shields.io/badge/Argon2%200.45.2-4053D6?style=for-the-badge)
![Multer 2.5.0](https://img.shields.io/badge/Multer%202.5.0-EF6C00?style=for-the-badge)
![Sharp 0.35.6](https://img.shields.io/badge/Sharp%200.35.6-99CC00?style=for-the-badge&logo=sharp&logoColor=black)
![dotenv 16.6.1](https://img.shields.io/badge/dotenv%2016.6.1-ECD53F?style=for-the-badge&logo=dotenv&logoColor=black)
![SSE](https://img.shields.io/badge/SSE-2563EB?style=for-the-badge)

### Database

![PostgreSQL 18.7](https://img.shields.io/badge/PostgreSQL%2018.7-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma 7.10.1](https://img.shields.io/badge/Prisma%207.10.1-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![pg 8.23.1](https://img.shields.io/badge/pg%208.23.1-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

### Messaging

![Apache Kafka 3.9.1](https://img.shields.io/badge/Apache%20Kafka%203.9.1-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Debezium Connect 3.0.8.Final](https://img.shields.io/badge/Debezium%20Connect%203.0.8.Final-8C3BFF?style=for-the-badge)
![KafkaJS 2.2.4](https://img.shields.io/badge/KafkaJS%202.2.4-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)

### Development & Infra

![npm workspaces 12.2.3](https://img.shields.io/badge/npm%20workspaces%2012.2.3-CB3837?style=for-the-badge&logo=npm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![ESLint 9.39.5](https://img.shields.io/badge/ESLint%209.39.5-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)

### Testing

![Vitest 5.1.2](https://img.shields.io/badge/Vitest%205.1.2-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Node.js Test Runner 24.22.3](https://img.shields.io/badge/Node.js%20Test%20Runner%2024.22.3-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React Testing Library 16.3.3](https://img.shields.io/badge/React%20Testing%20Library%2016.3.3-E33332?style=for-the-badge&logo=testinglibrary&logoColor=white)
![user-event 14.6.14](https://img.shields.io/badge/user--event%2014.6.14-E33332?style=for-the-badge&logo=testinglibrary&logoColor=white)
![jsdom 31.0.1](https://img.shields.io/badge/jsdom%2031.0.1-F7DF1E?style=for-the-badge)
![Supertest 7.3.2](https://img.shields.io/badge/Supertest%207.3.2-4A5568?style=for-the-badge)

### Collaboration

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

패키지 버전은 [앱 저장소의 잠금 파일](https://github.com/commit-us/p-join-app/blob/main/package-lock.json), Node.js는 [.nvmrc](https://github.com/commit-us/p-join-app/blob/main/.nvmrc), npm은 [packageManager 설정](https://github.com/commit-us/p-join-app/blob/main/package.json)을 기준으로 표기했습니다. PostgreSQL은 [로컬 DB 구성](https://github.com/commit-us/p-join-app/blob/main/docker-compose.yml), Kafka·Debezium은 [로컬 채팅 구성](https://github.com/commit-us/p-join-app/blob/main/docker-compose.chat.yml)의 이미지 버전입니다.


## 4. 팀 소개

**Commit Us** · P Join을 만드는 팀

| 이름 | R&R | 대표 PR | GitHub |
| --- | --- | --- | --- |
| 강교진 |  | [#142](https://github.com/commit-us/p-join-app/pull/142) | [GitHub](https://github.com/kj37kang) |
| 고민선 |  | [#132](https://github.com/commit-us/p-join-app/pull/132) | [GitHub](https://github.com/min8808) |
| 김리온 | 회원가입·로그인·세션 인증, Google SSO·GitHub 연동, 프로필·회원탈퇴 및 공통 헤더 구현 | [#147](https://github.com/commit-us/p-join-app/pull/147) | [GitHub](https://github.com/onlyrion-dotcom) |
| 송정현 | 프로젝트 문의·지원 채팅 및 파일 첨부 구현, 지원자 관리·알림센터 개선 및 공통 UI 정리 | [#152](https://github.com/commit-us/p-join-app/pull/152), [#158](https://github.com/commit-us/p-join-app/pull/158) | [GitHub](https://github.com/git-hyo) |
| 정선우 |  |  | [GitHub](https://github.com/wjdtjsdn1994-boop) |
| 정하준 |  |  | [GitHub](https://github.com/dev-hajun) |

## 5. 저장소 및 프로젝트 문서

| 링크 | 내용 |
| --- | --- |
| [p-join-app](https://github.com/commit-us/p-join-app) | P Join 웹과 API 소스 코드 |
| [p-join-docs](https://github.com/commit-us/p-join-docs) | 제품 요구사항, 화면 설계, 사용자 흐름, API 명세, 데이터베이스 설계 |