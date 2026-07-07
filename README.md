
# 🚨 Mindam (민담)

### 🔗 Repositories

Frontend | [mindam-frontend](https://github.com/team-ssaika/mindam-frontend)  
Backend | [mindam-backend](https://github.com/team-ssaika/mindam-backend)  
AI | [mindam-ai](https://github.com/team-ssaika/mindam-ai)

---

"제보는 쉽게, 처리는 편리하게"  
생활 속 위험과 불편을 시민이 빠르게 제보하고, 담당자는 AI가 정리한 정보를 바탕으로 효율적으로 처리할 수 있도록 만든 모바일 민원 제보 서비스, **민담(Mindam)** 입니다.


> **SSAFY X Kakao Tech Bootcamp AI Hackathon 카카오대표이사상 수상 프로젝트**

- 플랫폼 : Mobile App
- 개발 인원 : 7명
- 기관 : 카카오 · 삼성전자


![민담 프리뷰](README_IMG/preview.png)


## 👥 Team Members

| Position | Members |
| --- | --- |
| Frontend | 박서연, 양혜지 |
| Backend | 남우성, 박정훈, 이가은, 이승형 |
| AI | 허원영 |

---

## 📌 Project Overview

시민은 싱크홀, 파손된 보도블록, 쓰레기 무단투기, 쓰러진 나무, 길가의 취객 같은 생활 속 위험 상황을 발견해도 어디에 신고해야 할지 모르거나 절차가 번거로워 제보를 망설이기 쉽습니다.

기존 민원 서비스는 작성 과정이 복잡하고, 접수 이후 내 민원이 어떻게 처리되고 있는지 확인하기 어렵습니다. 담당자 입장에서도 담당 기관이 불분명한 민원, 반복·중복 민원이 많아 처리 효율이 떨어질 수 있습니다.

민담은 이 문제를 해결하기 위해 시민은 쉽게 제보하고, 담당자는 AI 기반 분류와 추천 정보를 바탕으로 더 빠르게 처리할 수 있는 흐름을 목표로 했습니다.

---

## ✨ Key Features

### 1. 시민용 간편 제보 플로우

- 한 줄 텍스트와 사진만으로 시작하는 간편 제보
- 위치 정보와 함께 민원 내용을 정리하는 단계형 작성 흐름
- 제보 이후 내 민원 목록과 상세 현황 확인

### 2. 지도 기반 민원 조회

- 현재 위치 주변 민원을 지도 마커로 시각화
- 주변 제보를 카드 형태로 확인하는 모바일 중심 UI
- 시민용 화면과 담당자용 화면에서 목적에 맞는 정보 제공

### 3. 담당자용 민원 관리

- 접수된 민원 목록 및 상세 정보 확인
- 접수 대기, 처리 중, 처리 완료 등 상태 기반 관리
- 중복 민원 그룹과 이관 요청 정보 확인

### 4. AI 기반 민원 분석

- 멀티모달 입력 기반 민원 구조화
- 다단계 분류와 유사 사례 보강
- 담당 기관 및 부서 추천
- 유사 제보 임베딩 및 챗봇 기능 제공

---

## 🖼️ Screen Preview

### Core Screens

<table>
  <tr>
    <th width="33%"><div align="center">시민용 제보 화면</div></th>
    <th width="33%"><div align="center">지도 기반 조회 화면</div></th>
    <th width="33%"><div align="center">담당자용 관리 화면</div></th>
  </tr>
  <tr>
    <td align="center">
      <img src="README_IMG/report-flow.png" alt="시민용 제보 화면" width="100%">
    </td>
    <td align="center">
      <img src="README_IMG/map-home.png" alt="지도 기반 조회 화면" width="100%">
    </td>
    <td align="center">
      <img src="README_IMG/officer-dashboard.png" alt="담당자용 관리 화면" width="100%">
    </td>
  </tr>
  <tr>
    <td>한 줄 텍스트와 사진으로 시작하는 간편 제보 흐름을 보여주는 화면</td>
    <td>현재 위치 주변 민원을 마커와 카드 리스트로 함께 보여주는 홈 화면</td>
    <td>상태 기반 민원 목록과 상세 확인 흐름을 보여주는 담당자 화면</td>
  </tr>
</table>

### Additional Screens

<table>
  <tr>
    <th width="33%"><div align="center">내 민원 조회</div></th>
    <th width="33%"><div align="center">민원 상세 / AI 결과</div></th>
    <th width="33%"><div align="center">민원 상세 추가 화면</div></th>
  </tr>
  <tr>
    <td align="center">
      <img src="README_IMG/my-reports.png" alt="내 민원 조회 화면" width="100%">
    </td>
    <td align="center">
      <img src="README_IMG/report-detail.png" alt="민원 상세 화면" width="100%">
    </td>
    <td align="center">
      <img src="README_IMG/report-detail-extra.png" alt="민원 상세 추가 화면" width="100%">
    </td>
  </tr>
  <tr>
    <td>사용자가 제출한 민원의 현황을 확인하는 화면</td>
    <td>요약 정보, 추천 담당 부서, 유사 제보를 확인하는 상세 화면</td>
    <td>홈 화면에서 민원 상세 정보를 확인하는 추가 화면</td>
  </tr>
</table>

---

## 🧰 Tech Stack

## 🔵 Frontend

<div align="center">
  <img src="https://img.shields.io/badge/Expo-54-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo">
  <img src="https://img.shields.io/badge/React_Native-0.81-61DAFB?style=for-the-badge&logo=react&logoColor=111111" alt="React Native">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=111111" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Expo_Router-6-000000?style=for-the-badge" alt="Expo Router">
  <img src="https://img.shields.io/badge/TanStack_Query-v5-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" alt="TanStack Query">
  <img src="https://img.shields.io/badge/Zustand-5-3F3F3F?style=for-the-badge" alt="Zustand">
  <img src="https://img.shields.io/badge/Kakao_SDK-Mobile-FFCD00?style=for-the-badge" alt="Kakao SDK">
</div>

| Category | Stack |
| --- | --- |
| Language | TypeScript |
| Framework | Expo 54, React Native 0.81, React 19 |
| Routing | Expo Router |
| Data / State | TanStack Query, Axios, Zustand |
| Device APIs | Expo Secure Store, Expo Location, Expo Notifications |
| External SDK | Kakao SDK for React Native |

---

## 🟣 Backend

<div align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white">
  <img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black">
  <img src="https://img.shields.io/badge/S3/R2-569A31?style=for-the-badge&logo=amazonaws&logoColor=white">
</div>

| Category | Stack |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot |
| Security | Spring Security, JWT |
| Data | Spring Data JPA, Redis, PostgreSQL |
| External | Firebase Cloud Messaging, S3-compatible object storage, WebClient |
| Build Tool | Gradle |

---

## 🟠 AI

<div align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/Uvicorn-2C3E50?style=for-the-badge" alt="Uvicorn">
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white">
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white">
  <img src="https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge" alt="uv">
</div>

| Category | Stack |
| --- | --- |
| Language | Python 3.12 |
| Framework | FastAPI |
| Server | Uvicorn |
| AI / LLM | OpenAI API, text-embedding-3-small |
| Data Modeling | Pydantic |
| Package Management | uv |

---

## 📱 User Flow

### 시민

`로그인 -> 지도 홈 -> 간편 제보 작성 -> 제출 -> 내 민원 조회 -> 상세 확인`

### 담당자

`로그인 / 역할 선택 -> 담당자 홈 -> 접수 민원 확인 -> 상세 확인 -> 상태 변경 / 이관 요청 확인`

---

## 🔗 Repository Structure

민담 프로젝트는 구현 영역을 분리한 멀티 레포 구조로 관리했습니다.

| Repository | Description |
| --- | --- |
| `mindam-frontend` | 시민용 제보 UI, 지도 기반 조회 화면, 담당자용 관리 화면 구현 |
| `mindam-backend` | 인증, 민원 처리 API, 데이터 관리, 알림 처리 |
| `mindam-ai` | 민원 요약, 분류, 유사 사례 분석, 담당 부서 추천 로직 |

---

## 🌿 Branch Strategy

민담 프로젝트는 **Frontend / Backend / AI를 분리한 Multirepo 구조**로 개발했습니다.

### Branch Rules

| Item | Rule |
| --- | --- |
| Base Branch | `main` |
| Feature Branch | `feature/{position}/{issue-number}-{description}` |
| Merge | Pull Request를 통해 `main` 으로 병합 |
| Repository Scope | `mindam-frontend`, `mindam-backend`, `mindam-ai` 각각 독립 운영 |

### Branch Examples

| Position | Example Branch |
| --- | --- |
| Frontend | `feature/fe/301-login-ui` |
| Backend | `feature/be/245-auth-jwt` |
| AI | `feature/ai/123-report-summary` |

### Collaboration Flow

```text
mindam-frontend
main
└── feature/fe/{issue-number}-{description}

mindam-backend
main
└── feature/be/{issue-number}-{description}

mindam-ai
main
└── feature/ai/{issue-number}-{description}
```

### Why Multirepo

| Point | Description |
| --- | --- |
| 역할 분리 | 프론트엔드, 백엔드, AI 서버의 책임을 명확히 나눌 수 있습니다. |
| 이력 관리 | 저장소별 변경 이력을 독립적으로 관리할 수 있습니다. |
| 운영 유연성 | 서비스별 개발, 테스트, 배포를 개별적으로 운영하기에 유리합니다. |
| 협업 효율 | 도메인별 협업 범위를 분리해 관리 효율을 높일 수 있습니다. |

---

## 🗂️ ERD

![ERD](README_IMG/erd.png)
