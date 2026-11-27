# 최세욱 탁구클럽 회원 관리 앱 (cm-csw)

탁구클럽 회원·스케줄·회비를 관리하는 웹 앱(PWA)입니다. Firebase Realtime Database에 데이터를 두고, 브라우저에서 설치해 앱처럼 씁니다.

| 항목 | 내용 |
| --- | --- |
| 종류 | 웹 앱 (PWA, HTML/CSS/JS) |
| 저장소 버전 | v1.0.0 (서비스 워커 캐시 이름 기준) |
| 데이터 | Firebase Realtime Database (`members`, `settings`) |
| 배포 경로 | 웹서버 `/cm-csw/` (`etc/manifest.json`의 `start_url`) |
| 저작자 | 문부기 (moonhouse) |

## 이 앱은 무엇인가

- 클럽 회원 목록을 등록·수정·삭제하고, 이름·전화번호로 검색, 등록일순·이름순·코치별로 정렬합니다.
- 회원마다 레슨 스케줄을 입력하고 주간·캘린더 형태로 봅니다.
- 월회비와 입금 내역을 입력·확인합니다.
- 코치별로 회원을 묶어 봅니다.
- 관리자 / 부관리자 / 게스트 권한으로 화면을 나눕니다.
- 카메라로 회원 사진을 찍어 올립니다.

## 폴더 구조

```
cm-csw/
├─ index.html              # 앱 화면 전체 (헤더·검색·탭·회원 폼·모달)
├─ css/
│  ├─ base.css             # 공통 스타일
│  ├─ login.css            # 로그인 UI
│  ├─ member.css           # 회원 목록·상세
│  ├─ schedule.css         # 스케줄
│  ├─ calendar.css         # 캘린더
│  ├─ coach.css            # 코치별 보기
│  ├─ camera.css           # 사진 촬영
│  └─ responsive.css       # 모바일 대응
├─ js/
│  ├─ base.js              # Firebase 초기화·데이터 로드/저장·서비스 워커 등록
│  ├─ login.js             # 로그인·권한
│  ├─ member.js            # 회원 목록·검색·정렬
│  ├─ form.js              # 회원 등록/수정 폼
│  ├─ schedule.js          # 스케줄 입력·저장
│  ├─ calendar.js          # 레슨 캘린더
│  ├─ coach.js             # 코치 버튼·집계
│  ├─ settings.js          # 설정(클럽명·회비·코치·계정)
│  ├─ camera.js            # 카메라·사진 업로드
│  └─ modal.js             # 알림·확인 모달
├─ etc/
│  ├─ manifest.json        # PWA 매니페스트
│  └─ icon-192x192.png     # 앱 아이콘
└─ sw.js                   # 서비스 워커 (앱 파일 캐시)
```

## 준비하기 (다른 클럽용으로 쓸 때)

이 저장소는 특정 클럽(cmcsw-a1901)의 Firebase 프로젝트에 연결되어 있습니다.

1. Firebase 콘솔에서 새 프로젝트를 만들고 **Realtime Database**를 생성합니다.
2. 프로젝트 설정 > 내 앱(웹)에서 Firebase 구성 값을 복사합니다.
3. `js/base.js`의 `firebaseConfig` 값을 발급받은 값으로 바꿉니다.
4. 같은 값이 `index.html`에도 들어 있으면 함께 바꿉니다.
5. 로그인 계정은 Realtime Database의 `settings` 노드에 둡니다. (`adminUser`, 부관리자 목록)
6. `etc/manifest.json`의 `name`, `short_name`, `start_url`을 사이트에 맞게 고칩니다.

## 올리고 설치하기

1. 이 폴더를 웹서버의 `/cm-csw/` 에 업로드합니다. (HTTPS 필수)
2. 브라우저로 `https://내사이트/cm-csw/` 를 엽니다.
3. 주소창의 설치 아이콘 또는 브라우저 메뉴의 "홈 화면에 추가"/"앱 설치"로 설치합니다.
4. `sw.js`가 앱 파일을 캐시하므로, **파일을 수정한 뒤에는 캐시 이름(`CACHE_NAME`)의 버전을 올려야** 폰에 새 화면이 반영됩니다.

## 주의 사항

- **Realtime Database 보안 규칙을 반드시 설정하세요.** 앱의 Firebase 구성 값은 누구나 볼 수 있고, 규칙을 열어 두면 누구나 회원 정보를 읽고 고칠 수 있습니다.
- 로그인은 Firebase Auth가 아니라 `settings` 노드의 아이디·비밀번호를 **평문으로 비교**하는 방식입니다. 사이트를 외부에 공개한다면 Firebase Auth로 바꾸는 편이 안전합니다.
- `settings` 노드의 관리자 비밀번호를 잊으면 DB에서 직접 고쳐야 합니다.
- 회원 사진은 카메라로 찍어 업로드합니다. iOS는 HTTPS가 아니면 카메라가 열리지 않습니다.
- 회원 개인정보를 다루므로 백업(Firebase 내보내기)과 접근 권한 관리가 필요합니다.
