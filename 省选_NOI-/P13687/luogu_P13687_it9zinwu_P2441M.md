## 题意

给定两个长度为 $n$ 的序列 $a,b$，你可以进行若干次操作：

- 选择一个整数 $x\in[1,n]$ 和正整数 $y$，然后 $\forall i\in [1,x],a_i\leftarrow a_i\oplus y$。这次操作会产生 $b_x$ 的代价。

需要在若干次操作后使 $a$ 不降，最小化代价总和。多测，$1\leq T,n,\sum{n}\leq 5\times 10^3$，$0\leq a_i<2^{13}$。

## 题解

这么牛。

显然我们最多只会做 $n$ 次操作，因为 $x$ 相同的操作可以合并。设我们在 $x=i$ 处选择的 $y$ 为 $y_i$，若没在 $x=i$ 处操作则记 $y_i$ 为 $0$。再设 $c$ 为最终操作后的序列，那么容易得到

$$
c_i=a_i\oplus\bigoplus_{j=i}^ny_j\Leftrightarrow \bigoplus_{j=i}^ny_j=a_i\oplus c_i
$$

差分一下得到

$$
y_{i-1}=(a_{i-1}\oplus c_{i-1})\oplus(a_i\oplus c_i)
$$

于是最小操作代价就是

$$
\sum_{i=1}^{n-1}[y_i\neq 0]b_i=\sum_{i=2}^n[(a_{i-1}\oplus c_{i-1})\neq(a_i\oplus c_i)]b_{i-1}
$$

我们发现这样子考虑不到 $y_n$，由此启发我们分类讨论是否在 $x=n$ 处进行操作。

### 不在 $x=n$ 处操作

此时 $c_i\leq a_n(1\leq i<n)$，有值域的限制，我们直接 DP。令 $f_{i,j}$ 表示确定了 $c[1,i]$，其中 $c_i=j$，**在 $1\leq x<i$ 位置的最小操作代价和**（也就是说，我们在这里不加入 $b_i$，因为这个值会受到 $c_{i+1}$ 的影响）。枚举 $c_{i-1}=k$，可以得到转移：

$$
f_{i,j}=\min_{k=1}^j\left\{f_{i-1,k}+[a_{i-1}\oplus k\neq a_i\oplus j]b_{i-1}\right\}
$$

这部分答案即为 $f_{n,a_n}$。

令 $V=a_n$，暴力做是 $\mathcal{O}(nV^2)$ 的。不难注意到 $[a_{i-1}\oplus k\neq a_i\oplus j]b_{i-1}$ 仅在 $k=a_{i-1}\oplus a_i\oplus j$ 时值为 $0$，于是我们先从 $f_{i-1}$ 的前缀 $\min$ 加上 $b_{i-1}$ 转移过来，然后若 $a_{i-1}\oplus a_i\oplus j\leq j$ 就令 $f_{i,j}\leftarrow \min(f_{i,j},f_{i-1,a_{i-1}\oplus a_i\oplus j})$ 即可。

这样我们就 $\mathcal{O}(nV)$ 地解决了这部分。

### 在 $x=n$ 处操作

我们发现此时没了值域的限制，我们可以通过操作一些高位来消除低位的限制。更具体地，我们考察一种对于 $a$ 的划段方式，使得对于每个段 $a[l,r]$ 都存在一个数 $x$，使得 $a_l\oplus x\leq a_{l+1}\oplus x\leq\cdots\leq a_r\oplus x$。而此时我们无需保证段之间的单调性，因为对于第 $i$ 个段，我们可以令 $x\leftarrow x\oplus 2^{100i}$，强制让段之间满足单调性。

还是考虑 DP。令 $g_i$ 表示对 $a[1,i]$ 进行划段的最小代价和，转移显然：

$$
g_i=b_i+\min_{\substack{1\leq j\leq i\\valid(j,i)}}g_{j-1}
$$

其中 $valid(j,i)$ 表示是否存在 $x$ 使得 $a[j,i]$ 全体异或上 $x$ 后单调不减。

