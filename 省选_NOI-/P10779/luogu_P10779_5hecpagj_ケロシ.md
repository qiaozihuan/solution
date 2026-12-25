不想写 tarjan，考虑广义串并联图（悲

第一想法是设 $f_{e,0/1,0/1}$ 表示一条边两个端点不同选择情况下的最大独立集大小。

但是删 $1$ 度点的时候贡献不是很好统计。

所以考虑把这种贡献挂到点上，那么现在的状态是 $a_{u,0/1}$ 表示点 $u$ 选或不选的最大独立集大小，以及 $f_{e,0/1,0/1}$ 表示在不记录两端点的贡献的情况下，一条边两个端点不同选择情况下的最大独立集大小。

这下就很好转移了，初始值为 $a_{u,0}=0,a_{u,1}=1$，对于一条边有 $f_{e,0,0}=f_{e,1,0}=f_{e,0,1}=0,f_{e,1,1}=-\infty$。

删一度点 $u$，假设与之连边的是 $v$，那么有 $a_{v,i}$ 加上 $\max \{ a_{u,j}+f_{e,j,i} \}$。

叠重边就是 $f_{e,i,j}=f_{e_1,i,j}+f_{e_2,i,j}$。

缩二度点 $u$ 就随便枚举一下这个点选择的状态：$f_{e,i,j}=\max \{ f_{e_1,k,i}+f_{e_2,k,j}+a_{u,k} \}$。

设最后剩的点为 $u$，那么答案即为 $\max(a_{u,0},a_{u,1})$。

```cpp
const int N = 5e4 + 5;
const int INF = 1e9 + 7;
int n, m, a[N][2];
struct Node { int a[2][2]; };
map<int, Node> mp[N];
Node rev(Node x) {
	Node y;
	REP(i, 2) REP(j, 2)
		y.a[i][j] = x.a[j][i];
	return y;
}
Node mul1(int u, Node A, Node B) {
	Node h;
	REP(i, 2) REP(j, 2) {
		int res = 0;
		REP(k, 2) chmax(res, A.a[k][i] + B.a[k][j] + a[u][k]);
		h.a[i][j] = res;
	}
	return h;
}
Node mul2(Node A, Node B) {
	Node h;
	REP(i, 2) REP(j, 2)
		h.a[i][j] = A.a[i][j] + B.a[i][j];
	return h;
}
void add_edge(int u, int v, Node x) {
	if(mp[u].count(v)) {
		mp[u][v] = mul2(mp[u][v], x);
		mp[v][u] = mul2(mp[v][u], rev(x));
	}
	else {
		mp[u][v] = x;
		mp[v][u] = rev(x);
	}
}
void solve() {
	cin >> n >> m;
	REP(_, m) {
		int u, v;
		cin >> u >> v;
		Node h;
		REP(i, 2) REP(j, 2) h.a[i][j] = 0;
		h.a[1][1] = - INF;
		add_edge(u, v, h);
	}
	FOR(i, 1, n) a[i][1] = 1;
	queue<int> q;
	FOR(i, 1, n) if(SZ(mp[i]) <= 2) q.push(i);
	int rt = 1;
	while(! q.empty()) {
		int u = q.front(); q.pop();
		if(SZ(mp[u]) == 1) {
			int v; Node h;
			tie(v, h) = * mp[u].begin();
			REP(i, 2) {
				int res = 0;
				REP(j, 2) chmax(res, h.a[j][i] + a[u][j]);
				a[v][i] += res;
			}
			rt = v;
		}
		if(SZ(mp[u]) == 2) {
			int l, r; Node L, R;
			tie(l, L) = * mp[u].begin();
			tie(r, R) = * prev(mp[u].end());
			add_edge(l, r, mul1(u, L, R));
		}
		for(auto h : mp[u]) {
			int v = FI(h);
			mp[v].erase(u);
			if(SZ(mp[v]) <= 2) q.push(v);
		}
		mp[u].clear();
	}
	cout << max(a[rt][0], a[rt][1]) << endl;
}
```
