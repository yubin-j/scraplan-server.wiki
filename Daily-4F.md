### Sprint1
<details>
<summary>21.04.06</summary>
<div markdown="1">

### 김주혜

**Fact (사실)**

- 마일스톤 작성, 태스크 카드 생성 및 분배
- Redux Setting
- Navbar 구현

**Feeling (느낌)**

- 드디어 길고 긴 SR이 끝났다.. 행복
- Redux를 타입스크립트랑 쓰려니까 Action의 타입, Action이 리턴하는 값의 타입, State에 있는 데이터들의 타입, 리듀서 타입....등 생각보다 지정해야하는 것들이 많아서 예상 시간보다 오래걸렸다. 제대로 작성이 되었는지 확인해보려고 useDispatch, useSelector을 써서 테스트를 해봤는데, state를 불러올때도, 보낼때도 타입을 지정하지 않으면 바ㅏㅏㅏ로 작동이 안됐다. 손이 많이가는 친구지만 실수하나는 진짜 확실히 방지할 수 있을 것 같다..@
- 확실히 태스크를 나누고 하나씩 처리하니까 내가 맡은 부분에 대해 좀 더 꼼꼼히 보게 되는것같다.

**Finding (교훈)**

- 꼼꼼히 하자

**Future action(앞으로의 행동)** 

- 타입스크립트 제대로 쓰기!
- 새로 배운 내용은 그때 그때 간단히라고 기록해두기

**What I learned**

