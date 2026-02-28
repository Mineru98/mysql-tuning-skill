# mysql-tuning-skill

MySQL 쿼리 성능 튜닝 및 최적화를 위한 AI 에이전트 스킬입니다.

> **출처**: 이 스킬은 **2026 KRT Company** 및 **daalsoft@gmail.com** 님의 자료를 기반으로 정리되었습니다.

---

## 포함된 스킬 목록

| 스킬 | 대상 | 설명 |
|------|------|------|
| `mysql-tuning-skill` | MySQL (범용) | EXPLAIN, 인덱스, 조인, 트랜잭션/락, 모니터링 |
| `jpa-mysql-tuning-skill` | JPA/Hibernate (Java/Kotlin) | N+1, Fetch Join, @BatchSize, DTO Projection |
| `sqlalchemy-mysql-tuning-skill` | SQLAlchemy (Python) | joinedload, selectinload, 커넥션 풀, 세션 관리 |
| `typeorm-mysql-tuning-skill` | TypeORM (Node.js/TypeScript) | QueryBuilder, relations, bulk insert, synchronize |

---

## 스킬 플러그인 설치 가이드

### Claude Code에서 플러그인 설치

Claude Code CLI를 실행합니다.

다음 명령어로 플러그인을 설치합니다:

```bash
# 마켓플레이스 추가
claude plugin marketplace add Mineru98/mysql-tuning-skill
# 또는 채팅에서
/plugin marketplace add Mineru98/mysql-tuning-skill
```

```bash
# 플러그인 설치
claude plugin install mysql-tuning-skill
# 또는 채팅에서
/plugin install mysql-tuning-skill
```

설치 후 사용 가능한 스킬을 확인합니다:

```bash
claude plugin list
```

---

### Codex에서 설치

OpenAI Codex는 다음 경로에서 스킬을 자동으로 스캔합니다:

| 경로 | 범위 |
|------|------|
| `$CWD/.agents/skills/` | 프로젝트 단위 |
| `~/.agents/skills/` | 사용자 전역 |

#### 방법 1: skill-installer로 설치

```bash
# Codex 채팅에서 skill-installer 사용 — 전체 스킬 설치
$skill-installer install https://github.com/Mineru98/mysql-tuning-skill/tree/main/skills/mysql-tuning-skill
$skill-installer install https://github.com/Mineru98/mysql-tuning-skill/tree/main/skills/jpa-mysql-tuning-skill
$skill-installer install https://github.com/Mineru98/mysql-tuning-skill/tree/main/skills/sqlalchemy-mysql-tuning-skill
$skill-installer install https://github.com/Mineru98/mysql-tuning-skill/tree/main/skills/typeorm-mysql-tuning-skill
```

> 필요한 스킬만 골라서 설치해도 됩니다. 각 스킬은 독립적으로 동작합니다.

#### 방법 2: 수동 설치 (Git Clone)

**Linux / macOS / Git Bash:**
```bash
# 저장소 클론
git clone https://github.com/Mineru98/mysql-tuning-skill.git
cd mysql-tuning-skill

# 전체 스킬 설치 (프로젝트 단위)
mkdir -p .agents/skills
cp -r skills/* .agents/skills/

# 또는 전체 스킬 설치 (사용자 전역)
mkdir -p ~/.agents/skills
cp -r skills/* ~/.agents/skills/
```

**Windows (PowerShell):**
```powershell
# 저장소 클론
git clone https://github.com/Mineru98/mysql-tuning-skill.git
cd mysql-tuning-skill

# 전체 스킬 설치 (프로젝트 단위)
New-Item -ItemType Directory -Force -Path .agents\skills
Copy-Item -Recurse skills\* .agents\skills\

# 또는 전체 스킬 설치 (사용자 전역)
New-Item -ItemType Directory -Force -Path $env:USERPROFILE\.agents\skills
Copy-Item -Recurse skills\* $env:USERPROFILE\.agents\skills\
```

#### 개별 스킬만 설치

필요한 ORM 스킬만 선택해서 설치할 수도 있습니다:

```bash
# MySQL 범용 (ORM 미사용)
cp -r skills/mysql-tuning-skill .agents/skills/

# JPA/Hibernate (Java/Kotlin, Spring Boot)
cp -r skills/jpa-mysql-tuning-skill .agents/skills/

# SQLAlchemy (Python)
cp -r skills/sqlalchemy-mysql-tuning-skill .agents/skills/

# TypeORM (Node.js/TypeScript)
cp -r skills/typeorm-mysql-tuning-skill .agents/skills/
```

