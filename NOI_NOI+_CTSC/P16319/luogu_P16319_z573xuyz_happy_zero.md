upd on 2026.9.21：原来状态转移方程有点问题，已修改，感谢 @[MornStar](luogu://user/760824)。

$O(n^3)$ 的 dp 是简单的：设 $f_{i,j}$ 前 $i$ 条铁路选了 $j$ 条的最大代价，$w(l,r)$ 表示只覆盖了 $[l,r]$ 可以得到的代价和。转移枚举 $[k,i]$ 全部被覆盖（不用管 $k-1$ 是否被覆盖，因为那样一定还会被 $k'=k-1$ 的时候转移到，且一定不劣）：

$$f_{i,j}=\max_{1\le k\le i}\{ f_{k-1,j-(i-k+1)}+w(k,i)\}$$

然后还可能第 $i$ 条铁路不被选：

$$f_{i,j}=\max(f_{i,j},f_{i-1,j})$$

观察到，$k-1-(j-(i-k+1))=i-j$，也就是说，转移只在 $i-j$ 相同的时候发生，然后发现 $i-j$ 就是没有选的铁路数，因此为了方便，改变状态为：$f_{d,i}$ 表示有 $d$ 条铁路没有选，当前考虑到前 $i$ 条铁路的最大代价，当且仅当 $i\ge d$ 的时候才有意义，转移为：

$$f_{d,i}=\max\{f_{d-1,i-1},\max_{0\le k<i} \{f_{d,k}+w(k+1,i))\}\}$$

设当前在处理 $f_{d,i}$。令 $g_k$ 等于 $f_{d,k}+w(k+1,i)$，那么当 $i$ 变成 $i+1$ 时对于所有的 $r=i+1$ 的线段，$\forall j\le l,g_j\leftarrow g_j+v$，可以用线段树维护这个过程，但是 $O(n(n+m)\log n)$ 应该过不了。

发现这个过程的特殊性质。$f_{d,k}$ 单调不减，但是随 $i$ 增大的过程中会不断增加 $g$ 一个前缀，可能让小的 $k$ 超过大的 $k$，并且此后不会被反超。即，若某一时刻有 $k_1\le k_2,g_{k_1}>g_{k_2}$ 的话，$k_2$ 就没用了。

于是维护一个类似单调栈的结构。但是不是最简单的弹顶操作，当进行“$\forall j\le l,g_j\leftarrow g_j+v$”的操作时，会使左边的最大值变大，然后可能踢掉右边的一些值。但是我们并不能直接维护单调栈中每个数的具体值，但是更新的时候只关注它是否比右边的大，所以可以维护其与右边那个数的差，更新或者踢掉都可以 $O(1)$ 更新。而更新时用栈顶的值更新 $f$，也可以 $O(1)$ 做到。

朴素的单调栈是不行的，可以用并查集维护这个过程，维护每个数左边最近的在栈中的位置（事实上，就是左边的 $g$ 的最大值的位置），复杂度 $O(n(n+m)\alpha(n))$，可以通过。

最后，空间才 128MB，但是 $f$ 的 $d$ 的那一维显然可以滚掉，不多赘述。

:::info[code 1.3k]{open}

PS：下面代码并查集没写按秩合并理论上来说不是 $O(n\alpha(n))$，但完全能过。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e4 + 5; 
struct node { int l, v; };
vector <node> p[N];  
int _, f[N], g[N], fa[N], w[N], nxt[N], ans[N];
inline int find(int x) {
	return fa[x] == x ? x : fa[x] = find(fa[x]);
}
inline void solve() {
	memset(f, 0, sizeof(f)); 
	int n, m; cin >> n >> m; 
	for (int i = 1; i <= n; i++) p[i].clear(); 
	for (int i = 1; i <= m; i++) {
		int l, r, v; cin >> l >> r >> v, l++; 
		p[r].push_back({l, v}); 
	}
	for (int i = 0; i < n; i++) {
		for (int j = i; j <= n; j++) 
			fa[j] = j, w[j] = 0, nxt[j] = j + 1; 
		memcpy(g, f, sizeof(g));
		memset(w, 0, sizeof(w)); 
		f[i] = 0; 
		for (int j = i + 1; j <= n; j++) {
			for (auto k : p[j]) {
				if (k.l <= i) continue; 
				int x = find(k.l - 1); w[x] -= k.v;
				while (nxt[x] != j && w[x] <= 0) {
					w[x] += w[nxt[x]]; 
					fa[nxt[x]] = x; nxt[x] = nxt[nxt[x]]; 
				} 
			}
			int t = find(j - 1); f[j] = -w[t];
			if (g[j - 1] <= f[j]) fa[j] = t; 
			else {
				w[t] = g[j - 1] - f[j];
				f[j] = g[j - 1], w[j] = -f[j]; 
			}
		}
		ans[n - i] = f[n]; 
	}
	for (int i = 1; i <= n; i++) cout << ans[i] << ' '; 
	cout << '\n'; 
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int T; cin >> T;
	while (T--) solve(); 
	return 0; 
}
```
:::
