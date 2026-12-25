# 前言
请尝试在 300byte 内解决这个问题~~虽然好像所有人都做到了~~。  

srO 讲题人 Orz，本题解在**原讲课**的基础上加入了自己的理解。


# 第一问

不管你是打表还是一眼瞪了出来。

我们感受到第一问的答案是 $\lceil \frac {KL} n \rceil$。

证明考虑**抽屉原理**：  

首先分析答案下界，设 $V_i(0\le i < n)$ 为将 $T$ 循环位移 $i$ 次之后，$S\ and\ T$ 中 $1$ 的个数。

显然有 $\sum V_i=KL$，因为任意一对 $1$ 恰好匹配一次。一对经过 $i$ 次匹配的 $1$ 在 $T$ 串循环位移一次后，必定失配。根据抽屉原理，至少有一个 $i$ 满足 $V_i \ge \lceil \frac {KL} {n} \rceil$。

# 第二问
指定 $S$ 的前 $K$ 位为 $1$，显然答案不变，限制变为 $T$ 中任意连续 $K$ 个数的和不超过 $L$。

***刷题数过万的话**，你会联想到一个叫做**万能欧几里得**的东西*

你有一条从 $(0,0)$ 出发到 $(L,n)$ 的线段，均匀分成 $n$ 段，若第 $i$ 段跨过了 $y=c(c\in \Z)$ 则 $T_i=1$，否则 $T_i=0$。

即 $T_i=\lfloor \frac {iL} n\rfloor-\lfloor \frac {(i-1)L} n\rfloor$。

为什么呢？因为一条长为 $\frac {KL} n$ 的线段  $(l,r]$ 最多经过不超过 $\lceil \frac {KL} n \rceil$ 个整点。

***
# 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define fo(i, a, b) for(int i = a; i <= b; i++)

using namespace std;

signed main() {
	int n, k, l;
	cin >> n >> k >> l;
	cout << (k * l + n - 1) / (n) << "\n";
	fo(i, 1, k)
		cout << 1;
	fo(i, k + 1, n)
	cout << 0;
	cout << '\n';
	fo(i, 1, n) {
		cout << ((i * l) / n) - (((i - 1) * l) / n);
	}
	cout << "\n";
	return 0;
}
```
srO 神仙讲题人 Orz 。
