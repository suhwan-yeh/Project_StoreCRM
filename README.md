# StoreCRM | 다중 매장 고객관리 시스템

한 계정으로 여러 매장의 고객 정보와 방문·매출 내역을 관리하고, 포인트 적립·쿠폰 발급과 고객 등급별 마케팅 문구 생성을 지원합니다.

![Java 25](https://img.shields.io/badge/Java-25-2563EB?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot 4](https://img.shields.io/badge/Spring_Boot-4-4B8B3B?style=flat-square&logo=springboot&logoColor=white) ![MySQL 8](https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white) ![AWS EC2 · S3](https://img.shields.io/badge/AWS-EC2%20%2B%20S3-D95700?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-1664C0?style=flat-square&logo=githubactions&logoColor=white)

| 항목 | 내용 |
| --- | --- |
| 프로젝트 형태 | 5인 팀 프로젝트 |
| 배포 기간 | 시연 운영 |
| 배포 주소 | [https://www.crm.n-e.kr/](https://www.crm.n-e.kr/) |

**목차**  
[배수환 · 부팀장](#배수환--부팀장) · [프로젝트 소개](#프로젝트-소개) · [주요 기능](#주요-기능) · [기술 스택](#기술-스택) · [시스템 구조](#시스템-구조)  
[ERD와 API 설계](#erd와-api-설계) · [팀원 및 담당](#팀원-및-담당) · [문제 해결 기록](#문제-해결-기록) · [로컬 실행과 테스트](#로컬-실행과-테스트)

## 배수환 · 부팀장

팀원이 기능 개발과 검증에 집중할 수 있도록 GitHub Actions에서 빌드·테스트를 자동화하고, AWS EC2에 새 버전을 배포하는 흐름을 구성했습니다. 도메인, HTTPS, Google 로그인까지 배포 환경에서 연결했습니다.

| 담당 작업 | 구현 및 검증 | 관련 코드 |
| --- | --- | --- |
| **CI · 빌드 및 테스트 자동화** | PR과 `main`·`develop` push에서 Gradle 빌드와 테스트를 실행했습니다. 팀 저장소에서는 `develop → main`으로 통합 경로를 제한했습니다. | [CI 워크플로](docs/deployment/ci.yml) |
| **CD · S3와 EC2 배포** | JAR를 실행별 경로로 S3에 저장하고, EC2에서 내려받아 SHA-256을 검증한 뒤 교체하도록 구성했습니다. | [CD 워크플로](docs/deployment/cd.yml) · [EC2 IAM 정책](deploy/iam-ec2-role-policy.json) |
| **서버 운영 · 기동 확인** | `systemd`로 Spring Boot를 실행하고 `dev`·`prod` 환경변수를 분리했습니다. 배포 후 서비스 실행 상태와 `/login` 응답을 검사했습니다. | [systemd 서비스](deploy/crm.service) · [환경 설정 예시](deploy/crm.env.example) |
| **도메인 · HTTPS · OAuth** | Nginx에서 HTTPS 요청을 받아 Spring Boot로 전달하도록 구성했습니다. Google OAuth 콜백 주소를 HTTPS 배포 도메인에 맞추고 로그인 화면의 응답을 확인했습니다. | [Google OAuth 점검 안내](docs/guides/google-oauth-network-guide.html) |

## 프로젝트 소개

StoreCRM은 소규모 매장 운영자를 위한 다중 매장 고객관리 서비스입니다. 운영자는 자신이 소유한 매장을 기준으로 고객과 거래 내역을 관리하고, 플랫폼 관리자는 사장님 계정과 매장 연결 현황을 관리합니다.

## 주요 기능

| 서비스 영역 | 주요 기능 |
| --- | --- |
| 매장 운영 | 소유 매장 선택, 고객 등록·검색, 방문·포인트·쿠폰 관리 |
| 운영 현황·마케팅 | 기간별 매출·방문 지표, RFM 고객 분류, AI 마케팅 문구 생성 |
| 플랫폼 관리 | 사장님 계정·매장 관리, 소유권에 따른 데이터 접근, 고객 정보 처리 |

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 언어·빌드 | Java 25, Gradle |
| 백엔드·인증 | Spring Boot 4, Spring Data JPA, Spring Security, Google OAuth2 |
| 데이터베이스 | MySQL 8 |
| 화면 | Thymeleaf |
| CI/CD | GitHub Actions |
| 인프라 | AWS EC2·S3·IAM, Nginx, systemd |

## 시스템 구조

### 서비스 요청과 배포 흐름

```mermaid
flowchart TD
    Main["GitHub main"] --> Actions["GitHub Actions · Gradle 빌드와 테스트"]
    Actions --> S3["AWS S3 · JAR 보관"]
    S3 --> Release["EC2 · JAR 다운로드 및 SHA-256 검증"]
    Release --> Systemd["systemd · 서비스 재시작"]
    Systemd --> App["Spring Boot"]
    Browser["사용자 브라우저"] --> Nginx["Nginx · HTTPS"]
    Nginx --> App
    App --> DB["MySQL 8"]
```

## ERD와 API 설계

| 문서 | 확인할 내용 |
| --- | --- |
| [ERD](docs/architecture/04_SaaS_ERD.md) | 회원과 다중 매장의 소유 관계, 고객별 방문·포인트·쿠폰 이력 |
| [API 설계](docs/architecture/05_SaaS_API.md) | 업무별 요청·응답과 방문 등록 재요청 처리 |

## 팀원 및 담당

| 팀원 | 역할 | 담당 영역 |
| --- | --- | --- |
| 김순민 | 팀장 | 고객 관리 · 관리자 기능 · 기능 통합 |
| **배수환** | **부팀장** | **인프라 · 빌드·테스트 자동화 · 배포** |
| 황현우 | 팀원 | 인증 · 회원 · 매장 |
| 이재준 | 팀원 | 방문 · 포인트 · 쿠폰 |
| 한상희 | 팀원 | 분석 · RFM · AI |

[팀 원본 저장소](https://github.com/sm-k-dev/team1crm) · [포트폴리오 기준 커밋](https://github.com/sm-k-dev/team1crm/commit/5125e238b72843a0349e1af8368490221de633fa)

## 문제 해결 기록

| 문제 | 확인한 부분 | 조치 |
| --- | --- | --- |
| S3 권한 오류 | GitHub Actions의 업로드 권한과 EC2의 다운로드 권한을 나누어 확인했습니다. | 각 실행 주체에 필요한 S3 권한을 부여했습니다. |
| 환경변수·프로필 불일치 | 서비스 로그로 설정 적용과 재기동 여부를 확인했습니다. | EC2 서비스 환경 파일에 운영 프로필과 DB 연결 정보를 지정했습니다. |
| 도메인 적용 후 로그인 확인 | HTTPS 접속과 Google OAuth 콜백을 배포 주소에서 확인했습니다. | Nginx 리버스 프록시, HTTPS 인증서, Google OAuth 리디렉션 URI를 배포 주소에 맞췄습니다. |

**팀 배포 검증 · 2026년 11월 27일**  
[CI 실행 기록](https://github.com/sm-k-dev/team1crm/actions/runs/45904615721) · [CD 실행 기록](https://github.com/sm-k-dev/team1crm/actions/runs/45904615776) · [팀 서비스 로그인](https://www.crm.n-e.kr/login)  
팀 저장소의 CI·CD 성공과 공개 HTTPS 로그인 화면의 HTTP 200을 확인했습니다.

팀의 워크플로 원본을 [CI](docs/deployment/ci.yml)와 [CD](docs/deployment/cd.yml)에 보관했습니다. 빌드·테스트와 운영 배포는 팀 저장소의 GitHub Actions에서 실행했습니다.

## 로컬 실행과 테스트

<details>
<summary>환경변수와 실행 명령 보기</summary>

### 1. 준비

JDK 25와 MySQL 8을 준비하고 개발용 `crm` 데이터베이스를 생성합니다.

### 2. 환경변수

[.env.example](.env.example)의 이름으로 IDE나 실행 프로세스에 값을 지정합니다.

| 항목 | 설정 |
| --- | --- |
| 프로필과 포트 | `SPRING_PROFILES_ACTIVE=dev`, `SERVER_PORT=8082` |
| MySQL | `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` |
| 인증과 메일 | `JWT_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `MAIL_USERNAME`, `MAIL_APP_PASSWORD` |
| AI 기능 | `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` |

Google OAuth를 로컬에서 사용할 때 콜백 주소는 `http://localhost:8082/login/oauth2/code/google`입니다. 운영 프로필과 DB 초기화는 [상세 환경 설정](docs/ENVIRONMENT_SETUP.md)을 참고하세요.

### 3. 실행

Windows PowerShell에서 다음 명령으로 실행하고 `http://localhost:8082/login`에 접속합니다.

```powershell
.\gradlew.bat bootRun
```

자동 테스트는 `.\gradlew.bat test`로 실행합니다. macOS·Linux에서는 `bash ./gradlew bootRun` 또는 `bash ./gradlew test`를 사용합니다.

</details>
