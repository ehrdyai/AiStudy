# AI Study: UE 5.7.3 Full-Stack Learning Project

UE 5.7.3 기반 게임 클라이언트, FastAPI 서버, 웹 다운로드/버전관리 페이지를 AI를 적극 활용해 통합 학습하는 저장소입니다.

## Fixed Stack
- Unreal Engine 5.7.3
- VSCode workspace 기반 개발
- Dedicated Server 기반 세션형 라운드 PvP
- Python FastAPI + PostgreSQL
- Web (로그인 + 게임 버전 히스토리/다운로드)
- CI/CD + 로그 대시보드

## Goal and Definition of Done
12주 내 아래 End-to-End 흐름이 동작하면 완료로 간주합니다.

1. 웹에서 로그인 후 최신 게임 버전 확인
2. 게임 실행 후 서버 로그인
3. 라운드 플레이 후 결과/점수 저장
4. 웹/API에서 저장된 결과와 버전 정보 재확인

## Architecture
```text
[Unreal Client (UE 5.7.3)]
        |
        | HTTPS (JWT)
        v
[FastAPI Backend] <----> [PostgreSQL]
        ^
        |
[Web App: Login + Version History + Download]
```

- Unreal: 세션/라운드 플레이, 결과 전송
- Backend: 인증, 매치 이벤트, 점수/버전 API
- Web: 로그인, 최신 버전/히스토리 확인, 다운로드 링크 제공

## Repository Structure
```bash
AiStudy/
├─ TEMP/                      # 소스컨트롤 제외 대상 임시 파일 보관
├─ REF/                       # 소스컨트롤 제외 대상 참고 자료 보관
└─ FSWA/                      # 학습 내용 버전 관리를 위한 저장소
   ├─ Client/                 # 클라이언트 학습/실습 코드
   ├─ Server/                 # 서버 학습/실습 코드
   ├─ Web/                    # 웹 학습/실습 코드
   └─ README.md
```

## Module READMEs
- Client 실습 목표: `Client/README.md`
- Server 실습 목표: `Server/README.md`
- Web 실습 목표: `Web/README.md`

## 12-Week Roadmap
### Phase 1 (Week 1-2): Unreal 실전 베이스
- 산출물: Dedicated Server 빌드/실행 체인, 세션 생성/참가/종료
- 포인트: 라운드 상태 머신(Waiting/InProgress/Result), VSCode 디버깅 분리
- Done: 2인 테스트 세션을 로컬에서 재현 가능

### Phase 2 (Week 3-4): 멀티플레이 권한/동기화 안정화
- 산출물: 핵심 액터 replication 정책, RPC 경계 확정
- 포인트: 서버 authoritative 판정, 지연/손실 환경 점검
- Done: 라운드 결과 일관성 검증 체크 통과

### Phase 3 (Week 5-6): FastAPI MVP
- 산출물: 인증/매치/점수 API + DB 마이그레이션
- 포인트: JWT, 에러코드 규약, OpenAPI 문서
- Done: Postman 또는 curl 기준 핵심 API 통과

### Phase 4 (Week 7-8): Unreal-Backend 통합
- 산출물: 게임 로그인, 매치 시작/종료 이벤트 저장, 점수 업로드
- 포인트: 토큰 만료/재시도/오류 처리 표준화
- Done: 게임 클라이언트에서 API 연동 End-to-End 성공

### Phase 5 (Week 9-10): Web + 1차 배포
- 산출물: 로그인, 최신 버전/히스토리, 다운로드 링크 페이지
- 포인트: 권한 라우팅, 배포 환경변수, CORS/HTTPS
- Done: 클라우드에서 웹+서버 1회 통합 검증

### Phase 6 (Week 11-12): CI/CD + 로그 대시보드 + 안정화
- 산출물: 파이프라인, 운영 로그 대시보드, 최종 데모 시나리오
- 포인트: 회귀 테스트, 장애 원인 추적, 릴리스 노트
- Done: 데모 리허설 1회 이상 완료

## Public API Draft
### Auth
- `POST /auth/register`
- `POST /auth/login`
- `GET /me`

### Match and Score
- `POST /matches/start`
- `POST /matches/end`
- `POST /scores`
- `GET /scores/me`

### Game Version
- `GET /game/version/latest`
- `GET /game/version/history`
- `POST /game/version/publish` (admin)

상세 요청/응답 스키마는 `docs/api`에 분리 관리합니다.

## Study Workflow (AI-First)
주당 8~10시간 기준으로 아래 루틴을 유지합니다.

1. 주간 목표 1~2개를 "실행 가능한 결과"로 정의
2. 구현 세션(90~120분) 진행
3. AI로 설계/코드리뷰/리스크 점검
4. `notes/weekly`에 로그 기록

### Weekly Log Template
```md
### YYYY-MM-DD
- 이번 세션 목표:
- 구현/검증 내용:
- 실패/이슈:
- AI에게 물어본 핵심 질문:
- 다음 액션:
```

## Test Checklist
### Network
- 2인 세션 동기화 일관성
- 이탈/재접속 시 상태 안정성

### API
- 인증 성공/실패/만료 토큰 처리
- 매치 시작/종료 이벤트 순서/무결성

### Integration
- 웹 로그인 -> 게임 실행 -> 플레이 -> 점수 저장 -> 웹/API 재확인

### Deployment
- 클라우드 1회 배포 성공
- 운영 로그에서 인증 실패율/에러율 확인 가능

## Working Rules
- Unreal 기초 학습보다 통합/운영/디버깅 중심으로 진행
- 모든 완료 기준은 "실행 데모 가능 여부"로 판정
- 변경사항은 문서(`docs/*`)와 함께 관리

## Milestones
- [ ] 폴더 구조 초기화 (`projects`, `docs`, `notes/weekly`)
- [ ] UE 5.7.3 Dedicated Server 베이스 프로젝트 생성
- [ ] FastAPI 인증/매치/점수 MVP 완성
- [ ] 웹 로그인/버전관리 페이지 완성
- [ ] 클라우드 1회 배포 + 통합 데모 완료

## Next Docs
- API 상세: `docs/api`
- 배포 런북: `docs/deploy`
- 아키텍처 노트: `docs/architecture`
