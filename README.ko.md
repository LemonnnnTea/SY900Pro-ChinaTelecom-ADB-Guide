<p align="center">
  🌐 <b>Language</b>:
  <a href="README.md">English</a> |
  <a href="README.cn.md">简体中文</a> |
  <a href="README.tw.md">繁體中文</a> |
  <a href="README.ja.md">日本語</a> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.fr.md">Français</a> |
  <a href="README.pt.md">Português</a>
</p>

---

# 🛠 실전 튜토리얼 (SY900Pro – 중국 전신버전, 플래시 불필요)

> 대상 기기: SY900Pro (RK3528) – 중국 전신버전  
> 핵심 방법: **Dangbei 런처로 기본 런처 교체 + ADB 활성화 + 시스템 앱 동결**

---

## 🚀 간단 버전 (고급 사용자용)

1. **Dangbei 런처** 설치 → 실행 → 「자동 시작」 활성화, 중국 전신 런처 교체  
2. **ZNAdbSettings** 설치 → ADB 활성화  
3. ADB로 중국 전신 런처 및 업데이트 서비스 동결  
4. 완료, 박스 완전히 언락됨  

---

## 📦 장치 버전 정보

SY900Pro XuanYing QingYun은 두 가지 버전이 있습니다:

| 버전 | RAM | 저장공간 | 플래시 가능 |
|------|-----|----------|-------------|
| 모바일 버전 | 2G  | 16G      | 가능        |
| 중국 전신 버전 | 2G  | 8G       | ❌ 불가 (모바일 버전 플래시 시 무한 재부팅) |

👉 이 튜토리얼은 **중국 전신 버전 전용**입니다

---

## ⚠️ 네트워크 연결 권장 (매우 중요)

초기 사용 시:

> **인터넷이 없는 Wi-Fi 네트워크에 연결하세요**

이유:

- 오프라인: 시스템이 계속해서 “네트워크에 연결하세요” 메시지 표시 → 설치 방해  
- 온라인: 시스템이 자동 업데이트 다운로드 → 방법 실패 가능  

권장: 모바일 핫스팟 사용, 모바일 데이터는 꺼두기

---

## 🖥 1단계: Dangbei 런처 설치 (핵심)

확인된 버전:

> 하드웨어 v2.0 / 앱 v1.7.5  

**Dangbei 런처 APK**를 USB에 복사하고 박스에 삽입합니다.

중국 전신 기본 인터페이스에서:

```

리모컨 【설정】 버튼 누르기
→ 장치 정보
→ 로컬 미디어
→ USB 열기
→ DangbeiLauncher.apk 선택
→ 설치

```

### ⚠️ 매우 중요

설치 후:

> **반드시 「열기」 클릭**  
> **「완료」 클릭 금지**  

만약 실수로 「완료」를 클릭했다면, 다시 설치하세요.

---

## 🧩 Dangbei를 부팅 시 런처로 설정

Dangbei 런처 실행 후:

```

Dangbei 런처 → 설정 → 자동 시작 → 활성화

```

박스를 재부팅하고 확인:

> 중국 전신 런처가 아닌 Dangbei 런처가 실행됨

---

## 🔧 2단계: ADB 활성화

시스템 설정에는 ADB 스위치가 없습니다.  
서드파티 앱 필요.

APK 설치:

> **ZNAdbSettings**

앱 실행 후 체크:

```

「ADB 디버그 모드 활성화」 체크

```

이제 박스를 ADB로 연결 가능

---

## 🧑‍💻 사용 가능한 ADB 도구

- 모바일: **甲壳虫 ADB 어시스턴트**  
- PC: **Happy TV Assistant**

박스 IP 주소로 연결

---

## ❄ 3단계: 중국 전신 시스템 앱 동결 (핵심)

ADB 연결 후 다음 앱 동결:

---

### 1️⃣ 중국 전신 기본 런처

| 항목 | 값 |
|------|----|
| 앱 이름 | IPTV-SC |
| 패키지 | `com.staryea.sclauncher` |
| Activity | `com.staryea.sclauncher.SplashActivity` |
| 설치 경로 | `/system/app/S_IPTV_Launcher_1.7.2_202403221940_sign/...apk` |

👉 필수 동결

---

### 2️⃣ 초기 설정 마법사

| 항목 | 값 |
|------|----|
| 패키지 | `com.android.amt.setupwizard` |
| Activity | `com.android.amt.setupwizard.MainActivity` |

---

### 3️⃣ 온라인 업데이트

| 항목 | 값 |
|------|----|
| 패키지 | `com.changhong.selfupdate` |
| Activity | `com.changhong.selfupdate.MainActivity` |

👉 시스템 자동 업데이트 방지

---

### 4️⃣ TR-069 원격 관리

| 항목 | 값 |
|------|----|
| 패키지 | `com.amt.itms` |
| 앱 이름 | tr069 |

👉 운영자 원격 관리 서비스, 반드시 비활성화

---

앱은 먼저 동결하고, 시스템 안정 후 제거 가능

---

## ✅ 최종 결과

SY900Pro는:

- 중국 전신 런처 미실행  
- APK 자유 설치 가능  
- Google TV / Kodi / TVBox 사용 가능  
- ADB 제어 가능  
- 완전한 Android TV Box가 됨  

---

## 📌 참고 튜토리얼 (커뮤니티 게시물)
https://www.znds.com/tv-1259858-24-1.html
