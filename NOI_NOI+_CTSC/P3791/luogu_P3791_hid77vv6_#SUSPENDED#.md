## 题目
[link](https://www.luogu.com.cn/problem/P3791)


## 分析
可以想到将 $d$ 函数的前缀和转化一下：

$S_d(i)=\sum_{i=1}^n d(i)=\sum_{i=1}^n \left\lfloor\frac{n}{i}\right\rfloor $
那么就可以求出 $O(\sqrt{n})$ 求出每一个前缀和了（整除分块），加上一个 unordered_map 去除不必要的计算。

将问题修改一下： $i \leq n, j \leq m \longrightarrow i < n + 1, j < m + 1$

接下来解决 $\mathrm{xor}$ 的问题，首先可以发现，我们可以转化一下问题，求出每一个 $d(i)$ 的贡献。可以（比较难）想到使用数位 dp 的思想，设定前面几位是相同的，然后固定某一位比原数小，然后后面的所有位随便放。

这里设定 $len_a, len_b, a, b$，其中 $a$ 的后 $len_a$ 是随便放的，强制令 $a$ 是第 $0$ 到 $len_a-1$ 都是 $0$ , 第 $len_a$ 位比 $n$ 小（只能是 $0$ 了），然后 $len_a$（含）之后的位都和 $n$ 相同, $len_b, b$ 同理。

设 $mx=\max\{len_a, len_b\}, mn=\min\{len_a, len_b\}$，一个数 $num$ 的二进制第 $p$ 位是 $num_p$。

那么可以发现，对于 $mx$(含）之后的位，都是可以确定的（废话），使用题目的公式计算出来就好了，我们设计算出的结果是 $pre$。那么公式可以是：

$pre=a \land b \land x \land \lnot2^{mx}$

 但是对于第 $1$ 到 $mx-1$ 的位，可以不管题目提供的 $x$，因为任何一种可能都能够配出来。设一种可能为 $val$，考虑第 $p$ 位，若 $p>mn$，那么只有一种可能，就是在 $len$ 的那个数(现在假设为 $len_a$ 较大)中配一个                           $ v~\mathrm{xor}~x_p~\mathrm{xor}~b_p$。    假设 $p\leq mn$，那么就有两种可能 $ v~\mathrm{xor}~x_p=a_p~\mathrm{xor}~b_p$。
 那么对于任何一种可能，都有 $2^{mn}$ 种 $a,b$ 的配合情况。所有的可能就是 $[pre,pre+2^{mx}-1]$ 中的整数了。那么一组 $len_a, len_b, a, b$ 的答案就是：
 
 $ ans(len_a, len_b, a, b)=\left(S_d\left(pre+2^{mx}-1\right)-S_d(pre-1)\right)\times 2^{mn}$
 
那么最终答案就是所有合法的 $len_a, len_b, a,b$ 答案之和了。
 
 
##  Code
```cpp
#include <bits/stdc++.h>
#define LL long long

using namespace std;

const LL MOD = 998244353;
unordered_map<LL, LL> mp;

LL n, m, vl;

LL calc_sd(LL n) {
	if (n < 0) return 0;
	if (mp.count(n)) return mp[n];
	LL ans = 0;
	for (LL l = 1, r; l <= n; l = r + 1) {
		r = n / (n / l);
		ans = (ans + (r - l + 1) * (n / l) % MOD) % MOD;
	}
	return mp[n] = ans;
}

LL calc_ans(LL x, LL y, LL lx, LL ly) {
	if (lx > ly) swap(x, y), swap(lx, ly);
	LL pre = (x ^ y ^ vl) & (~((1ll << ly) - 1));
	LL val1 = calc_sd(pre + (1ll << ly) - 1), val2 = calc_sd(pre - 1);
	return (val1 - val2 + MOD) % MOD * (1ll << lx) % MOD;
}
int main() {
	scanf("%lld%lld%lld", &n, &m, &vl), n++, m++;
	LL ans = 0;
	for (int i = 0; i <= 50; i++) if (n & (1ll << i)) 
		for (int j = 0; j <= 50; j++) if (m & (1ll << j)) 
			ans = (ans + calc_ans(n ^ (1ll << i), m ^ (1ll << j), i, j)) % MOD;
	printf("%lld\n", ans);
	return 0;
}
```