那么考察如何快速判定 $a[j,i]$ 是否合法。这里参考官方题解，设 $x_i$ 表示 $x$ 的二进制表示下从低位起的第 $i$ 位，我们指出一个性质：若 $a\neq b$，设 $k$ 为最高的位使得 $a_k\neq b_k$，则 $a\oplus x\leq b\oplus x\Leftrightarrow a_k=x_k$。

:::info[证明]
对于高于 $k$ 位的部分，显然 $a,b$ 异或上 $x$ 后保持相同；而对于第 $k$ 位，显然此时 $(a\oplus x)_k\neq (b\oplus x)_k$，因此我们需要有 $(a\oplus x)_k=0,(b\oplus x)_k=1$，也即 $a_k=x_k$。$\Box$
:::

由此考虑倒序枚举 $j$，向当前 $a_i$ 所在段中加入 $a_j$ 的过程，此时设 $a_j,a_{j+1}$ 最高的不同位为 $k$，于是我们得到了一条 $x_k=a_k$ 的限制。于是我们只需存储所有的限制，每次添加一条新限制时，判断其是否与前面的限制冲突即可。

$\mathcal{O}(n\log\max{a_i})$ 预处理 $a_i,a_{i+1}$ 最高的不同位，那么 DP 部分的总体复杂度就是 $\mathcal{O}(n^2)$ 的。

---

综合两部分的做法即可通过本题，时间复杂度为 $\mathcal{O}(n^2+nV)$。

## 代码

```cpp
// Problem: T620320 【MX-X16-T5】「DLESS-3」XOR and Rockets
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/T620320?contestId=265699

#include <iostream>
#include <algorithm>
#include <cmath>

using namespace std;

#define lowbit(x) ((x) & -(x))
#define chk_min(x, v) (x) = min((x), (v))
#define chk_max(x, v) (x) = max((x), (v))
typedef long long ll;
typedef pair<int, int> pii;
const int N = 5e3 + 5, V = 1 << 13, B = 13 + 5;
const ll INF = 1e18;

int T, n, v, a[N], b[N], bit[N], val[B];
ll f[2][V + 5], mn[2][V + 5], g[N];

int main() {
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> T;
    while (T--) {
    	cin >> n;
    	for (int i = 1; i <= n; ++i) cin >> a[i];
    	for (int i = 1; i <= n; ++i) cin >> b[i];
    	v = a[n];
    	int p = 1;
    	fill(f[p], f[p] + v + 1, 0), fill(mn[p], mn[p] + v + 1, 0);
    	for (int i = 2; i <= n; ++i) {
    		p ^= 1;
    		for (int j = 0; j <= v; ++j) {
    			f[p][j] = mn[p ^ 1][j] + b[i - 1];
    			if ((a[i] ^ a[i - 1] ^ j) <= j) chk_min(f[p][j], f[p ^ 1][a[i] ^ a[i - 1] ^ j]);
    			mn[p][j] = f[p][j];
	    	}
	    	for (int j = 1; j <= v; ++j) chk_min(mn[p][j], mn[p][j - 1]);
	    }
    	for (int i = 1; i < n; ++i) {
    		int p = 12;
    		for (; ~p && (a[i] >> p & 1) == (a[i + 1] >> p & 1); --p);
    		bit[i] = p;
    	}
    	for (int i = 1; i <= n; ++i) {
    		g[i] = g[i - 1];
    		fill(val, val + 13, -1);
    		for (int j = i - 1; j; --j) {
    			if (bit[j] == -1) { chk_min(g[i], g[j - 1]); continue; }
    			bool b = a[j] >> bit[j] & 1;
    			if (val[bit[j]] == !b) break;
    			chk_min(g[i], g[j - 1]), val[bit[j]] = b;
    		}
    		g[i] += b[i];
    	}
    	cout << min(f[p][a[n]], g[n]) << '\n';
    }
    return 0;
}
```
