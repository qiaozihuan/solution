[此处食用效果更佳](https://blog.huasushis.cn/2023/P1316%20Mivik%20%E5%86%99%E4%B9%A6%20%E9%A2%98%E8%A7%A3/)

# 前情提要

[洛谷 P1316](https://www.luogu.com.cn/problem/P1316)

标准题解实在是过于复杂，但是这道题可以用容斥来做。由于很少做容斥的题，题解看了一个下午才看懂，于是便准备讲一个更清楚的（新手向，如十分累赘，请大佬勿喷）。

# 题目分析

总的情况数已知，这道题实际上相当于求解每个字符串的不同子串的个数和。

那么这道题为什么能用容斥呢？我们考虑一个确定的字符串，长度为 $x$，考虑其贡献，就是包含这个字符串的文章的个数。那么怎么求呢？我们考虑其出现在第一位，第二位，一直到 $n - x + 1$ 位。接着我们就会发现可能会出现重复，比如在一个字符串中出现两次、三次……这时如果还不知道怎么对一个字符串进行容斥的请先了解请~~再次学习小学奥数~~访问 [oi wiki](oi-wiki.org)。

但是一个一个枚举子串是不可能的，我们发现，有一些子串性质是一样的。就比如一种出现方式在很多子串中都有贡献，那此时我们就有了新的思路，我们先枚举子串的长度 $x$，然后去枚举一个子串在哪些位置出现（就是子串第一个字符的位置），记为 $S$，从 $1$ 到 $2 ^ {n - x + 1} - 1$，代表哪些出现在哪些位置。此时一个满足这种出现方式的子串的贡献即为 $(-1) ^ {\rm{popcount}(S) + 1}$。

那么有多少种子串能像这样的格式重复出现呢？我们发现在文章中这样的子串可能会有重叠，于是我们使用一个并查集来维护子串中每一位是否应该与另一位上的字符相同，相同的就连在一起了，统计一个子串中能自由选择的有 $a$ 块，然后加上文章中不会被覆盖的位置有 $b$ 个，也就是说相当于有 $m^{a + b}$ 种选择，于是我们就求出了这种情况的方案数，贡献即为 $(-1) ^ {\rm{popcount}(S) + 1} \times m^{a + b}$。统计过程可以用位运算优化一下，详情见代码。

## 代码
 
```cpp
#include <bits/stdc++.h>
#define mod 1000000007ll
using namespace std;
using ll = long long;
int n;
ll m;
ll qp(ll x, ll y) {
	ll ans = 1;
	while (y) {
		if (y & 1) ans = ans * x % mod;
		y >>= 1;
		x = x * x % mod;
	}
	return ans;
}
ll ans;
int fa[25];
int getfa(int x) {
	return x == fa[x] ? x : fa[x] = getfa(fa[x]);
}
void sol(int x) {
	int a = (1 << (n - x + 1)), b = (1 << x) - 1; //a 是枚举出现位置，b 相当于一个掩膜
	for (int i = 1; i < a; ++i) {
		int c = 0, tot = 0;
		for (int j = 0; j < x; ++j) fa[j] = j;
		for (int j = 0; j < n; ++j) {
			c = (c << 1) | ((i >> j) & 1); //存储最近 x 位的情况
			c &= b;
			if (!c) {
				++tot;   //没有被其它字符串覆盖
			} else {
				int t = c - (c & -c), tmp = getfa(__builtin_ctz(c)); //合并应该相同的字符
				while (t) {
					fa[getfa(__builtin_ctz(t))] = tmp;
					t -= t & -t;
				}
			}
		}
		for (int j = 0; j < x; ++j) tot += (j == fa[j]); //加上不同的数量
		ll tmp = qp(m, tot);
		if (__builtin_parity(i)) { //出现奇数次加，偶数次减，容斥
			ans = (ans + tmp) % mod;
		} else {
			ans = (ans - tmp + mod) % mod;
		}
	}
}
int main() {
	scanf("%d%lld", &n, &m);
	for (int i = 1; i <= n; ++i) sol(i);
	printf("%lld", ans * qp(qp(m, n), mod - 2) % mod); //最后除以总的方案数就是期望
	return 0;
}
```
 

# 后记

这个容斥应该算是很经典的，非常适合像我一样的组合蒟蒻食用。
