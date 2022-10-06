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

## ✨ 파이썬용 한국투자증권 시작하기

<hr>

### 1. 라이브러리 설치

라이브러리는 파이썬 3.10을 기준으로 작성되었다.

```zsh
pip install python-kis
```

사용된 모듈은 다음과 같다.

```
requests>=2.28.1
SQLAlchemy>=1.4.39
websocket-client>=1.4.1
pycryptodome>=3.15.0
colorlog>=6.7.0
```

<hr>

### 2. 임포트

하도 클래스가 많아서 암 걸리기 싫으면 `from pykis import *`로 임포트 하자.

클래스 네이밍 규칙은 Kis + 기능명 이니까 충돌 할 일 없다.

```py
from pykis import *
```

##### PyKis 객체 생성

모든 KIS API는 PyKis 객체를 통해 사용할 수 있다.
하나의 파이썬 프로세스에서 여러 PyKis 객체 생성을 권장하지 않는다.
다 잘 되게 해놨다. 하나만 쓰자.

```py
kis = PyKis(
    # 앱 키  예) Pa0knAM6JLAjIa93Miajz7ykJIXXXXXXXXXX
    appkey=APPKEY,
    # 앱 시크릿  예) V9J3YGPE5q2ZRG5EgqnLHn7XqbJjzwXcNpvY . . .
    appsecret=APPSECRET,
    # 가상 계좌 여부
    virtual_account=True,
)
```
```log
[10/04 15:53:30] INFO MARKET: sync kospi, download https://new.real.download.dws.co.kr/common/master/kospi_code.mst.zip
[10/04 15:53:30] INFO RTC websocket connected
[10/04 15:53:31] INFO MARKET: parseing kospi data... 1967 lines
[10/04 15:53:32] INFO MARKET: sync kosdaq, download https://new.real.download.dws.co.kr/common/master/kosdaq_code.mst.zip
[10/04 15:53:33] INFO MARKET: parseing kosdaq data... 1587 lines
[10/04 15:53:34] INFO MARKET: sync sector, download https://new.real.download.dws.co.kr/common/master/idxcode.mst.zip
[10/04 15:53:35] INFO MARKET: parseing sector data... 483 lines
```

초기 생성시 시장정보를 동기화 한다. 시장 정보는 `$temp/.pykis-cache_market.{version}.db` 에 저장된다.

시장 정보는 마지막 동기화 시간을 기준으로 24시간마다 자동으로 갱신된다.

<hr>

### 3. 시장 조회

로컬 데이터베이스에 저장되어있는 종목 정보를 조회 할 수 있다.

<hr>

#### 3.1 시장 전종목 조회

다음은 코스피 시장에 상장된 모든 종목을 조회하는 예제이다.

`market.all()` 함수는 `Iterator`로 반환하는데, 이를 `list()`로 감싸면 전 종목이 직렬화 되어 랙이 발생할 수 있다.

```py
for stock in kis.market.kospi.all():
    print(stock.mksc_shrn_iscd, stock.hts_kor_isnm)
```

다음은 코스피, 코스닥 시장에 상장된 모든 종목을 조회하는 예제이다.

코스피, 코스닥 종목 아이템은 `KisKStockItem`을 베이스로 되어있다.

```py
from itertools import chain

for stock in chain(kis.market.kospi.all(), kis.market.kosdaq.all()):
    stock: KisKStockItem # 타입 힌트 (옵션)
    print(stock.mksc_shrn_iscd, stock.hts_kor_isnm)
```

<hr>

#### 3.2 시장 종목 조회

다음은 코스피 시장에 상장된 종목 중 종목코드로 조회하는 예제이다.

```py
stock = kis.market.kospi['000660']
print(stock.mksc_shrn_iscd, stock.hts_kor_isnm)
```

또는 코스피, 코스닥 시장에서 조회 할 수 있다.

```py
stock = kis.market.stock('000660')
print(stock.mksc_shrn_iscd, stock.hts_kor_isnm)
```

