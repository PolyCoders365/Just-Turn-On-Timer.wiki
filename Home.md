### Github Wiki 정리 방법
- https://hbase.tistory.com/223

- https://jinger.tistory.com/entry/%EA%B9%83%ED%97%88%EB%B8%8C-Wiki

- 본인이 문서화 할 문서를 New Page를 통해서 작성한다.

- 그 다음, 커스텀 바 편집을 통해서 인덱싱을 URL 참조를 통해 직접 정리한다.(Link를 통해 직접 만든 Wiki 페이지 URL을 걸어줘야함)

### Github & Jira 연동
- Github Clone으로 로컬에 연동

- [Jira 개념](https://medium.com/dtevangelist/devops-jira%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85-1%EB%B6%80-63c71489f21d)

- Epic - Story/Task - SubTask 단위로 나눔

- Jira Issue를 feature 브랜치 대행으로 Jira Issue로 만들어서 작업, 트랙킹 가능 + Commit 메시지 & PR내의 연동 가능

- 평소 Github 작업대로 진행하면서 Commit 메시지 & PR에서 Jira Issue 기반으로 작업을 진행하면 사전에 정한 Issue대로 트랙킹해서 코드를 볼 수 있게 작업 가능

##### 작업 순서
Jira -> 작업 -> commit(Jira에 적은거 기반으로 메시지 수정) -> PR(설명할 필요 있는거 메시지에 적기)

### Coding Convention & Linting
- Linting 적용 시 아래 글과 글 안 레퍼런스 참고, 직접 뭐가 있는지 체크해서 커스텀하게 하거나 제너럴 한 부분만 체크하게 할 수 있음 or 자동화 툴을 달아서 Code Smell을 Sonar Qube 등을 활용하여 정적 분석하는 방법도 있긴함

- [참고](https://velog.io/@dlwpdlf147/%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98-%EA%B0%95%EC%A0%9C%ED%95%98%EA%B8%B0-feat.-Ktlint-Detekt)

#### Android Naming
##### Naming
- 카멜 표기법 사용
- 함수 이름은 일반적으로 동사
- 변수 이름은 일반적으로 명사

##### Layouts

\(what)_(where\)

- what : activity, fragment, view, item, etc..
- where : main, setting, etc...

```
- acitivty_main : MainActivity의 뷰
- framgent_detail : DetailFragment의 뷰
- dialog_main : MainActivity에서 사용될 다이얼로그
- item_location : LocationRecyclerview에 들어갈 아이템 뷰
```
##### IDs
(what)\_(where\)_(description)
what에 사용하는 UI 컴포넌트는 줄임말을 사용한다. 
- what : tv(textview), btn(button), etc...
- where : main, setting, etc..
- description : result, name, etc...

```
- tv_main_result : MainActivity의 결과값을 보여주는 textview
```
##### Strings

\(where)\_(what)_(description\)  
- where : main, setting, etc..
- what : tv, btn, etc..
- description : title, content, etc...

```
- main_title : MainActivity의 title에 사용
- all_content : 모든 뷰에서 content에 사용
```
##### Drawables

(what)\_(where)\_(description\)_(size)\_(color)
- what: background, icon, etc..
- where : main, setting, all, etc...
- description : info, alert, etc...
- size : 24, 36, etc...
- color: black, white, etc...

```
- main_info_24 : MainActivity에서 사용될 24dp 크기의 info 이미지
- all_alert_36_black : 모든 뷰에서 사용될 36dp 크기의 alert 이미지의 black
```

##### Styles
스타일에서 크기와 공백같이 디자인을 보면서 작업해야하는 것들은 아이템에서 제외한다.
ex) android:layout_marginTop="16dp"

(what)_(description)\_(etc)
- what: tv, et, etc..
- description: background, logo, etc...
- etc: 색, 위치 등 -> top, bottom, left, right, orange, black, etc..

```
- main_background_black : MainActivity에서 사용될 검정색 배경의 스타일
- setting_logo_top : SettingActivty에서 위쪽에 위치한 로고의 스타일
```

##### Colors
Material 혹은 디자인 시스템을 기반으로 네이밍

(color\)_(brightness)
- color: black, white, etc..
- brightness: 10, 20, 200, 300, etc..


### Git & Commit Convention
Tag
- Design, Feature, Refactor


### 개발 규칙
#### 설계
- 개방 폐쇄 원칙을 지킨다.
1. 변경될 것과 변경되지 않을 것을 구분한다.
2. 변경될 것과 되지않을 것이 만나는 지점에 추상화(추상 클래스 or 인터페이스)
3. 정의한 추상화에 의존하도록 코드 작성

- 작성한 코드가 기존 코드와 의존 관계를 가지는지 확인한다.
의존 관계가 생기면 코드에 변경이 있을 경우에 해당 변경에 의존성을 가지는 코드를 전부 수정해야 정상적으로 작동되기 때문에 유지보수하기 불편하다.

- 순수 함수를 사용하여 부수효과를 없애고 있는지 확인한다

- 코드에 중복이 있는지 확인한다.
중복이 있다면 해당 코드를 함수나 변수로 분리시킬 수 있는지 확인하고 있다면 변경해서 중복을 없앤다.

- 널 가능성에 따른 처리를 필수적으로 한다.
!!, ?인 경우에 어떻게 처리할지 명시적으로 처리한다.

#### Collection
- 원소가 많은 컬렉션에 컬렉션 함수를 연쇄시킬때 sequnce를 사용한다.
컬렉션에 대해 연산을 수행할 때 연산 순서는 변환시 원소의 개수를 가장 적게 만드는 방식을 사용해서 전체 변환 횟수를 줄여야한다. 

#### 문법
- scope 함수를 사용하여 코드를 재사용한다.
```
let
- data의 null을 체크할때 사용

run
- 이미 생성한 객체에 대해 재접근시 사용

with
- view에 재접근할때 사용

apply
- 생성과 동시에 값을 초기화할때 사용

also
- 값을 복사할 때 사용
```
#### 설정 및 기타
- targetSDK는 33이상으로 한다.
POST_NOTIFICATIONS (Notification Permission) 은 Target SDK API 33 이상부터 추가 가능
Target SDK API 32 이하의 앱이 Android 13 디바이스에 설치되면 Notification Channel 등록될 때 자동으로 Notification 권한 요청 팝업 노출
Target SDK API 33 이상의 앱이 Android 13 디바이스에 설치되면 Notification 권한요청을 개발자가 원하는 타이밍에 노출 가능 
Target SDK API 33 이상의 앱이 Android 12 이하 디바이스에 설치되면 기존과 동일하게 Notification 권한 요청 없이 사용 가능

#### Android
- 데이터 수정은 UI를 기반으로 한다.
Recyclerview에서 수정한 값을 서버에 보낼때는 Adapter에 있는 값을 get으로 받아서 파라미터로 넘겨 UI에 적용되는 데이터와 서버에 올라가는 데이터의 동일성을 유지시킨다.


### 기술스택 
- Databinding
- MVVM
- Firebase
> Cloude Storage or Realtime Database * -> 데이터 연동을 위해  
>  Crashlystics   
>  Remote Config  
 
- Room: 로컬에 Folder, Docs 등 데이터 저장용
- Navigation: Fragment 트랜잭션 처리, viewmodel과 함께 사용하여 데이터 공유 처리를 쉽게 하기 위해

#### Unit test
- DI: Hilt
- Mockito