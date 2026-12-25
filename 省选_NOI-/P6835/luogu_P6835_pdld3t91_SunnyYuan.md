## 思路

我们设 $E_{x\rightarrow y}$ 为从 $x$ 到 $y$ 的期望长度。

那么 $E_{x\rightarrow y} = E_{x->x + 1} + E_{x + 1\rightarrow x + 2} + E_{x + 2 \rightarrow x + 3} + \dots + E_{y - 1 \rightarrow y}$。

那么从 $1$ 号点到 $n + 1$ 号点就是 $E_{1\rightarrow n + 1} = \sum\limits_{i = 1}^{n} E_{i\rightarrow i + 1}$

注意从 $x$ 到 $x + 1$ 不一定只走一条边，也有可能走到返祖边再回来。

设 $out_u$ 表示点 $u$ 的出度（不包括 $u\rightarrow u + 1$ 这条边）。

我们发现，我们既可以从 $u$ 到 $u + 1$，也可以从 $u$ 由返祖边回到之前的一个点然后再到 $u + 1$，设返祖边构成的集合为 $R$，有：

$$E_{u\rightarrow u + 1} = \frac{1}{out_u + 1}\times 1 + \frac{1}{out_u + 1}\sum\limits_{(u, v) \in R}{(1 + E_{v\rightarrow u + 1})}$$

$\frac{1}{out_u + 1}\times 1$ 表示有 $\frac{1}{out_u + 1}$ 的概率从 $u$ 直接走到 $u + 1$，并且长度为 $1$，期望为 $\frac{1}{out_u + 1}\times 1$。

$\frac{1}{out_u + 1}\sum\limits_{(u, v) \in R}{(1 + E_{v\rightarrow u + 1})}$ 表示有 $\frac{1}{out_u + 1}$ 的概率走到每一条返祖边里面，每次走的长度为从 $u$ 到 $v$ 的长度 $1$ 加上 $v\rightarrow u + 1$ 的期望长度 $E_{v\rightarrow u + 1}$。

然后我们发现 $E_{v\rightarrow u + 1} = \sum\limits_{d = v}^{u} E_{d\rightarrow d + 1}$。

带入原式得

$$E_{u\rightarrow u + 1} = \frac{1}{out_u + 1}\times 1 + \frac{1}{out_u + 1}\sum\limits_{(u, v) \in R}{(1 + \sum\limits_{d = v}^{u} E_{d\rightarrow d + 1})}$$

继续化简，将 $\sum\limits_{(u, v) \in R}{(1 + \sum\limits_{d = v}^{u} E_{d\rightarrow d + 1})}$ 继续化简得 $out_u + \sum\limits_{(u, v) \in R}{\sum\limits_{d = v}^{u} E_{d\rightarrow d + 1}}$，放回到原式得

$$
\begin{aligned}
E_{u\rightarrow u + 1} &= \frac{1}{out_u + 1} + \frac{out_u}{out_u + 1} + \frac{1}{out_u + 1}\sum\limits_{(u, v) \in R}{\sum\limits_{d = v}^{u} E_{d\rightarrow d + 1}}\\
&= 1 + \frac{1}{out_u + 1}\sum\limits_{(u, v) \in R}{\sum\limits_{d = v}^{u} E_{d\rightarrow d + 1}}
\end{aligned}
$$

现在我们设 $f_i$ 为 $E_{i\rightarrow i + 1}$，有：

$$f_u = 1 + \frac{1}{out_u + 1}\sum\limits_{(u, v) \in R}{\sum\limits_{d = v}^{u} f_d}$$

我们再设 $sum_i$ 表示 $f_i$ 的前缀和，$sum_i = \sum\limits_{j = 1}^{i} f_i$，有

$$f_u = 1 + \frac{1}{out_u + 1}\sum\limits_{(u, v) \in R}(sum_u - sum_{v - 1})$$

因为 $sum_u = sum_{u - 1} + f_u$，左右两边都有 $f_u$ 不好转移。

所以我们将所有右边的 $f_u$ 调到左边去。

我们先将两边同时乘以 $out_u + 1$：

$$
\begin{aligned}

(out_u + 1)f_u &= out_u + 1 + \sum\limits_{(u, v) \in R}(sum_u - sum_{v - 1})\\
&= out_u + 1 + \sum\limits_{(u, v) \in R}(f_u + sum_{u - 1} - sum_{v - 1})\\
&= out_u + 1 + out_uf_u + \sum\limits_{(u, v) \in R}(sum_{u - 1} - sum_{v - 1})\\
(out_u + 1)f_u - out_uf_u  &= out_u + 1 + \sum\limits_{(u, v) \in R}(sum_{u - 1} - sum_{v - 1})\\
f_u  &= out_u + 1 + \sum\limits_{(u, v) \in R}(sum_{u - 1} - sum_{v - 1})\\
\end{aligned}
$$

这就是递推式，最终的答案就是 $E_{1\rightarrow n + 1} = \sum\limits_{i = 1}^{n}E_{i\rightarrow i + 1} = sum_n$。

## 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1000010, MOD = 998244353;

int id, n, m;
int d[N], f[N], sum[N];
vector<int> edge[N];

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin >> id >> n >> m;
	for (int i = 1; i <= m; i++) {
		int u, v;
		cin >> u >> v;
		d[u]++;
		edge[u].push_back(v);
	}
	for (int i = 1; i <= n; i++) {
		f[i] = d[i] + 1;
		for (auto x : edge[i]) f[i] = (1ll * f[i] + sum[i - 1] - sum[x - 1]) % MOD;
		sum[i] = (1ll * sum[i - 1] + f[i]) % MOD;
	}
	cout << (sum[n] % MOD + MOD) % MOD << '\n';
	return 0;
}
```

## 参考文献

[题解 P6835 【[Cnoi2020]线形生物】](https://www.luogu.com.cn/blog/infinity-dimension/solution-p6835)
