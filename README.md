# Study Callcenter Basic

콜센터 기초 개념과 **WebRTC / 소프트폰 / 시그널링 실습용 데스크톱 앱**입니다.  
기존 `hospital-softphone-tauri`를 학습 전용으로 분리한 Tauri + Vite + React 프로젝트입니다.

## 목표
- 소프트폰 동작 원리 이해
- WebRTC 미디어/연결/시그널링 단계별 실습
- 이후 SIP, IVR, CTI/ACD 학습의 베이스 앱으로 확장

## 개발
```bash
npm install
npm run tauri dev
npm run build
npm run tauri build
```

## 개발 포트
- Vite dev server: `1425`

원본 `hospital-softphone-tauri`와 동시에 실행해도 충돌하지 않도록 포트를 분리했습니다.
