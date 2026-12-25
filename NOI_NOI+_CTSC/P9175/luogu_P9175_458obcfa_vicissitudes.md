# 前置知识
二分答案，主席树，倍增。

以此题解纪念我学了一晚上的可持久化数据结构。

# 思路
~~思路就是暴力思路。~~

我们先把从 $a$ 到 $b$ 的路径全部拎出来，二分一个最低速度 $mid$，如果这条边的初始速度 $v$ 小于最低速度 $mid$，那么我们就要花费这条边的费用 $c$ 升级。如果升级后的速度 $s$ 还是小于最低速度 $mid$，那么答案不合法。

方便起见，我们可以把答案上界取为这些边 $s$ 的最小值。

那么我们的花费就是这些边中初始速度 $v$ 小于答案 $mid$ 的费用 $c$ 之和。

最后判断一个答案的总花费是否小于 $e$ 就行。

# 实现
问题是怎么把边找出来呢？

暴力肯定是找 $lca$ 然后一个一个跳所有边。

考虑优化找边的过程，为了方便，先把边的值变到点上去。

我们要执行以下操作：

* 找 $a$ 到 $b$ 上的最小 $s$。

* 找到 $a$ 到 $b$ 上的所有点。

* 求出这些点中 $v$ 小于 $mid$ 的 $c$ 之和。

对于第一个问题，我们可以在倍增求 $lca$ 时一起求出来，类似与 $st$ 表。

对于第二个问题，我们可以考虑将 $a$ 和 $b$ 到根节点的所有点存下来。记 $a$ 到根节点的所有点的答案为 $cost(a)$,可以发现最后的答案就是 $cost(a) + cost(b) - 2 \times cost(lca(a, b))$。

如果是开数组的话，空间会爆。

可以考虑主席树的思想，节省空间。

对于最后一个就是线段树的基本操作了，这里的主席树是权值线段树。

注意：这里的 $s$ 很大，用主席树要离散化。

# 参考
## 倍增求lca以及路径上s最小值
```cpp
void bfs() {
	queue<int> q;
	q.push(1);
	dep[1] = 1;
	memset(st, 0x3f, sizeof st);
	while(q.size()) {
		int t = q.front(); q.pop();
		for(node to : vec[t]) {
			int v = to.to;
			if(dep[v]) continue;
			dep[v] = dep[t] + 1;
			fa[v][0] = t;
			val[v] = {to.v, to.c, to.s};
			st[v][0] = val[v].s;
			update(rt[v], rt[t], 1, cnt, val[v].v, val[v].c);
			for(int i = 1; i < 20; i ++) {
				fa[v][i] = fa[fa[v][i - 1]][i - 1];
				st[v][i] = min(st[v][i - 1], st[fa[v][i - 1]][i - 1]);
			}			
			q.push(v);
		}
	}
}

ll lca(ll a, ll b, ll &s) {
	if(dep[a] < dep[b]) swap(a, b);
	for(int i = 19; i >= 0; i --) {
		if(dep[fa[a][i]] >= dep[b]) {
			s = min(s, st[a][i]);
			a = fa[a][i];
		}
	}
	if(a == b) return a;
	for(int i = 19; i >= 0; i --) {
		if(fa[a][i] != fa[b][i]) {
			s = min(s, st[a][i]);
			s = min(s, st[b][i]);
			a = fa[a][i];
			b = fa[b][i];
		}
	} 
	s = min(s, st[a][0]);
	s = min(s, st[b][0]);
	return fa[a][0];
}
```

## 主席树的建树，插入，查询
```cpp
void build(ll &u, ll l, ll r) {
	if(!u) u = ++ tot;
	ll mid = l + r >> 1;
	if(l < r) {
		build(tr[u].l, l, mid);
		build(tr[u].r, mid + 1, r);
	} 
}
void update(ll &u, ll v, ll l, ll r, ll x, ll c) {
	if(!u) u = ++ tot;
	tr[u] = tr[v], tr[u].val = tr[v].val + c;
	if(l < r) {
		ll mid = l + r >> 1;
		if(x <= mid) update(tr[u].l = 0, tr[v].l, l, mid, x, c);
		else update(tr[u].r = 0, tr[v].r, mid + 1, r, x, c);
	}
}
ll query(ll u, ll l, ll r, ll ql, ll qr) {
	if(ql <= l && r <= qr) return tr[u].val;
	ll mid = l + r >> 1;
	ll ans = 0;
	if(mid >= ql) ans += query(tr[u].l, l, mid, ql, qr);
	if(mid < qr) ans += query(tr[u].r, mid + 1, r, ql, qr);
	return ans; 
}
```
## 二分的check
```cpp
bool check(ll a, ll b, ll p, ll mid, ll c) {
	ll d1 = query(rt[a], 1, cnt, 1, mid - 1);
	ll d2 = query(rt[b], 1, cnt, 1, mid - 1);
	ll d3 = query(rt[p], 1, cnt, 1, mid - 1);
	return d1 - d3 + d2 - d3 <= c;
}
```
主函数就不放了。