<hr>

#### 3.3. 시장 검색

다음은 코스피 시장에 상장된 종목 중 `삼성전자`를 검색하는 예제이다.

```py
for stock in kis.market.kospi.search("삼성전자"):
    print(stock.mksc_shrn_iscd, stock.hts_kor_isnm)
```

또한 `search()` 함수는 키워드로 검색하는데, 띄어쓰기가 포함되면 SQL LIKE, AND 구문으로 검색한다.

그렇기에 다음과 같이도 검색이 가능하다.

```py
    stock = kis.market.kospi.search_one("전자 삼성")

    if stock:
        print(stock.mksc_shrn_iscd, stock.hts_kor_isnm)
```

위와 같이 `search_one()` 함수를 사용하면 검색 결과 중 첫번째 결과를 반환한다.

마지막으로, 코스피와 코스닥 시장을 모두 검색하려면 `kis.market.search()` 함수를 사용하면 된다.

```py
for market, stocks in kis.market.stock_search("에너지").items():
    print(f' - - - {market} - - - ')
    for stock in stocks:
        print(stock.mksc_shrn_iscd, stock.hts_kor_isnm)
```
```log
 - - - kospi - - - 
002360 SH에너지화학
005090 SGC에너지
100840 SNT에너지
 . . .
 - - - kosdaq - - - 
095910 에스에너지
114190 강원에너지
119850 지엔씨에너지
 . . .
```

<hr>

### 4. 종목 상세

종목 상세는 `KisStockScope` 클래스로 구현되어 있다.

해당 클래스에서 종목의 체결가, 체결, 호가, 일봉 등을 조회 할 수 있다.

시작하기 전에, 먼저 다음과 같이 종목 스코프를 생성한다.

```py
stock = kis.stock('000660')
```

또는 다음과 같이 할 수 있다.

```py
# 만약 검색 결과가 없다면 None을 반환한다.
stock = kis.stock_search('하이닉스')

if not stock:
    print('주식 정보를 찾을 수 없습니다.')
    exit(1)
```

<hr>

#### 4.1. 현재가 조회

다음은 현재가를 조회하는 예제이다.

```py
price = stock.price()

print(stock.code, stock.name)
print(f'전일대비율: {price.prdy_ctrt:.2f}%')
print(f'현재가: {price.stck_prpr:,}원')
print(f'최저가: {price.stck_lwpr:,}원')
print(f'최고가: {price.stck_hgpr:,}원')
print(f'전일대비: {price.prdy_vrss:,}원')
print(f'전일대비거래량비율: {price.prdy_vrss_vol_rate:.2f}%')
print(f'거래대금: {price.acml_tr_pbmn:,}원')
```
```log
000660 SK하이닉스
전일대비율: 3.73%
현재가: 86,200원
최저가: 85,200원
최고가: 87,200원
전일대비: 3,100원
전일대비거래량비율: 90.79%
거래대금: 369,025,972,586원
```

<hr>

#### 4.2. 호가 조회

다음은 호가를 조회하는 예제이다.

```py
askp = stock.asking_price()

print(f'현재가: {askp.stck_prpr:,}원', end=' ')
print(f'최저가: {askp.stck_lwpr:,}원', end=' ')
print(f'최고가: {askp.stck_hgpr:,}원', end=' ')
print(f'예상체결가: {askp.antc_cnpr:,}원')

for i in range(9, -1, -1):
    print(f'SELL {i+1:3d}: {askp.askp[i]:8d}원 {askp.askp_rsqn[i]:8d}주')

for i in range(10):
    print(f'BUY  {i+1:3d}: {askp.bidp[i]:8d}원 {askp.bidp_rsqn[i]:8d}주')
```
```log
현재가: 86,200원 최저가: 85,200원 최고가: 87,200원 예상체결가: 86,200원
 . . .
SELL   5:    86700원    17075주
SELL   4:    86600원    24090주
SELL   3:    86500원    13767주
SELL   2:    86400원      870주
SELL   1:    86300원     7278주
BUY    1:    86200원    30293주
BUY    2:    86100원    13927주
BUY    3:    86000원   104941주
BUY    4:    85900원    19609주
BUY    5:    85800원    15663주
 . . .
```

