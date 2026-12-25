## 题意

[link](https://www.luogu.com.cn/problem/P3561)

## 题解

首先给出两条引理：

- Reidei 定理：竞赛图一定有汉密尔顿路径。
- Camion-Moon 定理：强连通竞赛图一定有汉密尔顿回路。

首先给出的图一定是一个竞赛图，根据引理 1，我们尝试先随便构造一条哈密尔顿路径。考虑现在已有路径 $s \rightarrow t$，考虑插入点 $x$，若存在连边 $x \rightarrow s$ 则插入头部，若存在连边 $t \rightarrow x$ 则插入尾部，否则根据竞赛图性质必有两个点 $u$，$v$ 满足 $u \rightarrow x$ 且 $x \rightarrow v$，将 $x$ 插入中间即可。

然后 Tarjan 缩点，根据引理 2，发现所有 SCC 对应了哈密尔顿路径上的一段区间，考虑对于每一个 SCC 构造哈密尔顿回路。仍然考虑之前的增量构造方式，每次取出一段路径的开头点，尝试用之前的方法把它扔到尽量靠后的位置，以给后面的点留出更大的答案。最后对于每一个点的答案就是对应 SCC 的答案和后面的 SCC 构成的哈密尔顿路径区间连起来。

## Code

```cpp
// Problem: P3561
#include <bits/stdc++.h>
#define ll long long
#define sz(x) (int)x.size()
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = getchar(); }
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
const int N = 2e3 + 3;
int n, e[N][N];
vector<int> ans[N], path, st;
int low[N], dfn[N], dfc, stk[N], top, scc[N], scnt;
bool vis[N];
void Tarjan(int u) {
	dfn[u] = low[u] = ++dfc, stk[++top] = u, vis[u] = 1;
	F(v, 1, n) {
		if (!e[u][v]) continue;
		if (!dfn[v]) Tarjan(v), low[u] = min(low[u], low[v]);
		else if (vis[v]) low[u] = min(low[u], dfn[v]);
	}
	if (low[u] == dfn[u]) {
		int tmp; ++scnt;
		do {
			tmp = stk[top--];
			vis[tmp] = 0, scc[tmp] = scnt;
		} while (tmp != u);
	}
}
int main() {
	// 竞赛图一定存在哈密尔顿路径，先动态加点求出一条
	n = rd();
	F(i, 2, n) {
		F(j, 1, i-1) {
			bool x = rd();
			if (x) e[j][i] = 1;
			else e[i][j] = 1;
		}
	}
	F(i, 1, n) {
		if (!path.size()) { path.push_back(i); continue; }
		if (e[i][path.front()]) { path.insert(path.begin(), i); continue; }
		if (e[path.back()][i]) {path.push_back(i); continue; }
		F(j, 1, sz(path)-1) {
			if (e[path[j-1]][i] && e[i][path[j]]) {
				path.insert(path.begin()+j, i);
				break;
			}
		}
	}
	F(i, 1, n) if (!dfn[i]) Tarjan(i);
	memset(vis, 0, sizeof vis);
	for (int l = 0; l < n; ) { // 双指针确定 scc
		int r = l;
		while (r+1 < n && scc[path[l]] == scc[path[r+1]]) ++r;
		st.clear();
		F(j, l, r) st.push_back(path[j]);
		int cnt = 0;
		while (cnt < r - l + 1) {
			if (!vis[st.front()]) {
				vis[st.front()] = 1, ++cnt;
				for (int v : st) ans[st.front()].push_back(v);
			}
			if (cnt >= r - l + 1) break;
			int t = st[0]; // 尝试把 t 丢到靠后面位置使后入的路径长度更长
			st.erase(st.begin());
			if (e[st.back()][t]) { st.push_back(t); continue; }
			D(j, sz(st)-1, 1) {
				if (e[st[j-1]][t] && e[t][st[j]]) {
					st.insert(st.begin()+j, t);
					break;
				}
			}
		}
		F(j, l, r) F(k, r + 1, sz(path)-1) ans[path[j]].push_back(path[k]);
		l = r + 1;
	}
	F(i, 1, n) {
		cout << sz(ans[i]) << ' ';
		for (int u : ans[i]) cout << u << ' ';
		cout << '\n';
	}
	return 0;
}
```