- Redux - window 선언

    리덕스 디버깅을 위해서 쓰는 `__REDUX_DEVTOOLS_EXTENSION_COMPOSE__` 는 기본적으로 Window 타입을 갖는데, tsx에서는 이 타입이 따로 없어서 Interface를 통해 따로 만들어줘야한다고 한다.

    ![_2021-04-06__5 57 45](https://user-images.githubusercontent.com/74640917/116091251-9bfe8a80-a6df-11eb-9283-e3c57ebd1b85.png)

    ```jsx
    import { compose, createStore, applyMiddleware } from "redux";
    import rootReducer from "../reducers/index";
    import thunk from "redux-thunk";
    import { persistStore } from "redux-persist";

    declare global {
      interface Window {
        __REDUX_DEVTOOLS_EXTENSION_COMPOSE__?: typeof compose;
      }
    }

    const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;
    const store = createStore(
      rootReducer,
      composeEnhancers(applyMiddleware(thunk))
    );
    const persistor = persistStore(store);

    export { store, persistor };
    ```

### 연제원

**Fact (사실)**

- 와이어프레임 완성
- 마일스톤 작성 및 Sprint1 태스크 카드 분배
- ESLint & Prettier 난항 중

**Feeling (느낌)**

- ESLint 설정에 대해서 언젠간 해보겠지 하며 사용을 하지않고 자세한 공부를 미뤘었는데, 오늘 후폭풍이 왔다. 때문에 또 너무 많은 시간을 잡아먹는 것 같다. 하지만 삽질 끝에 각 설정이 어떤 역할을 하는 지 어떤 것들이 필요한지 조금씩 알아가며 나중에 수정이 필요한 부분이 있을 때 금방 캐치를 할 수 있을 것 같다.

**Finding (교훈)**

- 시간이 있을 때 궁금한 것을 미루지 말고 즉시 찾아서 공부하고 정리하자.
- 단순히 Google 검색만 하지 말고 공식 문서를 같이 봐야할 것 같다. 해결책을 찾아 코드를 그대로 사용하면 무조건 또 다른 문제가 생기기 때문에, 정확한 파악을 해야한다.

**Future action(앞으로의 행동)** 

- ESLint & Prettier 설정 마무리 및 정리하기
- 문제를 인식하면 어떤식으로 분석하고 해결할 지 시간을 조금 투자하고 진행하기

### 장유빈

**Fact (사실)**

- 드디어 SR이 끝이 났다.
- Go lang으로 시도하려 했지만 짧은 기간내에 배워서 쓰기에 부담이 커서 Node.js로 하기로 마음 먹었다.
- 마일스톤으로 전체적인 개발 단계를 나누고 상세 태스크를 작성하니 뭘 해야할 지 한눈에 보였다.

**Feeling (느낌)**

- Node.js로 하기로 마음 먹으니 한결 안심이 된다.

**Finding (교훈)**

- 너무 무리한 스택을 사용하는 것보단 기본기를 제대로 갖춰서 진행해야 함을 느꼈다.

**Future action(앞으로의 행동)** 

- 도전적인 스택을 코드스테이츠에서 기대하는 듯하는데 이를 TDD를 적용하는 것으로 타협을 하자.
TDD를 적용한다면 타입스크립트를 쓰는 것과 비슷한 효과를 얻을 수 있다고 생각된다.
</div>
</details>
<details>
<summary>21.04.07</summary>
<div markdown="2">

### 김주혜

**Fact (사실)**

- 일반로그인창 구현완료
- 마이페이지 구현중
- navbar, signin css 수정
    - 와이드 모니터를 쓰는데 이걸로 볼 때랑 그냥 맥북화면으로 볼 때랑 느낌이 달라져서, 기존 레이아웃을 조금씩 수정해야하는 상황이 생겼다.

**Feeling (느낌)**

- 로그인창을 모달형식으로 구현했는데 마우스나 키보드 이벤트를 몇개씩 달았더니 typescript랑 DOM을 조작하는 부분에서 고려해야할 사항들이 굉장히 많았다. event 등록할 때마다 몇 분씩 쓴 것 같다. 확실히 작업 속도가 느려져서 약간의 답답함도 있는 것 같다.
- git을 내맘대로 더 잘 다루고싶다..!
- 집중력이 점점 떨어질 때 쉬어야할 것 같기는 한데 어떻게 쉬어야할지 잘 모르겠다,,

**Finding (교훈)**

- 할일의 우선순위를 세분화시키고, 기록해두고, 하나씩 처리해나가는 식으로 진행하는게 좋은 것 같다. 확실히뭔가를 빼먹거나 뭘 해야하는지 길을 잃는 경우가 줄어들었다.

**Fut ure action(앞으로의 행동)**

- css 작업을 할 때는 비율을 늘리지 말고 쓰거나 그냥 맥북화면으로 봐야겠다.

### 연제원

**Fact (사실)**

- YesNoModal 컴포넌트 구현 완료
- 지금까지 Merge한 것들 수정
- Mypage 유저 정보 수정 페이지 구현 중

**Feeling (느낌)**

- 저번 프로젝트때 했던 것들을 다시 하는 데도 시간이 오래걸렸다. 아직 익숙지 않은 것 같다. 특히 CSS! 반복해서 하는 것도 중요하겠지만 기능을 생각했을 때 바로 떠오르도록 하나하나 생각을 하면서 진행하며 정리해야 할 것 같다.
- 아직 typescript의 참교육을 받지 않는 것 같다. 타입 지정이라고 해봤자 아직 `string` `number` `() ⇒ void` 밖에 사용하지 않았는데 제네릭, 이넘 등을 정말로 사용해야 할 때 이것을 사용해야 한다는 인식 자체를 할 수 있을 지 겁이 난다.
- 헷갈리는 것들이 너무 많지만 재밌다. 하지만 항상 느끼는 것은 어떤 오류나 기능을 구현해야 할 때 의문점이 항상 드는데, 정리가 안된다. 또한, 막힐 때 마다 항상 집중력이 흐트러지는것 같다.

**Finding (교훈)**

- 나의 기억에 대한 신뢰도 보단 내 기록의 신뢰도가 몇배는 높다. 따라서 정리를 하는 시간을 갖자.
- 매번 같은 궁금증이 생기는 것은 그 순간에만 넘어가려 `아 알겠다~` 하고 넘어간 것이다.
- 태스크를 나눠 그 중에서도 세분화를 하니 확실히 어떻게 구현해야할 지 감이 오는 것 같다.

**Future action(앞으로의 행동)** 

- 말로만 하지말고 진짜 기록을 하자.
- 맡은 태스크에 대해 세분화를 꾸준히 하자.

### 장유빈

**Fact (사실)**

- API 요청 메서드, 응답 메서드(200 코드 한정) 작성
- AWS domain 이전 완료, certification, s3, ec2, loadbalance, 세팅 완료

**Feeling (느낌)**

- API 관련 명세를 와이어 프레임을 보면서 하니 첫번째 프로젝트에서 하던 것보다 확실성?을 가지고 할 수 있었다. 
첫번째 프로젝트에서는 이렇게 하면 되겠지 하고 했던 느낌이었다면 이번에는
음 이렇게 주면 되겠군 이렇게 받으면 되겠군 이라는 느낌이었다.
- aws에서 도메인을 미리 구입해 둔 것을 프리티어 제한때문에 새로 만든 계정으로 이전을 하였는데
생각보다는 오래 걸린 것 같다. 이전을 요청 할 수 도 있지만 비용이 청구되는 것 같은 화면 때문에 직접 aws cli를 이용해서 했는데 공식문서의 딱 해당하는 부분만으로는 해결하기 힘든 부분이 있었다.
블로그 글로 작성을 한번 해둬야겠다는 생각이 들었다.
- 흠.. 진행이 좀 느린것 같다. 몸관리는 알아서 하자고 말했는데.. 내일부터는 좀 빠른 텐션으로 진행을 해야할듯 하다.

**Finding (교훈)**

- aws를 통해 역시 부딪히면 어떻게든 해결할 수 있다는 것을 다시금 느낀다.
이미 구현되어 있고 동작하는 것들은 내가 모르는 것일 뿐이니 해결하기위해 끝까지 노력하자.
- 프로세스라는 것이 괜히 있는 것이 아니다. 좀 더 나은 방향의 진행방법이 있다면 적극적으로 조사해보고 차용해보자.

**Future action(앞으로의 행동)** 

- 좀 더 빠르게 움직이자!
</div>
</details>
<details>
<summary>21.04.08</summary>
<div markdown="3">

### 김주혜

**Fact (사실)**

- 지도 필터링
- 시/군/구 json 파일만듦
- 마이페이지, 내일정관리, PlanSummary 구현

**Feeling (느낌)**

- 코드리뷰 좋은 것 같다. 질문받는시간 = 복습하는시간!

**Finding (교훈)**

- 

**Future action(앞으로의 행동)** 

- 아침에 하루치 목표를 정하자!
- `삽질` 을 통해 알게된것
    - fs모듈 React에선 바로 사용불가..

        대신 json파일 import 하면 parse 적용된 것처럼 동작함

    - <datalist> → 자동완성인데 직접입력 가능해서 변수가 너무 많음

        <select> → 제안된 값들 중에서만 선택 가능한데 대표값이 안뜸 ㅠ
</div>
</details>
<details>
<summary>21.04.09</summary>
<div markdown="4">

### 김주혜

**Fact (사실)**

- modal창 개편
    - props로 type을 받아 타입에 맞는 레이아웃으로 띄우기
- hover 상태에 따라 다른 html 태그가 토글되도록 구현 (테마부분)
- Kakao Map 관련
    - map setting
    - 관련 정보들 state로 관리 - 현재 중심위치, 전체 영역, level ..등
    - 키워드 기반으로 지도 위치 이동시키기
    - 렌더링되는 영역이 바뀔 때마다 서버에서 그 영역 내의 마커 데이터를 받고, kakao 형식에 맞게 변환 후 재렌더링

**Feeling (느낌)**

- css가 javascript를 조작하게 하는게 생각보다 오래걸렸다. 그래도 하고나니까 나중에 튜토리얼 애니메이션을 구현할 때 어떤 식으로 해야할지 조금 감이 잡힌 것 같다.
- DOM을 직접 건드리는 map API를 React에서 쓰려니 공식문서만 보고 해결이 불가능한 것들이 많았다.
- 검색에 의해 위치가 이동될 때, 드래그로 이동할 때, 확대/축소를 할 때 등.. 처음 써보는 이벤트들이 많았다. 근데 어떤 하나의 이벤트를 추가하기 위해서는.. 이것도 리액트를 써서 고려해야할 상황도 많았던 것 같다.
- 물론 시간은 굉장히 빨리 갔지만, 어제보단 좀 더 효율적으로 시간관리를 한 것 같아서 편히 잠을 잘 수 있을 것 같다.
- 브랜치를 왔다갔다하면서 git 관리를 하는게 좀 익숙해진 느낌이다!

**Finding (교훈)**

- 해야할 일들이 계속 생각나거나 생겨나면 내가 뭐하려했지..?하는 상태가 되는 것 같다.

**Future action(앞으로의 행동)** 

- 피드백을 받은 사항들은 그때그때 이슈카드를 만들거나 기록해두고 우선순위에 따라 처리해야겠다.
- 주말동안 할 것들, 목표를 미리 정리해둬야겠다.
- **삽질**

    ![_2021-04-09__8 21 38](https://user-images.githubusercontent.com/74640917/116090719-209cd900-a6df-11eb-9f13-62f49c65b5b3.png)

    - 저 빈틈에서는 hover상태가 끊김
        - wrapper 추가로 해결
    - React, Typescript 에서 전역변수에 kakao 가 없어 생기는 오류

        [https://chaewonkong.github.io/posts/react-kakao-maps.html](https://chaewonkong.github.io/posts/react-kakao-maps.html)

    - React에서는 map이나 중심좌표를 state로 관리해줘야하는 문제

        [https://github.com/zeakd/react-naver-maps/issues/5](https://github.com/zeakd/react-naver-maps/issues/5)

### 연제원

**Fact (사실)**

- 회원가입을 구현하면서 한번에 너무 많은 것들을 생각하다보니 더 꼬여서 시간이 오래걸렸다. 심지어 정규표현식을 재사용했는데도 코드가 길어지니 어디서부터 다시 접근해야할 지 혼란을 겪었다.
- Planpage 내 Curation list, Plan list 레이아웃 진행 중

**Feeling (느낌)**

- 금방 끝날 줄 알고 이슈카드에 Todo를 세분화하지 않았는데 멍청한 생각이었다!
- 역시 뭐든지 해보면 안다고 git을 발톱의 때만큼 안 것 같다.
- 아직도 무언가를 정리할 엄두가 나지 않는다.

**Finding (교훈)**

- 이슈카드 내에서도 세분화를 통해 어떻게 구현해나갈지 생각을 하자.
- (고정) : 천천히 생각, 고민
- 예상한 시간보다 항상 몇 배는 더 걸리니깐 조심하기

**Future action(앞으로의 행동)** 

- 이슈카드 세분화를 통해 생각, 구현해 낼 방법 정리하는 시간 갖기
- 이것저것 건드리지 말기

**Today I Learned(배운 것)**

- 

    `position: absolute;`를 사용할 때 끝으로 보내고 싶으면 `right: 0px;` 처럼 하자.

    Es모듈과 CommonJS (좀 더 알아보기)

    typescript - interface(확장성 O) vs type(확장성 X)

### 장유빈

**Fact (사실)**

- 목표 : 
-sequelize 모델링 → 달성완료
-sign API 모카 적용하여 완료하기 → API작성 완료 모카 미적용
- 모카 적용을 찾아봤는데.. 공식문서는 생각도 안하고 블로그 글을 찾아다님...
- sign API의 경우 이전 프로젝트에서 작성한 로직을 가져와서 다시 작성을 했는데
응답코드가 세분화되지 않아 있었고 필수 항목 체크가 빠져있었다.

**Feeling (느낌)**

- 항상 공식문서를 그렇게 얘기했으면서 정작 나 자신도 블로그 글만 찾아다닌 것을 방금 깨달아서..
나 스스로에게 배신감이 든다...
- 아침에 오늘 할일을 확실히 공유를 하니 좀 타이트하게 진행을 하는 것 같다. 아주 좋은 방법인 것 같다.
- 기존 코드를 다시 보니 역시 부족하게 작성한 부분들이 많았다. 
더 심혈을 기울여서 코딩을 해야 함을 느꼈다.

**Finding (교훈)**

- 꼭...공식문서부터 보자..공식문서를 먼저 보고 가는 것이 아니면 힘들게 가는것이다..
- 역시나 부족하다 더 꼼꼼하게 진행하자.

**Future action(앞으로의 행동)** 

- 새로운 스택은 무조건! 공식문서부터..
- 아침에 오늘 할일 공유 유지하기
- mocha를 도입하기로 하였으니 더 많은 예외 상황을 가정해서 테스트 코드를 작성할 것이다.
</div>
</details>
<details>
<summary>21.04.10</summary>
<div markdown="5">

### 김주혜

**Fact (사실)**

- MyPage - 큐레이션 요청 취소제한, scss 수정
- MyPage - 시군구 검색 필터링 수정
    - data - 4depth → 3depth로 변경
    - UI 변경
- PlanPage - 검색바 수정
    - 키워드검색 실시간 반영, 리스트 형태로 제안하도록
    - 키보드이벤트 추가
</div>
</details>

### Sprint2
<details>
<summary>21.04.12</summary>
<div markdown="7">

### 김주혜

**Fact (사실)**

- Page / ViewCuration
    - Page → Modal Component
- Com / Feedback
- Com / Plancard
- Page / FeedPage
- Com / PlanSummary (진행중)

**Feeling (느낌)**

- 많이 한 것 같은데 많이 남았다!
- 주말에 많이 잔 것 같은데도 몸에 힘이 안들어갔다.. 머리는 멍한데 손만 코딩중인 느낌..?
- 6시간이면 많이 자는거 아닌가했는데 들어가자마자 보이는 베댓,, ([잠 충분히 자라는 영상](https://www.youtube.com/watch?v=IVWw4Oi_O4s) ) 잠과 해야할 일의 균형을 맞추는게 어렵다.

    요샌 사실 누워도 못끝낸게 계속 생각나서 한참 잠을 못자거나, 이럴바엔 뭐라도 하자는 마음에 주섬주섬 노트북을 침대로 가져와서 마저 하다가 잠들기도하는데 이게 잘하는거라는 생각은 들지 않는다. 시간이 얼마 안남은 상태라 쉽지는 않겠지만 마음을 좀 더 여유롭게 가져야할 것 같다..!

    ![_2021-04-12__11 27 08](https://user-images.githubusercontent.com/74640917/116091651-00214e80-a6e0-11eb-9cb8-728d2ca00f25.png)

**Finding (교훈)**

- 객관적으로 내가 정해둔 시간동안 할 수 있는 일의 양을 파악하고, 시간분배를 더 효율적으로 해야 마음이 좀 더 여유로워질 것 같다.

**Future action(앞으로의 행동)** 

- 나를 힘들게 할 정도의 욕심은 버리기..!

**알게된것**

- gitignore - 서브파일 ignore에서 제외하기

    ```tsx
    #
    # If all files excluded and you will include only specific sub-directories
    # the parent path must matched before.
    #

    /**
    !/.gitignore

    ###############################
    # Un-ignore the affected subdirectory
    !/libraries/
    # Ignore subdirectory and all including directories and files to match pattern as valid for the next pattern
    /libraries/**
    # This pattern only works with the two previous patterns
    # (i remember it was working alone on older git versions)
    !/libraries/myLibrary/
    ###############################

    # Another example
    !/templates/
    /templates/**
    !/templates/myTemplate/
    ```

- flex-flow속성

    이런 형식의 레이아웃을 flex로 구현하려면 `flex-flow` 속성을 사용해야한다. 아니면 그 row 요소 중 가장 큰 요소 크기에 맞춰 height이 결정되어버림 ㅠ

    ```tsx
    flex-flow: column wrap
    ```

    ![_2021-04-12__10 35 36](https://user-images.githubusercontent.com/74640917/116091601-f4358c80-a6df-11eb-828f-fce5f4a0dd8b.png)

- mocking

    [https://www.daleseo.com/python-unittest-mock/](https://www.daleseo.com/python-unittest-mock/)

    단위 테스트를 작성할 때 외부에 의존하는 부분을 임의의 가짜로 대체하는 기법이 자주 사용되는데 이를 **모킹(mocking)**이라고 합니다. 다시 말해, 모킹(mocking)은 외부 서비스에 의존하지 않고 독립적으로 실행이 가능한 단위 테스트를 작성하기 위해서 사용되는 테스팅 기법입니다.

    → 서버에서 **nock**이라는 라이브러리 사용해서 테스팅중

### 연제원

**Fact (사실)**

- Com - SetTheme
- Com - SetTime (혼나는데 옆에서 웃는 중)
- Com - AddPlan (혼나는 중)
- 전에는 중간에 막히는 것을 무조건 종이에 적고 나중에 봐야지 하고 안보는 것을 느끼고 정말 간단하게 한 줄, 해결방법을 못찾아도 문제나 궁금한 것을 노션에 적으려고 노력하고 있다.

**Feeling (느낌)**

- 오늘도 만만하게 본 친구한테 두들겨 맞은 느낌이다.. 고려할 부분이 자꾸자꾸 떠올라서 또 머릿속이 복잡해졌다. 태스크를 나눌걸 그랬다..
- 구현하려 했던 기능 중 하나씩 발목이 잡혀서 이걸 미뤄야할지 계속잡고있어야할 지 너무 고민이다. 미뤄도 결국 내가 해야하고, 계속 잡고있으면 너무 시간을 끄는 것 같다...ㅠ
- 주말에 푹자서 어제 늦게 잤는데 역시 오늘 영향을 정말 많이 끼쳤다.
- 확실히 CSS에는 왕도가 없는 것 같다. 건드리니까 조금이나마 알 것 같다.

**Finding (교훈)**

- input이 있는 컴포넌트는 무조건 나누자..!
- 나를 믿지 않기..?

**Future action(앞으로의 행동)** 

- 깔끔하게 정리하지 않아도 되니 궁금증이나 문제가 생기면 종이가 아닌 노션에 적어놓기

**Today I Learn**

- flex 자식 요소 관리

### 장유빈

**Fact (사실)**

- 아침 목표
모든 sprint1 과제 완료 ⇒ 완료
오후 마일스톤 재 설정, 태스크 분배 ⇒ 곧 완료
재설정한 태스크에서 API 하나라도 테스트 케이스 작성까지 완료시키기 ⇒ 실패.
- google-sign API 작성 및 테스트케이스 작성 완료
- user API 작성 및 테스트 케이스 작성 완료

**Feeling (느낌)**

- 작업당 예상 소요 시간을 아직 잘 못 잡고 있는 것 같다.
- 테스트 케이스를 작성하면서.. 
내가 작성한 테스트 케이스로 커버가 어느정도 될지 장담하기가 힘들다.
설계, DB, 테스트 등 부족한 것이 보일 때마다 점점 더 실력자와 함께 일하고 싶은 마음이 커진다.
쉽게 지식을 얻기보다 조언을 얻어서 더 빠르게 성장하고 싶다.

**Finding (교훈)**

- 내가 가장 잘 아는 것은 난 모른다는 것이다
- 좀 높은 목표를 설정해서 달려가는 것도 좋지만 정확한 측정을 통해 일정에 차질이 없도록 하자.

**Future action(앞으로의 행동)** 

- 조금 더 여유롭게 작업 시간을 책정하자.
- 열심히 공부하고 공부하자.
</div>
</details>
<details>
<summary>21.04.13</summary>
<div markdown="8">

### 김주혜

**Fact (사실)**

- Com / PlanSummary
    - 카카오톡 공유하기
    - url 클립보드 복사
- Com / Toast
    - 토스트를 구현하려면 리듀서에서 비동기 처리를 해줘야해서 생각보다 복잡했다. + 이것도 Typescript랑 합쳐지니까 dispatch의 타입도 지정해주는 등 이것저것 알아보느라 꽤 시간이 걸렸다.
- Page / Admin - Management
- User, Sign API 서버 테스트
    - 성공적..!

**Feeling (느낌)**

- 아침까지만해도 카카오톡 공유하기 구현하고 내 카톡으로 내가 보낸 메세지가 오는걸 보고 굉장히 신나있었는데.. 점점 집중력이 떨어지는 시간이 빨ㄹㅏ지는것 같다..
- 사용하는 html태그가 한정적인 것 같다.
- 정말 세부적인 사항들까지 설계해뒀다면 좀 더 편했겠지만 시간문제로 넘어갔던 점이 조금 아쉽다. 구현단계해서 고려해야할게 굉장히 많은 느낌이다.
- 아직 Typescript 세계에는 모르는게 너무 많다. 더 공부해야한다..!

**Finding (교훈)**

- 컴포넌트 설계 단계에서 단순히 무엇을 컴포넌트화시키고 어떤 역할을 하는지 정도에서 그칠게 아니라, 컴포넌트가 어떤식으로 다양하게 이용되고, 어떤 props를 받게될건지도 고려해둬야할 것 같다.

**Future action(앞으로의 행동)** 

- 내가 작성한 코드라고 하더라도 복습하기!
- 머리식히기
- Typescript 더 공부하기
- 시맨틱 태그 더 알아보기

**알게된것, 읽어볼것**

- Redux & Typescript

    [https://redux-toolkit.js.org/usage/usage-with-typescript](https://redux-toolkit.js.org/usage/usage-with-typescript)

- const assertion

    [https://medium.com/@seungha_kim_IT/typescript-3-4-const-assertion-b50a749dd53b](https://medium.com/@seungha_kim_IT/typescript-3-4-const-assertion-b50a749dd53b)

- ReturnType

    [https://medium.com/@seungha_kim_IT/typescript-최신-기능을-활용한-redux-액션-타이핑-ef46fff8850b](https://medium.com/@seungha_kim_IT/typescript-%EC%B5%9C%EC%8B%A0-%EA%B8%B0%EB%8A%A5%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-redux-%EC%95%A1%EC%85%98-%ED%83%80%EC%9D%B4%ED%95%91-ef46fff8850b)

### 연제원

**Fact (사실)**

- AddPlan 컴포넌트 구현을 (planlist에 추가를 빼고... ㅠㅠ)끝냈다.

**Feeling (느낌)**

- 갈수록 뭔가 이해력이 떨어지는 것 같아서 무섭고 멍청해 진것 같아 멘붕이 온다. 천천히 파악해보려 해도 시간만 오래걸리고 이해도 안되는 것 같다. ADHD 인가..?? 
addplan을 구현하면서 주혜님께서 작성하셨던 카카오 맵 관련 코드가 눈에 1도 들어오지 않았고, 어떤 값을 사용해야하는지도 파악이 안되어 진짜 쓸데없이 시간만 낭비한 것 같다. 이건 삽질도 아니고 단순 사고의 문제인 것 같아 자신감이 떨어지고있다..
- 내 코드를 남이 봤을 때 진짜 알아보기 힘들것같다는 느낌이 들었다.
- 시간관리를 정말 못한 느낌이다.

**Finding (교훈)**

- 처음 작성할 때 술술 적히던 코드를 정리하는 과정이 꼭 필요할 것 같다. 지금까진 기능 구현만 되면 PR을 날렸는데 그 전에 한번 코드 정리를 해야할 것 같다.(코드작성하는데 시간이 많이 안걸렸을때..!)
- 내 머리를 믿지말자 (주석같은 것들로 적어보고 진행하자)

**Future action(앞으로의 행동)** 

- 정한 태스크를 무시하지말고 순서대로 **깊게** 생각하며 진행해보기
- 순서를 진행하면서 내 머리를 믿지말고 적어보자

### 장유빈

**Fact (사실)**

- 아침 목표
curation API 작성하기 ⇒ 완료
 GET, POST, DELETE 작성
 PUT은 기존에는 있었으나 기능을 계획한 것이 아니어서 제외함.
- geometry 정보를 다루는 것을 하느라 시간이 좀 지체됨.
그래도 단계별로 몇시간씩 지체되는 이슈는 없이 잘 지나감.
- geometry정보를 sequelize 에서 추가, 조회, 삭제 기능을 구현

**Feeling (느낌)**

- 이전 프로젝트에서 sequelize로 많은 삽질을 한 적이 있어서 그런지 한결 수월한 느낌이었다.
- db에서 geometry 타입을 사용할 수 있게 해준 OGC에 매우 감사함을 느꼈다.
- 테스트케이스를 작성하면서 하니 포스트맨으로 직접 테스트 할 때보다 더 편한 것을 느꼈다.
포스트맨으로도 자동화 테스트를 할 수 있다고 알고 있는데 한번 알아보고 싶다.
- 태스크 별로 시간 라벨 할당을 머리속으로 어느작업을 어느정도 할 지 상상을 해보면서 하니 좀 잘 맞는 느낌이 들었다.

**Finding (교훈)**

- 태스크를 상세히 나누고 각각 시간 할당을 이미지화하여 작성을 하니 좀 더 탄력적으로 진행할 수 있다.

**Future action(앞으로의 행동)** 

- 지속적으로 태스크를 어떤 단위로 나누고 어떤 작업이 얼마나 걸릴지를 생각하는 연습을 해야 할 거 같다.
</div>
</details>
<details>
<summary>21.04.14</summary>
<div markdown="9">

### 김주혜

**Fact (사실)**

- Admin page 를 갈아엎었다..
    - Magament (완료)
    - Request (진행중)

**Feeling (느낌)**

- 여러 요청을 두페이지에서 처리하도록 구현하려다보니까 생각할게 괴ㅣㅣㅇ장히 많다!  +  권한이 많은만큼 구현할 기능도 많았다. 머리가 깨질것같다!
- 기록하는 습관을 잘 들인 것같다. + 이슈카드도 전에 비하면 훨씬 더 세분화해서 작성하는 중이다.

    이건 유지할 사항! 

- 확실히 완전 세분화시켜서 구현할 사항들을 순서대로 적어두니까, 흐름을 놓치지 않고 앞만보고 할 수 있게되는 것 같다. 그리고 약간 체크박스를 하나씩 체크해나가는 재미..와 성취감..이 있다! 난 성취감을 느끼는게

**Finding (교훈)**

- stateless에 대해 좀더 고민하기

**Future action(앞으로의 행동)** 

- 리팩토링을 꼭 해야겠다

**알게된 것**

- 알게된것
    - package-lock.json
        - [https://hyunjun19.github.io/2018/03/23/package-lock-why-need/](https://hyunjun19.github.io/2018/03/23/package-lock-why-need/)
        - package.json 파일의 의존성 선언에는 `version range`가 사용됩니다.(특정 버전X, 버전의 범위O). ex. `npm install express` → package.json 파일에는 “^4.16.3”([Caret Ranges](https://github.com/npm/node-semver#caret-ranges-123-025-004))로 버전 범위가 추가됩니다.
        - 이 package.json 파일로 npm install을 실행하면 현재는 4.16.3 버전이 설치되지만

            새로운 minor, patch가 publish 되면 동일한 package.json 파일로 npm install을 실행해도 4.17.3, 이나 4.16.4 같은 업데이트된 버전이 설치됩니다.

            → 대부분의 경우에는 문제가 없지만 간혹 업데이트된 버전이 오류를 발생시키는 경우가 있습니다.

            → 결론 : **package-lock.json** 파일은 의존성 트리에 대한 정보를 가지고 있으며 **package-lock.json** 파일이 작성된 시점의 의존성 트리가 다시 생성될 수 있도록 보장합니다.

    - 이벤트 리스너 클로저
        - [https://apis.map.kakao.com/web/sample/multipleMarkerEvent/](https://apis.map.kakao.com/web/sample/multipleMarkerEvent/)
    - 이벤트 전파 관련
        - [https://programmingsummaries.tistory.com/313](https://programmingsummaries.tistory.com/313)
    - stopPropagation()
        - [https://stackoverflow.com/questions/37911618/how-to-call-stoppropagation-in-typescript](https://stackoverflow.com/questions/37911618/how-to-call-stoppropagation-in-typescript)
    - input type=file & Typescript
        - [https://github.com/microsoft/TypeScript/issues/31816](https://github.com/microsoft/TypeScript/issues/31816)

### 연제원

**Fact (사실)**

- Planpage - 내 일정 보기 / 전체 보기 구현
- Google 로그인 / 회원가입 구현 중

**Feeling (느낌)**

- 처음 할 때 확실히 알고가야할 것 같다. 저번 프로젝트를 진행할 때 구글 관련 sign요청은 다 이해했다고 생각했는데 다시보니 새롭고 짜릿하다.

**Finding (교훈)**

- 일단 적는 습관을 들이자.

**Future action(앞으로의 행동)** 

- 헷갈리는, 찾아본 것들 대충이라도 기록하기 (생각의 흐름)

### 장유빈

**Fact (사실)**

- 아침 목표: 
Curation-card API GET,POST,PATCH,DELETE 작성하기
⇒GET,POST,PATCH 완료
- curation을 조회할 때 theme을 기준으로 필터링하기 위해서 사전 작업을 진행했다.
- DB curation 테이블 themeInfo 컬럼 추가, 
- curation-card를 추가하거나 변경할 때 curation의 themeInfo 조작
⇒ sprint2기간(~4/15) 안에 themeInfo 컬럼을 이용해 
curation API의 GET 요청에서 필터링할 수 있도록 작업할 예정

**Feeling (느낌)**

- 생각하지 못하고 있던 요구사항을 적용하느라 태스크 별 목표 시간을 많이 초과해서 압박감이 느껴졌다.
- 기한이 있다 보니 코드 작성 전에 충분한 고민과 테스트를 적용하는 시간이 부족함을 느꼈다.

**Finding (교훈)**

- 완벽한 명세서는 없다. 항상 여유있게 작업시간을 정해야 한다.

**Future action(앞으로의 행동)** 

- 지금 프로젝트는 모든 일정을 타이트하게 적어서 어쩔 수 없지만 다음 프로젝트부터는 루즈하지도 타이트하지도 않게 예상일정을 정해서 많은 것을 고민하고 테스트 해볼수 있게 할 것이다.
</div>
</details>

### Sprint3
<details>
<summary>21.04.15</summary>
<div markdown="10">

### 김주혜

**Fact (사실)**

- Plancard 데이터 처리
    - planlist에 있는 plancard 의 크기 → 시간으로 변환
- Plancard & setTheme, setTime 연동
- PlanCard 삭제 버튼 기능추가
- CurationCard → PlanCard로 이동시키기
- AddPlan → PlanCard로 이동시키기 (하고잘예정.)

**Feeling (느낌)**

- Component를 쪼개둔게 장점도 있고(코드를 보기 쉬움, 필요한 부분만 변경 가능) 단점(부모, 자식 간 상호작용? 이 들어가면 고려할 사항이 많아짐)도 있는 것 같다.
- Class형으로 했다면 생명주기 때문에 머리가 더 터졌을 것 같다..! Hooks를 사용할 수 있어서 다행인 것 같다.
- 조급함!
- 이게되긴되네?!..
- 원래 일어나면 머리가 깨질 것 같았는데 자기전에 스트레칭을 하고 자서그런건지 상쾌하게 아침을 맞이했다..!

**Finding (교훈)**

- 조급함은 할 수 있는 것도 할수 없게 만들수 있다 주의하자!

**Future action(앞으로의 행동)** 

- 다음날을 위해 스트레칭하고 자기. 해보고 내일도 상쾌하다면 유지하기..!
- 조금남았다 더 집중하자!

**알게된 것**

- 삽질 `?`
    - 처음에 생각없이 push로 배열을 변경했는데 rendering이 안되는 현상이 있었다. mutable한걸 써서..! state 변경으로 재렌더링이 되게하려면 immutable한 concat을 쓰자!

        [https://velog.io/@raram2/리액트의-참조형-데이터-업데이트](https://velog.io/@raram2/%EB%A6%AC%EC%95%A1%ED%8A%B8%EC%9D%98-%EC%B0%B8%EC%A1%B0%ED%98%95-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8)

### 연제원

**Fact (사실)**

- 구글 OAuth 회원가입 , 로그인 구현
- PlanList Day 관련 작업 중

**Feeling (느낌)**

- 노션도 리다이렉트가 이상하다..?
- 정말 간단한 건데 그걸 파악하기가 너무 어렵다. 삽질을 하며 배우는 건 좋지만 빨리 끝낼 수 있으면 좋을 것 같다. 진짜 며칠 안 남았는데 진행속도가 너무 느리다.
- 기능을 구현하면서 상태를 자꾸 여러개 만드는 데 내가 구현하려는 방식이 물론 아니겠지만 옳은 방법인지 궁금하다. 알고리즘도 자꾸만 이상하게 복잡해지고 스스로 복잡하게 생각하며 진행하는 느낌이다.
- 맡은 기능을 우선 구현하려할 때 엮인 것들이 자꾸 생각나서 고민한다고 시간을 너무 지체하는 것 같다. 8시부터 시작했는데 작성한 코드는 50줄도 안되는 느낌..ㅠ 
예를들면, Day 에 따라 planlist를 보여주거나 생성하거나 하는 기능을 먼저 구현하면 되는데, 서버에서 불러올 때 리듀서내에서 미리 필터링을 통해 day별로 planlist를 저장해서 클라이언트에서 사용할 지, 전부 다 불러온 후 planpage에서 day별로 구분할 지 등.. 
고려는 하는게 맞다고 생각하지만 당장 내가 치고있는 코드의 내용을 보면 결국 당장은 관련이 없다. 나중에 수정할 것이 무서워서 생각나는건가..흑
- SR단계에서 나름 구분을 잘했다고 생각했는데 까보니 엄청나게 복잡하고 생각하지 못한 부분들이 너무 많았다.

**Future action(앞으로의 행동)** 

- 일단 코드를 치려고 노력할 것

**TIL**

- 배운 것
    1. index Signature (동적으로 Object에 property 추가하기)
    구글 login을 진행하면서 객체에 for in을 사용했는데 오류 발생
    → js는 key type을 암묵적으로 인식하지 않음

    [index Signature (동적으로 Object에 property 추가하기)](https://velog.io/@dongdong98/index-Signature-%EB%8F%99%EC%A0%81%EC%9C%BC%EB%A1%9C-Object%EC%97%90-property-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0)

    2. 리다이렉트(+ url) 공부하기 (`/`  있는것과 없는 것의 차이 찾아볼 것)

### 장유빈

**Fact (사실)**

- 아침 목표 : curation-card-feedback API GET,POST,PATCH,DELETE구현
⇒ 목표 달성!!
: curation API GET메서드에서 테마 기준으로 필터링하기 추가 ⇒ 완료
: curation-card API GET메서드 응답 시 API와 일치하지 않는 정보 수정 ⇒ 진행 중

**Feeling (느낌)**

- 이제 테스트케이스 적는 것은 적응이 되서 그런지 점점 테스트케이스 구조화 작업을 생각하고 있는 중이다.
자주쓰이는 더미 데이터, 함수 들을 모아두지 않으면.. 테스트케이스 작성하기가 매우 힘들다는 게 느껴진다.
이를 어떻게 하면 더 잘 작성할 수 있는지 고민해 봐야함을 느꼈다.
- 오늘 엄청 집중을 해서 마일스톤 기간에 맞출 수 있어서 매우 보람차다.
- 생각 정리가 잘 안된다 싶을때마다 수도코드를 주석으로 달아서 작성을 하니 한결 쉬웠다.

**Finding (교훈)**

- 내가 앉아 있는 시간보다 그 시간동안 얼마나 집중을 하고 있느냐가 더 중요하다.
- 너무 머리속이 복잡하면 큰 틀을 수도코드로 작성을 하고 세밀하게 코드를 작성해보는 것도 좋은 방법이다.

**Future action(앞으로의 행동)** 

- 집중력이 흐트러지는 마음가짐 제거하기.
- 테스트 케이스의 구조화 고민해보고 다음 프로젝트에 적용해보기.
</div>
</details>
<details>
<summary>21.04.16</summary>
<div markdown="11">

### 김주혜

**Fact (사실)**

- 필요한 기능 구현은 거의 다 된 것 같아 미뤄뒀던 오류들을 찾고 고쳐나가는데 집중했다.
- planlist 수정
    - 대표지역 입력창 추가, 시군구 주소입력 관련 오류 수정
    - 기타 자잘한 오류 수정..
- curation, curation-card 서버 테스트 + 버그수정
- mainpage 구상
    - [reference](https://www.notion.so/Reference-20a85e53eb594ef5950663ad522548fc)

**Feeling (느낌)**

- 철자 하나.. 등 사소한 것들을 수정해야했다. 그래도 큰 문제는 없어서 저ㅓ엉말 다행이었다. plan도 잘 작동하길..!
- 내일부터 주말이라 하루종일 카페에 있을 수 있어서 벌써 행복 :D
- 이슈카드들을 치워나가고 있다. 얼른 다 치우고싶다
- 날씨가 너무 좋아서 약간 뛰어나가서 놀고싶다..

**Finding (교훈)**

- 사소한 것이더라도 생각나는대로 이슈카드를 만들어두자! todo list처럼 순서대로 처리하기 훨씬 편하다.

**Future action(앞으로의 행동)** 

- 침착하게 + 꼼꼼하게 잘 마무리하기

### 연제원

**Fact (사실)**

- planlist Day 관련 기능 구현

**Feeling (느낌)**

- 다시 생각해보면 정말 간단한 건데 처음 생각할때 너무 복잡하게 생각한 느낌쓰.. 나중에 내 코드가 왜이런지 상태를 굳이 중복인 것인지 나중에 아예 못알아볼까봐 선뜻 작성하기가 무섭긴하다.
- 조금만 생각할게 많아져도 진행을 못하는 것이 큰 문제!

**Finding (교훈)**

- 상태관리 롬곡옾눞
- 항상 느끼지만 처음부터 너무많은것들을 생각하는 것은 지양하자.

**Future action(앞으로의 행동)**

- 꼭 리팩토링
- 힘내기

**TIL**

- 배운 것

### 장유빈

**Fact (사실)**

- 아침 목표: plan API GET,POST,PATCH 구현
⇒ GET, POST 완료, PATCH 미완료.
- 추가적으로 구현한 부분 : 
요청 본문에서 숫자로 이루어져야 하는 값을 필수값,옵션값 여부에 따라 
다 다르게 모든 파일에서 작성했는데 함수로 만들어 통일화 시켰다.
- 현재하고 있는 사항: curation-card POST 버그 수정
⇒API수정완료, 테스트 케이스 작성 중

**Feeling (느낌)**

- 테스트 케이스를 작성하는 부분이나 
요청 본문에서 들어오는 값을 각 API에서 개별로 필수로 체크하는 부분에서 
구조화가 안되서 복잡한 느낌이 점점 심해지고 있다.
⇒ 프로젝트를 하면서 이와 같은 불편함이 느껴질때마다 생각을 조금씩 해보는데
오늘은 이걸 왜 생각 못했을까 하는 아이디어가 생겼다. 
ORM으로 sequelize를 쓰고 있는데 hook을 이용하면 적어도 
값 입력전, 업데이트 전에 필수값이나 데이터 타입을 확인하는 것을 적용하면 
그나마 비슷한 구문의 코드가 사라지지 않을까 라는 생각이었다.
프로젝트 마무리 단계에서 리팩토링 부분을 고려해볼만하다고 생각했다.
모카로 테스트는 다 작성을 해두었으니 기존테스트대로 통과만 한다면 
리팩토링 검증에 대해서 소모되는 시간은 생각보다 크지 않을것 같기도 하다.

**Finding (교훈)**

- 애초에 프로젝트의 구조를 잘 잡는 것도 중요하고 
많은 방법을 알고 있는 상태, 즉 경험이 많은 상태일 수록 프로젝트를 진행하는 것이 수월하다. 
그러므로 공부하자.

**Future action(앞으로의 행동)** 

- 리팩토링 일정 고려해보기.
- 끊임없이 공부하기.
</div>
</details>
<details>
<summary>21.04.18</summary>
<div markdown="12">

### 김주혜

**Fact (사실)**

- MainPage
    - 레이아웃, css 적용
    - 스크롤 애니메이션 추가

**Feeling (느낌)**

- 

**Finding (교훈)**

- 

**Future action(앞으로의 행동)** 

- 

**알게된 것**

- 알게된것

    스크롤 애니메이션 in React 

    - [https://elvanov.com/2195](https://elvanov.com/2195)

    svg 다루기

    - [https://svgontheweb.com/ko/](https://svgontheweb.com/ko/)
    - [https://www.w3schools.com/graphics/svg_intro.asp](https://www.w3schools.com/graphics/svg_intro.asp)
    - [https://blueshw.github.io/2020/01/27/svg-path-onscroll/](https://blueshw.github.io/2020/01/27/svg-path-onscroll/)

    Intersection Observer

    - [https://godsenal.com/posts/React-Intersection-Observer를-사용하여-인피니트-스크롤-구현하기/](https://godsenal.com/posts/React-Intersection-Observer%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-%EC%9D%B8%ED%94%BC%EB%8B%88%ED%8A%B8-%EC%8A%A4%ED%81%AC%EB%A1%A4-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0/)

</div>
</details>

### QA
<details>
<summary>21.04.20</summary>
<div markdown="14">

### 김주혜

**Fact (사실)**

- 오랜만에..배포를 진행했다..!
- QA를 시작하고 계속 오류들을 수정해나가고 있다.
    - 수정할게 많다

**Feeling (느낌)**

- 시간이 빠듯하다 + 너무 빨리간다
- 정신이 탁한느낌.. 산공기라도 마시고싶다..
- 역시 아무런 데이터가 없는 초기상태로 돌려보니까 안보이던 오류들이 나온다. 세심하게 신경쓰지 못했던 부분들이 하나씩 터지고 있다,,
- 꼼꼼함이 부족한 것 같다.

**Finding (교훈)**

- 복잡하다 싶으면 머리로만 생각하려하지말고 천천히 종이에라도 써내려가면서 생각해야한다.
- 우선순위를 잘 정해야한다.

**Future action(앞으로의 행동)** 

- 최대한 네트워크 요청이 적게 갈 수 있는 방법을 고려하자
- 1. 정확하게 2. 빠르게하자

### 연제원

**Fact (사실)**

- 내 일정 보기 오류 수정
- Google 회원가입 / 로그인 수정 (서버 연결, 여러 상황 notification)

**Feeling (느낌)**

- 오류를 발견했을 때 그 오류만 생각하고 코드를 고치면 생각지못한 다른 오류가 발생한다.
- 평소에 기능 구현을 할 때 기능 구현만 하더라도 너무 시간이 많이 들어 서버와의 연결, 다양한 오류 상황을 생각하지 않았는데, 그 여파가 지금 오는 것 같다.
- 아침에 내 일정보기 오류를 수정할 때 평소엔 값들을 console로 계속 확인 했으면서, 왜 이 문제만 이상하게 다른곳을 파고든 것 같다. 멍청해 진 느낌
- 내가 맡았던 것들에서 개선할 점들이 너무 많이보여 죄송하다.

**Finding (교훈)**

- 어떤 기능을 만들 때 항상 다양한 오류 및 변수를 생각하고 그에 대한 대처를 생각만하지말고 미리 구현해두는 것이 좋을 것 같다.

**Future action(앞으로의 행동)** 

- 오류가 생겼을 때 생각만 하지말고 여러 원인들을 적어놓고 (체크리스트) 확인하기
- 꼼꼼하게!

**TIL**

- 배운 것
    - decodeURI
    구글 form 제출 후, url을 가져오는 과정에서 한글이 있을 경우 깨져서 이것을 사용

### 장유빈

**Fact (사실)**

- 지금까지 개발한 내용을 배포를 했다.

**Feeling (느낌)**

- 백엔드랑 프론트엔드랑 따로 개발을 해서 그런지 어긋나는 부분이 많이 느껴졌다.

**Finding (교훈)**

- 중간중간 배포를 하거나 통합 테스트를 진행해야한다.

**Future action(앞으로의 행동)** 

- 다음 프로젝트에서는 마일스톤 별로 백엔드, 프론트엔드를 통일화하여 개발을 진행하고 
마일스톤 기간내에서 개발한 부분까지 테스트를 거치고 진행을 할 것이다.
</div>
</details>
<details>
<summary>21.04.21</summary>
<div markdown="15">

### 김주혜

**Fact (사실)**

- 계속 QA를 하고있다.

**Feeling (느낌)**

- (아직 할게 많긴하지만) 어제 가장 걱정했던 부분은 수정해두고 자서 한시름 놓긴했다.
- 정규시간에 집중이 안되는것같다. 새벽에 익숙해지면 안되는데,,
- 사실상 10일? 정도밖에 안지났지만, 그 때의 미흡한 점이 벌써 보인다. 그래도 뭔가 다음 프로젝트땐 더 잘 할 수 있을 것 같은 느낌,,?!

**Finding (교훈)**

- 익숙해지는 것도 물론 중요하지만, 익숙함에 익숙해지지 말자..!

**Future action(앞으로의 행동)** 

- 어제 늦게 잤더니 집중력이 많이 떨어져 오늘 목표량을 다 못채운것같다. 집중해서 빨리끝내자.!

### 연제원

**Fact (사실)**

- planpage 마커 수정 및 정리
- 되는 것도 안되는 걸로 인식해서 시간 낭비

**Feeling (느낌)**

- 무섭다..
- 처음부터 좀 알고 코드를 작성 했으면 좋았을 것 같다. 두번 세번 보니까 그나마 조금 감이 잡힌다. 괜히 코드를 쳐보라는 것이 아닌듯!
- 조금만 천천히, 깊이 생각해봤으면 금방 해결될 문제를 질질 끈 내 자신이 밉다....

    ![_2021-04-21__11 01 22](https://user-images.githubusercontent.com/74640917/116091986-5db59b00-a6e0-11eb-8cc8-db63648e419e.png)

**Finding (교훈)**

- 앞으로 새로운 것들을 배우고 공부할 때 우선 코드를 치면서 익숙해지기도 하고, 원리와 이론을 조금 깊이 생각해야할 것 같다.

**Future action(앞으로의 행동)** 

- 항상 문제의 원인은 나에게 있다고 깔고 진행
- 제발 안되면 조금만 깊게 생각해보기..!

**TIL**

- 배운 것

    string 비교할 때 localecompare()

    카카오맵 마커는 한번 생성하면 계속 남아있다...

### 장유빈

**Fact (사실)**

- QA진행중.
- 클라이언트 - API요청 후 응답에 따른 반응이 미흡한 부분 일부 수정
react-redux 를 정말 오랜만에 다시 사용해보았다.

**Feeling (느낌)**

- 대략적인 흐름만 알고 있던 것이 여실히 드러나서 더 해야 할게 많다고 느꼈다.
일단은 백엔드 쪽으로도 부족한 부분이 많이 있기에 선택과 집중의 중요성이 느껴졌다.
- 그래도 재밌다.

**Finding (교훈)**

- 할 것은 정말 많다. 차근차근 목표에 맞게 우선순위를 두어서 진행하면서 동료가 쓰는 스택에 대해서도 조금씩은 알아두자.

**Future action(앞으로의 행동)** 

- 한가지에서 깊게 알아가면서 틈틈이 다른 스택에 대해서도 공부를 하자.
나 혼자 하는 것이 아니고 같이 하고 있는 동료가 있고 서로 소통이 되야 하기 때문이다.
</div>
</details>

<details>
<summary>21.04.22</summary>
<div markdown="16">

### 김주혜

**Fact (사실)**

- QA
    - Infinite Scroll pagenation 구현
    - 기타 (자잘한) 오류들 수정

**Feeling (느낌)**

- 뭔가 계속 한 것 같은데 대부분 오류랑 관련된 부분들이었어서 뭔가 반복작업을 하는 느낌,,?이었다.

**Future action(앞으로의 행동)** 

- 오늘밤까지는 이슈카드에 있는 것들을 마무리 짓고 내일부터는 발표준비에도 신경을 써야겠다.
- 주말에는 메인페이지나 UX적인 측면에서 좀더 손봐야할 것 같다.

**알게된 것**

- 알게된것

    [https://medium.com/@shanplourde/react-hooks-rendered-more-hooks-than-during-the-previous-render-d2c026d7cca3](https://medium.com/@shanplourde/react-hooks-rendered-more-hooks-than-during-the-previous-render-d2c026d7cca3)

### 연제원

**Fact (사실)**

- QA는 오늘이 마지막인데..
- Planpage 내 기능 오류 수정 및 개선
- 저녁이 되니 쌩쌩해졌다.

**Feeling (느낌)**

- 빨리빨리 해야하는데 머리가 말을 듣지 않는다. 그래도 지금 실마리가 보여서 얼른 마무리하고 남은 것들을 오늘 새벽에 달릴 것이다.
- 구글 로그인 시 form을 제출하기 위해 렌더링이 다시되어 값들이 초기화되니 이것들을 관리하기 어렵다. 그래도 하다보니 감이 잡힌느낌

**Finding (교훈)**

- 일단 진행하고 다시 처음부터 원인 결과를 생각하며 진행하면 좀 수월했다.

**Future action(앞으로의 행동)** 

- 코드스테이츠 수료 후 혼자서 무언가를 만들어보자! (구조적으로 잘 생각)

**TIL**

- 배운 것

### 장유빈

**Fact (사실)**

- QA 진행중
- 오늘도 아주 조그마한 수정을 진행했다.
-구글 회원가입 시 중복 닉네임을 입력한 경우 다시 전체 회원가입 과정을 진행하는 것이 아닌 
닉네임만 입력하도록 수정.

**Feeling (느낌)**

- 아직 상태관련해서 크게 수정한 것은 없지만 분석을 하면서 공부했던 것을 기억해보니
대략 어떤 흐름으로 돌아가는지 보이는 것이 느껴졌다.

**Finding (교훈)**

- 

**Future action(앞으로의 행동)** 

- 풀스택 개발 프로젝트 진행해보기. - 백엔드에 node.js를 사용하고 있으니 언어를 새로 배워야하는 부담은 없기에 도전해볼 만한 것 같다.
</div>
</details>

<details>
<summary>21.04.23</summary>
<div markdown="17">

### 김주혜

**Fact (사실)**

- 

**Feeling (느낌)**

- 

**Finding (교훈)**

- 

**Future action(앞으로의 행동)** 

- 

**알게된 것**

- 알게된것

    HTML태그에 useRef쓸때

    [https://github.com/DefinitelyTyped/DefinitelyTyped/issues/35572](https://github.com/DefinitelyTyped/DefinitelyTyped/issues/35572)
</div>
</details>