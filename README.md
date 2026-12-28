### 장홍재

AI 채용 평가 플랫폼을 2023년부터 만들어 왔습니다.
사람이 하던 검토 공정을 자동화하는 일과, 대량 인입이나 장애 상황에서도 멈추지 않는 구조를 만드는 일을 주로 했습니다.

---

#### 공개 레포

실무에서 설계했던 패턴을 도메인을 걷어내고 백지에서 다시 구현한 것들입니다.

**[lease-queue](https://github.com/janghongjae/lease-queue)**
여러 인스턴스가 공유 저장소 하나를 단일 원본으로 두고 나눠 쓰는 작업 큐. 선점만 원자화해서 기존 실행 모델을 그대로 둔 채 분산 안전성과 무중단 배포를 얻는다.
`Java 21` `Spring Boot` `Redis(Lua)`

**[verdict-calibration](https://github.com/janghongjae/verdict-calibration)**
자동 판정의 확정 기준을 항목별로 산출한다. 목표를 임계값이 아니라 허용 오판 통과율로 두고, 불일치율 신뢰구간 상한이 목표를 넘지 않는 지점을 고른다. 표본이 적은 항목은 상한이 넓어져 자동 확정에서 저절로 빠진다.
`Java 21`

**[report-composer](https://github.com/janghongjae/report-composer)**
공통 리포트 위에 테넌트별 변형을 얹는 렌더링. 신규 테넌트는 설정만 추가하면 되고 권한 밖 섹션은 출력에서 빠진다. 웹·인쇄·엑셀 3종.
`Java 21` `Spring Boot`

#### 기술 노트

- [멀쩡한 파드가 계속 죽던 이유](https://github.com/janghongjae/lease-queue/blob/main/docs/01-managed-redis-healthcheck-pitfalls.md)
  세션을 관리형 Redis로 외부화하며 겪은 두 함정. 커넥션이 용도별로 갈려 헬스체크만 인증에 실패하던 문제와, 헬스 지표가 막힌 관리 명령에 의존해 정상 인스턴스가 재기동 루프에 빠지던 문제.
- [돌아가는 서비스의 실행 모델을 7개로 쪼개서 바꾸기](https://github.com/janghongjae/lease-queue/blob/main/docs/02-incremental-migration.md)
  대기열을 메모리에서 공유 저장소로 옮길 때 PR을 나눈 순서와 그 기준. 왜 적재를 먼저 옮기고 소비를 나중에 옮겼는지.

#### 기술 스택

| | |
| --- | --- |
| Language | Java |
| Framework | Spring Boot, Spring Session |
| Build | Maven, Gradle |
| Data | MariaDB, PostgreSQL, MongoDB, SQLite, Redis |
| Infra | Kubernetes, AWS, TeamCity, Argo CD |
| Frontend | JavaScript, jQuery |

---

[블로그](https://moorenew.tistory.com/) · wkdghdwo12@naver.com
