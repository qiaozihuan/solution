## [Luogu P4480 餐巾计划问题](https://www.luogu.com.cn/problem/P4480)

本系列经验中数据范围最大的一道，可以拿这个水掉其他的三个

### [**Luogu P1251 餐巾计划问题**](https://www.luogu.com.cn/problem/P1251)

### [**Luogu P2223 软件开发**](https://www.luogu.com.cn/problem/P2223)
(注意天数需要 +1)

### [**Luogu P2917 Toys G**](https://www.luogu.com.cn/problem/P2917)

## **思路部分**

可以用费用流卡过去，但这里讲贪心的思路。

考虑 **买的餐巾** 若太多，则花费很高。

如若太少，则可能无法安排，或需要换洗的次数过多，花费也很高。

故可以感性理解到，花费随购买餐巾变化的函数 是一个 **单峰函数**，可以想到**三分**购买的餐巾数。

（其中左边界 $L$ 可直接取第一天所需餐巾数，右边界 $R$ 取所需餐巾数之和）

```cpp
while (L + 2 < R) {
	K = (R - L) / 3, LM = L + K, RM = R - K;
	(Check(LM) >= Check(RM)) ? L = LM : R = RM;
}
```

可以将两种洗餐巾的方式按时间排序，以下称所需时间长的为 **慢洗**，另一种为 **快洗**

**若钦定慢洗更便宜**，则可以想到使用餐巾的优先顺序：

1. 先用已经买好的，相当于 **没有花费**
2. 再用慢洗的部分，每张花费 $C_{slow}$ 
3. 最后用快洗的部分，每张花费 $C_{fast}$

可以用**双端队列**维护已经洗好的部分，每次从队列中取走所需并支付即可 

## **实现部分**

先用结构体存储餐巾信息。

```cpp
struct Node {
	int id; // 来源在第几天
	long long n; // 数量
};
```



以 **Check** 函数为主，

记录所需花销 $Cost$，初始将其赋值为当前购买的餐巾数 $r$ 乘以单价 $p$。

```cpp
long long Cost = r * p;
```

枚举天数，在每天开始把待洗队列中符合条件（能在今天前洗好的）的餐巾放入两种清洗队列。

```cpp
while (!buy.empty() && buy.front().id + m <= i) fast.push_back(buy.front()), buy.pop_front(); // m 即快洗时间
while (!fast.empty() && fast.front().id + n <= i) slow.push_back(fast.front()), fast.pop_front(); // n 为慢洗时间
```

能买则买

```cpp
Ret = NR[i]; // 今日所需餐巾数
int Buy = min(Ret, r); // r 为当前三分到的总购买餐巾数
Ret -= Buy, r -= Buy;
```

先慢洗，再快洗

```cpp
while (Ret && !slow.empty()) {
    SlowNum = min(Ret, slow.back().n);
    Ret -= SlowNum, Cost += SlowNum * s;
    if (slow.back().n == SlowNum) slow.pop_back();
    else slow.back().n -= SlowNum;
}
while (Ret && !fast.empty()) {
    FastNum = min(Ret, fast.back().n);
    Ret -= FastNum, Cost += FastNum * f;
    if (fast.back().n == FastNum) fast.pop_back();
    else fast.back().n -= FastNum;
}
```

有剩的说明不可行，否则全部加入**待洗队列**。

```cpp
if (Ret) return INF;
buy.push_back({i, NR[i]});
```

最后返回花销即可。

注意到本题**并未给出清洗时间长花费一定小**的条件，故而特判这种情况。

```cpp
if (cslow > cfast) cslow = cfast, tslow = tfast; // 既然快洗便宜那么全部采用快洗
```

## **完整代码**

```cpp
#include <bits/stdc++.h>

const int MAXN = 300005;
const long long INF = 8e18;

using namespace std;

struct Node {
	int id;
	long long n;
};

long long NR[MAXN], Num[MAXN];
long long N;
long long L, R, LM, RM, K, Ans = INF;
long long p, m, f, n, s;

inline long long Check (long long r) {
	memset(Num, 0, sizeof Num);
	long long Cost = r * p;
	long long Ret = 0, SlowNum, FastNum;
	deque <Node> fast, slow, buy;
	for (int i = 1; i <= N; ++ i) {
		while (!buy.empty() && buy.front().id + m <= i) fast.push_back(buy.front()), buy.pop_front();
		while (!fast.empty() && fast.front().id + n <= i) slow.push_back(fast.front()), fast.pop_front();
		Ret = NR[i];
		int Buy = min(Ret, r);
		Ret -= Buy, r -= Buy;
		while (Ret && !slow.empty()) {
			SlowNum = min(Ret, slow.back().n);
			Ret -= SlowNum, Cost += SlowNum * s;
			if (slow.back().n == SlowNum) slow.pop_back();
			else slow.back().n -= SlowNum;
		}
		while (Ret && !fast.empty()) {
			FastNum = min(Ret, fast.back().n);
			Ret -= FastNum, Cost += FastNum * f;
			if (fast.back().n == FastNum) fast.pop_back();
			else fast.back().n -= FastNum;
		}
		
		if (Ret) return INF;
		buy.push_back({i, NR[i]});
	}
	return Cost;
}
int cfast, cslow, tfast, tslow, bc;

signed main () {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> N >> tfast >> tslow >> cfast >> cslow >> bc;
	if (tfast > tslow) swap(tfast, tslow), swap(cfast, cslow);
	if (cslow > cfast) cslow = cfast, tslow = tfast;
	n = tslow, s = cslow, m = tfast, f = cfast, p = bc;
	
	for (int i = 1; i <= N; ++ i) 
		cin >> NR[i], R += NR[i];
	L = NR[1];
	
	while (L + 2 < R) {
		K = (R - L) / 3, LM = L + K, RM = R - K;
		(Check(LM) >= Check(RM)) ? L = LM : R = RM;
	}
	for (; L <= R; ++ L) Ans = min(Ans, Check(L));
	
	cout << Ans;
	return 0;
}
```
