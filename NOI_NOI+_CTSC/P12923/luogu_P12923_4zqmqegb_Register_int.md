你发现暴力是对的就做完了吧。

首先你考虑贪心。枚举前缀长度 $i$，设当前覆盖到 $[1,k)$，每次选择这个区间内最靠前的位置盖下去即可。注意到每跳两次 $k$ 至少右移 $i$，跳的次数是 $\mathcal{O}(n\ln n)$ 的。

问题转化为如何快速去找这个最靠前的位置。考虑预处理出 $x_i$ 表示 $i$ 开始的后缀与原串的 LCP，$y_i$ 表示 $i$ 开始的前缀与反串的 LCS。这两个都能通过 ExKMP 做掉。盖一次有两种选择：

1. 用正串盖。设 $\le k$ 的第一个满足 $x_j\ge i$ 的位置为 $j$，跳到 $j+i$。
2. 用反串盖。设 $\le k+i-1$ 的第一个满足 $y_j\ge i$ 的位置为 $j$，跳到 $j+1$。

对 $i$ 做扫描线，发现我们要做的等价于：单点删除，查询前驱。用并查集维护即可，时间复杂度 $\mathcal{O}(n\ln n\alpha(n))$。

还能再给力一点吗？能的。按 $w$ 分块，块内前驱即可用二进制操作维护。时间复杂度 $\mathcal{O}(n\log n/w+n\ln n)=O(n\ln n)$。轻松拿下最优解。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef unsigned long long ull;

const int MAXN = 1e6 + 10;

int n, x[MAXN], y[MAXN]; char s[MAXN];

vector<int> px[MAXN], py[MAXN];

struct dsu {
	
	static const int B = 64;
	static const ull mask = -1llu;
	
	int p[MAXN / B + 1]; ull d[MAXN / B + 1];
	
	inline 
	void init(int n) {
		for (int i = 0; i <= n >> 6; i++) p[i] = i, d[i] = mask;
	}
	
	int find(int u) { return u == p[u] ? u : p[u] = find(p[u]); }
	
	inline 
	int pre(int u) {
		int x = u >> 6, y = u & 63;
		if (d[x] >> y & 1) return u;
		ull k = d[x] & (1llu << y) - 1;
		if (!k) x = find(x - 1), k = d[x];
		return x << 6 | __lg(k);
	}
	
	inline 
	void del(int u) {
		int x = u >> 6, y = u & 63;
		d[x] &= mask ^ 1llu << y;
		if (!d[x]) p[x] = x - 1;
	}
	
} dx, dy;

int main() {
	scanf("%s", s), n = strlen(s), x[1] = n;
	for (int i = 2, l = 0, r = 0; i <= n; i++) {
		if (i <= r) x[i] = min(x[i - l + 1], r - i + 1);
		for (; i + x[i] <= n && s[i + x[i] - 1] == s[x[i]]; x[i]++);
        if (i + x[i] - 1 > r) l = i, r = i + x[i] - 1;
	}
	for (int i = 1, l = 0, r = 0; i <= n; i++) {
		if (i <= r) y[i] = min(x[i - l + 1], r - i + 1);
		for (; i + y[i] <= n && s[n - i - y[i]] == s[y[i]]; y[i]++);
        if (i + y[i] - 1 > r) l = i, r = i + y[i] - 1;
	}
	for (int i = 1; i <= n; i++) px[x[i]].emplace_back(i);
	for (int i = 1; i <= n; i++) py[y[i]].emplace_back(n - i + 1);
	dx.init(n + 1), dy.init(n + 1);
	for (int i : px[0]) dx.del(i);
	for (int i : py[0]) dy.del(i);
	for (int i = 1; i <= n; i++) {
		for (int k = 1; ; ) {
			if (k > n) { printf("%d ", i); break; }
			int nxt = max(dx.pre(k), dy.pre(min(k + i - 1, n)) - i + 1);
			if (nxt <= 0 || nxt + i <= k) break; k = nxt + i;
		}
		for (int j : px[i]) dx.del(j);
		for (int j : py[i]) dy.del(j);
	}
}
```
