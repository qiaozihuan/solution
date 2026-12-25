# 题解：P15985 [PA 2026] 骰子 / Kostki

## Part Zero

本题解可能字数较多，但是思维链严密，符合做题者的思维过程，值得耐心阅读。内容当中存在“如何想出解法”的过程，不单纯是这道题的解法。

## Part One
每个时刻游戏的状态数量是 $\operatorname{O}(m^n)$ 级别的，这就意味着“整体维护”等技巧也无法将全部状态维护出来，直接对着原问题 dp 是没有前途的。

游戏状态无法枚举，但是游戏还具有后效性，我们需要将游戏分为 $u+1$ 个阶段，每个阶段 $i\in[0,u]$ 的初始状态对应了 $v_i$ 种不同形态，满足在该阶段内，我们只关心进入该阶段时游戏状态属于哪种形态，具体是这种形态当中的哪一个我们并不关心。只要对每对 $i\in[0,u],j\in[1,v_i]$ 算出“进入第 $i$ 阶段时状态属于形态 $j$ 的概率”与“从第 $i$ 阶段的形态 $j$ 走到第 $i+1$ 阶段的期望步数”，则统计每对 $(i,j)$ 的这两个量的乘积，再求和，就能够算出答案。

## Part Two

回首原问题。每次操作相当于将所有数的最小值 $x$ 变为比 $x$ 大的 $y$。显然当 $x$ 相等时操作们最为类似。所以钦定阶段 $i$ 表示当前玩家得分的最小值为 $i$，其中的形态 $j$ 表示这个最小值重复出现 $j$ 次。不难发现走出这个阶段的时间只和 $i,j$ 有关，且该阶段内的所有操作 $x$ 都一样。

暂时考虑枚举 $i,j$，则如何计算出引号里的两个量？

::::success[“进入第 $i$ 阶段时状态属于形态 $j$ 的概率”]
即：当所有 $<i$ 得分的玩家刚好消失时，存在得分恰好为 $i$ 的玩家 $j$ 人。

对于每个玩家，他的得分序列实际上只和轮到他操作时骰子示数有关，也就是说，实际上每个玩家在游戏中会经过哪些得分是互不相关的。

据此，存在两个固定的序列 $f_{[0,m]},g_{[0,m]}$，$f_i,g_i$ 分别表示一个人的得分经过 $i$ 的概率、不经过 $i$ 且没有直接从 $<i$ 的数跨到 $\geq m$ 的概率。

:::success[如何计算 $f_{[0,m]}$ 和 $g_{[0,m]}$]
在每个 $f_i$ 处会有转移：（$x\in[1,k]$）

$$f_i\xrightarrow{\times\frac1k}f_{i+x}$$

反推成被动转移可得：

$$f_i=\begin{cases}1&i=0\\\sum_{j=\max(0,i-k)}^{i-1}\frac{f_j}k&i>0\end{cases}$$

可以使用前缀和优化做到线性。

$g_i$ 可以从 $g_{i-1}$ 转移过来。$g_i$ 比 $g_{i-1}$ 多了跨越路径从 $i-1$ 而来的可能性，但不能够恰好走到 $i$，于是又有：

$$g_i=\begin{cases}0&i=0\\g_{i-1}+f_{i-1}\cdot\frac{\max(0,\min((m-1)-(i-1),k))}{k}-f_i&i>0\end{cases}$$
:::

考虑选取哪些人得分恰好为 $i$，于是所求即为：

$$\binom nj(f_i)^j(g_i)^{n-j}$$
::::
:::success[“从第 $i$ 阶段的形态 $j$ 走到第 $i+1$ 阶段的期望步数”]
这 $j$ 个得分恰好为 $i$ 的人会在接下来的几步操作当中被依次操作，显然顺序不关键，可以任意钦定。

走出第 $i$ 阶段，要么靠把这 $j$ 个人都靠走，要么就得直接结束游戏。从得分为 $i$ 没有直接变成 $\geq m$ 的概率显然为 $p=\frac{\min(k,m-1-i)}k$。

（$E$ 为期望，$P$ 为概率）根据经典套路，对于整数 $x$，$\operatorname{E}(x)=\operatorname{P}(x\geq1)+\operatorname{P}(x\geq2)+\operatorname{P}(x\geq3)+\dots$，所以这里所求的答案就是：

