因为我在模拟赛秒杀这题 $\log^2$ 做法之后认定这个复杂度一定过不了 $5 \times 10^5$ 并狂暴写了个乱搞而且跑的飞快，所以这是一篇乱搞题解。

不难得到暴力做法：对于所有 $s_i$ 建 ACAM，每次询问就是把若干 Fail 树上的到根路径上所有点的出现次数 $x_i$ 加 $1$，然后求第 $k$ 大的 $x_iv_i$。这个可以直接二分解决。

考虑精细实现这个暴力，我们直接暴力求出所有这些点到根的路径并，这显然是一个连通块，所以我们只遍历该连通块上的点。我们发现在 $|S|> \sqrt L$ 的时候这样的单次询问代价不超过 $L$，询问次数不超过 $\sqrt L$，在 $|S| \le \sqrt L$ 的时候这样的代价不超过 $|S|\sqrt L$（因为它们在 Fail 树上的深度都不超过 $\sqrt L$），于是它的复杂度算上二分是 $O(L\sqrt L  \times \text{polylog})$ 的。按理说它完全过不了，但是我卡了半天都没把这个东西卡满，所以我交了，然后它跑的飞快。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
int n, m;
char s[500005];
int nxt[500005][26], prt[500005], tcn = 1;
vector<int> w[500005];
vector<int> eN[500005];
void Ins(char *s, int n, int v) {
	int p = 1;
	for (int i = 1; i <= n; i++) {
		int &q = nxt[p][s[i] - 'a'];
		if (!q) q = ++tcn;
		p = q;
	}
	w[p].push_back(v);
}
void Build() {
	queue<int> q;
	for (int i = 0; i < 26; i++) nxt[0][i] = 1;
	q.push(1);
	while (!q.empty()) {
		int u = q.front(); q.pop();
		for (int i = 0; i < 26; i++) {
			if (nxt[u][i]) {
				prt[nxt[u][i]] = nxt[prt[u]][i];
				q.push(nxt[u][i]);
			}
			else nxt[u][i] = nxt[prt[u]][i];
		}
	}
}
int x[500005], vis[500005], vC;
void DFS(int u) {
	for (int v : eN[u]) DFS(v), x[u] += x[v];
}
int sum;
void Check(int u, int t) {
	sum += w[u].end() - lower_bound(w[u].begin(), w[u].end(), (t + x[u] - 1) / x[u]);
	for (int v : eN[u]) Check(v, t);
}
void Clear(int u) {
	x[u] = 0;
	for (int v : eN[u]) Clear(v);
	eN[u].clear();
}
int main() {
	scanf("%d%d", &n, &m);
	for (int i = 1, v; i <= n; i++) {
		scanf("%s%d", s + 1, &v);
		Ins(s, strlen(s + 1), v);
	}
	Build();
	for (int i = 1; i <= tcn; i++) if (w[i].size()) sort(w[i].begin(), w[i].end());
	while (m--) {
		vC++;
		int k, len;
		scanf("%s%d", s + 1, &k);
		len = strlen(s + 1);
		int p = 1;
		for (int i = 1; i <= len; i++) {
			p = nxt[p][s[i] - 'a'];
			x[p]++;
			int t = p;
			while (t && vis[t] != vC) {
				if (prt[t]) eN[prt[t]].push_back(t);
				vis[t] = vC, t = prt[t];
			}
		}
		int l = 0, r = 1000 * len, res = 0;
		DFS(1);
		while (l <= r) {
			int mid = l + r >> 1;
			sum = 0, Check(1, mid);
			if (sum >= k) res = mid, l = mid + 1;
			else r = mid - 1;
		}
		printf("%d\n", res);
		Clear(1);
	}
	return 0;
}
```
