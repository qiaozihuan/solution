### 引流：提到了优化空间

---

约定：为了方便，以下将父母和儿子反转了（fa 存所有儿子，ls 和 rs 存父亲母亲，同时，“后代”“祖先”同样反转），可以理解为一颗“二叉有向图”。

题目就是一个递推式。
$$f_{u,v}=\frac{f_{ls_{u},v}+f_{rs_{u},v}}{2}$$
$f_{u,v}$ 表示 u 和 v 的基因相似度。

我选择了记忆化搜索。

肯定是从祖先往后代搜，不然就越搜越远。

每推一步就特判，若 v 变为了当前 u 的祖先就 swap。

预处理把 0 和 1 都处理好，搜索时会方便一点。
- $f_{u, u} = 1$
- 若 u 和 v 都没有子节点，即都推不动，$f_{u, v} = 0 (u \neq v)$

排一个 topo，随后按 topo 序搜，时刻保证 u 是 v 的祖先就可以啦。

由于递推式涉及到除以 2，因此会出现 n 位小数，需要高精度。

---

我的高精度空间开到 $2n^{3}$ 被卡了 qwq。

怎么办呢......

我 oi 生涯第一次使用了 short。

```cpp
int n, m, Q, ls[N], rs[N], cd[N], h[N], tot, ord[N], vis[N][N];
vector<int> fa[N];

queue<int> q;
void topo() {
	for (int i = 1; i <= n; ++i)
		if (!cd[i]) q.push(i);
	while (!q.empty()) {
		int u = q.front(); q.pop();
		h[++tot] = u;
		ord[u] = tot;
		for (int Fa : fa[u])
			if (!--cd[Fa]) q.push(Fa);
	}
}

Double dfs(int s, int t) {
	if (vis[s][t]) return f[s][t];
	if (ord[s] < ord[t]) swap(s, t);
	vis[s][t] = vis[t][s] = 1;
	f[s][t] = f[t][s] = (dfs(ls[s], t)+dfs(rs[s], t))/2;
	return f[s][t];
}

signed main() {
	cin >> n >> m;
	for (int i = 1; i <= m; ++i) {
		int u; cin >> u;
		cin >> ls[u] >> rs[u];
		fa[ls[u]].push_back(u);
		fa[rs[u]].push_back(u);
		cd[u] = 2;
	}
	for (int s = 1; s <= n; ++s)
		for (int t = 1; t <= n; ++t) {
			if (s == t) f[s][t].pre[1] = 1, vis[s][t] = 1;
			else if (!cd[s] && !cd[t]) vis[s][t] = 1;
		}
	topo();
	cin >> Q;
	while (Q--) {
		int s, t; cin >> s >> t;
		dfs(s, t).print();
	}
	return 0;
}
```

鉴于我的高精度调了很久，还是把板子给你们吧。

```cpp
struct Double {
	int szp, szs;
	short pre[N], suf[N];
	Double () {
		memset(pre, 0, sizeof pre);
		memset(suf, 0, sizeof suf);
		szp = 1, szs = 0;
	}
	void chgsz() {
		for (int i = 300; i; --i)
			if (pre[i] || i == 1) {
				szp = i;
				break;
			}
		for (int i = 300; i; --i)
			if (suf[i]) {
				szs = i;
				break;
			}
	}
	friend Double operator +(Double a, Double b) {
		Double res;
		int szp = max(a.szp, b.szp);
		int szs = max(a.szs, b.szs);
		for (int i = szs; i >= 1; --i)
			res.suf[i] += a.suf[i]+b.suf[i];
		for (int i = 1; i <= szp; ++i)
			res.pre[i] += a.pre[i]+b.pre[i];
		for (int i = szs; i > 1; --i) {
			res.suf[i-1] += res.suf[i]/10;
			res.suf[i] %= 10;
		}
		res.pre[1] += res.suf[1]/10;
		res.suf[1] %= 10;
		for (int i = 1; i <= szp; ++i) {
			res.pre[i+1] += res.pre[i]/10;
			res.pre[i] %= 10;
		}
		res.chgsz();
		return res;
	}
	friend Double operator /(Double a, int b) {
		Double res;
		int now = 0;
		for (int i = a.szp; i >= 1; --i) {
			now = now*10+a.pre[i];
			res.pre[i] = now/b;
			now %= b;
		}
		for (int i = 1; i <= a.szs; ++i) {
			now = now*10+a.suf[i];
			res.suf[i] = now/b;
			now %= b;
		}
		for (int i = a.szs+1; now; ++i) {
			now = now*10;
			res.suf[i] = now/b;
			now %= b;
		}
		res.chgsz();
		return res;
	}
	friend Double operator *(Double a, int b) {
		Double res;
		for (int i = a.szs; i >= 1; --i)
			res.suf[i] += a.suf[i]*b;
		for (int i = 1; i <= a.szp; ++i)
			res.pre[i] += a.pre[i]*b;
		for (int i = a.szs; i > 1; --i) {
			res.suf[i-1] += res.suf[i]/10;
			res.suf[i] %= 10;
		}
		res.pre[1] += res.suf[1]/10;
		res.suf[1] %= 10;
		for (int i = 1; i <= a.szp; ++i) {
			res.pre[i+1] += res.pre[i]/10;
			res.pre[i] %= 10;
		}
		res.chgsz();
		return res;
	}
	void print() {
		Double now = *this;
		Double res = now*100;
		for (int i = res.szp; i >= 1; --i)
			cout << res.pre[i];
		if (res.szs) cout << ".";
		for (int i = 1; i <= res.szs; ++i)
			cout << res.suf[i];
		cout << "%" << endl;
	}
}f[N][N];
```
