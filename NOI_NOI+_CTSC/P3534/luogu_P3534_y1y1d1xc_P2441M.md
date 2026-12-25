## 题意

给定一个长度为 $n$ 的正整数序列 $a$。你可以进行最多 $m$ 次操作，每次操作可以单点减 $1$。在保证至少存在一个 $i$ 使得 $a_i=0$ 的前提下，最小化 $\max\limits_{i=1}^{n-1}|a_i-a_{i+1}|$。$1\leq n\leq 10^6$。

## 题解

slope trick 做法。

一眼二分答案 $x$，然后问题转化为，求最小操作次数，使得至少存在一个 $i$ 满足 $a_i=0$，并且 $\forall 1\leq i<n,|a_i-{a_{i+1}}|\leq x$。

考虑枚举 $0$ 的位置，然后前后缀做 DP 合并。具体来说令 $f_{i,j}/g_{i,j}$ 表示考虑 $a[1,i]/a[i,n]$，把 $a_i$ 操作成 $j$ 的最小操作次数。那么 check 就只需判断是否有 $f_{i,0}+g_{i,0}-a_i\leq m$ 的 $i$ 即可。

以 $f$ 的转移为例，容易列出转移方程：

$$
f_{i,j}=(a_i-j)+\min_{k=j-x}^{j+x}f_{i-1,k}(j\leq a_i)
$$

暴力做是 $\mathcal{O}(nV)$ 的，要考虑优化。这种形式很像 slope trick 能做的东西，我们来刻画一次转移是在做什么，同时归纳证明 $f_i$ 是下凸的。

$f_1$ 是一条斜率为 $-1$，截距为 $a_1$，**定义域**为 $[0,a_1]$ 的直线，满足下凸性。

考察 $f_{i-1}$ 取到最小值 $mn$ 的区间 $[l,r]$。分类讨论 $[j-x,j+x]$ 和 $[l,r]$ 的位置关系：

- $[j-x,j+x]$ 和 $[l,r]$ 有交：$f_{i,j}=mn$。
- $j+x<l$：根据 $f_{i-1}$ 的下凸性，这一侧的 $f_{i-1}$ 是单调递减的，因此 $\min$ 在最右侧取到，即 $f_{i,j}=f_{i-1,j+x}$。
- $j-x>r$：不会出现这种情况，因为**可以归纳证明 $f_{i}$ 在到达斜率为 $0$ 的段后斜率不会再上升了**。

因此区间 $\min$ 的部分相当于把 $f_{i-1}$ 整体向左平移 $x$ 个单位，然后把最小值**点**向右延伸 $2x$ 个单位，显然不改变下凸性。

接下来我们需要截下来 $x\in[0,a_i]$ 的部分，然后加上斜率为 $-1$，截距为 $a_i$ 的一次函数。同样不改变下凸性。

于是考虑用 slope trick 维护这个过程。由于我们总是把定义域截到 $[0,a_i]$ 内，所以 $f_{i,0}$ 的值就是最左侧的直线的截距。我们维护当前最左侧的直线 $(k_l,b_l)$ 和定义域的右端点 $R$，用双端队列维护 $(p,\Delta_k)$ 二元组，对于每个 $i$：

- 在队尾添加 $(R,-k_r)$，其中 $k_r$ 表示最右侧的直线的斜率，这个可以通过记录队列中 $\Delta_k$ 的总和得到。
- 将队列中的所有 $p$ 向左偏移 $x$ 个单位，记录偏移量即可。
- 通过弹队头和队尾把定义域截到 $[0,a_i]$ 内。
- 加一次函数 $y=-x+a_i$。

这样我们就能把 DP 优化到 $\mathcal{O}(n)$ 了。

时间复杂度 $\mathcal{O}(n\log{V})$。

## 代码

```cpp
#include <iostream>

using namespace std;

#define lowbit(x) ((x) & -(x))
#define chk_min(x, v) (x) = min((x), (v))
#define chk_max(x, v) (x) = max((x), (v))
typedef long long ll;
typedef pair<int, int> pii;
typedef pair<ll, ll> pll;
const int N = 1e6 + 5;
const ll INF = 1e18 + 5;

namespace IO {
	const int S = 1 << 24, lm = 1 << 23;
	char bi[S + 5], bo[S + 5], *p1 = bi, *p2 = bi, *p3 = bo, ch;
	int s, bts, szo;
	#define gc() (p1 == p2 && (p2 = (p1 = bi) + fread(bi, 1, 1 << 23, stdin), p1 == p2) ? EOF : *p1++)
	inline ll rd() {
		s = 1, bts = 0; char ch;
		while (ch = gc(), (ch < '0'));
		ll x = ch ^ 48;
		while (ch = gc(), (ch >= '0')) x = (x << 3) + (x << 1) + (ch ^ 48);
		return s == 1 ? x : -x;
	}
}
using IO::rd;

int n, v, pos = 1, a[N];
ll m, sum, f[N], g[N];
int hd, tl;
pll q[N];

inline bool check(int x) {
	ll k = -1, b = a[1], R = a[1], d = 0;
	f[1] = a[1], sum = 0;
	hd = 1, tl = 0;
	for (int i = 2; i <= n; ++i) {
		q[++tl] = {R + d, -(k + sum)}, sum = -k;
		d += x, R += x, b += k * x;
		chk_min(R, (ll)a[i]);
		while (hd <= tl && q[hd].first - d <= 0) k += q[hd].second, sum -= q[hd].second, b -= (q[hd].first - d) * q[hd].second, ++hd;
		while (hd <= tl && q[tl].first - d >= a[i]) sum -= q[tl--].second;
		--k, b += a[i];
		f[i] = b;
	}
	k = -1, b = a[n], R = a[n], d = 0;
	g[n] = a[n], sum = 0;
	hd = 1, tl = 0;
	for (int i = n - 1; i; --i) {
		q[++tl] = {R + d, -(k + sum)}, sum = -k;
		d += x, R += x, b += k * x;
		chk_min(R, (ll)a[i]);
		while (hd <= tl && q[hd].first - d <= 0) k += q[hd].second, sum -= q[hd].second, b -= (q[hd].first - d) * q[hd].second, ++hd;
		while (hd <= tl && q[tl].first - d >= a[i]) sum -= q[tl--].second;
		--k, b += a[i];
		g[i] = b;
	}
	for (int i = 1; i <= n; ++i) if (f[i] + g[i] - a[i] <= m) return pos = i, 1;
	return 0;
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0);
    n = rd(), m = rd();
    for (int i = 1; i <= n; ++i) chk_max(v, a[i] = rd());
    int l = 0, r = v, mid;
    while (l < r) check(mid = l + r >> 1) ? r = mid : l = mid + 1;
    cout << pos << ' ' << l;
    return 0;
}
```