<hr>

#### 4.3. 기간봉 조회

다음은 기간봉을 조회하는 예제이다.

먼저 콘솔에서 그래프를 그릴 수 있는 `asciichartpy` 패키지를 설치한다.

```sh
pip install asciichartpy
```

```py
from datetime import datetime, timedelta
import asciichartpy as ac

now = datetime.now()
prices = stock.period_price(
    # 조회 시작일
    now-timedelta(weeks=26),
    # 조회 종료일
    now
)

print(f'26주 최고가: {prices.stck_hgpr} 최저가: {prices.stck_lwpr} 거래량: {prices.acml_vol:,}')

print('26주 주가')
print(ac.plot([p.stck_clpr for p in prices.prices], {'height': 12}))

print('26주 거래량')
print(ac.plot([p.acml_vol for p in prices.prices], {'height': 4}))
```
```log
26주 최고가: 87200 최저가: 85200 거래량: 4,277,404
26주 주가
113500.00   ┤                                                                                            ╭╮
110984.62   ┤                                                                                         ╭──╯╰──╮╭╮
108469.23   ┤                                                                                   ╭╮  ╭─╯      ╰╯╰
105953.85   ┤                                                                              ╭─╮╭─╯╰─╮│
103438.46   ┤                                                ╭╮                           ╭╯ ╰╯    ╰╯
100923.08   ┤                                            ╭───╯╰──╮                        │
98407.69    ┤                              ╭╮     ╭──╮╭──╯       ╰╮                   ╭───╯
95892.31    ┤             ╭╮     ╭╮ ╭─╮ ╭──╯╰╮  ╭─╯  ╰╯           │   ╭╮      ╭─╮  ╭──╯
93376.92    ┤           ╭─╯│ ╭╮╭─╯╰─╯ ╰─╯    ╰──╯                 ╰───╯╰──╮  ╭╯ ╰╮╭╯
90861.54    ┤         ╭─╯  ╰─╯╰╯                                          ╰╮╭╯   ╰╯
88346.15    ┼╮     ╭──╯                                                    ╰╯
85830.77    ┤│    ╭╯
83315.38    ┤╰────╯
80800.00    ┤
26주 거래량
8523001.00  ┼                                                                                      ╭╮
7096365.00  ┤                                                                                      ││
5669729.00  ┤╭╮                               ╭╮                ╭╮         ╭╮              ╭╮      ││╭╮
4243093.00  ┼╯│╭╮╭─╮╭─╮   ╭╮                ╭╮│╰──╮    ╭──╮ ╭╮╭─╯╰╮╭╮ ╭────╯╰╮ ╭────╮╭─╮╭──╯╰─╮╭─╮╭╯╰╯╰╮╭─╮╭────
2816457.00  ┤ ╰╯╰╯ ╰╯ ╰───╯╰────────────────╯╰╯   ╰────╯  ╰─╯╰╯   ╰╯╰─╯      ╰─╯    ╰╯ ╰╯     ╰╯ ╰╯    ╰╯ ╰╯
1389821.00  ┤
```

<hr>

#### 4.4. 이 외 기능

나머지 기능 (주식체결정보, ELW가격, 투자자별매매동향, 회원별거래량, 시간외체결정보, 시간외일자별가격, 일봉 등)은

저자가 튜토리얼을 만들다 과로사 할 것 같으니 생략한다.

<hr>

### 5. 실시간 조회

해당 기능은 웹소켓을 이용하여 실시간으로 데이터를 조회한다.

만약 `PyKis` 클래스를 생성할 때 `realtime=False`이면 사용이 불가하다.

