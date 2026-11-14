# Node.js 풀스택 체크리스트

Node.js와 TypeScript로 프론트와 백엔드를 함께 볼 때 쓰는 체크리스트입니다.
각 문서는 공통, 프론트엔드, 백엔드 순입니다. 필요한 문서만 열면 됩니다.

| 문서 | 용도 | 언제 쓰나 |
|------|------|-----------|
| [refactoring.md](./refactoring.md) | 코드 구조·타입·품질 개선 | 정기 리팩토링, PR 리뷰 |
| [migration.md](./migration.md) | 런타임·프레임워크·라이브러리·DB 전환 | 버전 업그레이드, 기술 스택 교체 |
| [performance.md](./performance.md) | 프론트엔드 렌더링/번들, 백엔드 처리량/지연 | 성능 이슈 대응, 릴리스 전 점검 |
| [security-operations.md](./security-operations.md) | 보안, 빌드, 배포, 관측성 | 배포 파이프라인 구성, 보안 점검 |

### 대상 스택 예시
- **공통**: Node.js (LTS), TypeScript, npm / pnpm / yarn, ESLint, Prettier, Vitest / Jest
- **프론트엔드**: React, Next.js, Vite, React Router, TanStack Query, Zustand / Redux 등
- **백엔드**: Express, Fastify, NestJS, Prisma / TypeORM / Drizzle, PostgreSQL / MySQL / MongoDB, Redis

---

## 우선순위 가이드

### 🔴 높음 (즉시 대응)
- any 타입 제거
- 무한 루프 가능성
- 메모리 누수
- 보안 취약점
- 에러 처리 누락
- 처리되지 않은 Promise rejection / 이벤트 루프 블로킹 (백엔드)
- 인증·인가 누락, SQL/NoSQL Injection (백엔드)
- 지원 종료(EOL)된 Node.js 런타임 사용

### 🟡 중간 (계획된 작업)
- Props Drilling 개선
- 성능 최적화
- 테스트 커버리지 증대
- 타입 안정성 강화
- 코드 중복 제거
- N+1 쿼리, 인덱스 누락 해결 (백엔드)
- 레이어 분리(Controller / Service / Repository) (백엔드)
- 메이저 버전 마이그레이션 계획 수립

### 🟢 낮음 (점진적 개선)
- 문서화 보강
- 네이밍 일관성
- 코드 주석 개선
- 파일 구조 정리
- 모노레포 도입 / 패키지 경계 정리

---

## 체크리스트 활용법

1. **프로젝트 시작 시**: 전체 체크리스트 검토하여 베이스라인 설정
2. **PR 리뷰**: 해당 섹션의 체크리스트 적용
3. **정기 리팩토링**: 우선순위별로 분기마다 처리
4. **온보딩**: 새 팀원에게 프로젝트의 현황 전달
5. **마이그레이션 전**: [migration.md](./migration.md)의 "사전 준비"와 "롤백 계획"을 먼저 완료
6. **성능 개선 시**: 측정 → 병목 확인 → 개선 → 재측정 순서를 지키고, 측정 없이 최적화하지 않기

---

## 참고 자료

- [Node.js 공식 문서](https://nodejs.org/docs/latest/api/)
- [Node.js 릴리스 일정](https://nodejs.org/en/about/previous-releases)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [React 공식 문서](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
