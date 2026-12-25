学生模拟赛多测没清空挂了 $56$ 分。

很神秘的题啊我有点破防所以来写个题解。

首先必要条件是，图的点数是 $3^k$，边的数量是 $\frac{3(3^k - 1)}{2}$，并且图联通。

我们考虑这个树递归建立的过程，每次都会连一个三元环，画一画图会感觉合法的图似乎可以把三元环当成点去处理，于是我们分析一下合法图对应圆方树的结构。

最后一次连出的三元环对应的方点在删掉该三元环后图必然会分成均等的三份。由于删点后联通分量均等，让圆点权重为 $1$ 方点为 $0$ 时，该方点一定是树的带权重心。

反过来，我们可以通过找重心并判定该重心各连通块大小来判断这一层的连边是否合法。

删掉该三元环后图分成了三块，我们仍需要检测这三块是否也满足结构，考虑递归判定，类似点分治地分治下去，每次找重心然后检查：

1. 是否是三个连通块。
2. 三个连通块大小相等。

> 其实这里直接检查每个连通分量大小是否都是 $\frac{\text{siz}}{3}$ 即可。

特别的在递归到大小为 $1$ 的圆点时显然合法。


时间复杂度和点分治一致：$O(n \log n)$。

注意圆方树需要开二倍空间同时清空数组时也不要只清空原图的点，字字泣血。


::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 10;
typedef long long ll;
typedef pair<int, int> pi;
#define endl '\n'
#define siz(x) (int)x.size()
int n, m;
vector<int> g[N], G[N];
int dfn[N], low[N], idx, tot;
int st[N], top;
void tarjan(int u) {
	dfn[u] = low[u] = ++ tot;
	st[++ top] = u;
	for (int v: g[u]) {
		if (!dfn[v]) {
			tarjan(v), low[u] = min(low[u], low[v]);
			if (low[v] >= dfn[u]) {
				++ idx;
				do {
					G[st[top]].push_back(idx);
					G[idx].push_back(st[top --]);
				} while(st[top + 1] != v);
				G[u].push_back(idx);
				G[idx].push_back(u);
			}
		} else low[u] = min(low[u], dfn[v]);
	}
}
int f[N], siz[N];
int bsiz;
bool del[N];
void init (int u, int from) {
	siz[u] = (u <= n), f[u] = 0, bsiz += (u <= n);
	st[++ top] = u;
	for (int v : G[u]) if (v != from && !del[v]) init(v, u), siz[u] += siz[v], f[u] = max(f[u], siz[v]);
}
int findrt (int u) {
	top = bsiz = 0;
	init(u, 0);
	int rt = u;
	for (int i = 1; i <= top; i ++) {
		int v = st[i];
		f[v] = max(f[v], bsiz - siz[v]);
		if (f[v] < f[rt]) rt = v;
	}
	return rt;
}
bool ok;
void chk (int u) {
	u = findrt(u);
	del[u] = 1;
	bsiz = top = 0;
	init(u, 0);
	for (int v : G[u]) {
		if (del[v]) continue;
		if (siz[v] != bsiz / 3) {
			ok = 0;
		}
	}
	for (int v : G[u]) if (!del[v]) chk(v); 
}
int pw3[N];
void sol() {
	cin >> n >> m;
	for (int i = 1; i <= n; i ++) g[i].clear(), del[i] = dfn[i] = low[i] = 0, G[i].clear();
	for (int i = 1; i <= m; i ++) {
		int u, v;
		cin >> u >> v;
		g[u].push_back(v), g[v].push_back(u);
	}
	int res = 0, res2 = 1, k = 0;
	pw3[0] = 1;
	while (res < m) res = res * 3 + 3, res2 *= 3, k ++, pw3[k] = res2;
	if (res != m || res2 != n) {
		cout << "ne\n";
	} else {
		if(n == 1) cout << "da\n";
		else {
			int ti = 0;
			idx = n;
			top = 0;
			for (int i = 1; i <= n; i ++) if(!dfn[i]) tarjan(i), ti ++;
			cerr << idx - n << endl;
			if (ti != 1) cout << "ne\n";
			else {
				ok = 1;
				chk(1);
				cout << (ok ? "da\n" : "ne\n");
			}
		}
	}
}

int main() {
	ios::sync_with_stdio(0);
	int t = 1;
	// cin >> t;
	while (t --) sol();
	return 0;
}
```
::::
