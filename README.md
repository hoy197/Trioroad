# Trio Road

네 줄로 타일이 내려오는 리듬 게임이에요. 일반 곡 25곡과 이벤트 곡 17곡(클래식·크리스마스 캐럴)이 들어 있어요.

이 저장소를 GitHub에 올리면 두 가지가 자동으로 돌아가요.

| 무엇 | 결과 |
|---|---|
| **웹 게임** (GitHub Pages) | `https://내아이디.github.io/저장소이름/` 링크로 휴대폰·컴퓨터 어디서나 플레이. 휴대폰에서 **홈 화면에 추가**하면 앱처럼 전체 화면으로 실행되고, 한 번 연 뒤엔 인터넷 없이도 돼요. |
| **안드로이드 앱** (GitHub Actions) | 올릴 때마다 설치용 `TrioRoad.apk`가 자동으로 만들어져요. Android Studio가 필요 없어요. |

```
├─ www/                       ← 게임 본체 (index.html), 웹 앱 설정, 아이콘
├─ assets/                    ← 앱 아이콘·시작 화면 원본
├─ .github/workflows/
│   ├─ pages.yml              ← 웹 게임 자동 배포
│   └─ android.yml            ← 안드로이드 APK 자동 빌드
├─ capacitor.config.json      ← 앱 이름·아이디·색
└─ package.json
```

---

## 1. GitHub에 올리기

### 방법 A: 웹사이트에서 (프로그램 설치 없이)
1. [github.com/new](https://github.com/new)에서 새 저장소를 만들어요. 이름 예: `trio-road`, **Public** 선택.
2. 저장소 화면에서 **Add file → Upload files**를 누르고, 압축을 푼 폴더 **안의 내용물 전체**를 끌어다 놓은 뒤 **Commit changes**.
3. **`.github` 폴더가 올라갔는지 확인하세요.** 이름이 점(.)으로 시작해 숨김 폴더라 빠지기 쉬워요.
   빠졌다면 **Add file → Create new file**에서 파일 이름 칸에
   `.github/workflows/pages.yml`을 입력하고, 같은 이름 파일의 내용을 붙여 넣어 저장해요. `android.yml`도 똑같이 해요.

### 방법 B: git 명령어로
```bash
git init -b main
git add .
git commit -m "Trio Road"
git remote add origin https://github.com/내아이디/trio-road.git
git push -u origin main
```

---

## 2. 웹 게임 켜기 (GitHub Pages)
1. 저장소 **Settings → Pages**로 가요.
2. **Source**를 **GitHub Actions**로 바꿔요.
3. **Actions** 탭에서 "웹 게임 배포"가 초록 체크가 될 때까지 1~2분 기다려요.
   (처음 한 번은 Actions 탭에서 해당 항목을 눌러 **Re-run all jobs**를 해야 할 수도 있어요.)
4. `https://내아이디.github.io/trio-road/`로 접속하면 바로 플레이할 수 있어요.

### 휴대폰 홈 화면에 앱처럼 추가
- **안드로이드(Chrome)**: 메뉴 ⋮ → **홈 화면에 추가** (또는 "앱 설치")
- **아이폰(Safari)**: 공유 버튼 → **홈 화면에 추가**

---

## 3. 안드로이드 앱(APK) 받기
1. 올리고 나면 **Actions** 탭에서 "안드로이드 APK 빌드"가 자동으로 돌아가요 (5~10분).
2. 초록 체크가 되면 그 항목을 누르고, 아래쪽 **Artifacts**의 `TrioRoad-apk`를 내려받아 압축을 풀어요.
3. 휴대폰으로 `TrioRoad.apk`를 옮겨서 열면 설치돼요.
   처음엔 "출처를 알 수 없는 앱 설치"를 허용해야 해요.

### 릴리스로 내려받기 쉽게 만들기
저장소에서 **Releases → Create a new release**, 태그 이름을 `v1.0.0`처럼 `v`로 시작하게 만들면,
몇 분 뒤 그 릴리스에 `TrioRoad.apk`가 자동으로 붙어요. 친구에게 릴리스 링크만 보내면 돼요.

> 이 APK는 **테스트용(디버그) 서명**이에요. 친구들과 나눠 설치하기엔 충분하지만, **Google Play 스토어에 올리려면** 따로 만든 서명 키로 빌드해야 해요(아래 4번).

---

## 4. 스토어에 올리고 싶을 때
- **Google Play**: 개발자 계정(1회 25달러)이 필요하고, 서명 키(keystore)로 만든 `.aab` 파일을 올려야 해요. 서명 키는 Android Studio에서 만들거나, GitHub Secrets에 넣어 Actions로 빌드하도록 바꿀 수 있어요.
- **App Store(아이폰)**: Mac과 Xcode, Apple 개발자 계정(연 99달러)이 필요해요. 이 폴더에서 `npm install` → `npx cap add ios` → `npx cap open ios`로 Xcode 프로젝트를 열 수 있어요.

---

## 게임을 고친 뒤
`www/index.html`만 새 파일로 바꿔 올리면, 웹 게임과 APK가 둘 다 자동으로 새로 만들어져요.
웹 게임은 이미 열어 둔 휴대폰에서는 **다음에 실행할 때** 새 버전으로 바뀌어요.

## 참고
- 기록(정확도·점수·해금)은 각 기기·브라우저 안에 저장돼요. 웹과 APK의 기록은 서로 따로예요.
- 글꼴(Pretendard)은 인터넷에서 불러와요. 오프라인일 때는 기본 글꼴로 보여요.
- 음악은 모두 이 게임을 위해 새로 작곡했거나, 저작권이 끝난 클래식·전통 캐럴을 편곡한 거예요.
- 앱 아이디 `com.trioroad.game`은 Play 스토어에 올릴 때 이미 쓰는 사람이 있으면 `capacitor.config.json`에서 바꿔 주세요.

## 앱 기록이 지워지지 않게 (서명 키 고정)
`keystore/debug.keystore`는 APK에 서명하는 키예요. 빌드할 때마다 **같은 키**를 쓰므로, 새 APK를 설치하면 기존 앱 위에 업데이트로 깔리고 **기록이 그대로 남아요.** 이 파일은 지우거나 바꾸지 마세요.
- 이 키로 바꾼 뒤 **처음 한 번만**은 예전 앱과 서명이 달라서 지우고 다시 설치해야 할 수 있어요. 그 전에 **설정 → 기록 → 기록 저장하기**로 코드를 받아 두고, 새 앱에서 불러오세요.
