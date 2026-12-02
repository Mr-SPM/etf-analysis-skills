# 腾讯实时接口备用

一、当前技能使用的两个腾讯接口
用途	地址	代码位置
批量实时报价（当日 OHLC + 成交额 + 涨跌幅）	https://qt.gtimg.cn/q={codes}	fetch_ohlc.py:42 QT_URL
日 K 线（历史 OHLC，算 MACD/KDJ 用）	https://web.ifzq.gtimg.cn/appstock/app/fqkline/get	fetch_ohlc.py:39 TX_URL
ENDPOINTS.md 里写明：当 /all 实时接口超时（curl 28）时，qt.gtimg.cn 是首选替代；趋势接口不含当天数据，凡是要算指标，一律用腾讯日 K。

二、接口 1：批量实时报价（这个才是“实时 ETF 数据”）
项	值
地址	https://qt.gtimg.cn/q=sh510880,sz159530,sh518880
代码格式	小写前缀 + 6 位：沪 sh、深 sz、北 bj
单次上限	200 只（逗号分隔），1709 只分 9 批约 2.2 秒
编码	GBK，不是 UTF-8
认证	无，但建议带 Referer: https://gu.qq.com/
返回	v_sh518880="1~黄金ETF华安~518880~7.392~..."; 用 ~ 分割，88 个字段
已核实可用的字段下标（我拿 518880 实测过，88 个字段）：

下标	含义	下标	含义
1	名称	33	最高
2	代码	34	最低
3	现价	37	成交额（万元）​
4	昨收	38	换手率 %
5	今开	43	振幅 %
6	成交量（手）	44 / 45	流通 / 总市值（亿）
30	时间戳 20261201142936	47 / 48	涨停 / 跌停价
31	涨跌额	77	溢价率 %
32	涨跌幅 %	78	IOPV 实时净值
81	最新公布净值
溢价率校验（两个方向都对得上）：

518880：现价 7.392 / IOPV 7.3916 − 1 = +0.01%，字段 [77] = 0.01 ✓
520870：现价 1.011 / IOPV 1.0175 − 1 = −0.64%，字段 [77] = −0.64 ✓
直接跑：

bash

curl -s "https://qt.gtimg.cn/q=sh510880,sz159530,sh518880" \
  -H "User-Agent: Mozilla/5.0" -H "Referer: https://gu.qq.com/" \
  | iconv -f GBK -t UTF-8
Python 解析：

python

import urllib.request
req = urllib.request.Request(
    "https://qt.gtimg.cn/q=sh518880",
    headers={"User-Agent": "Mozilla/5.0", "Referer": "https://gu.qq.com/"})
raw = urllib.request.urlopen(req, timeout=25).read().decode("gbk", "ignore")

body = raw.split('="')[1].rstrip('"\n;')
f = body.split("~")
print(f[1], f[3], f[32] + "%", f[37], "万元")
三、接口 2：日 K 线
项	值
地址	https://web.ifzq.gtimg.cn/appstock/app/fqkline/get?param=sh510880,day,,,5,qfq
参数	param=代码,周期,起,止,根数,复权，day=日线，qfq=前复权
根数上限	648 根（约 2.6 年），要更多也只返回 648
认证	无
返回	{"code":0,"data":{"sh510880":{"qfqday":[["日期","开","收","高","低","量"],...]}}}
三个等价主机自动轮换（TX_HOSTS，实测 web.ifzq 高频调用会被限流 HTTP 501）：

主机	路径	备注
web.ifzq.gtimg.cn	/appstock/app/fqkline/get	高频后 501
ifzq.gtimg.cn	/appstock/app/fqkline/get	正常
proxy.finance.qq.com	/ifzqgtimg/appstock/app/newfqkline/get	正常
四、怎么用：优先走脚本，别自己拼请求
SKILL.md 第 6 节第 7 条是硬规则：脚本失败就如实报告，不要绕过脚本自己取数（自己拼的请求没有 sources 标记、字段容易错、还会绕过脚本的安全判断）。所以正确用法是：

bash

# 全市场当日批量报价（1709 只约 2 秒），这是实时数据的入口
python ~/.workbuddy-ai/skills/etf-analysis/scripts/fetch_ohlc.py \
  --from-data ~/.workbuddy-ai/etf-plugin/etf_data_latest.json --all --quotes \
  --out quotes.json

# 指定标的
python fetch_ohlc.py --symbols SZ159530,SH518880 --quotes --out quotes.json

# 历史日 K（喂给 indicators.py 算 MACD/KDJ）
python fetch_ohlc.py --from-data etf_data.json --top 400 --csv ohlc.csv
python fetch_ohlc.py --symbols SZ159530 --count 640 --out ohlc_long.json
--quotes 模式会直接打印涨跌家数和快照时间，输出结构是 {symbol, name, current, prev_close, open, high, low, volume, amount, percent, chg, turnover, amplitude, time}。

五、四个需要注意的问题
必须 GBK 解码 —— 用 UTF-8 会得到一堆乱码，而且不报错，是静默失败。
代码前缀不能省 —— 510880 查不到，必须 sh510880；深市是 sz（159xxx / 51xxxx 是沪，159xxx 是深）。
200 只上限 —— 超过不会报错，只会静默截断。
代理 —— 脚本内置 urllib/curl × 代理/直连四条通路。手工 curl 建议加 --noproxy '*'，否则可能走代理返回 502。
顺带说明：fetch_etf.py 主采集链路走的是 my-stock.918968.xyz/all（实时）和 stock2.1168168.xyz（走势），腾讯是 fetch_ohlc.py 里的兜底与指标数据源，两条链路是分开的。
