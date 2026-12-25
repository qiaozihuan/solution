[前置知识](https://www.luogu.com.cn/article/rqq3g7ih)。

### 思路
这边建议先将[【模板】线段树分治 / 二分图](https://www.luogu.com.cn/problem/P5787)这题做了。

如果你没做也没关系，我们直接看这题。

首先发现 $v\le 10$，此时一个很明显的思路摆在我们眼前。我们从小到达枚举一个值 $k$，然后把所有 $v\le k$ 的边加入图中，那么每个询问的答案就是最早使他们联通的 $k$。考虑怎么处理询问，由于此题还有删边的操作，此时我们可以使用 LCT 来做。但是这样子码量有大，常数还大。考虑其他更简单的做法。

首先将删除转化成每条边只会出现在一段时间内。这样子，我们就可以利用线段树分治的思想将加边的操作弄到线段树上。我们考虑按时间建一棵线段树，然后将所有的边对应到他的时间段在线段树上的节点。此时，我们每个叶子节点就代表某一个时间，并且这个时间存在的所有边就是从根节点到这个叶子节点路径上的所有边。我们又直到，相邻两个叶子节点到根节点的路径，只有从自己到某个祖先的一段不同，这就使得我们可以使用[可撤销并查集](https://www.luogu.com/article/h5e9sdjb)。即每次递归完自己的子树时撤销当前节点的所有加边操作。

最后梳理一边算法流程：先将删边操作变成边只存在一段时间。然后将所有边挂到对应时间的线段树的节点上。最后我们枚举每一个 $v$，使用可撤销并查集从左到右维护每个叶子节点的询问的答案即可。
### 代码
```cpp
#include<bits/stdc++.h>
#define pi make_pair
#define fi first
#define se second

using namespace std;

const int N = 1e5 + 5;

int n, q, fa[N], sz[N], tot, ans[N], cnt;

map <pair <int, int>, int> mp;// 用map处理边存在的区间

struct line {
	int u, v, w;
} s[N];

struct Node {
	int l, r;
	vector <line> v;
} tr[N << 2];

struct Op {
	int op, l, r, w;
} op[N];

#define mid (tr[p].l + tr[p].r >> 1)
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)

void Build(int p, int l, int r) {
	tr[p].l = l, tr[p].r = r;

	if(l == r)
		return;

	Build(ls(p), l, mid);
	Build(rs(p), mid + 1, r);
}

void Push_Date(int p, int l, int r, Op k) {
	if(tr[p].l >= l && tr[p].r <= r)
		return tr[p].v.push_back({k.l, k.r, k.w});// 把边挂在节点上

	if(l > mid)
		Push_Date(rs(p), l, r, k);
	else if(r <= mid)
		Push_Date(ls(p), l, r, k);
	else
		Push_Date(ls(p), l, r, k),
		Push_Date(rs(p), l, r, k);
}

__inline__ bool cmp(line x1, line x2) {
	return x1.w < x2.w;
}

void init(int p) {
	stable_sort(tr[p].v.begin(), tr[p].v.end(), cmp);// 将边按权值排序

	if(tr[p].l == tr[p].r)
		return;

	init(ls(p));
	init(rs(p));
}

int find(int x) {
	return fa[x] == x ? x : find(fa[x]);
}

void hb(int u, int v) {
	u = find(u), v = find(v);

	if(u == v)
		return;

	if(sz[u] < sz[v])// 由于可撤销并查集的特点，我们不能路径压缩，只能按秩合并。
		swap(u, v);

	s[++ tot] = {u, v, sz[v]};
	fa[v] = u;
	sz[u] += sz[v];
}

void Query(int p, int k) {
	int lst = tot;

	for(auto it : tr[p].v)
		if(it.w > k)
			break;
		else
			hb(it.u, it.v);

	if(tr[p].l == tr[p].r) {
		if(op[tr[p].l].op == 2)
			if(ans[op[tr[p].l].w] == -1)
				if(find(op[tr[p].l].l) == find(op[tr[p].l].r))// 如果满足查询的节点联通就更新答案
					ans[op[tr[p].l].w] = k;
		
		return;
	}

	Query(ls(p), k);
	Query(rs(p), k);

	while(tot > lst) {
		fa[s[tot].v] = s[tot].v;
		sz[s[tot].u] -= s[tot].w;
		tot --;
	}
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);

	cin >> n >> q;

	for(int i = 1; i <= n; i ++)
		fa[i] = i, sz[i] = 1;

	for(int i = 1; i <= q; i ++) {
		cin >> op[i].op;

		if(op[i].op == 0)
			cin >> op[i].l >> op[i].r >> op[i].w;
		else if(op[i].op == 1)
			cin >> op[i].l >> op[i].r;
		else
			op[i].w = ++ cnt,
			cin >> op[i].l >> op[i].r;

		if(op[i].l > op[i].r)
			swap(op[i].l, op[i].r);

		op[i].l ++, op[i].r ++;
		mp[pi(op[i].l, op[i].r)] = q;
	}

	for(int i = 1; i <= cnt; i ++)
		ans[i] = -1;

	Build(1, 1, q);

	for(int i = q; i >= 1; i --)
		if(op[i].op == 1)
			mp[pi(op[i].l, op[i].r)] = i - 1;
		else if(op[i].op == 0)
			Push_Date(1, i, mp[pi(op[i].l, op[i].r)], op[i]);

	init(1);

	for(int i = 0; i <= 10; i ++)
		Query(1, i);

	for(int i = 1; i <= cnt; i ++)
		cout << ans[i] << '\n';

	return 0;
}
```