#### 스킬 비활성화 (삭제하지 않고)

```toml
# ~/.codex/config.toml
[[skills.config]]
path = "/path/to/mysql-tuning-skill/SKILL.md"
enabled = false
```

---

### Cursor에서 설치

Cursor는 다음 경로에서 스킬을 자동으로 로드합니다:

| 경로 | 범위 |
|------|------|
| `.cursor/skills/` | 프로젝트 단위 |
| `.agents/skills/` | 프로젝트 단위 |
| `~/.cursor/skills/` | 사용자 전역 |

#### 방법 1: 수동 설치 (Git Clone)

**Linux / macOS / Git Bash:**
```bash
# 저장소 클론
git clone https://github.com/Mineru98/mysql-tuning-skill.git
cd mysql-tuning-skill

# 전체 스킬 설치 (프로젝트 단위)
mkdir -p .cursor/skills
cp -r skills/* .cursor/skills/

# 또는 전체 스킬 설치 (사용자 전역)
mkdir -p ~/.cursor/skills
cp -r skills/* ~/.cursor/skills/
```

**Windows (PowerShell):**
```powershell
# 저장소 클론
git clone https://github.com/Mineru98/mysql-tuning-skill.git
cd mysql-tuning-skill

# 전체 스킬 설치 (프로젝트 단위)
New-Item -ItemType Directory -Force -Path .cursor\skills
Copy-Item -Recurse skills\* .cursor\skills\

# 또는 전체 스킬 설치 (사용자 전역)
New-Item -ItemType Directory -Force -Path $env:USERPROFILE\.cursor\skills
Copy-Item -Recurse skills\* $env:USERPROFILE\.cursor\skills\
```

> 개별 스킬만 설치하려면 `skills/*` 대신 `skills/mysql-tuning-skill` 등 원하는 스킬 폴더명을 지정하세요.

#### 방법 2: GitHub 원격 규칙으로 설치

1. Cursor에서 **Settings** → **Rules** 이동
2. **Add Rule** 클릭
3. **Remote Rule (Github)** 선택
4. 저장소 URL 입력: `https://github.com/Mineru98/mysql-tuning-skill`
5. 경로: `skills` (전체 스킬 폴더 지정)

#### 방법 3: 직접 폴더 복사

1. 이 저장소의 `skills/` 폴더 안의 원하는 스킬 폴더를 복사 (전체 설치 시 모든 폴더)
2. `.cursor/skills/` 또는 `~/.cursor/skills/` 에 붙여넣기
3. 각 스킬 폴더 내 `SKILL.md` 및 `reference/*.md` 파일 구조를 유지할 것

---

## 동작 원리

### 전체 아키텍처

```
mysql-tuning-skill/
├── .claude-plugin/
│   ├── plugin.json          ← Claude Code 플러그인 메타데이터
│   └── marketplace.json     ← 마켓플레이스 등록 정보 (4개 스킬)
│
└── skills/
    ├── mysql-tuning-skill/              ← 순수 MySQL 튜닝
    │   ├── SKILL.md                     ← 스킬 진입점 (트리거 + 진단 흐름)
    │   └── reference/
    │       ├── 01-explain.md             ← EXPLAIN 실행계획
    │       ├── 02-index.md               ← 인덱스 설계
    │       ├── 03-query-patterns.md      ← 쿼리 튜닝 패턴
    │       ├── 04-join.md                ← 조인 최적화
    │       ├── 05-transaction-lock.md    ← 트랜잭션/Lock
    │       ├── 06-config-monitoring.md   ← 설정/모니터링
    │       └── 07-checklist.md           ← 종합 체크리스트
    │
    ├── jpa-mysql-tuning-skill/           ← JPA/Hibernate + MySQL
    │   ├── SKILL.md
    │   └── reference/ (6개 파일)
    │
    ├── sqlalchemy-mysql-tuning-skill/   ← SQLAlchemy + MySQL
    │   ├── SKILL.md
    │   └── reference/ (6개 파일)
    │
    └── typeorm-mysql-tuning-skill/      ← TypeORM + MySQL
        ├── SKILL.md
        └── reference/ (6개 파일)
```