또한 **장 운영 시간이 아니면 실시간 조회를 등록하더라도 이벤트가 발생하지 않으니 주의하자**.

장 이전에 등록하더라도 장이 시작하면 정상적으로 작동하니 참고하자.

아래의 내용을 참고하여 실시간 조회를 해보자.
| 기능 | 코드 | 클래스 |
| --- | --- | --- |
| 실시간체결가 | `cntg` | `KisRTPrice` |
| 실시간호가 | `rsqn` | `KisRTAskingPrice` |
| 실시간시세 | `oder` | `KisRTConclude` |


<hr>

#### 5.1. 실시간 체결가

다음은 실시간 체결가를 조회하는 예제이다.

**cntg라는 이름은 이 라이브러리에서 실시간 체결가를 뜻한다.**

먼저 이벤트 리스너 함수를 만든다.

해당 함수에 체결가 정보가 수신 될 것이다.
```py
def on_cntg(cli: KisRTClient, res: KisRTPrice):
    print(f'시간: {res.stck_cntg_hour.strftime("%H:%M:%S")}', end=' ')
    print(f'현재가: {res.stck_prpr:,}', end=' ')
    print(f'전일대비: {res.prdy_vrss:,}', end=' ')
    print(f'전일대비율: {res.prdy_ctrt:.2f}%', end=' ')
    print(f'거래량: {res.acml_vol:,}', end=' ')
    print(f'거래대금: {res.acml_tr_pbmn:,}')
```

\# 이제 이벤트 리스너에 위의 함수를 등록한다.
```py
kis.rtclient.event.cntg.add(on_cntg)
```

\# 이제 실시간 체결가를 등록한다. 두 번째 필드는 종목의 코드를 입력해야 한다.

```py
kis.rtclient.add('체결가', '000660')
```

