# 여행 일정표

주소: https://kimchiplan.com (예전 주소 https://googis556.github.io/trip/ 도 자동으로 넘어가요)

함께 짜는 여행 일정표예요. 회원가입(개인 이름 또는 단체 이름) → 여행 만들기 → 시간표에서 드래그하거나 시간을 입력해 일정 추가 → 링크로 공유 → 이미지(PNG)·PDF로 내보내기.

- 링크를 받은 사람은 **로그인 없이 보기**만 할 수 있어요.
- 링크로 들어와서 **로그인하면 자동으로 편집자**가 돼요.
- 여행 삭제는 만든 사람만 할 수 있어요.

## 주요 기능

- 시간표: 드래그로 일정 추가·이동·길이 조절, 자정을 넘는 일정, 최대 60일 여행
- 시간 간격 5단계(아주 좁게~아주 넓게), 두 손가락으로 날짜 칸 폭 조절(PC는 Ctrl+휠)
- 일정마다 사진 최대 4장 (아이폰 HEIC도 JPEG로 변환해서 저장)
- 여행 설정: 여행 제목 옆 톱니바퀴
- 내 여행 ⋮ 메뉴: 여행 파일(.json) 보내기, 여행 삭제 / 내 목록에서 빼기
- 내보내기: 텍스트 복사, 목록 이미지(PNG), PDF(날짜별 페이지), 주간 시간표(일~토), 2주 시간표(가로)
  - 주간·2주 버튼을 한 번 더 누르면 출발 요일부터 시작
  - 이미지·PDF에 로고와 회사명(KimchiPlan) 표시
- 한국어 / English 전환

## 처음 한 번 설정 (여행 일정표 전용 Firebase 프로젝트)

1. [Firebase 콘솔](https://console.firebase.google.com)에서 **새 프로젝트**를 만들어요. 예: `trip-planner`
2. **Authentication** → 시작하기 → 로그인 방법 → **이메일/비밀번호** 사용 설정
3. Authentication → 설정 → **승인된 도메인**에 `googis556.github.io` 추가
4. **Firestore Database** → 데이터베이스 만들기 (위치: `asia-northeast3` 서울 추천, 프로덕션 모드)
5. Firestore → **규칙** 탭에 [`firestore.rules`](firestore.rules) 내용을 통째로 붙여넣고 게시
6. 프로젝트 설정(톱니바퀴) → 일반 → 내 앱 → **웹 앱(`</>`) 추가** → 나오는 `firebaseConfig` 값을 [`firebase-config.js`](firebase-config.js)의 `null` 자리에 붙여넣기
7. 저장소 Settings → Pages → Branch를 `main` / `(root)`로 저장해요. 도메인은 `CNAME` 파일(kimchiplan.com)로 연결돼 있고, Firebase 승인된 도메인에 `kimchiplan.com`, `www.kimchiplan.com`이 들어가 있어야 로그인이 돼요.

## 파일

| 파일 | 내용 |
| --- | --- |
| `index.html` | 앱 전체 (HTML·CSS·JS 한 파일) |
| `firebase-config.js` | 여행 앱 전용 Firebase 설정값 |
| `firestore.rules` | Firestore 보안 규칙 (여행 앱 프로젝트에만 적용) |

## 데이터 구조

- `trips/{여행ID}`: `title`, `start`(YYYY-MM-DD), `days`, `ownerId`, `members`(uid → 표시 이름), `memberIds`
- `trips/{여행ID}/events/{일정ID}`: `title`, `place`, `memo`, `cat`, `day`, `start`/`end`(0시부터 분 단위), 작성자·수정자
