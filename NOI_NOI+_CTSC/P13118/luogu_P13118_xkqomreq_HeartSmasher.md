闲话：这道题被丢到校内模拟赛里的 T2 了。赛时忘记 Tarjan 怎么打了，于是手搓出来一个 Tarjan，用几个图去试也没问题，然后我放心大胆地打下去了。赛后调了一万年也没调出来，然后发现 Tarjan 写错了。

# 变铅

建图，如果金属 $u$ 能变成金属 $v$，那么把结点 $u$ 和 $v$ 用有向边连起来。考虑这个图里每一个 SCC 的形态，分为 $3$ 种：

1. 一个点，没有自环；
2. 一个环；
3. 不是环。

分类讨论，第一种可以对每个后继的 SCC 贡献自己重量的金属，后两种可以对每个后继的 SCC 贡献 $\infty\operatorname g$ 的金属。而若没有前驱的 SCC，前两种 SCC 自己的总重是不会变成 $\infty\operatorname g$ 的，只有第三种会（除非它的重量为 $0\operatorname g$）。为什么？第一种 SCC 不能自己产生自己，变过一次就没了；第二种 SCC 只能复制一份给 SCC 内的金属，剩下一份是分到 SCC 外的。

然后可以 DP。设 $f_i$ 为第 $i$ 个 SCC 内的金属质量的最大值，$S_i$ 为第 $i$ 个 SCC 内初始的金属总质量，初始时 $f_i\gets S_i$（如果 $S_i\neq0$ 并且第 $i$ 个 SCC 是上文提到的第三种 SCC，令 $f_i\gets\infty$）。然后对于一个 SCC $u$，考虑他的后继 $v$。如果 $f_v\neq\infty$ 并且 $u$ 是单个点不自环，那么令 $f_v\gets f_u+f_v$，否则令 $f_v\gets\infty$。若 $f_u=\infty$，或者 $f_u\neq0$ 且 $v$ 是上文提到的第三种 SCC，直接令 $f_v\gets\infty$。

注意到题目要求取模。模拟赛出数据的故意放了几个 $f_i\equiv0\pmod{10^9+7}$ 且 $f_i\ne0$ 的数据，导致很多人被卡。所以最好用一个数组记录 $f_i$ 的真实值是否为 $0$。


## ACCode

```cpp line-numbers lines=66-71
#include <iostream>
#include <vector>
#include <queue>
using namespace std;
typedef long long ll;

const int maxn = 2e5+5, mod = 1e9+7;

vector<int> G[maxn],H[maxn],SCC[maxn];
int dfn[maxn],low[maxn],node_cnt;
int stk[maxn],top,sccbel[maxn],sccc;
bool ins[maxn];  int sccege[maxn];
int ind[maxn],sccsiz[maxn];
void ddd(int u) { // tower sword
	dfn[u] = low[u] = ++node_cnt;
	stk[++top] = u; ins[u] = 1;
	for (int v : G[u]) {
		if (!dfn[v]) {
			ddd(v); low[u] = min(low[u],low[v]);
		} else if (ins[v]) {
			low[u] = min(low[u],dfn[v]);
		}
	}
	if (low[u] == dfn[u]) {
		sccc++; int v;
		do {
			v = stk[top--];
			sccbel[v] = sccc;
			sccsiz[sccc]++;
			ins[v] = 0;
		} while (u != v);
	}
}

ll a[maxn],sum[maxn],f[maxn],GXR[maxn];
bool ne[maxn];

void topological_sort() {
	queue<int> q;
	for (int i = 1; i <= sccc; i++) {
		if (ind[i] == 0) q.push(i);
		if (sccsiz[i] <  sccege[i]) GXR[i] = 3;
		if (sccsiz[i] == sccege[i]) GXR[i] = 2;
		if (sccsiz[i] >  sccege[i]) GXR[i] = 1;
		f[i] = (GXR[i] == 3 && ne[i] ? -1 : sum[i]);
		// 记录 SCC 类型
	}
	while (!q.empty()) {
		int u = q.front(); q.pop();
		for (int v : H[u]) {
			if (f[u] == -1) { 
				f[v] = -1; 
				ne[v] = 1; 
			} else {
				if (f[v] != -1) f[v] = (f[u]+f[v]) % mod;
				ne[v] = ne[u] | ne[v];
				if (ne[u] && (GXR[u] >= 2 || GXR[v] == 3)) f[v] = -1;
			}
			if (--ind[v] == 0) q.push(v);
		}
	}
}

int mian() {
	int n; cin >> n;
	for (int i = 1; i <= n; i++) {
		f[i] = 0; ne[i] = ins[i] = 0; ind[i] = 0;
		G[i].clear(); H[i].clear(); SCC[i].clear();
		dfn[i] = low[i] = sccbel[i] = sccsiz[i] = sccege[i] = 0;
		sum[i] = a[i] = GXR[i] = 0;
	} sccc = node_cnt = 0; // 多测不清空，亲人两行泪。
	for (int i = 1; i <= n; i++) {
		int u,v; cin >> u >> v;
		G[i].push_back(u);
		G[i].push_back(v);
	}
	for (int i = 1; i <= n; i++)
		if (!dfn[i]) ddd(i);
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
		if (a[i] > 0) ne[sccbel[i]] = 1;
		sum[sccbel[i]] = (sum[sccbel[i]]+a[i])%mod;
	}
	for (int u = 1; u <= n; u++)
		for (int v : G[u]) {
			if (sccbel[u] == sccbel[v]) {
				sccege[sccbel[u]]++; continue;
			}
			H[sccbel[u]].push_back(sccbel[v]);
			ind[sccbel[v]]++;
		}
	topological_sort();
	return f[sccbel[1]];
}
int main() {
	int T; cin >> T;
	for (int i = 1; i <= T; i++) {
		int ans = mian();
		cout << "Case #" << i << ": ";
		if (ans == -1) cout << "UNBOUNDED";
		else cout << ans;
		cout << endl;
	}
}
```
