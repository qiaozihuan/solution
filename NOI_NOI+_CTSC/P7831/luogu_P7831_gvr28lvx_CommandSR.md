## 题意

[link](https://www.luogu.com.cn/problem/P7831)

## 题解

令 $f_u$ 为从 $u$ 出发能不停走下去的最小资产，则有转移 $f_u = \min(f_u, \max(r_i, f_v - p_i))$，其中 $i$ 是一条连接 $u \rightarrow v$ 的边。但是因为有环所以不好处理。

注意到一个出度为 $0$ 的点一定不能不停走下去，所以可以把出度为 $0$ 的点加入队列，然后建反图跑拓扑排序。

按照 $r$ 从大到小枚举每条边，然后跑拓扑排序，枚举后继过程中，可以按上面的式子转移。同时，在拓扑排序过程中需要标记哪些边被访问过，且每条边只能被访问一次。

最后如果这条边在当前的拓扑过程中没有的访问过，就只能用 $r_i$ 更新 $u_i$。因为这等价于从 $u_i$ 出发能不停地移动，而 $r$ 是从大到小枚举的，所以可以用 $r_i$ 进行更新。

## Code

```cpp
// Problem: P7831
#include <bits/stdc++.h>
#define ll long long
#define sz(x) (int)x.size()
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
namespace IO {
#define typ ll
	inline typ rd() {
		typ x = 0; bool f = 1; char ch = getchar();
		while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = getchar(); }
		while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
		return (f ? x : (-x));
	}
	inline void wr(typ x) {
		if (x < 0) putchar('-'), x = -x;
		if (x < 10) putchar(x+'0');
		else wr(x / 10), putchar(x%10+'0');
	}
}
using namespace IO;
const int N = 2e5 + 5, inf = 2147483647;
int n, m;
struct V { int u, v, r, p, id; } E[N];
struct EE { int to, r, p, id, nxt; } e[N<<1];
bool cmp(V u, V v) { return u.r > v.r; }
int hd[N], ec;
int outd[N], ans[N];
bool vis[N<<1];
void AE(int u, int v, int r, int p, int id) { e[++ec] = (EE){v, r, p, id, hd[u]}, hd[u] = ec; } 
int main() {
	n = rd(), m = rd();
	F(i, 1, m) {
		E[i].u = rd(), E[i].v = rd(), E[i].r = rd(), E[i].p = rd(), E[i].id = i;
		AE(E[i].v, E[i].u, E[i].r, E[i].p, E[i].id), ++outd[E[i].u];
	}
	sort(E + 1, E + 1 + m, cmp);
	queue<int> q;
	F(i, 1, n) if (!outd[i]) q.push(i);
	F(i, 1, n) ans[i] = inf;
	F(i, 1, m) {
		while (!q.empty()) {
			int u = q.front(); q.pop();
			for (int i = hd[u]; i; i = e[i].nxt) {
				if (vis[e[i].id]) continue;
				vis[e[i].id] = 1;
				int v = e[i].to;
				if (ans[u] != inf) ans[v] = min(ans[v], max(e[i].r, ans[u] - e[i].p)); // 建的是反图
				if (!--outd[v]) q.push(v);
			}
		}
		if (!vis[E[i].id]) {
			vis[E[i].id] = 1, ans[E[i].u] = min(ans[E[i].u], E[i].r);
			if (!--outd[E[i].u]) q.push(E[i].u);
		}
	}
	F(i, 1, n) cout << (ans[i] == inf ? -1 : ans[i]) << ' ';
	return 0;
}
```