또는 [(4. 종목 상세)](#4-종목-상세)에서의 `KisStockScope` 클래스를 이용하여 등록할 수도 있다.

```py
stock.rt_add('체결가')
```

<hr>

#### 5.2. 실시간 호가

다음은 실시간 호가를 조회하는 예제이다.

**rsqn이라는 이름은 이 라이브러리에서 실시간 호가를 뜻한다.**

먼저 이벤트 리스너 함수를 만든다.

해당 함수에 호가 정보가 수신 될 것이다.
```py
def on_rsqn(cli: KisRTClient, res: KisRTAskingPrice):
    print(f'예상체결가: {res.antc_cnpr:,}원', end=' ')
    print(f'예상전일대비: {res.antc_cntg_prdy_ctrt:.2f}%', end=' ')
    print(f'누적 거래량: {res.acml_vol:,}주', end=' ')
    print(res.antc_cntg_vrss_name)
```

\# 이제 이벤트 리스너에 위의 함수를 등록한다.
```py
kis.rtclient.event.rsqn.add(on_rsqn)
```

\# 이제 실시간 체결가를 등록한다. 두 번째 필드는 종목의 코드를 입력해야 한다.

```py
kis.rtclient.add('호가', '000660')
```

또는 [(4. 종목 상세)](#4-종목-상세)에서의 `KisStockScope` 클래스를 이용하여 등록할 수도 있다.

```py
stock.rt_add('호가')
```

<hr>

#### 5.3. 실시간 체결

다음은 실시간 체결을 조회하는 예제이다.

**oder라는 이름은 이 라이브러리에서 실시간 체결을 뜻한다.**

주문, 정정, 취소, 체결에 대한 정보를 수신할 수 있다.

먼저 이벤트 리스너 함수를 만든다.
해당 함수에 체결 정보가 수신 될 것이다.
```py
def on_oder(cli: KisRTClient, res: KisRTConclude):
    print(f'{res.acnt_no} {res.acpt_yn_name} {res.cntg_isnm} {res.cntg_yn_name} {res.order_kind_name}', end=' ')
    print(f'수량: {res.oder_qty:,}', end=' ')
    print(f'가격: {res.cntg_unpr:,}')
```

\# 이제 이벤트 리스너에 위의 함수를 등록한다.
```py
kis.rtclient.event.oder.add(on_oder)
```

\# 이제 실시간 체결가를 등록한다. <b>두 번째 필드는 한국투자증권 로그인 ID (HTS ID)</b>이다.

\# <b>로그인 ID는 한국투자증권 API에 로그인 한 로그인 ID를 말한다.</b>

```py
kis.rtclient.add('체결', 'kth****')
```

<hr>

#### 5.4. 리스너 해제

**이는 로컬 리스너를 제거하는 방법이다. 수신을 해제하려면 [(5.5. 실시간 해제)](#55-실시간-해제)를 이용하여 해제 해야한다.**

예를 들어 체결 이벤트 리스너를 해제하는 방법은 다음과 같다.

```py
kis.rtclient.event.oder.remove(on_oder)
```

<hr>

#### 5.5. 실시간 해제

다음은 실시간 해제를 하는 예제이다.

예를 들어 000660 종목의 실시간 체결가를 해제하는 방법은 다음과 같다.

```py
kis.rtclient.remove('체결가', '000660')
```

또는, 모든 실시간 체결가를 해제하려면 다음과 같이 한다.

```py
kis.rtclient.remove('체결가')
```

다른 예로 실시간 체결을 해제하는 방법은 다음과 같다.

```py
kis.rtclient.remove('체결')
```

모든 실시간 조회를 해재하려면 다음과 같이 한다.

```py
kis.rtclient.remove_all()
```

<hr>

#### 5.6. 모든 이벤트 수신

다음은 모든 이벤트를 수신하는 방법이다.
먼저 전역 이벤트 리스너를 만든다.

```py
def on_any(cli: KisRTClient, res):
    if isinstance(res, KisRTConclude):
        . . .
    elif . . .
```

\# 이제 이벤트 리스너에 위의 함수를 등록한다.
```py
kis.rtclient.event += on_any
```

또한, 다음의 방식으로 해제할 수 있다.

```py
kis.rtclient.event -= on_any
```

<hr>

### 6. 계좌

계좌에서 잔고 조회, 주문, 체결 조회 등을 할 수 있다.

#### 6.1. 잔고 조회

다음은 잔고 조회를 하는 예제이다.
먼저 계좌 스코프를 생성한다.

```py
# 잔고
account = kis.account(ACCOUNT_NO) # 계좌번호 ex) 50071022-01 또는 5007102201
```

\# 이제 잔고를 조회한다.
```py
balance = account.balance_all()
```

시각화를 위해 PrettyTable를 사용했다.

다음의 명령어로 PrettyTable을 설치할 수 있다.
```sh
pip install prettytable
```

\# 결과를 출력한다.
```py
from prettytable import PrettyTable

table = PrettyTable(field_names=[
        '상품번호',
        '상품명',
        '보유수량',
        '매입금액',
        '현재가',
        '평가손익율',
        '평가손익',
    ],
    align='r',
)

print(f'예수금: {balance.dnca_tot_amt:,}원 평가금: {balance.tot_evlu_amt:,} 손익: {balance.evlu_pfls_smtl_amt:,}원')

for stock in balance.stocks:
    table.add_row([
        stock.pdno,
        stock.prdt_name,
        f'{stock.hldg_qty:,}주',
        f'{stock.pchs_amt:,}원',
        f'{stock.prpr:,}원',
        f'{stock.evlu_pfls_rt:.2f}%',
        f'{stock.evlu_pfls_amt:,}원',
    ])

print(table)
```
```log
예수금: 7,799,675원 평가금: 10,071,255 손익: 70,165원
+----------+----------------+----------+-----------+-----------+------------+-----------+
| 상품번호 |         상품명 | 보유수량 |  매입금액 |    현재가 | 평가손익율 |  평가손익 |
+----------+----------------+----------+-----------+-----------+------------+-----------+
|   004370 |           농심 |      3주 | 910,500원 | 298,000원 |     -1.81% | -16,500원 |
|   005305 |     롯데칠성우 |      4주 | 274,900원 |  68,200원 |     -0.76% |  -2,100원 |
|   005935 |     삼성전자우 |      4주 | 190,000원 |  51,000원 |      7.37% |  14,000원 |
|   034220 |   LG디스플레이 |     20주 | 241,000원 |  13,550원 |     12.45% |  30,000원 |
|   053260 |       금강철강 |     20주 | 145,800원 |   7,550원 |      3.57% |   5,200원 |
|   073240 |     금호타이어 |      3주 |  10,215원 |   3,260원 |     -4.26% |    -435원 |
|   373220 | LG에너지솔루션 |      1주 | 429,000원 | 469,000원 |      9.32% |  40,000원 |
+----------+----------------+----------+-----------+-----------+------------+-----------+
```
~~투자 결과가 나쁘지 않은걸?~~

<hr>

#### 6.2. 주문가능 금액 조회

다음은 주문가능 금액을 조회하는 예제이다.

먼저 계좌 스코프를 생성한다.

```py
# 잔고
account = kis.account(ACCOUNT_NO) # 계좌번호 ex) 50071022-01 또는 5007102201
```
\# 이제 주문가능 금액을 조회한다.
```py
# 000660 종목을 89300원에 매수할 수 있는 수량 조회
amount = account.amount('000660', 89300)

print(f'최대 매수 가능 수량: {amount.max_buy_qty:,}')
print(f'최대 매수 가능 금액: {amount.max_buy_amt:,}')
```
```log
최대 매수 가능 수량: 436
최대 매수 가능 금액: 38,998,375
```

<hr>

#### 6.3. 매수 주문

먼저 계좌 스코프를 생성한다.

```py
account = kis.account(ACCOUNT_NO) # 계좌번호 ex) 50071022-01 또는 5007102201
```

```py
# 매수 주문
order = account.buy(
    # 종목 코드
    '000660',
    # 주문 수량
    qty=436,
    # 주문 단가
    unpr=89300,
)
```
\# 또는 시장가 매수 주문은 다음과 같이 한다.
```py
# 시장가 매수 주문
order = account.buy(
    # 종목 코드
    '000660',
    # 주문 수량
    qty=436,
    # 주문 단가 (시장가 주문이므로 0)
    unpr=0,
    dvsn='시장가'
)
```

<hr>

#### 6.4. 매도 주문

매도 주문은 매수 주문과 동일하다.

다만, `buy` 메소드 대신 `sell` 메소드를 사용한다.

먼저 계좌 스코프를 생성한다.

```py
account = kis.account(ACCOUNT_NO) # 계좌번호 ex) 50071022-01 또는 5007102201
```
```py
# 매도 주문
order = account.sell(
    # 종목 코드
    '000660',
    # 주문 수량
    qty=436,
    # 주문 단가
    unpr=89300,
)
```

나머지는 매수와 동일하므로 생락한다.

<hr>

#### 6.5. 주문 취소

아까 위의 매수/매도 결과의 `order`값을 이용하여 주문을 취소할 수 있다.

먼저 계좌 스코프를 생성한다.

```py
account = kis.account(ACCOUNT_NO) # 계좌번호 ex) 50071022-01 또는 5007102201
```
```py
order = account.cancel(order) # qty=None이면 전량
```

또한 주문번호를 이용하여 주문을 취소할 수 있다.

```py
# 주문 취소
order = account.cancel(KisStockOrderBase(
    # KRX주문조직번호
    '06010', 
    # 주문번호
    '0001569157'
))
```

<hr>

#### 6.6. 주문 정정

주문 정정은 주문 취소와 유사하다.

아까 위의 매수/매도 결과의 `order`값을 이용하여 주문을 취소할 수 있다.

먼저 계좌 스코프를 생성한다.

```py
account = kis.account(ACCOUNT_NO) # 계좌번호 ex) 50071022-01 또는 5007102201
```

```py
# 주문 정정
order = account.revise(
    # 기존 주문
    order,
    # 주문 수량 None이면 전량
    None,
    # 주문 단가
    89100
)
```

또한 주문번호를 이용하여 주문을 취소할 수 있다.

```py
# 주문 정정
order = account.revise(
    # 기존 주문
    KisStockOrderBase(
        # KRX주문조직번호
        '06010', 
        # 주문번호
        '0001569157'
    ),
    # 주문 수량 None이면 전량
    None,
    # 주문 단가
    89100
)
```

<hr>

#### 6.7. 이 외의 기능

이 외에도 다양한 기능들이 있다. (일별주문내역 조회, 정정가능주문 조회)

위의 예제들과 비슷한 방식으로 작성되어 있어 사용하기 쉽다. ^^

<hr>

### 7. 유틸리티

해당 기능은 한국투자증권 API에는 없는 편리한 기능이다.

하지만 다른 기능에 비해 안정적이지 않을 수 있다.

시작하기전에 다음의 기능을 임포트를 해야한다.
```py
from pykis.utlis import *
```

<hr>

#### 7.1. 상한가/하한가 조회

다음은 상한가/하한가를 조회하는 예제이다.

먼저 [7. 유틸리티](#7-유틸리티)의 기능을 임포트한다.

다음의 코드로 상한가/하한가를 조회할 수 있다.

```py
rank = KRXLimitRank.fetch(table='상한가') # 또는 '하한가'
```
또는 옵션을 설정하여 조회할 수 있다.
```py
rank = KRXLimitRank.fetch(
    # 날짜가 None인 경우 마지막 장 운영일을 기준으로 조회한다.
    date=None,
    # 테이블명
    table='상한가', # 또는 '하한가'
    # 시장 구분
    market='전체', # '전체', '코스피', '코스닥', '코넥스'
    # 정렬 기준
    sort='거래량', # '거래량', '거래대금'
    # 기준에 반대 차순 정렬
    reverse=False,
)
```

다음의 코드로 조회된 결과를 출력할 수 있다.

```py
from prettytable import PrettyTable
from pykis.utlis import *

table = PrettyTable(field_names=['순위', '종목코드', '종목명', '등락율', '거래량', '거래대금(만)'], align='r')
for i, item in enumerate(rank):
    table.add_row([
        i+1,
        item.isu_cd,
        item.isu_abbrv,
        item.fluc_rt,
        item.acc_trdvol,
        item.acc_trdval / 10000 if p else item.acc_trdval // 10000
    ])

```
```log
+----------+----------+--------------------+---------+----------+--------------+
|     순위 | 종목코드 |             종목명 |  등락율 |   거래량 | 거래대금(만) |
+----------+----------+--------------------+---------+----------+--------------+
|        1 |   073570 |                 WI |   29.91 | 38303162 |     10347108 |
|        2 |   394280 | 오픈엣지테크놀로지 |   29.86 |  5916901 |      7595024 |
|        3 |   049180 |           셀루메드 |    29.9 |  5015420 |      2469634 |
|        4 |   092200 |           디아이씨 |    30.0 |  2864257 |      1116949 |
+----------+----------+--------------------+---------+----------+--------------+
```

<hr>

#### 7.2. 등락율 순위 조회

다음은 등락율 순위를 조회하는 예제이다.

먼저 [7. 유틸리티](#7-유틸리티)의 기능을 임포트한다.

다음의 코드로 상승, 하락, 거래 상위 종목을 조회할 수 있다.

```py
rank = KRXFluctRank.fetch(table='상승') # '상승', '하락', '거래상위'
```

또는 옵션을 설정하여 조회할 수 있다.
```py
rank = KRXFluctRank.fetch(
    # 날짜가 None인 경우 마지막 장 운영일을 기준으로 조회한다.
    start_date=None,
    # 날짜가 None인 경우 마지막 장 운영일을 기준으로 조회한다.
    end_date=None,
    # 테이블명
    table='상승', # '상승', '하락', '거래상위'
    # 시장 구분
    market='전체', # '전체', '코스피', '코스닥', '코넥스'
    # 수정주가 적용
    proc=True,
    # 정렬 기준
    sort='자동', # '자동', '등락율', '거래량', '거래대금'
    # 기준에 반대 차순 정렬
    reverse=False,
)
```

다음의 코드로 조회된 결과를 출력할 수 있다.

```py
from prettytable import PrettyTable
from pykis.utlis import *

table = PrettyTable(field_names=['순위', '종목코드', '종목명', '등락율', '거래량', '거래대금(만)'], align='r')
for i, item in enumerate(rank):
    table.add_row([
        i+1,
        item.isu_cd,
        item.isu_abbrv,
        item.fluc_rt,
        item.acc_trdvol,
        item.acc_trdval / 10000 if p else item.acc_trdval // 10000
    ])

```
```log
+----------+----------+--------------------+---------+----------+--------------+
|     순위 | 종목코드 |             종목명 |  등락율 |   거래량 | 거래대금(만) |
+----------+----------+--------------------+---------+----------+--------------+
|        1 |   092200 |           디아이씨 |    30.0 |  2864257 |      1116949 |
|        2 |   073570 |                 WI |   29.91 | 38303162 |     10347108 |
|        3 |   000995 |        DB하이텍1우 |   29.91 |     2130 |        17413 |
|        4 |   049180 |           셀루메드 |    29.9 |  5015420 |      2469634 |
+----------+----------+--------------------+---------+----------+--------------+
```

<hr>

#### 7.3. 시장오픈여부 조회

다음은 시장오픈여부를 조회하는 예제이다.

먼저 [7. 유틸리티](#7-유틸리티)의 기능을 임포트한다.

정확한 공휴일을 계산하려면 공공데이터포털의 한국천문연구원_특일 정보 서비스 키[일반 인증키 (Decoding)]가 필요하다.

서비스 키는 [한국천문연구원_특일 정보](https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15012690)에서 발급받을 수 있다.

다음의 코드로 서비스 키를 등록한다.
```py
KRXMarketOpen.set_service_key('Zo74qDEhPe0yaBXXXXXXXXXXXXXXX')
```

<hr>

다음의 코드로 KIS Developer 서버의 시간을 조회합니다.

```py
server_time = KRXMarketOpen.kis_server_date()
now = datetime.now(tz=tz_kst)

print(f'서버 시간: {server_time:%Y-%m-%d %H:%M:%S} 지연: {now.timestamp()-server_time.timestamp():.2f}초')
```
```log
서버 시간: 2022-10-04 22:37:26 지연: -0.71초
```

<hr>

다음의 코드로 오늘 시장 오픈 여부를 조회합니다.

```py
print(f'오늘 시장 오픈 여부: {KRXMarketOpen.daily_open()}')
```
```log
오늘 시장 오픈 여부: (True, '평일')
```

<hr>

다음의 코드로 특정 날짜의 시장 오픈 여부를 조회합니다.

```py
from datetime import datetime

tdt = datetime(2022, 10, 3)
print(f'{tdt:%Y-%m-%d} 시장 오픈 여부: {KRXMarketOpen.daily_open(tdt)}')
```
```log
2022-10-03 시장 오픈 여부: (False, '개천절')
```

<hr>

다음의 코드로 이전 오픈일, 다음 오픈일을 조회합니다.

```py
print(f'이전 오픈일: {KRXMarketOpen.prev_open()}')
print(f'다음 오픈일: {KRXMarketOpen.next_open()}')
```
```log
이전 오픈일: 2022-09-30
다음 오픈일: 2022-10-05
```

<hr>

