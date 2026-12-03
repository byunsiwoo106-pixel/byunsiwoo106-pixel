# 기숙사 룸메이트 매칭 사이트

한국기술대학교 창의적공학설계 1분반 6팀 · 변시우

## 프로젝트 소개

기숙사 룸메이트를 구할 때 처음 만나는 사람의 생활 습관을 미리 알기 어렵다는 점에서 출발했습니다. 생활 성향 검사를 통해 자신의 유형을 확인하고, 추천 결과와 모집 게시판을 살펴본 뒤 관심 있는 사람에게 채팅을 보낼 수 있는 웹사이트를 만들었습니다.

- **성향 검사**에서는 생활 습관과 선호를 입력하고 결과와 추천을 확인할 수 있습니다.
- **모집 게시판과 채팅**에서는 룸메이트 모집 글을 올리거나 찾아보고, 상대방과 대화할 수 있습니다.
- **마이페이지와 관리자 페이지**에서는 내 활동을 확인하거나, 관리자 권한으로 모집 글을 관리할 수 있습니다.

사용 기술은 HTML, CSS, JavaScript, Firebase Authentication, Cloud Firestore입니다. [팀 프로젝트 소스 코드](https://github.com/nyarq/matching_site)

## 프로그램 실행 방법

1. [팀 저장소](https://github.com/nyarq/matching_site)에서 **Code → Download ZIP**으로 코드를 내려받아 압축을 풉니다. Git을 사용한다면 아래 명령으로 같은 코드를 받을 수 있습니다.

   ```bash
   git clone https://github.com/nyarq/matching_site.git
   ```

2. VS Code에서 내려받은 프로젝트 폴더를 열고, **Live Server** 확장을 설치합니다.
3. `index.html`을 우클릭하고 **Open with Live Server**를 선택합니다. JavaScript 모듈을 사용하므로 로컬 HTTP 서버에서 실행해야 합니다.
4. 브라우저에서 학번과 비밀번호로 로그인합니다. 로그인 후 성향 검사, 모집 게시판, 채팅, 마이페이지를 이용할 수 있습니다. 관리자 페이지(`admin.html`)는 관리자 권한이 부여된 계정으로 확인할 수 있습니다.

로그인과 데이터 조회에는 인터넷 연결이 필요합니다. [Firebase 연동 가이드](https://github.com/nyarq/matching_site/blob/2221ffb0bc1ab81ac1f0a195775a2c38af1d106e/FIREBASE_GUIDE.md)

## 제가 맡은 부분

마이페이지와 관리자 페이지를 만들고, 팀의 공용 Firebase 모듈에 두 화면을 연결했습니다.

### 마이페이지에서 현재 계정의 정보만 표시하기

마이페이지에서는 로그인한 사용자의 프로필, 성향 검사 결과, 내 모집 글, 채팅 목록을 `Promise.all()`로 함께 불러옵니다. 조회 도중 계정을 바꾸거나 다시 불러오면 이전 요청의 응답이 뒤늦게 도착할 수 있습니다. 이를 막기 위해 조회마다 번호를 올리고, 응답이 돌아왔을 때 최신 요청인지와 현재 로그인한 계정의 UID가 일치하는지를 확인했습니다. [마이페이지 코드](https://github.com/nyarq/matching_site/blob/2221ffb0bc1ab81ac1f0a195775a2c38af1d106e/mypage.html#L315)

```js
const generation = ++loadGeneration;
// 이 사이에 화면을 가리고 로그인한 계정을 확인합니다.
const { profile, survey, posts, chats } = await dashboardData.load(account.uid);
if (generation !== loadGeneration || auth.currentUser?.uid !== account.uid) return;
// 두 조건이 맞을 때 화면을 갱신합니다.
```

또한 작성자가 관리자의 조치를 알 수 있도록, 관리자가 숨긴 글에는 마이페이지에서 **숨김 처리됨** 상태를 표시했습니다. 해당 항목에서는 모집 글 상세 화면으로 이동하는 링크를 표시하지 않습니다.

### 관리자 화면에서 모집 글 상태와 처리 이력 관리하기

관리자 화면에는 모집 글 검색·필터, 마감·다시 열기, 숨김·복구 기능을 구현했습니다. 숨기거나 복구할 때는 처리 사유를 입력받습니다. 화면에서 공용 함수 `adminSetVisibility()`를 호출하면 Firestore 트랜잭션으로 글의 숨김 상태와 처리 이력을 함께 저장합니다. 처리 이력에는 글 제목, 조치 유형, 사유, 처리 시각, 관리자 ID를 표시했습니다. 다른 관리자가 먼저 상태를 바꿨으면 화면에 안내하고 최신 목록을 다시 불러옵니다. [관리자 페이지 코드](https://github.com/nyarq/matching_site/blob/2221ffb0bc1ab81ac1f0a195775a2c38af1d106e/admin.html#L340) · [공용 Firebase 모듈의 처리 코드](https://github.com/nyarq/matching_site/blob/2221ffb0bc1ab81ac1f0a195775a2c38af1d106e/firebase.js#L425)

## 느낀 점과 향후 수정할 부분

처음에는 프로필을 저장하고 화면에 보여주는 데 집중했습니다. Firebase와 연결한 뒤에는 계정이 바뀌는 시점과 데이터가 도착하는 시점이 어긋날 수 있다는 점까지 고려해야 했습니다. 또 관리자 페이지에서 글을 숨겼을 때 작성자의 마이페이지에는 어떤 상태로 보여야 하는지 정하면서, 한 화면에서 한 동작이 다른 화면에서 어떻게 나타나는지도 같이 설계해야 한다는 걸 배웠습니다.

현재는 프로필·검사 결과·모집 글·채팅 목록 중 하나라도 조회에 실패하면 마이페이지 전체에 다시 시도 안내가 뜹니다. 다음에는 조회에 성공한 항목부터 보여 주고, 실패한 항목만 다시 불러올 수 있도록 바꾸고 싶습니다.