$$\sum_{q=1}^jp^{q-1}=\sum_{q=0}^{j-1}p^q$$
:::

## Part Three

现在要对每个 $i\in[0,m-1]$ 求：

$$\sum_{j=1}^n\binom nj(f_i)^j(g_i)^{n-j}\sum_{q=0}^{j-1}p^q$$

最后一个等比数列求和，对于 $p=1$ 时较为特殊，单独处理：

:::success[当 $p=1$ 时]
$$\begin{aligned}\text{原式}&=\sum_{j=1}^n\binom nj(f_i)^j(g_i)^{n-j}j\\&=\sum_{j=1}^n(\binom njj)(f_i)^j(g_i)^{n-j}\\&=\sum_{j=1}^nn\binom{n-1}{j-1}(f_i)^j(g_i)^{n-j}\\&=nf_i\sum_{j=1}^n\binom{n-1}{j-1}(f_i)^{j-1}(g_i)^{n-j}\\&=nf_i\sum_{j=0}^{n-1}\binom{n-1}{j}(f_i)^j(g_i)^{n-(j+1)}\\&=nf_i(f_i+g_i)^{n-1}\end{aligned}$$
:::
:::success[当 $p\neq1$ 时]
$$\begin{aligned}\text{原式}&=\sum_{j=1}^n\binom nj(f_i)^j(g_i)^{n-j}\frac{p^j-1}{p-1}\\&=\frac1{p-1}\sum_{j=1}^n\binom nj(f_i)^j(g_i)^{n-j}(p^j-1)\\&=\frac1{p-1}\sum_{j=0}^n\binom nj(f_i)^j(g_i)^{n-j}(p^j-1)\\&=\frac1{p-1}(\sum_{j=0}^n\binom nj(f_i)^j(g_i)^{n-j}p^j-\sum_{j=0}^n\binom nj(f_i)^j(g_i)^{n-j})\\&=\frac1{p-1}(\sum_{j=0}^n\binom nj(f_ip)^j(g_i)^{n-j}-\sum_{j=0}^n\binom nj(f_i)^j(g_i)^{n-j})\\&=\frac1{p-1}((f_ip+g_i)^n-(f_i+g_i)^n)\end{aligned}$$
:::

于是就能算了，时间复杂度 $\operatorname{O}(m(\log M+\log n))$，瓶颈在于快速幂与求逆元。

## Part Four

:::success[code]
```cpp
#include <bits/stdc++.h>

using namespace std;

constexpr int N = 1e6;
constexpr int K = 1e6;
constexpr int M = 1e6;
constexpr int P = int(1e9) + 7;

int my_pow(int num, int by) {
	int ret = 1, now = num;
	for (int i = 0; i <= 30; i++) {
		if (by >> i & 1)
			ret = ret * 1LL * now % P;
		now = now * 1LL * now % P;
	}
	return ret;
}

int n, k, m;
int invk;

int f[M + 1], g[M + 1];
int sum[M + 1];

int get_sum(int l, int r) {
	if (l - 1 < 0)
		return sum[r];
	else
		return (sum[r] + P - sum[l - 1]) % P;
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin >> n >> k >> m;
	invk = my_pow(k, P - 2);
	f[0] = sum[0] = 1;
	for (int i = 1; i <= m; i++) {
		f[i] = get_sum(i - k, i - 1) * 1LL * invk % P;
		sum[i] = (sum[i - 1] + f[i]) % P;
	}
	g[0] = 0;
	for (int i = 1; i <= m; i++) {
		int &upd = g[i] = g[i - 1];
		upd = (upd + P - f[i]) % P;
		int cnt = max(0, min((m - 1) - (i - 1), k));
		upd = (upd + f[i - 1] * 1LL * invk % P * cnt % P) % P;
	}
	int ans = 0;
	for (int i = 0; i < m; i++) {
		int p = min(k, m - 1 - i) * 1LL * invk % P;
		if (p == 1)
			ans = (ans + f[i] * 1LL * n % P * my_pow((f[i] + g[i]) % P, n - 1) % P) % P;
		else
			ans = (ans + my_pow((P + p - 1) % P, P - 2) * 1LL * ((my_pow((p * 1LL * f[i] % P + g[i]) % P, n) + P - (my_pow((f[i] + g[i]) % P, n))) % P) % P) % P;
	}
	cout << ans << '\n';
	return 0;
}
```
:::
