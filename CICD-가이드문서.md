# 🐳자동 빌드+배포 가이드: 
백엔드 RunPod 배포 + 프론트엔드 컨테이너 빌드/배포
---
# 자동 빌드 & 배포 시스템 가이드 (Netlify + RunPod 기준)

## 1. 시스템 개요
GitHub Actions를 활용한 자동화 배포 시스템으로 다음 기능을 제공합니다:
- 백엔드/프론트엔드 도커 이미지 자동 빌드
- GitHub Container Registry(GHCR)에 이미지 푸시
- RunPod에 백엔드 컨테이너 자동 배포
- 프론트엔드는 Netlify에 별도 배포 (기본 설정)

## 2. 워크플로우 설정

### 2.1 워크플로우 파일 위치 / 소스코드
[.github/workflows/deploy.yml] (https://github.com/LxNx-Hn/chatbot-with-kt-dgucenter/blob/main/.github/workflows/deploy.yml)

### 2.2 실행 조건
- `v`로 시작하는 태그가 메인 브랜치에 푸시될 때만 실행
- 예: `git tag v1.0 && git push origin v1.0`

## 3. 필수 설정

### 3.1 RunPod 설정
1. [RunPod 콘솔](https://www.runpod.io/console/pods)에서 팟 생성
2. 필수 설정 값:
   - GPU: 1개 (NVIDIA RTX 5000 등)
   - Container Disk: 20GB
   - Port: `8000/http`
   - 환경변수: `NVIDIA_VISIBLE_DEVICES=all`

### 3.2 GitHub Secrets
리포지토리 Settings → Secrets and variables → Actions에서 다음 값 설정:

| Secret 이름             | 설명                     |
|------------------------|--------------------------|
| RUNPOD_API_KEY         | RunPod API 키            |
| RUNPOD_BACKEND_POD_ID  | 생성한 백엔드 팟 ID      |
| SERVICE_KEY            | 백엔드 서비스 키         |
| NAVER_CLIENT_ID        | 네이버 API 클라이언트 ID |
| NAVER_CLIENT_SECRET    | 네이버 API 클라이언트 시크릿 |

## 4. 배포 프로세스

1. 이미지 빌드 단계:
   - 백엔드/프론트엔드 도커 이미지 빌드
   - GHCR에 이미지 푸시

2. 배포 단계:
   - 기존 RunPod 팟 중지
   - 새 이미지로 팟 업데이트
   - 팟 재시작

## 5. 이미지 사용 방법

```bash
# 백엔드 이미지 가져오기
docker pull ghcr.io/chatbot-with-kt-dgucenter/chatbot-with-kt-dgucenter-backend:latest

# 프론트엔드 이미지 가져오기
docker pull ghcr.io/chatbot-with-kt-dgucenter/chatbot-with-kt-dgucenter-frontend:latest
```

## 6. 환경변수 관리

- **GitHub Secrets**: CI/CD 자동화용 민감정보 저장
- **RunPod 환경변수**: 백엔드 실행시 필요한 설정값
- **Netlify 환경변수**: 프론트엔드 빌드시 필요한 값

> 주의: 모든 민감정보는 반드시 Secrets이나 환경변수로 관리해야 합니다.

## 7. 문제 해결

- **팟 업데이트 실패**: RunPod 콘솔에서 수동 확인
- **이미지 푸시 실패**: GitHub Token 권한 확인
- **환경변수 오류**: Secrets 값 재확인

로그 확인 위치:
- GitHub Actions: 리포지토리 → Actions → 해당 워크플로우
- RunPod: 콘솔 → 해당 팟 → Logs 탭