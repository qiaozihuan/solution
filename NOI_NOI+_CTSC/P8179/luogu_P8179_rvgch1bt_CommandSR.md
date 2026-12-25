## 题意

[link](https://www.luogu.com.cn/problem/P8179)

## 题解

首先有一个 $O(nm^2)$ 的暴力 dp。设 $f_j$ 为转 $j$ 圈的最小代价，然后从 $f_{j-k}$ 中转移，加上第 $i$ 套轮胎转 $k$ 圈的代价，做一个背包即可。

然后发现 $t=0$ 时可以直接贪心，每次从堆中取一个代价最小的多转一圈，计算代价。

考虑把上面两个思路平衡规划。我们令 $B = \sqrt{t}$，发现 $B$ 圈之后的价格一定比 $B$ 圈之前的价格贵，且是单调的。

所以我们考虑对小于等于 $B$ 圈的做一遍背包，对大于 $B$ 的用堆做贪心。最后枚举所有答案，两者合并即可。

复杂度 $O(n^2t + m\log n)$。

## Code

```cpp
// Problem: P8179
#include <bits/stdc++.h>
#define db double
#define int long long
#define ll long long
#define pc putchar
#define gc getchar
#define sz(x) ((int)x.size())
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
namespace IO {
#define typ ll
	inline typ rd() {
		typ x = 0; bool f = 1; char ch = gc();
		while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = gc(); }
		while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = gc();
		return (f ? x : (-x));
	}
	inline void wr(typ x) {
		if (x < 0) pc('-'), x = -x;
		if (x > 9) wr(x / 10); pc(x % 10 + '0');
	}
}
using namespace IO;
// ----------------- Main Code -----------------
const int B = 25, N = 505;
int n, m, t, f[N][30], g[20005], h[200005], a[N], b[N], c[N], cm;
struct V {
	int x;
	friend bool operator < (V u, V v) { return (a[u.x] + b[u.x] * c[u.x] * c[u.x] > a[v.x] + b[v.x] * c[v.x] * c[v.x]); }
}; priority_queue<V> q;
signed main() {
	n = rd(), m = rd(), t = rd();
	F(i, 1, n) {
		a[i] = rd(), b[i] = rd(), c[i] = B, q.push((V){i});
		f[i][1] = a[i] + t; F(j, 2, B) f[i][j] = f[i][j-1] + a[i] + b[i] * (j-1) * (j-1); 
	}
	memset(g, 0x3f, sizeof g), g[0] = 0;
	F(i, 1, n) {
		cm = min(cm + B, m);
		D(j, cm, 0) F(k, 0, min(j, B)) g[j] = min(g[j], g[j-k] + f[i][k]);
	} 
	F(i, 1, m) {
		int j = q.top().x; q.pop();
		h[i] = h[i-1] + a[j] + b[j] * c[j] * c[j], ++c[j], q.push((V){j});
	}
	int ans = (1ull << 63) - 1;
	F(i, 1, min(cm, m)) ans = min(ans, g[i] + h[m-i] - t);
	wr(ans), pc('\n');
	return 0;
}
```
