考虑点分治。下面只考虑过一个分治中心的路径。

把所有的询问拿下来按时间排序。用线段树维护每个点和分治中心的距离，如果不是关键点则 ```+inf```。询问直接拿这个点深度和全局最小值拼起来即可。你不需要排除不过分治中心的路径，因为一定不优。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define N 100005
#define int long long
#define inf 100000000000000000ll
int L[N << 2], R[N << 2], val[N << 2], tag[N << 2], leaf[N];

inline void cov(int u, int v) {
	if (L[u]^R[u])
		tag[u] += v;
	val[u] += v;
}

inline void down(int u) {
	if (tag[u])
		cov(u * 2, tag[u]), cov(u * 2 + 1, tag[u]), tag[u] = 0;
}

void build(int l, int r, int p) {
	L[p] = l, R[p] = r, val[p] = tag[p] = 0;
	if (l == r) {
		leaf[l] = p;
		return;
	}
	int m = (l + r) / 2;
	build(l, m, p * 2), build(m + 1, r, p * 2 + 1);
}

void add(int l, int r, int p, int v) {
	if (L[p] > r || R[p] < l)
		return;
	if (L[p] >= l && R[p] <= r)
		return cov(p, v);
	down(p), add(l, r, p * 2, v), add(l, r, p * 2 + 1, v), val[p] = min(val[p * 2], val[p * 2 + 1]);
}

int quev(int x, int p) {
	if (L[p] > x || R[p] < x)
		return 0;
	if (L[p] == R[p])
		return val[p];
	down(p);
	return quev(x, p * 2) | quev(x, p * 2 + 1);
}
int op[N], que[N][3], ans[N], n, q, El[N], Er[N], Et[N], Ew[N], curEw[N];
vector<int> E[N], Q[N], EQ[N], sub[N], qcur;
unordered_map<int, int> EN;
int dfn[N], siz[N], gra[N], ok[N], dif[N], dep[N], ifn[N], tot, cen, sz;

void dfs(int u, int f) {
	if (!ok[u])
		return;
	siz[u] = 1, qcur.clear();
	for (auto cure : E[u]) {
		int it = Et[cure] - u;
		if (it ^ f)
			dfs(it, u), siz[u] += siz[it], dif[u] = max(dif[u], siz[it]);
	}
	dif[u] = max(dif[u], sz - siz[u]);
	if (!cen || dif[u] < dif[cen])
		cen = u;
}

void efs(int u, int f) {
	dfn[u] = ++tot, ifn[tot] = u, siz[u] = 1;
	for (int it : Q[u])
		qcur.push_back(it);
	for (int cure : E[u]) {
		int it = Et[cure] - u, w = Ew[cure];
		if (ok[it] && (it ^ f)) {
			for (int it : EQ[cure])
				qcur.push_back(it);
			dep[it] = dep[u] + w, efs(it, u), siz[u] += siz[it];
		}
	}
}

void solve(vector<int> &V) {
	sz = V.size();
	for (int it : V)
		ok[it] = 1;
	cen = tot = 0, qcur.clear(), dfs(V[0], 0), efs(cen, 0), build(1, sz, 1);
	sort(qcur.begin(), qcur.end());
	for (int it : V)
		add(dfn[it], dfn[it], 1, dep[it] + inf);
	for (int it : qcur) {
		int U = que[it][0];
		if (op[it] == 1)
			ans[it] = min(ans[it], quev(dfn[U], 1) + val[1] - inf * (gra[U] ^ 1));
		if (op[it] == 2)
			if (gra[U])
				gra[U] = 0, add(dfn[U], dfn[U], 1, +inf);
			else
				gra[U] = 1, add(dfn[U], dfn[U], 1, -inf);
		if (op[it] == 3) {
			int L = que[it][0], R = que[it][1], idx = EN[min(L, R) * N + max(L, R)], W = que[it][2] - curEw[idx];
			if (dep[L] > dep[R])
				swap(L, R);
			curEw[idx] += W, add(dfn[R], dfn[R] + siz[R] - 1, 1, W);
		}
	}
	int CC = cen;
	for (int cure : E[CC]) {
		int it = Et[cure] - CC;
		for (int p = dfn[it]; p < dfn[it] + siz[it]; p++)
			sub[it].push_back(ifn[p]);
	}
	for (int it : V)
		ok[it] = gra[it] = dfn[it] = siz[it] = dif[it] = dep[it] = 0;
	for (int i = 1; i <= sz; i++)
		ifn[i] = 0;
	for (int it : V)
		for (int cure : E[it])
			curEw[cure] = Ew[cure];
	for (int cure : E[CC]) {
		int it = Et[cure] - CC;
		if (sub[it].size()) {
			vector<int> VV = sub[it];
			sub[it].clear(), solve(VV);
		}
	}
}

main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> q;
	for (int i = 1, u, v, w; i < n; i++)
		cin >> u >> v >> w, El[i] = min(u, v), Er[i] = max(u, v), Et[i] = u + v, Ew[i] = curEw[i] = w, E[u].push_back(i), E[v].push_back(i), EN[min(u, v) * N + max(u, v)] = i;
	vector<int> vec;
	for (int i = 1; i <= n; i++)
		vec.push_back(i);
	for (int i = 1; i <= q; i++) {
		cin >> op[i], ans[i] = 1e18;
		if (op[i] < 3)
			cin >> que[i][0], Q[que[i][0]].push_back(i);
		else
			cin >> que[i][0] >> que[i][1] >> que[i][2], EQ[EN[min(que[i][0], que[i][1])*N + max(que[i][0], que[i][1])]].push_back(i);
	}
	solve(vec);
	for (int i = 1; i <= q; i++)
		if (op[i] == 1)
			cout << ((ans[i] < 1e17) ? ans[i] : -1) << '\n';
}
```
