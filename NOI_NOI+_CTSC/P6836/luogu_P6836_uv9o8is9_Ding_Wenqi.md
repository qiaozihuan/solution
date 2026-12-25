## 题意

有 $n$ 件物品，第 $i$ 件物品有 $a_i$ 个，重量是 $2^i$。问存在多少个 $y$，使得存在方案装满 $x$ 个容量是 $y$ 的背包。

## 分析

注：本文的所有区间把较大的数放在了左边，这是因为二进制下较高的位在左边。

考虑如何判断一个 $y$ 是否合法。

从高到低考虑每一位。设 $b_i$ 表示第 $i$ 位需要装入几个物品。如果 $a_i<b_i$，则这一位的需求会传到下一位，即 $b_{i-1}\gets b_{i-1}+2(b_i-a_i)$。否则，这一位的需求将不再往下传递。也就是说，我们可以将 $y$ 的二进制位分段。

那么设 $f_i$ 表示考虑前 $i$ 位（指最高位到第 $i$ 位），以 $i$ 为一段的末尾时，合法的 $y$ 的数量。枚举上一段末尾 $j$，如果符合 $[j,i]$ 为一段的取值有 $g_{i,j}$ 种，那么转移为：

$$f_i=\sum_jg_{i,j+1}f_j$$

答案即 $f_0$。

现在考虑如何求 $g_{i,j}$。需要 $j\sim i+1$ 位的 $a_i$ 不够用从而传递到下一位，而 $i$ 的 $a_i$ 够用从而被截断。前一条件给出下界，而后一条件给出上界。

具体的，我们从左到右遍历 $[j+1,i]$，遍历到 $k$，动态维护一个 $t=\sum\limits_{p=j+1}^ka_p\cdot2^{p-k}$，表示各个 $a_p$ 在此位的贡献。设遍历到 $k\ne i$ 时下界为 $l$，则有

$$l\cdot x>t$$

即需求 $>$ 供给。解出 $l$，得

$$l>\frac t x$$

即

$$l_{\min}=\left\lfloor\frac t x\right\rfloor+1$$

设 $L$ 为全局下界，则更新 $L\gets\max\{L,l_{\min}\cdot2^{k-i}\}$。注意 $l_{\min}$ 需要进行移位。

当遍历到 $k=i$ 时，设上界为 $r$，则

$$r\cdot x\le t$$

即需求 $\le$ 供给。解出 $r$，得

$$r\le\frac t x$$

即

$$r_{\max}=\left\lfloor\frac t x\right\rfloor$$

则全局上界 $R=\min\{r_{\max},2^{j-i}-1\}$。后一项即为这一位全填 $1$ 的值。

于是 $g_{i,j}=\max\{R-L+1,0\}$。

单次询问复杂度 $\mathcal O(k^3)$。

## 代码

```cpp
#include <bits/stdc++.h>
#include "biscuits.h"
#define ll long long
using namespace std;
ll count_tastiness(ll x, vector<ll> a)
{
	a.resize(60);
	ll f[61] = {};
	f[60] = 1;
	for (int i = 59; ~i; i--)
		for (int j = 60; j > i; j--)
		{
			ll l = 0, r = (1ll << j - i) - 1, t = 0;
			for (int k = j - 1; k >= i; k--)
			{
				t = t * 2 + a[k];
				if (k > i)
					l = max(l, t / x + 1 << k - i);
				else r = min(r, t / x);
			}
			f[i] += f[j] * max(r - l + 1, 0ll);
		}
	return f[0];
}
```
