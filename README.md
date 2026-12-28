# Press Media Recommendation Backend

VAN AI혁신부 「4-1. 기자·언론사 DB」 Backend.

언론사와 기자 정보를 관리하고, 기자의 전문 분야와 최근 기사 키워드를 기반으로
보도 주제에 적합한 기자를 자동 추천하는 Spring Boot 기반 백엔드 시스템이다.

> 기자 및 언론사 데이터를 관리하고, 기사 주제와 키워드에 따라 적합한 기자를
> 추천하는 것을 목표로 한다.

- **GitHub 저장소**: https://github.com/VAN-AI-Innovation-team/press-media-recommendation-backend
- **Render 서버**: https://press-media-recommendation-backend.onrender.com/
- **Swagger**: https://press-media-recommendation-backend.onrender.com/swagger-ui/index.html
- **GitHub Actions**: https://github.com/VAN-AI-Innovation-team/press-media-recommendation-backend/actions

---

## Project Overview

- **목적**: 언론사 및 기자 정보를 체계적으로 관리하고, 기사 작성 시 주제와 키워드에 적합한 기자를 자동 추천하는 백엔드 시스템
- **주요 기능**
  - 언론사 등록 및 조회
  - 기자 등록 및 조회
  - 언론사별 기자 조회
  - 기자 정보 Validation
  - 이메일 중복 검증
  - 언론사 존재 여부 검증
  - 주제 및 키워드 기반 기자 추천
  - 기자 추천 점수 계산
  - Swagger 기반 API 문서 제공
- **Backend**: Spring Boot
- **Language**: Java 17
- **Build Tool**: Gradle 8.5
- **Database**: H2
- **Deployment**: Render
- **API Documentation**: Swagger UI

---

## Features

| 기능 | 상태 |
|---|---|
| 언론사 등록 API | ✅ 구현 |
| 언론사 목록 조회 API | ✅ 구현 |
| 기자 등록 API | ✅ 구현 |
| 기자 목록 조회 API | ✅ 구현 |
| 언론사별 기자 조회 | ✅ 구현 |
| 기자 이름 필수값 검증 | ✅ 구현 |
| 이메일 형식 검증 | ✅ 구현 |
| 이메일 중복 검증 | ✅ 구현 |
| 존재하지 않는 언론사 검증 | ✅ 구현 |
| 기자 추천 API | ✅ 구현 |
| 카테고리 기반 기자 추천 | ✅ 구현 |
| 키워드 기반 기자 추천 | ✅ 구현 |
| 기자 추천 점수 계산 | ✅ 구현 |
| Controller 테스트 | ✅ 구현 |
| Service 테스트 | ✅ 구현 |
| GitHub Actions CI | ✅ 구현 |
| Docker 기반 배포 | ✅ 구현 |
| Render 배포 | ✅ 구현 |
| Swagger API 문서 공개 | ✅ 구현 |
| 서버 상태 확인 Endpoint | ✅ 구현 |

---

## Recommendation System

기자 추천 API는 기자의 전문 분야와 최근 기사 키워드를 기반으로
추천 점수를 계산한다.

### Recommendation Score

| 기준 | 가중치 |
|---|---:|
| 카테고리 일치 | 40점 |
| 키워드 연관도 | 최대 40점 |
| 활동성 및 가용성 | 20점 |
| **총점** | **100점** |

### Recommendation Flow

