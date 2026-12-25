Deepseek 教我如何解决 Stirling 数模板题。

现在初中生都那么先进的吗，都要用到 Stirling 数这么高级的玩意的，膜拜。

:::info[题意]{open}
[原题](https://www.luogu.com.cn/problem/B4572)

- 对于长为 $n$ 的排列 $p$，令 $c(p)$ 为其前缀最小值个数。
- $T$ 次询问，每次给定 $n,d$，求对于所有长为 $n$ 的排列 $p$，$c(p)^d$ 的和，对大质数取模。
- $1\leq T\leq 10^5$，$1\leq n\leq 10^6$，$0\leq d\leq 50$。
:::

首先，有 $k$ 个前缀最小值的排列 $p$ 数量恰为第一类 Stirling 数 $\displaystyle{n \brack k}$。

:::info[$\displaystyle{n \brack k}$ 不是表示将 $n$ 个两两不同的元素，划分为 $k$ 个互不区分的非空轮换的方案数吗？]
我们构建 $A$，即有 $k$ 个前缀最小值的排列 $p$，到 $B$，即 $k$ 个互不区分的非空轮换的双射。

先构建 $A\mapsto B$ 的单射：在每个前缀最小值之前断开，构成 $k$ 个序列（注意第一个元素必定为前缀最小值），将其视为 $k$ 个非空轮换。

再构建 $B\mapsto A$ 的单射：对于每个非空轮换，将它的最小元素放在第一个，然后顺次连接。

虽然这两个排列是互逆排列，但是如果不想说，一个 Cantor-Bernstein 定理也可以直接结束。
:::

下面就是开心的推柿子环节了。答案是

$$
\sum_{i=1}^n{n \brack i}i^d
$$

我们希望有个好的递推式，但是这个显然没有（但是是有递推式的，不过因为普通幂没有下降幂那么优良的性质，求解时是 $\mathcal O(d)$ 所以最后是 $\mathcal O(nd^2)$ 的，过不了）。于是考虑套路地将普通幂变为下降幂：

$$
\begin{aligned}
& \sum_{i=1}^n{n\brack i}i^d\\
= & \sum_{i=1}^n{n\brack i}\sum_{j=0}^d{d\brace j}i^{\underline j}\\
= & \sum_{j=0}^d{d\brace j}\sum_{i=1}^n{n\brack i}i^{\underline j}\\
\overset{\Delta}{=} & \sum_{j=0}^d{d\brace j}F(n,j) & (1)
\end{aligned}
$$

于是 $\displaystyle F(n,k)=\sum_{i=1}^n{n\brack i}i^{\underline k}$，我们来推导 $F(n,k)$ 的递推式。

首先，第一类 Stirling 数有递推式

$$
{n\brack k}=(n-1){n-1\brack k}+{n-1\brack k-1}
$$

代入：

$$
\begin{aligned}
F(n,k)= & \sum_{i=1}^n{n\brack i}i^{\underline k}\\
= & \sum_{i=1}^n\left((n-1){n-1\brack i}+{n-1\brack i-1}\right)i^{\underline k}\\
= & (n-1)\left(\sum_{i=1}^{n-1}{n-1\brack i}i^{\underline k}\right)+\left(\sum_{i=2}^n{n-1\brack i-1}i^{\underline k}\right)\\
= & (n-1)F(n-1,k)+\sum_{i=2}^n{n-1\brack i-1}i^{\underline k}\\
= & (n-1)F(n-1,k)+\sum_{i=2}^n{n-1\brack i-1}\left((i-1)^{\underline k}+k(i-1)^{\underline{k-1}}\right) & (2)\\
= & (n-1)F(n-1,k)+\left(\sum_{i=2}^n{n-1\brack i-1}(i-1)^{\underline k}\right)+k\left(\sum_{i=2}^n{n-1\brack i-1}(i-1)^{\underline{k-1}}\right)\\
= & (n-1)F(n-1,k)+\left(\sum_{i=1}^{n-1}{n-1\brack i}i^{\underline k}\right)+k\left(\sum_{i=1}^{n-1}{n-1\brack i}i^{\underline{k-1}}\right)\\
= & (n-1)F(n-1,k)+F(n-1,k)+kF(n-1,k-1)\\
= & nF(n-1,k)+kF(n-1,k-1) & (3)
\end{aligned}
$$

其中 $(2)$ 这一步用到了恒等式

$$
(x+1)^{\underline n}=x^{\underline n}+nx^{\underline{n-1}}
$$

这个柿子读者自证不难。

完事了！我们的任务就是：

- 先用 $\mathcal O(d^2)$ 的时间预处理所有第二类 Stirling 数 $\displaystyle{n \brace k}$，使用式 $(3)$，用 $\mathcal O(nd)$ 的时间预处理所有 $F(n,k)$；
- 对于每组询问，使用式 $(1)$，用 $\mathcal O(d)$ 计算答案。
- 但是如果你是和我一样的 `long long` 战神，你会发现存 $F$ 时你根本开不下 $\mathcal O(nd)$ 个 `long long`，可以选择 ~~开 `int`~~ 将 $n$ 这一维滚掉，将询问离线，处理 $F$ 到一个特定的 $n$ 时解决问题。

总时间复杂度 $\mathcal O((n+d+T)d)$，空间复杂度 $\mathcal O(nd)$ 或 $\mathcal O(d+T)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod = 998244353;
const int N = 1000010, M = 100010, D = 60;
int T, n, d, qn[M], qd[M], qp[M];
ll s2[D][D], dp[D], qans[M];
int main () {
	scanf ("%d", &T);
	for (int t = 1; t <= T; t++) {
		qp[t] = t;
		scanf ("%d%d", &qn[t], &qd[t]);
		n = max (n, qn[t]), d = max (d, qd[t]);
		if (qn[t] == 1) {
			qans[t] = 1;
		}
	}
	sort (qp + 1, qp + T + 1, [] (int x, int y) { return qn[x] < qn[y]; });
	s2[0][0] = 1;
	for (int i = 1; i <= d; i++) {
		for (int j = 1; j <= i; j++) {
			s2[i][j] = (s2[i - 1][j - 1] + s2[i - 1][j] * j) % mod;
		}
	}
	dp[0] = dp[1] = 1;
	for (int i = 2, x = 1; i <= n; i++) {
		while (qn[qp[x]] == 1) {
			x++;
		}
		for (int j = d; j >= 1; j--) {
			dp[j] = (dp[j] * i + dp[j - 1] * j) % mod;
		}
		(dp[0] *= i) %= mod;
		for (; x <= T && qn[qp[x]] == i; x++) {
			for (int j = 0; j <= qd[qp[x]]; j++) {
				(qans[qp[x]] += s2[qd[qp[x]]][j] * dp[j]) %= mod;
			}
		}
	}
	for (int t = 1; t <= T; t++) {
		printf ("%lld\n", qans[t]);
	}
	return 0;
}
```
:::

:::info[另外的做法？]
Deepseek 告诉我 $F(n,k)$ 有简洁闭式：$\displaystyle F(n,k)=k!{n+1 \brack k+1}$，这个柿子可以通过计算 $F(n,\ast)$ 的 EGF 证明。
:::
