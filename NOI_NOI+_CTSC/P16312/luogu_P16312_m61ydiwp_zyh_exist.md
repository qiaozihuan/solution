挺好一道网洛流的题，触及了二分图上增广的底层。

提供一种比较多余的思考方法。

## 题意

给定一个左右部顶点数相同的二分图，求有多少种加边方案可以使得加边后仍是二分图且最大匹配数增加。

数据范围：$1 \le n, m \le 10^5$。

## 思路

直接做的话，枚举边是 $O(n^2)$ 的，判断匹配数增加是 $O(n)$ 的，总复杂度为 $O(n^3)$，显然超时。

如果我们能有一种统计方式能够让我们快速找到可行的边就好了。

Q：我们回到这个问题的最开始，我们在二分图上是如何增广出一条新的增广路呢？

A：无论你用的是网络流还是匈牙利，其本质是一样的：找到一个由非匹配边（网络流中的正向边）与匹配边（网络流中的反向边）交替形成的路径。

当我们无法增广时，本质上是我们最后找到了一条匹配边，但是对应的左部点 $u$ 已经没有可以流出的边了。

**结论 1**：所有增加的边对应的左部点 $u$，都可以从源点出发到达，但是却没有出边了。

同理，有下面的这个结论。

**结论 2**：所有增加的边对应的右部点 $v$ 一定可以到达汇点，但是却没有入边了。

那是否只要是满足上面两个条件的 $u, v$，将其连边一定可以增加匹配呢？

证明是简单的。

由最大流最小割定理：一张图取到最大流当且仅当源点与汇点在残量网络上不连通。

因为 $s$ 到 $u$ 是连通的，$v$ 到 $t$ 是连通的，当我们手动连接 $u,v$ 后，残量网络上便又连通了，故可以继续增广（匹配数增加）。

由上面三个结论就得到了最终答案：在原图上通过最大流算法求出最大匹配后，统计能从源点出发到达的左部点数量与能到达汇点的右部点数量（注意不是直接到达，需要用 dfs 统计一下），二者相乘即得答案。

时间复杂度为 $O(m\sqrt n)$，瓶颈在最大流上。

代码比较好打，但需要注意：

多测不 __ __，亲人两行泪。

十年 OI 一场空，不开 __ __ 见祖宗。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using ull = unsigned ll;
using pii = pair<int, int>;
using ld = long double;
using lll = __int128;
using ui = unsigned;
using pli = pair<ll, int>;
using pll = pair<ll, ll>;
using vi = vector<int>;
#define ft first
#define sd second
#define ls x << 1
#define rs x << 1 | 1
#define clz __builtin_clz
#define ctz __builtin_ctz
#define popc __builtin_popcount
#define popcll __builtin_popcountll
template <typename T> inline void mes(T* x, int siz, int op = 0, int l = 1) {memset(x + l, op, sizeof(T) * siz);}
template <typename T> inline void mec(T* x, T* y, int siz, int l1 = 1, int l2 = 1) {memcpy(x + l1, y + l2, sizeof(T) * siz);}
template <typename T> inline void gmax(T& x, T y) {if (x < y) x = y;}
template <typename T> inline void gmin(T& x, T y) {if (x > y) x = y;}
const int mod = 98244353, inf = 0x3f3f3f3f, N = 1e6 + 10, M = 4e6 + 10;
const ll linf = 0x3f3f3f3f3f3f3f3f;




int T, n, m, dep[N], now[N], head[N], s, t, cnt = 1, visl[N], visr[N], lcnt, rcnt;
// 比较板的建图，不做赘述 
struct no{
	int to, c, nxt;
} g[N];
inline void adde(int u, int v, int c) {g[++cnt] = {v, c, head[u]}, head[u] = cnt;}
inline void add(int u, int v, int c) {adde(u, v, c), adde(v, u, 0);}

//比较板的Dinic，不做赘述 
bool bfs() {
	mes(dep, t), dep[s] = 1;
	queue<int> q; q.push(s);
	while (q.size()) {
		int u = q.front(); q.pop();
		for (int i = head[u]; i; i = g[i].nxt)
			if (g[i].c && !dep[g[i].to]) dep[g[i].to] = dep[u] + 1, q.push(g[i].to);
	}
	return dep[t];
}
int dfs(int u, int sum) {
	if (u == t) return sum;
	int res = sum;
	for (int i = now[u], tmp; i && sum; i = g[i].nxt)
		if (now[u] = i, g[i].c && dep[g[i].to] == dep[u] + 1) tmp = dfs(g[i].to, min(sum, g[i].c)), g[i].c -= tmp, g[i ^ 1].c += tmp, sum -= tmp;
	return res - sum;
}
int dinic() {
	int flow = 0;
	while (bfs()) mec(now, head, t), flow += dfs(s, inf);
	return flow;
}

void dfsl(int u) { //统计能从原点出发到达的左部点数量
	visl[u] = 1;
	if (u <= n) ++lcnt;
	for (int i = head[u]; i; i = g[i].nxt)
		if (g[i].c && !visl[g[i].to]) dfsl(g[i].to);
}
void dfsr(int u) { //统计能到达汇点的右部点数量
	visr[u] = 1;
	if (u > n && u < s) ++rcnt;
	for (int i = head[u]; i; i = g[i].nxt)
		if (g[i ^ 1].c /*这里由于我们是从汇点出发统计的，故我们需要看反向边的容量*/ && !visr[g[i].to]) dfsr(g[i].to);
}

int main() {
	cin.tie(0) -> ios::sync_with_stdio(false);
	cin >> T;
	while (T--) {
		cin >> n >> m, s = n * 2 + 1, t = s + 1, mes(head, t), mes(visl, t), mes(visr, t), lcnt = 0, rcnt = 0, cnt = 1; //注意初始化 
		// 比较板的二分图建图 
		for (int i = 1, u, v; i <= m; i++) cin >> u >> v, add(u, v + n, 1);
		for (int i = 1; i <= n; i++) add(s, i, 1), add(i + n, t, 1);
		dinic(); // 随便跑出个最大匹配 
		dfsl(s), dfsr(t);  
		cout << 1ll * lcnt * rcnt << '\n'; // 将左右部答案相乘输出，注意开longlong 
	}
	return 0;
}

```
