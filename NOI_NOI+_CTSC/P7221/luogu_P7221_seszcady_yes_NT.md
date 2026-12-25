[P7221](https://www.luogu.com.cn/problem/P7221)

题意：略

考虑什么情况下答案会是正无穷。

如果点 $u$ 有多于一个儿子，记 $fa_u$ 为 $u$ 的父亲，$c_1$ 和 $c_2$ 为其中两个儿子。对于 $u$ 的一次修改，有 $v_u\gets v_{fa_u}+v_{c_1}-v_u$，选中另一个儿子，有 $v_u\gets v_{c_2}-v_{c_1}+v_u$。这意味着，如果一个点有着多于一个值不相同的儿子且这个点不是根节点，一定可以操作到正无穷。

这个还是很麻烦，考虑进一步转化。

把不能改的节点 $1$ 删掉，这样就形成了若干个子树，而且所有子树内的操作都是独立的。

不难发现，即使一个点的儿子权值相同，也可以通过修改其中一个儿子使得操作到正无穷。这意味着有解的前提是儿子都不能修改。如果所有的点都不能通过修改操作改变权值，那自然是有解的。否则，不能到达正无穷意味着**所有叶子节点的父亲相同且深度相同的点的权值相同**。

怎么证明这个东西，考虑到叶节点同父，说明一个点如果有多于一个儿子，则它们都是叶子，这就说明儿子全都是不可以修改的，这就满足了刚才的条件。同时，为了保证不会到达正无穷，深度相同的点的权值应当相同。

梳理一下上面的过程，先将 $1$ 号点的子树分离出来。然后，对于每一个子树。

1. 所有点都不能改动一定有解。
2. 深度相同的点，权值不一样就可以到达正无穷。
3. 叶子节点没有共同父亲就可以到达正无穷。

剩下的都有解。

接下来考虑怎么算答案。根据修改操作，我们将所有深度相同的点的权值按照深度存下来。不难发现单次修改本质上是前后交换差分，将序列的差分按照从大到小的顺序排序，就可以使得最后的结果更大。

**Code：**

```cpp
#define ll long long
const int N = 2e5 + 5;
const ll inf = 1000000000000000;
int n, fa[N];
int head[N], to[N], cnt, nxt[N];
void add(int u, int v) {
	cnt++;
	nxt[cnt] = head[u];
	to[cnt] = v;
	head[u] = cnt;
}
ll a[N], res, val[N], num[N], b[N];
bool flag;//flag是1表示不是inf 
int dep[N], maxdep, lst;
vector<int> vec;
void dfs(int u) {
	vec.push_back(u);
	dep[u] = dep[fa[u]] + 1;
	maxdep = max(maxdep, dep[u]);//以下为步骤2
	if (val[dep[u]] == inf) val[dep[u]] = a[u];
	else if (val[dep[u]] != a[u])
		flag = 0;
	num[dep[u]]++;
	int son = 0;
	for (int i = head[u]; i; i = nxt[i]) {
		int v = to[i];
		dfs(v);
		son++;
	}
	if (son == 0) {//以下为步骤3
		if (lst == -1) lst = fa[u];
		else if (lst != fa[u])
			flag = 0;
	}
}
bool cmp(ll a, ll b) {
	return a > b;
}
void solve() {
	read(n);
	if (n == 0)
		exit(0);
	cnt = 0;
	for (int i = 1; i <= n; ++i)
		head[i] = 0;
	for (int i = 1; i <= n; ++i) {
		read(fa[i]); read(a[i]);
		if (fa[i] != -1) add(fa[i], i);
	}
	res = a[1];
	bool flg = 1;
	for (int _ = 1; _ <= n; ++_)
		val[_] = inf;
	for (int _ = 1; _ <= n; ++_)
		num[_] = 0;
	for (int i = head[1]; i; i = nxt[i]) {
		int u = to[i];
		maxdep = dep[1];
		val[0] = a[1];
		lst = -1;
		vec.clear();
		flag = 1;
		dfs(u); bool fg = 1;//以下为步骤1
		for (int _ = 0; _ < vec.size(); ++_) {
			int v = vec[_];
			if (fa[v] > 1 && a[fa[fa[v]]] + a[v] - a[fa[v]] != a[fa[v]])
				fg = 0;
		}
		flag = flag | fg;
		flg = flg & flag;
		for (int k = 1; k <= maxdep; ++k)
			b[k] = val[k] - val[k - 1];
		sort(b + 1, b + maxdep + 1, cmp);
		for (int k = 1; k <= maxdep; ++k) {
			val[k] = val[k - 1] + b[k];
			res += val[k] * num[k];
		}
		for (int _ = 1; _ <= maxdep; ++_) {
			val[_] = inf;
			num[_] = 0;
		}
	}
	if (flg == 0) {
		printf("+inf\n");
		return;
	}
	printf("%lld\n", res);
}
```
