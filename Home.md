![header](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=260&section=header&text=%ED%8C%8C%EC%9D%B4%EC%8D%AC%20%ED%95%9C%EA%B5%AD%ED%88%AC%EC%9E%90%EC%A6%9D%EA%B6%8C%20API%20WIKI&fontSize=50&animation=fadeIn&fontAlignY=38&desc=KIS%20Open%20Trading%20API%20Client&descAlignY=51&descAlign=62&customColorList=24)

<div align="center">
    [
    <a href="./">Home</a>
    /
    <a href="./Tutorial">Tutorial</a>
    /
    <a href="./Examples">Examples</a>
    ]
</div>

## ✨ 파이썬용 한국투자증권 API 위키 홈

#### 시작하기 전에...

초보 이용자를 위해 수명 10분 아끼는 방법 몇 가지를 소개한다.

1. **사용할줄 모르면 기본값으로 두자.**

2. 이 라이브러리는 다른 라이브러리와 다르게 모든 데이터가 타이핑이 되어있다.
그렇기에 문서 없이 IDE의 자동완성 기능만으로도 사용이 가능하다.
예를 들어 VSCode에서 `price = kis.stock('000660').price()` 이후 `price.`을 입력하면 다음과 같은 자동완성이 나온다.
나오지 않는 경우 `Ctrl + Space`를 눌러 자동완성을 활성화 시키자.

![image](https://user-images.githubusercontent.com/34199905/193761942-55bf37ed-b50c-48ec-8a31-effc9126c899.png)

해당 화면에서 찾기 어려운 경우 함수 부분에 커서를 두고 `F12`를 눌러 해당 함수의 정의로 이동한다.

![image](https://user-images.githubusercontent.com/34199905/193762382-2210cb75-3a78-44de-ae9e-02e02794f01d.png)

그 후 함수의 리턴 타입 `->` 다음 부분에 커서를 두고 `F12`를 누르면 해당 타입의 정의로 이동 할 수 있다.

![image](https://user-images.githubusercontent.com/34199905/193763078-dcca18ce-f15a-4619-bf87-615370e91378.png)

다음과 같이 해당 클래스의 필드들을 한번에 확인 할 수 있다.

![image](https://user-images.githubusercontent.com/34199905/193764039-b651720a-e1e2-4f4b-bbf5-6735dd83a32f.png)

이 방법을 이용하여 수명을 늘릴 수 있다.

### 📚 튜토리얼 목록

- <b>[1. 라이브러리 설치](./wiki/Tutorial#1-라이브러리-설치)</b>
- <b>[2. 임포트](./wiki/Tutorial#2-임포트)</b>
- <b>[3. 시장 조회](./wiki/Tutorial#3-시장-조회)</b>
- [3.1. 시장 전종목 조회](./wiki/Tutorial#31-시장-전종목-조회)
- [3.2. 시장 종목 조회](./wiki/Tutorial#32-시장-종목-조회)
- [3.3. 시장 검색](./wiki/Tutorial#33-시장-검색)
- <b>[4. 종목 상세](./wiki/Tutorial#4-종목-상세)</b>
- [4.1. 현재가 조회](./wiki/Tutorial#41-현재가-조회)
- [4.2. 호가 조회](./wiki/Tutorial#42-호가-조회)
- [4.3. 기간봉 조회](./wiki/Tutorial#43-기간봉-조회)
- [4.4. 이 외 기능](./wiki/Tutorial#44-이-외-기능)
- <b>[5. 실시간 조회](./wiki/Tutorial#5-실시간-조회)</b>
- [5.1. 실시간 체결가](./wiki/Tutorial#51-실시간-체결가)
- [5.2. 실시간 호가](./wiki/Tutorial#52-실시간-호가)
- [5.3. 실시간 체결](./wiki/Tutorial#53-실시간-체결)
- [5.4. 리스너 해제](./wiki/Tutorial#54-리스너-해제)
- [5.5. 실시간 해제](./wiki/Tutorial#55-실시간-해제)
- [5.6. 모든 이벤트 수신](./wiki/Tutorial#56-모든-이벤트-수신)
- <b>[6. 계좌](./wiki/Tutorial#6-계좌)</b>
- [6.1. 잔고 조회](./wiki/Tutorial#61-잔고-조회)
- [6.2. 주문가능 금액 조회](./wiki/Tutorial#62-주문가능-금액-조회)
- [6.3. 매수 주문](./wiki/Tutorial#63-매수-주문)
- [6.4. 매도 주문](./wiki/Tutorial#64-매도-주문)
- [6.5. 주문 취소](./wiki/Tutorial#65-주문-취소)
- [6.6. 주문 정정](./wiki/Tutorial#66-주문-정정)
- [6.7. 이 외의 기능](./wiki/Tutorial#67-이-외의-기능)
- <b>[7. 유틸리티](./wiki/Tutorial#7-유틸리티)</b>
- [7.1. 상한가하한가 조회](./wiki/Tutorial#71-상한가하한가-조회)
- [7.2. 등락율 순위 조회](./wiki/Tutorial#72-등락율-순위-조회)
- [7.3. 시장오픈여부 조회](./wiki/Tutorial#73-시장오픈여부-조회)

### 📚 예제 목록

- [계좌 조회](./wiki/Examples#1-계좌-조회)
- [계좌 주문](./wiki/Examples#2-계좌-주문)
- [종목 시세](./wiki/Examples#3-종목-시세)
- [실시간 체결가체결 조회](./wiki/Examples#4-실시간-체결가체결-조회)
- [상한가/하한가/상승/하락/거래상위 종목 조회](./wiki/Examples#5-상한가하한가상승하락거래상위-종목-조회)
- [시장 오픈 여부](./wiki/Examples#6-시장-오픈-여부)
