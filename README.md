# Pose Correction
> 컴퓨터 사용자를 위한 인공지능 기반 웹캠 자세 교정 프로그램
<br>

## 📅 Project Information
- 개발 기간 : 24.09 - 25.11
- 개발 인원 : 3명
- 담당 역할
  - React와 TypeScript 기반 사용자 인터페이스 구현
  - React 프론트엔드와 Flask 백엔드 간 API 연동
  - Electron을 활용한 데스크톱 애플리케이션 구현
  - Flask 기반 회원가입 및 로그인 기능 구현
<br>

## 🛠️ Tech Stack
### Frontend
<div>
  <img alt="Static Badge" src="https://img.shields.io/badge/React-%2361DAFB?style=flat-square&logo=react&logoColor=white">
  <img alt="Static Badge" src="https://img.shields.io/badge/TypeScript-%233178C6?style=flat-square&logo=TypeScript&logoColor=white">
  <img alt="Static Badge" src="https://img.shields.io/badge/Tailwind CSS-%2306B6D4?style=flat-square&logo=Tailwind-CSS&logoColor=white">
  <img alt="Static Badge" src="https://img.shields.io/badge/Electron-%2347848F?style=flat-square&logo=Electron&logoColor=white">
</div>
<br>

### Backend
<div>
  <img alt="Static Badge" src="https://img.shields.io/badge/Python-%233776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Static Badge" src="https://img.shields.io/badge/Flask-%233BABC3?style=flat-square&logo=Flask&logoColor=white">
</div>
<br>

### AI / CV
<div>
  <img alt="Static Badge" src="https://img.shields.io/badge/MediaPipe-%230097A7?style=flat-square&logo=MediaPipe&logoColor=white">
  <img alt="Static Badge" src="https://img.shields.io/badge/PyTorch-%23EE4C2C?style=flat-square&logo=PyTorch&logoColor=white">
</div>
<br><br>

## ⚒️Tools
<div>
  <img alt="Static Badge" src="https://img.shields.io/badge/GitHub-%23181717?style=flat-square&logo=GitHub&logoColor=white">
  <img alt="Static Badge" src="https://img.shields.io/badge/VSCode-007ACC.svg?style=flat-square&logo=visual-studio-code&logoColor=white">
</div>
<br><br>

## ✨ Features
### 실시간 자세 분석 및 피드백
<img src="./images/main.png" width="80%" style="border: 1px solid gray;" />
<br>

### 회원가입 및 로그인
<div>
  <img src="./images/login.png" width="40%" style="border: 1px solid gray;" />
  <img src="./images/sign-up.png" width="40%" style="border: 1px solid gray;" />
</div>
<br>

### 초기 자세 설정
<img src="./images/setting.png" width="80%" />
<br>

### 실시간 알림
<img src="./images/notification.png" width="80%" />
<br>

### 자세 기록 및 통계
<div>
  <img src="./images/stats.png" width="40%" />
  <img src="./images/stats2.png" width="40%" />
</div>
<br>

### 맞춤형 스트레칭 추천
<img src="./images/stretching.png" width="80%" />
<br><br>

## 📊 Results
- 실시간 자세 분석 및 교정 피드백 제공
- 자세 분류 모델 **F1-score 90% 이상** 달성
- 사용자별 자세 기록 및 통계 시각화 제공
- 맞춤형 스트레칭 추천 기능 제공
- 데스크톱 애플리케이션 완성
<br><br>

## 🚀 Getting Started

✅ Powershell 환경에서 실행<br>
✅ Backend와 Frontend 각각 실행<br>
✅ Backend가 실행 중인 상태에서 Frontend 실행<br>

### Backend
가상환경 생성
```powershell
cd PoseCorrection-back
python -m venv .venv
```
<br>

가상환경 활성화
```powershell
.\.venv\Scripts\Activate.ps1
```
<br>

패키지 설치 및 Backend 실행
```powershell
pip install -r requirements.txt
cd code
python -m server.predictor
```

### Frontend
Electron 애플리케이션 실행
```powershell
cd PoseCorrection-front
npm install
npm run dev
```