### 스킬 동작 흐름

```mermaid
flowchart TD
    A["사용자 요청<br/>예: 쿼리가 느려요"] --> B{"키워드 매칭<br/>(SKILL.md description)"}

    B -->|"MySQL 일반<br/>EXPLAIN, 인덱스, 조인"| C["mysql-tuning-skill"]
    B -->|"JPA/Hibernate<br/>N+1, Fetch Join, OSIV"| D["jpa-mysql-tuning-skill"]
    B -->|"SQLAlchemy<br/>joinedload, pool_recycle"| E["sqlalchemy-mysql-tuning-skill"]
    B -->|"TypeORM<br/>relations, QueryBuilder"| F["typeorm-mysql-tuning-skill"]

    C --> G["SKILL.md 읽기<br/>(진단 가이드 확인)"]
    D --> G
    E --> G
    F --> G

    G --> H{"필요한 reference 파일<br/>선택적 로드"}
    H -->|"실행계획 해석"| I["01-explain*.md"]
    H -->|"인덱스 설계"| J["02-index.md"]
    H -->|"N+1 문제"| K["03-n-plus-one.md"]
    H -->|"쿼리 패턴"| L["03/04-query-patterns.md"]
    H -->|"조인/Lock/설정"| M["04~07 기타 참조"]

    I --> N["레퍼런스 기반<br/>진단 + 해결책 제시"]
    J --> N
    K --> N
    L --> N
    M --> N
```

### 스킬 트리거 → 응답 과정 (상세)

```
┌────────────────────────────────────────────────────────────────────┐
│               AI 에이전트 (Claude / Codex / Cursor)                  │
│                                                                    │
│  1. 사용자 메시지 수신                                                 │
│     "JPA에서 N+1 문제가 발생해요"                                      │
│                                                                    │
│  2. SKILL.md description 키워드 매칭                                 │
│     ┌──────────────────────────────────────────────────────┐       │
│     │ description: "...N+1 문제 해결, EXPLAIN 분석..."        │       │
│     │              → jpa-mysql-tuning-skill 선택            │       │
│     └──────────────────────────────────────────────────────┘       │
│                               │                                    │
│  3. SKILL.md의 진단 가이드 참조                                        │
│     ┌──────────────────────────────────────────────────────┐       │
│     │  빠른 진단 가이드:                                      │       │
│     │  Step 1. SQL 로깅 → 01-explain-logging.md            │       │
│     │  Step 2. N+1 문제? → 03-n-plus-one.md    ← HIT!      │       │
│     │  Step 3. 인덱스?   → 02-index.md                      │       │
│     │  Step 4. 쿼리패턴? → 04-query-patterns.md             │       │
│     │  Step 5. ORM 함정? → 05-orm-pitfalls.md              │       │
│     └──────────────────────────────────────────────────────┘       │
│                               │                                    │
│  4. 필요한 레퍼런스 파일 선택적 로드                                      │
│     ┌──────────────────────────────────────────────────────┐       │
│     │  view("reference/03-n-plus-one.md")                  │       │
│     │  → Fetch Join, @BatchSize, EntityGraph 해결책 로드     │       │
│     └──────────────────────────────────────────────────────┘       │
│                               │                                    │
│  5. 레퍼런스 기반 구체적 답변 생성                                       │
│     "N+1 문제를 해결하려면 @BatchSize(size=100)을..."                  │
└────────────────────────────────────────────────────────────────────┘
```

### MySQL 일반 튜닝 진단 흐름

```mermaid
flowchart TD
    START["쿼리가 느려요"] --> EXPLAIN["EXPLAIN 실행<br/>01-explain.md"]

    EXPLAIN --> CHECK_TYPE{"type 확인"}
    CHECK_TYPE -->|"type = ALL<br/>(풀 테이블 스캔)"| INDEX["인덱스 확인/설계<br/>02-index.md"]
    CHECK_TYPE -->|"Using temporary<br/>Using filesort"| QUERY["쿼리 패턴 최적화<br/>03-query-patterns.md"]
    CHECK_TYPE -->|"type = ref/range<br/>(인덱스 사용 중)"| NEXT{"그래도 느린가?"}

    INDEX -->|"인덱스 있는데 안 탐"| QUERY
    INDEX -->|"인덱스 추가로 해결"| DONE["해결"]

    QUERY -->|"좌변 함수 제거<br/>OR to IN 변환 등"| DONE

    NEXT -->|"조인이 느림"| JOIN["조인 최적화<br/>04-join.md"]
    NEXT -->|"쿼리는 빠른데<br/>응답이 느림"| LOCK["Lock/트랜잭션 확인<br/>05-transaction-lock.md"]
    NEXT -->|"전반적으로 느림"| CONFIG["시스템 설정 점검<br/>06-config-monitoring.md"]

    JOIN --> DONE
    LOCK --> DONE
    CONFIG --> DONE
```

