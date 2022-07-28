# Project-List

1. [산길(22.04.22-22.06.03) / 팀프로젝트](#1-산길-팀프로젝트)<br>
2. [Slack 클론 코딩(22.04.15-22.04.21) / 팀프로젝트](#2-slack-clone-coding-팀프로젝트)<br>
3. [Eyetravel(22.04.8-22.04.14) / 팀프로젝트](#3-eye-travel-미니-팀프로젝트)<br>

<br>

# 1. 산길 (팀프로젝트)
![sangil_project_mainImg](https://user-images.githubusercontent.com/91959791/177091693-6975f34a-deb8-4994-bfbe-c3771d779787.png)


- 전국 등산인을 위한 등산모임 및 맵트랙킹 서비스
- react와 axios, redux를 사용하여, 등산코스를 추천하고 기록하는 서비스를 제공하는 웹사이트 구축(기획, 개발, 배포)
- ‘산길’은 유저들이 모여 등산코스를 추천하고 기록하는 서비스입니다. <br>
등산 모임을 만들어 같이 등산할 파티를 구성해 같이 등산을 진행하고 피드도 공유해보세요!

## Introduction
**🗓 프로젝트 기간**<br>
2022.04.22 - 2022.06.03 (6주)

**💬 팀 구성**<br>
Front-End(2명), Back-End(3명), 디자이너(2명)

**🔗 link**
- [웹사이트](https://산길.com)
- [Github frontend repo](https://github.com/SanGil-Project/SanGil_FE)
- [Team notion](https://www.notion.so/4bc091b8477f44a3a14b164b8599a76f?v=ea4b50a3ab81410f88b7e31e660a1415)
- [시연영상](https://youtu.be/FaJjhkxgDtU)

## Features
- 제공페이지 : 로그인, 메인페이지, 마이페이지, 검색페이지(산검색), 동호회페이지, 트랙킹페이지, 피드페이지) 
- 카카오톡, 네이버, 구글 api를 이용한 소셜로그인
- 유저의 개인정보 수정 및 타이틀 관리가 가능한 마이페이지 
- axios와 redux를 통해 기본적인 CRUD 및 정렬기능
- kakaomap api와 geolocation를 사용해 위치 기반 서비스를 포함한 맵트랙킹 기능과 검색기능
- 웹소켓(sockjs, stomp)을 통해 실시간 채팅기능
- 모바일 환경에서 최적화를 위한 PWA 적용

**🙋‍♀️ 담당기능**
- SocialOauth를 활용해 소셜로그인(카카오, 네이버, 구글) 구현 ([코드 링크](https://velog.io/@parkksss/sparta-54-TIL))
- 유저의 개인정보 수정, 개인활동 관리, 타이틀 관리가 가능한 마이페이지
- 산 정보에대한 검색기능을 통해 검색한 리스트를 보여주는 검색페이지 
- 모임에대한 기본적인 CRUD(리스트를 확인, 생성, 수정, 삭제)가 가능하고, 원하는 모임을 검색하는 기능을 제공하는 동호회페이지
- react-kakao-maps-sdk 를 사용한 커스텀 오버레이로, 지도위에 직관적이고 브랜드에 적절한 UI(마커, 인포윈도우) 적용
- SockJs 와 Stomp 를 사용하여 웹 소켓을 구현해, 모집된 등산 모임 인원별로 실시간 채팅을 가능하게 해주는 서비스
- 반응형 웹서비스 구현을 위한 반응형 css 작업
- IntersectionObserver API를 사용한 무한스크롤 구현 ([코드 링크](https://velog.io/@parkksss/sparta-79-TIL))


## Libraries
- React
- Redux
- axios
- react-router-dom
- styled-components
- sockjs
- stomp
- react-kakao-maps-sdk
- react-datepicker
- lodash
- immer

## Issue & Trouble shooting

#### Axios Interceptor - <a href="https://github.com/SanGil-Project/SanGil_FE/wiki/Axios-Interceptor">WIKI</a>

#### wakeLock api - <a href="https://github.com/SanGil-Project/SanGil_FE/wiki/wakeLock-api">WIKI</a>

#### 이벤트 버블링 - <a href="https://github.com/SanGil-Project/SanGil_FE/wiki/%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EB%B2%84%EB%B8%94%EB%A7%81">WIKI</a>

<br>

<br>

<details>
<summary> <b> ⭐ Check Project List ⭐ </b> </summary>

<br>

1. [산길(22.04.22-22.06.03) / 팀프로젝트](#1-산길-팀프로젝트)<br>
2. [Slack 클론 코딩(22.04.15-22.04.21) / 팀프로젝트](#2-slack-clone-coding-팀프로젝트)<br>
3. [Eyetravel(22.04.8-22.04.14) / 팀프로젝트](#3-eye-travel-미니-팀프로젝트)<br>
    
</details>


<br>

# 2. Slack Clone Coding (팀프로젝트)

![SlackClone_project_mainImg](https://user-images.githubusercontent.com/91959791/177121131-03bf26f5-d95d-441c-a7f0-418a6ccf3446.png)

- 협업을 위한 플랫폼 Slack의 채팅기능 클론 코딩 
- react와 axios, redux를 사용하여 채팅방을 생성하고, 웹소켓(sockjs, stomp)을 통해 실시간 채팅을 구현

## Introduction
**🗓 프로젝트 기간**<br>
2022.04.15 - 2022.04.21 (1주)

**💬 팀 구성**<br>
Front-End(2명), Back-End(3명)

**🔗 link**<br>
- [Github frontend repo](https://github.com/Hanghae99/Slack_Clone_FE)
- [Team notion](https://www.notion.so/5-Slack-43686a405ad94b61a6b52467f5f42dc5)

## Features
- 제공페이지 : 로그인, 회원가입, 메인페이지, 마이페이지, 채팅방 
- 회원가입, 로그인 기능
- 유저의 개인정보(닉네임, 프로필사진) 수정기능을 제공하는 마이페이지 
- 채팅방 생성, 입장, 이전채팅조회
- 웹소켓(sockjs, stomp)을 통한 실시간 채팅

**🙋‍♀️ 담당기능**
- 프로필 사진 업로드와 개인정보 수정이 가능한 마이페이지
- 모달작업(마이페이지, alert창) 
- 채팅방 생성, 이전 채팅리스트 조회 기능
- 반응형 웹사이트를 기반으로 하는 뷰의 구현을 위한 css 작업(전체페이지)

## Libraries
- React
- Redux
- axios
- react-router-dom
- styled-components
- sockjs
- stomp
- mui


<br>

<br>

<details>
<summary> <b> ⭐ Check Project List ⭐ </b> </summary>

<br>

1. [산길(22.04.22-22.06.03) / 팀프로젝트](#1-산길-팀프로젝트)<br>
2. [Slack 클론 코딩(22.04.15-22.04.21) / 팀프로젝트](#2-slack-clone-coding-팀프로젝트)<br>
3. [Eyetravel(22.04.8-22.04.14) / 팀프로젝트](#3-eye-travel-미니-팀프로젝트)<br>
    
</details>


<br>


# 3. Eye travel (미니 팀프로젝트)
![eyeTravel_project_mainImg](https://user-images.githubusercontent.com/91959791/177128851-ff32b7b2-db18-473d-b3fd-10e7d8c68d24.png)
- 사용자들이 각자의 여행피드를 공유하며, 눈으로 여행하는 즐거움, 힐링을 경험할 수 있는 웹 어플리케이션
- react와 axios, redux를 사용하여 기본적인 CRUD 기능이 가능한 웹사이트


## Introduction
**🗓 프로젝트 기간**<br>
2022.04.08 - 2022.04.14 (1주)

**💬 팀 구성**<br>
Front-End(2명), Back-End(3명)

**🔗 link**<br>
- [시연영상](https://www.youtube.com/watch?v=UtMJc3_kFg0)
- [Github frontend repo](https://github.com/trip-miniproject-team8/TripFrontEnd)
- [Team notion](https://amethyst-hail-237.notion.site/Eye-Travel-998f3273e0bf4185a7912127e15b7594)

## Features
- 제공페이지 : 로그인, 회원가입, 메인페이지(피드 리스트페이지), 마이페이지, 피드 작성&수정 페이지, 피드 상세페이지
- JWT를 활용한 회원가입 & 로그인
- 유저의 개인정보(닉네임, 프로필사진) 업로드 & 수정 가능
- axios와 redux를 통해 기본적인 CRUD 기능

**🙋‍♀️ 담당기능**
- 로그인, 회원가입, 메인페이지, 마이페이지, 피드 상세페이지
- axios와 redux를 통해 기본적인 CRUD 기능
- 반응형 웹사이트를 기반으로 하는 뷰의 구현을 위한 css 작업(전체페이지)

## Libraries
- React
- Redux
- axios
- react-router-dom
- styled-components


<br>

<br>

<details>
<summary> <b> ⭐ Check Project List ⭐ </b> </summary>

<br>

1. [산길(22.04.22-22.06.03) / 팀프로젝트](#1-산길-팀프로젝트)<br>
2. [Slack 클론 코딩(22.04.15-22.04.21) / 팀프로젝트](#2-slack-clone-coding-팀프로젝트)<br>
3. [Eyetravel(22.04.8-22.04.14) / 팀프로젝트](#3-eye-travel-미니-팀프로젝트)<br>
    
</details>


<br>



