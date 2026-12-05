# DevOps Docker Lab

## 프로젝트 목적

Docker를 활용한 실행 환경 구축, 이미지 패키징, 이미지 배포 및 환경 재현성을 학습하는 프로젝트입니다.

향후 Jenkins를 활용한 CI/CD 자동화 환경 구축을 목표로 합니다.

## 기술 스택

- Windows
- Docker Desktop
- Docker Compose
- Ubuntu 24.04
- Nginx
- Git / GitHub
- Docker Hub

## 프로젝트 구조

- ubuntu/Dockerfile : Ubuntu 기반 Nginx 이미지 구축
- nginx/Dockerfile : Nginx 공식 이미지 커스터마이징
- nginx/index.html : 사용자 정의 웹 페이지
- compose.yaml : 컨테이너 실행 환경 정의

## Docker Hub

- 1suk/docker-lab:1.0
- 1suk/docker-lab:1.1

## 실행 방법

Docker Desktop 실행 후 프로젝트 최상위 디렉터리에서 다음 명령어를 실행합니다.

`docker compose pull`

`docker compose up -d`

## 서비스 접속

- Version 1.1 : http://localhost:8085
- Version 1.0 : http://localhost:8086

## 실행 상태 확인

`docker compose ps`

## 서비스 종료

`docker compose down`

## 학습 내용

- Docker 공식 이미지 활용
- Dockerfile 기반 이미지 구축
- 기존 이미지 커스터마이징
- 이미지 버전 관리
- 컨테이너 배포 및 롤백
- Docker Hub 이미지 Push/Pull
- Docker Compose 기반 환경 구성
- GitHub 형상 관리 및 환경 재현성 검증

## 향후 학습 계획

- Jenkins 설치 및 초기 환경 구성
- Jenkins와 Docker 연동
- Jenkins Pipeline 기반 CI/CD 구축
