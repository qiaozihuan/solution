为了方便描述，下文中：
+ 改变 $X$ 表示将区间 $X$ 中所有卡牌翻转，其余不变。
+ $XY$ 表示连续的两个区间 $X$ 和 $Y$ 连成的大区间。

---

显然，只需要将 $B,D$ 两部分的卡牌翻转，$A,C,E$ 部分不变。

可以转化为以下三种情况：
+ 改变 $B$，改变 $D$。
+ 改变 $BC$，改变 $CD$。
+ 改变 $BCD$，改变 $C$。

所以我们只需要考虑如何将一个区间翻转，且使其他区间不变。

可以将第 $i$ 种操作抽象为一条连接点 $L_i,R_i+1$ 且边权为 $R_i-L_i+1$ 的双向边。改变区间 $[l, r]$ 就是求点 $l$ 到点 $r$ 的最短路。

::::info[为什么这样是正确的？]
约定 $dis_{l,r}$ 表示 $l$ 到 $r$ 的最短路。

假如 $dis_{l,r}$ 经过点 $x$。
+ 若 $x$ 在区间 $[l,r]$ 中，相当于分别改变 $[l, x-1]$ 和 $[x,r]$，等价于改变 $[l,r]$。
+ 若 $x$ 在区间左侧，相当于分别改变 $[x, l - 1]$ 和 $[x,r]$，发现 $[x,l-1]$ 这一段被改变了两次，相当于没有被改变，因此仍只有 $[l,r]$ 被改变。
+ 在区间右侧时同理。
::::

约定 $dis_{l,r}$ 表示 $l$ 到 $r$ 的最短路。

只需求出：
+ $dis_{A+1,A+B+1}+dis_{A+B+C+1,A+B+C+D+1}$
+ $dis_{A+1,A+B+C+1}+dis_{A+B+1, A+B+C+D+1}$
+ $dis_{A+1,A+B+C+D+1}+dis_{A+B+1,A+B+C+1}$

跑六遍单源最短路，最后对三个答案取最小值即可。

::::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ls(p) (p) << 1
#define rs(p) (p) << 1 | 1

const int N = 1e5 + 5;
const int P = 1e9 + 7;//998244353
const int INF = 0x3f3f3f3f3f3f3f3f;

struct Edge {
	int to, len;
	bool operator > (const Edge & x) const {
		return len < x.len;
	}
	bool operator < (const Edge & x) const {
		return len > x.len;
	}
};
int n, a[6], pre[6], L[N], R[N];
int dis[5 * N], vis[5 * N], ans = INF;
vector <Edge> G[5 * N];

int Dis (int s, int t) {
	priority_queue <Edge> q;
	memset(dis, 0x3f, sizeof dis);
	memset(vis, 0, sizeof vis);
	dis[s] = 0; q.push({s, 0});
	while(!q.empty()) {
		int u = q.top().to; q.pop();
		if (vis[u]) continue;
		vis[u] = 1;
		for (auto [v, w] : G[u]) {
			if (dis[v] > dis[u] + w) {
				dis[v] = dis[u] + w;
				q.push({v, dis[v]});
			}
		}
	}
	return dis[t];
}

void solve () {
	pre[0] = 1;
	for (int i = 1; i <= 5; i++) 
		cin >> a[i], pre[i] = pre[i - 1] + a[i];
	cin >> n;
	for (int i = 1; i <= n; i++) {
		cin >> L[i] >> R[i];
		int len = R[i] - L[i] + 1;
		G[L[i]].push_back({R[i] + 1, len});
		G[R[i] + 1].push_back({L[i], len});
	}
	ans = min(ans, Dis(pre[1], pre[2]) + Dis(pre[3], pre[4]));
	ans = min(ans, Dis(pre[1], pre[3]) + Dis(pre[2], pre[4]));
	ans = min(ans, Dis(pre[1], pre[4]) + Dis(pre[2], pre[3]));
	if (ans == INF) cout << -1;
	else cout << ans;
} 

signed main () {
//	freopen (".in", "r", stdin);
//	freopen (".out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	int tid = 0, T = 1; // cin >> tid >> T;
	while (tid + 1 && T--) solve ();
	return 0;
}
```
::::