```text
기사 주제 및 키워드 입력
        ↓
활동 상태가 ACTIVE인 기자 조회
        ↓
카테고리 일치 여부 확인
        ↓
최근 기사 키워드와 입력 키워드 비교
        ↓
활동성 및 가용성 점수 반영
        ↓
추천 점수 계산
        ↓
추천 점수가 높은 기자 순으로 정렬
        ↓
추천 기자 목록 반환

API
Journalist API
기자 등록
POST /api/journalists

Request:

{
  "name": "박지훈",
  "email": "park123@example.com",
  "pressId": 1
}

Success:

201 Created
기자 목록 조회
GET /api/journalists
언론사별 기자 조회
GET /api/journalists?pressId=1
기자 추천
GET /api/journalists/recommend?category=IT&keywords=AI&keywords=Java
Validation

기자 등록 과정에서 입력값을 검증한다.

필수값 검증

기자 이름이 없는 경우:

400 Bad Request
{
  "name": "name은 필수값입니다."
}
이메일 형식 검증

잘못된 이메일 형식 입력 시:

400 Bad Request
{
  "email": "올바른 이메일 형식이 아닙니다."
}
언론사 존재 여부 검증

존재하지 않는 pressId 입력 시:

404 Not Found
{
  "error": "존재하지 않는 언론사입니다. ID: 1"
}
이메일 중복 검증

이미 등록된 이메일을 사용하는 경우
중복 등록을 방지한다.

Architecture

전체적인 처리 구조는 다음과 같다.

Client
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
Database

기자 추천 기능은 별도의 추천 서비스를 통해 처리한다.

Client
  ↓
JournalistController
  ↓
JournalistRecommendService
  ↓
JournalistRepository
  ↓
ACTIVE 기자 조회
  ↓
추천 점수 계산
  ↓
추천 결과 반환
Project Structure
src/
├─ main/
│  └─ java/
│     └─ com/
│        └─ example/
│           └─ demo/
│              ├─ controller/
│              │  ├─ HomeController.java
│              │  ├─ JournalistController.java
│              │  └─ PressController.java
│              │
│              ├─ domain/
│              │  ├─ Journalist.java
│              │  ├─ JournalistStatus.java
│              │  ├─ Press.java
│              │  └─ repository/
│              │
│              ├─ dto/
│              │  ├─ JournalistRequestDto.java
│              │  ├─ JournalistResponseDto.java
│              │  └─ JournalistRecommendResponseDto.java
│              │
│              └─ service/
│                 ├─ JournalistService.java
│                 ├─ JournalistRecommendService.java
│                 └─ PressService.java
│
└─ test/
   └─ java/
      └─ com/
         └─ example/
            └─ demo/
               ├─ JournalistControllerTest.java
               └─ JournalistRecommendServiceTest.java
Requirements
Java 17
Gradle 8.5
Spring Boot
H2 Database
Installation
Clone
git clone https://github.com/VAN-AI-Innovation-team/press-media-recommendation-backend.git
cd press-media-recommendation-backend
Build

Windows:

gradlew.bat clean build
Run
gradlew.bat bootRun
Run Tests

Windows:

gradlew.bat test

또는 전체 빌드 및 테스트:

gradlew.bat clean build

테스트 및 빌드가 정상적으로 완료되면:

BUILD SUCCESSFUL

이 출력된다.

Swagger

Swagger UI를 통해 API 목록을 확인하고
각 API를 직접 테스트할 수 있다.

Local

http://localhost:8080/swagger-ui/index.html

Production

https://press-media-recommendation-backend.onrender.com/swagger-ui/index.html

Deployment

현재 Render를 통해 외부에 배포되어 있다.

Backend Server

https://press-media-recommendation-backend.onrender.com/

서버 루트 접속 시 다음 메시지를 확인할 수 있다.

Press Media Recommendation Backend is running!
Swagger UI

https://press-media-recommendation-backend.onrender.com/swagger-ui/index.html

Render Free 플랜 특성상 일정 시간 요청이 없으면 서버가 sleep 상태가 될 수 있으며,
첫 요청 시 응답까지 시간이 걸릴 수 있다.

CI/CD

GitHub Actions를 사용하여 코드 변경 시
자동으로 빌드 및 테스트를 수행한다.

GitHub Push / Pull Request
        ↓
GitHub Actions
        ↓
Gradle Build
        ↓
Test
        ↓
Build Success

Pull Request에 대해 GitHub Actions가 정상적으로 통과하는지 확인한 후
main 브랜치에 Merge하는 방식으로 관리한다.

GitHub Actions

https://github.com/VAN-AI-Innovation-team/press-media-recommendation-backend/actions

Docker

Render 배포를 위해 Dockerfile을 사용한다.

Dockerfile
    ↓
Eclipse Temurin JDK 17
    ↓
Gradle Build
    ↓
Spring Boot JAR
    ↓
Render Deployment

Docker 기반 배포 환경에서는 Spring Boot 실행용 JAR을 사용하여
애플리케이션을 실행한다.

Database

현재 개발 및 데모 환경에서는 H2 In-Memory Database를 사용한다.

spring:
  datasource:
    url: jdbc:h2:mem:testdb

현재 설정에서는 서버가 재시작되면 데이터가 초기화된다.

향후 실제 서비스 환경에서는 MySQL 등의 영속적인 데이터베이스로
확장할 수 있다.

Testing

주요 테스트 범위:

기자 정상 등록
기자 이름 누락
이메일 형식 오류
기자 추천 로직
카테고리 기반 추천
키워드 기반 추천
추천 점수 계산
API 응답 상태 검증

테스트는 다음 명령어로 실행할 수 있다.

gradlew.bat test

전체 빌드 및 테스트:

gradlew.bat clean build

최종 확인 결과:

BUILD SUCCESSFUL
8 actionable tasks: 8 executed
Implementation Status
✅ 언론사 등록 및 조회
✅ 기자 등록 및 조회
✅ 언론사별 기자 조회
✅ 기자 입력값 Validation
✅ 이메일 형식 검증
✅ 이메일 중복 검증
✅ 언론사 존재 여부 검증
✅ 기자 추천 API
✅ 카테고리 기반 추천
✅ 키워드 기반 추천
✅ 추천 점수 계산
✅ Controller 테스트
✅ Service 테스트
✅ GitHub Actions CI
✅ Docker 배포 구성
✅ Render 배포
✅ Swagger API 문서 공개
✅ 서버 상태 확인 Endpoint
GitHub Workflow

이 저장소는 다음 작업 흐름을 따른다.

GitHub Issue
    ↓
Feature Branch
    ↓
Commit
    ↓
Pull Request
    ↓
GitHub Actions CI
    ↓
Review
    ↓
Merge
    ↓
Main

주요 기능은 Issue 단위로 관리하며,
기능별 Branch에서 작업한 후 Pull Request를 통해
main 브랜치에 통합한다.

Limitations
현재 H2 In-Memory Database를 사용하므로 서버 재시작 시 데이터가 초기화된다.
기자 추천 점수는 현재 카테고리, 키워드, 이메일 존재 여부를 기반으로 계산한다.
추천 알고리즘은 향후 실제 기자 활동 데이터와 기사 데이터를 활용하여 고도화할 수 있다.
현재 시스템은 기자 및 언론사 관리와 기자 추천 기능을 중심으로 구현되어 있다.
Roadmap

향후 다음과 같은 기능으로 확장할 수 있다.

영속 DB(MySQL)
      ↓
기자 활동 이력 데이터 축적
      ↓
기사/주제별 기자 전문성 분석
      ↓
추천 알고리즘 고도화
      ↓
추천 결과 개인화
      ↓
AI 기반 기자 추천
About

Backend system for journalist and press management,
including topic-based journalist recommendation for VAN AI Innovation.