### ORM별 스킬 진단 흐름

```mermaid
flowchart TD
    START["ORM 쿼리가 느려요"] --> LOG["SQL 로깅 켜기<br/>01-explain-logging.md"]

    LOG --> CHECK_COUNT{"발생 쿼리 수 확인"}

    CHECK_COUNT -->|"쿼리가 N번 반복<br/>(N+1 문제)"| N1["N+1 해결<br/>03-n-plus-one.md"]
    CHECK_COUNT -->|"쿼리 수는 정상"| EXPLAIN_CHECK{"EXPLAIN 확인"}

    N1 -->|JPA| N1_JPA["Fetch Join<br/>@BatchSize<br/>EntityGraph"]
    N1 -->|SQLAlchemy| N1_SA["joinedload<br/>selectinload<br/>subqueryload"]
    N1 -->|TypeORM| N1_TO["relations<br/>leftJoinAndSelect"]

    EXPLAIN_CHECK -->|"풀스캔 발생"| IDX["인덱스 확인<br/>02-index.md"]
    EXPLAIN_CHECK -->|"인덱스 사용 중"| QP["쿼리 패턴 점검<br/>04-query-patterns.md"]

    IDX --> DONE["해결"]
    QP --> PITFALL["ORM 특유 함정 확인<br/>05-orm-pitfalls.md"]
    N1_JPA --> DONE
    N1_SA --> DONE
    N1_TO --> DONE
    PITFALL --> DONE
```

### 스킬 구성 요소 요약

```
┌────────────────────────────────────────────────────────────────────┐
│                         스킬 플러그인 구성                             │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌──────────────┐    ┌──────────────────────────────────────┐      │
│  │  plugin.json │───>│           marketplace.json           │      │
│  │ (메타데이터) │    │           (4개 스킬 등록)                 │      │
│  └──────────────┘    └──────────────────────────────────────┘      │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                       skills/ 디렉토리                         │  │
│  │                                                              │  │
│  │  ┌─────────────────────┐  ┌───────────────────────────────┐  │  │
│  │  │      SKILL.md       │  │        reference/*.md         │  │  │
│  │  │ ─────────────────── │  │ ───────────────────────────── │  │  │
│  │  │ - name (식별자)     │  │ - 01: EXPLAIN/SQL 로깅          │  │  │
│  │  │ - description       │  │ - 02: 인덱스 설계               │  │  │
│  │  │   (트리거 키워드)   │─>│ - 03: N+1 / 쿼리패턴              │  │  │
│  │  │ - 사용 흐름         │  │ - 04: 조인 / 쿼리패턴             │  │  │
│  │  │ - 핵심 원칙         │  │ - 05: 트랜잭션 / ORM 함정         │  │  │
│  │  │ - 빠른 진단 가이드  │  │ - 06: 설정 / 체크리스트             │  │  │
│  │  └─────────────────────┘  │ - 07: 체크리스트 (MySQL)        │  │  │
│  │                           └───────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│   핵심: SKILL.md가 "진입점 + 라우터" 역할을 하고,                         │
│         reference/*.md가 "실제 지식 베이스" 역할을 한다.                 │
└────────────────────────────────────────────────────────────────────┘
```

---

## 사용 방법

- **자동 적용**: MySQL 쿼리 성능, EXPLAIN, 인덱스, 조인 튜닝, N+1 문제 등 관련 요청 시 에이전트가 컨텍스트에 맞는 스킬을 자동으로 적용합니다.
- **수동 호출**: Agent 채팅에서 `/` 입력 후 `mysql-tuning` 검색하여 직접 호출할 수 있습니다.
- **ORM 자동 감지**: JPA, SQLAlchemy, TypeORM 관련 코드나 질문이 감지되면 해당 ORM 전용 스킬이 우선 적용됩니다.

---

## 라이선스

MIT License
