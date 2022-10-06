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

## ✨ 파이썬용 한국투자증권 예제

시작하기 전에 [튜토리얼 1. 라이브러리 설치](./Tutorial#1-라이브러리-설치) 부터 먼저 진행한다.

<hr>

### 1. 계좌 조회

해당 예제는 API를 응용하는 예제이다. 기능에 대한 자세한 설명은 [튜토리얼](./Tutorial)을 참고하자.

시각화를 위해 PrettyTable를 사용했다.
다음의 명령어로 PrettyTable을 설치할 수 있다.
```sh
pip install prettytable
```

먼저 python-kis와 prettytable를 임포트한다.
```py
from prettytable import PrettyTable
from pykis import *
```
\# PyKis 객체를 생성한다.
```py
kis = PyKis(
    # 앱 키  예) Pa0knAM6JLAjIa93Miajz7ykJIXXXXXXXXXX
    appkey=APPKEY,
    # 앱 시크릿  예) V9J3YGPE5q2ZRG5EgqnLHn7XqbJjzwXcNpvY . . .
    appsecret=APPSECRET,
    # 가상 계좌 여부
    virtual_account=True,
    # 실시간 조회 비활성화
    realtime=False
)
```
\# 계좌 스코프를 생성한다.
```py
account = kis.account(ACCOUNT_NO) # 계좌번호 ex) 50071022-01 또는 5007102201
```
\# 계좌 잔고를 조회한다.
```py
balance = account.balance_all()
```
\# 조회 결과를 출력한다.
```py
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
\# FM 대로 사용 다한 임시 토큰은 삭제한다.
```py
if kis.client.token:
    kis.client.token.discard()
```
\# 결과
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

원본 예제 파일은 [(tests/account.py)](../blob/master/tests/account.py)에서 확인할 수 있다.

<hr>

### 2. 계좌 주문

해당 예제는 API를 응용하는 예제이다. 기능에 대한 자세한 설명은 [튜토리얼](./Tutorial)을 참고하자.

먼저 `PyKis` 객체를 생성한다.

```py
from pykis import *

kis = PyKis(
    # 앱 키  예) Pa0knAM6JLAjIa93Miajz7ykJIXXXXXXXXXX
    appkey=APPKEY,
    # 앱 시크릿  예) V9J3YGPE5q2ZRG5EgqnLHn7XqbJjzwXcNpvY . . .
    appsecret=APPSECRET,
    # 가상 계좌 여부
    virtual_account=True,
    # 실시간 조회 비활성화
    realtime=False
)
```
\# 그 후 계좌 스코프를 생성한다.
```py
account = kis.account(ACCOUNT_NO) # 계좌번호 ex) 50071022-01 또는 5007102201
```
\# 주문할 주식의 정보를 가져온다.
```py
# 주식 정보
stock = kis.stock_search('하이닉스')

if not stock:
    print('주식 정보를 찾을 수 없습니다.')
    exit(1)
```
\# 현재가를 불러오고, 현재가 - 500원의 매수 가능 수량을 조회한다.
```py
# 현재가 조회
unpr = stock.price().stck_prpr - 500 # 현재가 - 500원

# 매수가능 수량 조회
amount = account.amount(stock.code, unpr)

# 최대 매수 가능 수량
qty = amount.max_buy_qty

print(f'매수 수량: {qty:,}')
print(f'매수 단가: {unpr:,}')
print(f'매수 금액: {amount.max_buy_amt:,}')
```
이제 매수 주문을 한다.
```py
# 매수 주문
order = account.buy(
    # 종목 코드 ex) 000660
    stock.code,
    # 주문 수량
    qty=qty,
    # 주문 단가
    unpr=unpr,
)

print(order.message)
```
\# 매수 주문이 성공적으로 이루어졌다면, 매수 주문 내역을 출력한다.

\# 또한 다음과 같이 주문을 정정할 수도 있다.
```py
# 주문 정정
order = account.revise(
    # 기존 주문
    order,
    # 주문 수량 None이면 전량
    None,
    unpr-100
)

print(order.message)
```

\# 마지막으로 다음과 같이 주문을 취소할 수도 있다.
```py
# 주문 취소
order = account.cancel(order) # qty=None이면 전량

print(order.message)
```
\# FM 대로 사용 다한 임시 토큰은 삭제한다.
```py
if kis.client.token:
    kis.client.token.discard()
```

원본 예제 파일은 [(tests/order.py)](../blob/master/tests/order.py)에서 확인할 수 있다.

<hr>

### 3. 종목 시세

해당 예제는 API를 응용하는 예제이다. 기능에 대한 자세한 설명은 [튜토리얼](./Tutorial)을 참고하자.

시각화를 위해 `asciichartpy` 라이브러리를 사용한다. 설치는 다음과 같다.
```sh
pip install asciichartpy
```

먼저 `PyKis` 객체를 생성한다.

```py
from pykis import *

kis = PyKis(
    # 앱 키  예) Pa0knAM6JLAjIa93Miajz7ykJIXXXXXXXXXX
    appkey=APPKEY,
    # 앱 시크릿  예) V9J3YGPE5q2ZRG5EgqnLHn7XqbJjzwXcNpvY . . .
    appsecret=APPSECRET,
    # 가상 계좌 여부
    virtual_account=True,
    # 실시간 조회 비활성화
    realtime=False
)
```
\# 그 후 종목 스코프를 생성한다.
```py
stock = kis.stock('005930')

if stock is None:
    raise ValueError('코스피/코스닥 종목이 존재하지 않습니다.')
```

\# 종목의 현재가를 조회하고 출력한다.
```py

price = stock.price()

print(stock.code, stock.name, end=' ')
print(f'전일대비율: {price.prdy_ctrt:.2f}%', end=' ')
print(f'현재가: {price.stck_prpr:,}', end=' ')
print(f'전일대비: {price.prdy_vrss:,}', end=' ')
print(f'전일대비거래량비율: {price.prdy_vrss_vol_rate:.2f}%', end=' ')
print(f'거래대금: {price.acml_tr_pbmn:,}')
```
\# 종목의 시세를 조회하고 출력한다.
```py
import asciichartpy as ac

now = datetime.now()
prices = stock.period_price(now-timedelta(weeks=26), now, org_adj=True)

print(f'26주 최고가: {prices.stck_hgpr} 최저가: {prices.stck_lwpr} 거래량: {prices.acml_vol:,}')

print('26주 주가')
print(ac.plot([p.stck_clpr for p in prices.prices], {'height': 16}))

print('26주 거래량')
print(ac.plot([p.acml_vol for p in prices.prices], {'height': 6}))
```
출력 결과는 다음과 같다.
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

원본 예제 파일은 [(tests/stock_info.py)](../blob/master/tests/stock_info.py)에서 확인할 수 있다.

<hr>

### 4. 실시간 체결가/체결 조회

해당 예제는 API를 응용하는 예제이다. 기능에 대한 자세한 설명은 [튜토리얼](./Tutorial)을 참고하자.

먼저 `PyKis` 객체를 생성한다.

```py
from pykis import *

kis = PyKis(
    # 앱 키  예) Pa0knAM6JLAjIa93Miajz7ykJIXXXXXXXXXX
    appkey=APPKEY,
    # 앱 시크릿  예) V9J3YGPE5q2ZRG5EgqnLHn7XqbJjzwXcNpvY . . .
    appsecret=APPSECRET,
    # 가상 계좌 여부
    virtual_account=True,
    # 실시간 조회 비활성화
    realtime=False
)
```
\# 그 후 종목 스코프를 생성한다.
```py
stock = kis.market.stock_search_one('하이닉스')

if not stock:
    print('주식 정보를 찾을 수 없습니다.')
    exit(1)
```
\# 간단한 종목 정보를 출력한다.
```py
stock = kis.stock(stock)
info = stock.info

print(f'{info.mksc_shrn_iscd} \t{info.hts_kor_isnm} \t시총: {info.prdy_avls_scal:,}억 구분: {info.avls_scal_cls_name} \t영업이익: {info.bsop_prfi:,}억')
```
\# 실시간 체결가, 체결 이벤트 핸들러를 만든다.
```py
# 실시간 체결가
def on_cntg(cli: KisRTClient, res: KisRTPrice):
    print(f'시간: {res.stck_cntg_hour.strftime("%H:%M:%S")}', end=' ')
    print(f'현재가: {res.stck_prpr:,}', end=' ')
    print(f'전일대비: {res.prdy_vrss:,}', end=' ')
    print(f'전일대비율: {res.prdy_ctrt:.2f}%', end=' ')
    print(f'거래량: {res.acml_vol:,}', end=' ')
    print(f'거래대금: {res.acml_tr_pbmn:,}')

# 실시간 체결
def on_oder(cli: KisRTClient, res: KisRTConclude):
    print(f'{res.acnt_no} {res.acpt_yn_name} {res.cntg_isnm} {res.cntg_yn_name} {res.order_kind_name}', end=' ')
    print(f'수량: {res.oder_qty:,}', end=' ')
    print(f'가격: {res.cntg_unpr:,}')
```
\# 실시간 체결가, 체결 이벤트 핸들러를 등록한다.
```py
kis.rtclient.event.cntg.add(on_cntg)
kis.rtclient.event.oder.add(on_oder)
```
\# 실시간 체결가, 체결을 구독한다.
```py
stock.rt_add('체결가')
kis.rtclient.add('체결', 'kth****') # 한국투자증권 로그인 ID (HTS ID)
```
\# 이제 이벤트를 기다린다.
```py
input('[ENTER]를 누르면 종료합니다.\n')
```
```log
[10/05 11:31:26] INFO MARKET: up to date kospi
[10/05 11:31:26] INFO MARKET: up to date kosdaq
[10/05 11:31:27] INFO MARKET: up to date sector
[10/05 11:31:27] INFO RTC websocket connected
000660  SK하이닉스      시총: 627,538억 구분: 대        영업이익: 70,522억
[10/05 11:31:28] INFO RTC sending request: REG H0STCNT0.000660
[10/05 11:31:28] INFO RTC received sysMag: H0STCNT0.000660 subscribed
[10/05 11:31:28] INFO RTC sending request: REG H0STCNI9.kth****
[10/05 11:31:28] INFO RTC received sysMag: H0STCNI9.kth**** subscribed
[ENTER]를 누르면 종료합니다.
시간: 11:31:29 현재가: 88,800 전일대비: 2,600.0 전일대비율: 3.02% 거래량: 2,912,082 거래대금: 259,181,568,300
시간: 11:31:31 현재가: 88,700 전일대비: 2,500.0 전일대비율: 2.90% 거래량: 2,912,102 거래대금: 259,183,342,300
시간: 11:31:31 현재가: 88,700 전일대비: 2,500.0 전일대비율: 2.90% 거래량: 2,912,103 거래대금: 259,183,431,000
시간: 11:31:33 현재가: 88,800 전일대비: 2,600.0 전일대비율: 3.02% 거래량: 2,912,130 거래대금: 259,185,828,400
시간: 11:31:34 현재가: 88,700 전일대비: 2,500.0 전일대비율: 2.90% 거래량: 2,912,131 거래대금: 259,185,917,100
 . . .
```

원본 예제 파일은 [(tests/realtime_price.py)](../blob/master/tests/realtime_price.py)에서 확인할 수 있다.

<hr>

### 5. 상한가/하한가/상승/하락/거래상위 종목 조회

해당 예제는 API를 응용하는 예제이다. 기능에 대한 자세한 설명은 [튜토리얼](./Tutorial)을 참고하자.

시각화를 위해 PrettyTable를 사용했다.
다음의 명령어로 PrettyTable을 설치할 수 있다.
```sh
pip install prettytable
```

이제 utlis와 prettytable를 임포트한다.
```py
from prettytable import PrettyTable
from pykis.utlis import *
```
\# 다음은 조회 결과를 출력하기 위한 함수이다.
```py

table = PrettyTable(field_names=[
        '순위',
        '종목코드',
        '종목명',
        '등락율',
        '거래량',
        '거래대금(만)'
    ],
    align='r',
)

def add_split(name: str):
    table.add_row([
        '- - - -' if e != 0 else name for e in range(len(table.field_names))
    ])

def add_rank(rank: list, p: bool = False):
    for i, item in enumerate(rank):
        item: KRXRank

        table.add_row([
            i+1,
            item.isu_cd,
            item.isu_abbrv,
            item.fluc_rt,
            item.acc_trdvol,
            item.acc_trdval / 10000 if p else item.acc_trdval // 10000
        ])
```
\# 다음은 상한가 종목 상위 8종을 조회하는 함수이다.
```py
rank = KRXLimitRank.fetch(table='상한가')[:8]
add_split('상한가')
add_rank(rank)
```
\# 다음은 하한가 종목 상위 8종을 조회하는 함수이다.
```py
rank = KRXLimitRank.fetch(table='하한가')[:8]
add_split('하한가')
add_rank(rank)
```
\# 다음은 상승 종목 상위 8종을 조회하는 함수이다.
```py
rank = KRXFluctRank.fetch(table='상승')[:8]
add_split('상승순위')
add_rank(rank)
```
\# 다음은 하락 종목 상위 8종을 조회하는 함수이다.
```py
rank = KRXFluctRank.fetch(table='하락')[:8]
add_split('하락순위')
add_rank(rank, p=True)
```
\# 다음은 거래상위 8종을 조회하는 함수이다.
```py
add_split('거래상위')
rank = KRXFluctRank.fetch(table='거래상위')[:8]
add_rank(rank)
```
\# 다음은 결과를 출력한다.
```py
print(table)
```
결과는 다음과 같다.
```
+----------+----------+--------------------+---------+-----------+--------------+
|     순위 | 종목코드 |             종목명 |  등락율 |    거래량 | 거래대금(만) |
+----------+----------+--------------------+---------+-----------+--------------+
|   상한가 |  - - - - |            - - - - | - - - - |   - - - - |      - - - - |
|        1 |   096300 |        베트남개발1 |   29.79 | 366156486 |      9959484 |
|        2 |   085810 |         알티캐스트 |   29.87 |   7042907 |      1228899 |
|        3 |   377220 |         프롬바이오 |   29.88 |   6247510 |      5067625 |
|        4 |   059090 |               미코 |   29.91 |   5419708 |      4230956 |
|        5 |   145210 |     다이나믹디자인 |    30.0 |   2218509 |      1257731 |
|        6 |   199290 |     바이오프로테크 |   14.52 |     22061 |         2286 |
|        7 |   322190 |               베른 |   14.96 |        38 |            1 |
|        8 |   311060 |           엘에이티 |    15.0 |         2 |            1 |
|   하한가 |  - - - - |            - - - - | - - - - |   - - - - |      - - - - |
|        1 |   215570 |           크로넥스 |  -14.86 |     19362 |         3731 |
|        2 |   286000 |         씨엔티드림 |   -15.0 |       339 |           56 |
|        3 |   413300 |     티엘엔지니어링 |  -14.95 |        39 |           38 |
|        4 |   092590 |           럭스피아 |  -14.84 |         4 |            0 |
|        5 |   086460 |   에스엔피제네틱스 |  -14.66 |         0 |            0 |
| 상승순위 |  - - - - |            - - - - | - - - - |   - - - - |      - - - - |
|        1 |   145210 |     다이나믹디자인 |    30.0 |   2218509 |      1257731 |
|        2 |   059090 |               미코 |   29.91 |   5419708 |      4230956 |
|        3 |   377220 |         프롬바이오 |   29.88 |   6247510 |      5067625 |
|        4 |   085810 |         알티캐스트 |   29.87 |   7042907 |      1228899 |
|        5 |   096300 |        베트남개발1 |   29.79 | 366156486 |      9959484 |
|        6 |   900110 | 이스트아시아홀딩스 |   28.05 |  57712227 |      1130972 |
|        7 |   011810 |                STX |    27.0 |  14900580 |      5915185 |
|        8 |   255440 |               야스 |   22.34 |   1061162 |       852771 |
| 하락순위 |  - - - - |            - - - - | - - - - |   - - - - |      - - - - |
|        1 |   090740 |         연이비앤티 |  -86.22 |  12201100 |  293173.8186 |
|        2 |   298690 |           에어부산 |  -24.31 |   6471827 | 1592497.9935 |
|        3 |   001745 |       SK네트웍스우 |  -22.46 |     41027 |    263206.67 |
|        4 |   031860 |           엔에스엔 |  -15.85 |  28798184 | 2379905.2317 |
|        5 |   286000 |         씨엔티드림 |   -15.0 |       339 |       56.303 |
|        6 |   413300 |     티엘엔지니어링 |  -14.95 |        39 |       38.166 |
|        7 |   215570 |           크로넥스 |  -14.86 |     19362 |    3731.5405 |
|        8 |   092590 |           럭스피아 |  -14.84 |         4 |        0.686 |
| 거래상위 |  - - - - |            - - - - | - - - - |   - - - - |      - - - - |
|        1 |   096300 |        베트남개발1 |   29.79 | 366156486 |      9959484 |
|        2 |   131400 |     이브이첨단소재 |   13.95 |  61956586 |     13186235 |
|        3 |   900110 | 이스트아시아홀딩스 |   28.05 |  57712227 |      1130972 |
|        4 |   031860 |           엔에스엔 |  -15.85 |  28798184 |      2379905 |
|        5 |   003060 |     에이프로젠제약 |    2.43 |  25515101 |      1668478 |
|        6 |   005930 |           삼성전자 |    1.45 |  22458970 |    126193404 |
|        7 |   024890 |           대원화성 |   11.34 |  20086419 |      6240726 |
|        8 |   065450 |               빅텍 |    9.65 |  19325787 |     12163448 |
+----------+----------+--------------------+---------+-----------+--------------+
```

원본 예제 파일은 [(tests/krx_test.py)](../blob/master/tests/krx_test.py)에서 확인할 수 있다.

<hr>

### 6. 시장 오픈 여부

해당 기능을 사용하려면 공공데이터포털의 한국천문연구원_특일 정보를 신청해야한다. (공휴일 계산용)
서비스 키[일반 인증키 (Decoding)]가 필요.
서비스 키는 [한국천문연구원_특일](https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15012690)에서 발급받을 수 있다.

먼저 utlis를 임포트한다.
```py
from pykis.utlis import *
```
\# 서비스 키 설정
```py
KRXMarketOpen.set_service_key(service_key)
```
\# KIS 서버 시간 조회 (서비스 키 필요 없음)
```py
server_time = KRXMarketOpen.kis_server_date()
now = datetime.now(tz=tz_kst)

print(f'서버 시간: {server_time:%Y-%m-%d %H:%M:%S} 지연: {now.timestamp()-server_time.timestamp():.2f}초')
```
\# 시장 오픈 여부 조회
```py
print(f'오늘 시장 오픈 여부: {KRXMarketOpen.daily_open()}')
print(f'이전 오픈일: {KRXMarketOpen.prev_open()}')
print(f'다음 오픈일: {KRXMarketOpen.next_open()}')
```
\# 특정일 시장 오픈 여부 조회
```py
tdt = datetime(2022, 10, 3)
print(f'{tdt:%Y-%m-%d} 시장 오픈 여부: {KRXMarketOpen.daily_open(tdt)}')
```
```log
서버 시간: 2022-10-05 22:33:49 지연: 0.36초
오늘 시장 오픈 여부: (True, '평일')
이전 오픈일: 2022-10-04
다음 오픈일: 2022-10-06
2022-10-03 시장 오픈 여부: (False, '개천절')
```

원본 예제 파일은 [(tests/market_open.py)](../blob/master/tests/market_open.py)에서 확인할 수 있다.

<hr>
