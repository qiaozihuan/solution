概述：本文将以 [P5435 基于值域预处理的快速 GCD](https://www.luogu.com.cn/problem/P5435) 为例，介绍使用线性筛预处理所有数的素因子，然后计算最大公因数的算法。

## 题意简述

给定 $n$ 个正整数 $\langle a_n \rangle$ 和 $n$ 个正整数 $\langle b_n \rangle$，对所有的 $i, j$ 计算 $\gcd(a_i, b_j)$。

其中 $1 \le a_i, b_j \le W = 10^6$，$n \le 5,000$，使用 $O(n^2 \log W)$ 的做法不好通过此题。

## 分解素因数计算 gcd

使用分解素因数计算 $\gcd(a, b)$ 的方法大致为如下几步：

1. 预处理所有数的素因子分解；
2. 从小到大枚举素因子，将两数共有的素因子并入结果。

接下来逐一解释每一步的实现方法。

### 存储素因子分解

根据算术基本定理，任何正整数 $n$ 都有如下的唯一分解形式：

$$
n = p_1^{b_1}p_2^{b_2}\dots p_k^{b_k}
$$

其中 $p_1 \lt p_2 \lt \dots \lt p_k$ 皆为素数，$b_i \in \N^+$ 为相应的指数。

朴素存储方法为记录所有二元组 $(p_i, b_i)$，但是且不说时间上过不过得去，空间上就已经爆了（本题空间限制 32 MB）。

更好的存储方法为只记录 $n$ 的最小素因子 $\operatorname{lpf}(n) = p_1$ 和下一个数 $\operatorname{pa}(n) = \frac{n}{p_1^{b_1}}$，此时就可以类似链表那样存储所有数的素因子分解并节省空间。

此时所有的 $n$ 与有向边 $n \to \operatorname{pa}(n)$ 形成如下的树形结构：

![](https://cdn.luogu.com.cn/upload/image_hosting/pbfoac24.png)

并且根据 $\operatorname{lpf}$ 的定义可知，所有树上路径 $u \to \dots \to v$ 的 $\operatorname{lpf}$ 单调递增。

现在考虑如何使用线性筛计算所有的 $\operatorname{lpf}(n)$ 和 $\operatorname{pa}(n)$。在以 $n$ 为当前节点，从小到大枚举素数 $p$ 的过程中：

- 若 $p \nmid n$，由于 $p$ 是从小到大枚举的，因此 $\operatorname{lpf}(n) \gt p$（否则更小的素数会被提前枚举到并进入下一情况），所以 $\operatorname{lpf}(np) = p$，$\operatorname{pa}(np) = n$；
- 否则 $p \mid n$，此时有 $\operatorname{lpf}(n) \ge p$，因此 $\operatorname{lpf}(np) = \operatorname{lpf}(n)$，$\operatorname{pa}(np) = \operatorname{pa}(n)$；由于到这一步线性筛就会终止继续对 $n$ 伸展节点，此时必有 $\operatorname{lpf}(n) = p$，因此也可以直接令 $\operatorname{lpf}(np) = p$。

最后特别的，$\operatorname{lpf}(p) = p$，$\operatorname{pa}(p) = 1$。

综上，可以在 $O(W)$ 的时间计算每个数 $n$ 的 $\operatorname{lpf}(n)$ 和 $\operatorname{pa}(n)$。

```
#include <algorithm>
#include <vector>

using u32 = unsigned int;
using std::vector;

constexpr u32 W = 1'000'000;

u32 lpf[W + 1] = {}, pa[W + 1] = {};
vector<u32> primes;
bool vis[W + 1] = {};

void sieve() {

	for(u32 n = 2; n <= W; ++n) {
		// n 是素数
		if(!vis[n]) {
			primes.emplace_back(n);
			lpf[n] = n;
			pa[n] = 1;
		}
		// 枚举已知的素数 p
		for(u32 p : primes) {
			
			// 超出值域范围
			if(n * p > W) break;

			// 筛掉 n * p
			vis[n * p] = true;

			// 若 p | n
			if(n % p == 0) {
				lpf[n * p] = lpf[n];
				pa[n * p] = pa[n];
				break;
			}
			else {
				lpf[n * p] = p;
				pa[n * p] = n;
			}
		}
	}
}
```

### 并入共有的素因子

从小到大枚举 $a,b$ 的素因子 $\operatorname{lpf}(a)$ 和 $\operatorname{lpf}(b)$，如果存在共有的素因子，则将对应的素因子的幂次 $\min\Big(\frac{a}{\operatorname{pa}(a)}, \frac{b}{\operatorname{pa}(b)}\Big)$ 并入答案。

枚举的同时将 $a, b$ 除去当前最小的素因子，方式为：

- 若 $\operatorname{lpf}(a) \lt \operatorname{lpf}(b)$，则令 $a \to \operatorname{pa}(a)$；
- 若 $\operatorname{lpf}(a) \gt \operatorname{lpf}(b)$，则令 $b \to \operatorname{pa}(b)$；
- 若 $\operatorname{lpf}(a) = \operatorname{lpf}(b)$，则同时令 $a \to \operatorname{pa}(a)$ 和 $b \to \operatorname{pa}(b)$。

```cpp
u32 gcd(u32 a, u32 b) {
	u32 res = 1;
	while(a != 1 && b != 1) {
		if(lpf[a] == lpf[b]) {
			res *= std::min(a / pa[a], b / pa[b]);
			a = pa[a];
			b = pa[b];
		}
		else
			(lpf[a] < lpf[b]) ? (a = pa[a]) : (b = pa[b]);
	}
	return res;
}
```

这一步的时间复杂度取决于本质不同的素因子个数 $\omega(a) + \omega(b)$，期望为 $O(\log\log W)$ 最恶劣为 $O\Big(\frac{\log W}{\log\log W}\Big)$。关于如何卡这一算法有许多特别的想法，接下来分析其中一些：

1. 将素数交错乘进 $a, b$ 中，比如令

$$
\begin{aligned}
a &= 2 \times 3 \times 5 \times 7  \times 11 \times 13 \times 29 = 870,870 \\
b &= 17 \times 19 \times 23 \times 31 = 230,299
\end{aligned}
$$

此时循环的迭代次数达到了极限 $10$ 次，我本机测出来在 `1.8s` 左右。如果所有数据都是如上这样比较极端的，没做其它常数优化的代码可能受制于评测机性能。

2. 素数的积与一个大素数，比如令

$$
\begin{aligned}
a &= 2 \times 3 \times 5 \times 7 \times 11 \times 13 \times 17 = 510,510 \\
b &= 999,983
\end{aligned}
$$

此时循环迭代的次数最大为 $7$（就是 $a$ 的不同素因子个数），我本机测出来在 `1.3s` 左右。如果所有数据都是如上这样比较极端的，没做其它常数优化的代码可能受制于评测机性能。

3. 素数的积复制一份，比如令

$$
\begin{aligned}
a &= 2 \times 3 \times 5 \times 7 \times 11 \times 13 \times 17 = 510,510 \\
b &= 2 \times 3 \times 5 \times 7 \times 11 \times 13 \times 17 = 510,510
\end{aligned}
$$

这里主要是盯着整除运算所需的大常数卡的，我本机测出来在 `1.6s` 左右。如果所有数据都是如上这样比较极端的，没做其它常数优化的代码可能受制于评测机性能。

---

综上得到了期望 $O(W + n^2\log\log W)$ 最恶劣 $O\Big(W + \frac{n^2\log W}{\log\log W}\Big)$ 的算法，诚然还不是渐进最优的算法。但因其做法极其简单且常数较小，因此甚至拿下了最优解第一页，记录见[此处](https://www.luogu.com.cn/record/173166499)。
