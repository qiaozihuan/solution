显然地，查询树上两点路径上的信息，这题需要用到树链剖分与线段树维护。

但是，我们很快就会遇到一个棘手的问题：如何合并两端区间的信息？

一个直观的想法是，以每个区间第一个数为起始点，算出这几个区间贡献后相加。可真的是这样吗？我们看一个例子：$10110\ 01001001\ 1$

这样计算之后，我们算出来第一段的贡献是 $2$，剩下一个 $1$ 第二段的贡献为 $2$，剩下一个 $0$，第三段无贡献，剩下一个 $1$。将剩下的 $1$ 与 $0$ 融合，总贡献是 $6$。但是，我们合并过后算出来的正确贡献为 $7$，这是为什么呢？

仔细思考，我们可以发现，我们这么做，相当于小浣熊提着空篮子从每个区间的起点开始走。而实际上，小浣熊的篮子在一开始是可能并不是空的！

但是，我们并不知道在走这一段之前，小浣熊的篮子的状态怎么办？容易发现，篮子状态只可能有以下几种：
* 空的；
* 有一个 $0$；
* 有一个 $1$；
* 有两个 $0$；
* 有两个 $1$。

（为什么没有一个 $0$ 一个 $1$ 的情况呢？因为这种情况下小浣熊会将它们合成吃掉。）

因此，我们可以用线段树维护每种状态下，每段区间的贡献已及走过每段区间之后篮子的状态。

但这道题到这里就结束了吗？

事实上，我们还有两个地方需要注意：

一是，在查询的时候，我们并不知道篮子的状态，因此不可以直接查询出贡献。我们可以建一个 vector，将要用到的线段树上的点都存入 vector 中，等查询完路径时一并处理。

二是，在处理树上路径时，我们会遇到下图所示的情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/4ub5mnyr.png)

图中，箭头表示小浣熊走的方向，我们会发现，在 $x$ 所在的链上，访问顺序与 dfs 序相反；而在 $y$ 所在的链上，访问顺序与 dfs 相同，所以，我们需要分类处理。

在 $x$ 所在的链上，我们之前用线段树维护的信息正好是颠倒的，因此，我们还需要用线段树维护一个反过来的情况，查询后，将返回的序列翻转进行处理。

而在 $y$ 所在的链上，我们发现无法确定篮子的状态，所以将所有询问返回的点再加入另一个 vector，最后一并处理。

Talk is cheap.Let me show u the code.

```cpp
#include<bits/stdc++.h>
#define ll long long
#define rll register ll
#define F(i, a, b) for(rll i = a; i <= b; i++)
#define Fdn(i, a, b) for(rll i = a; i >= b; i--)
#define int ll
#define pii pair<int, int>

using namespace std;

const int inf = 0x3f3f3f3f,mod = 1e9 + 7;
const int maxn = 1e5 + 7;

int n, _;
vector<int> G[maxn];
vector<int> ops, yousa;
int num[maxn];
int dfn[maxn], top[maxn], fa[maxn], siz[maxn], hson[maxn], rnk[maxn], dep[maxn], dfn_clock;
int Tree[5][maxn << 2], Left[5][maxn << 2];
int _Tree[5][maxn << 2], _Left[5][maxn << 2];
// 0:empty; 1:0; 2:1; 3:00; 4:11;

inline void dfs1(int u, int f) {
	fa[u] = f, dep[u] = dep[f] + 1, siz[u] = 1, hson[u] = -1;
	for(int v : G[u]) {
		if(v == f) continue;
		dfs1(v, u);
		siz[u] += siz[v];
		if(hson[u] == -1 || siz[v] > siz[hson[u]]) hson[u] = v;
	}
}

inline void dfs2(int u, int tp) {
	top[u] = tp, dfn[u] = ++dfn_clock, rnk[dfn_clock] = u;
	if(hson[u] != -1) dfs2(hson[u], tp);
	for(int v : G[u]) 
		if(v != fa[u] && v != hson[u])
			dfs2(v, v);
}

inline void PushUp(int p) {
	F(i, 0, 4) 
		Tree[i][p] = Tree[i][p << 1] + Tree[Left[i][p << 1]][p << 1 | 1],
		Left[i][p] = Left[Left[i][p << 1]][p << 1 | 1];
	F(i, 0, 4)
		_Tree[i][p] = _Tree[i][p << 1 | 1] + _Tree[_Left[i][p << 1 | 1]][p << 1],
		_Left[i][p] = _Left[_Left[i][p << 1 | 1]][p << 1];
}

inline void calc(int k, int l) { //对于长度为 1 的区间，根据 num[k] 进行处理
	Left[0][l] = (num[k] == 0 ? 1 : 2);
	Tree[1][l] = (num[k] == 0 ? 0 : 1), Left[1][l] = (num[k] == 0 ? 3 : 0);
	Tree[2][l] = (num[k] == 0 ? 1 : 0), Left[2][l] = (num[k] == 0 ? 0 : 4);
	Tree[3][l] = (num[k] == 0 ? 0 : 1), Left[3][l] = (num[k] == 0 ? 3 : 1);
	Tree[4][l] = (num[k] == 0 ? 1 : 0), Left[4][l] = (num[k] == 0 ? 2 : 4);
	F(i, 0, 4)
		_Tree[i][l] = Tree[i][l], _Left[i][l] = Left[i][l];
}

inline void Build(int p, int l, int r) {
	if(l == r) {
		int k = rnk[l];
		calc(k, p);
		return ;
	}
	int mid = (l + r) >> 1;
	Build(p << 1, l, mid), Build(p << 1 | 1, mid + 1, r);
	PushUp(p);
}

inline void Modify(int p, int l, int r, int k) {
	if(l == r && l == k) {
		int kkk = rnk[l];
		num[kkk] ^= 1;
		calc(kkk, p);
		return ;
	}
	int mid = (l + r) >> 1;
	if(k <= mid) Modify(p << 1, l, mid, k);
	else Modify(p << 1 | 1, mid + 1, r, k);
	PushUp(p);
}

inline void Query(int p, int l, int r, int s, int t) {
	if(s <= l && r <= t) 
		return ops.push_back(p), void();
	int mid = (l + r) >> 1;
	if(s <= mid) Query(p << 1, l, mid, s, t);
	if(mid < t) Query(p << 1 | 1, mid + 1, r, s, t);
}

inline int QueryPath(int x, int y) {
	int tot = 0, lst = 0; yousa.clear();
	while(top[x] != top[y]) {
		if(dep[top[x]] < dep[top[y]]) {
			ops.clear();
			Query(1, 1, n, dfn[top[y]], dfn[y]);
			yousa.insert(yousa.begin(), ops.begin(), ops.end());
			y = fa[top[y]];
		} else {
			ops.clear();
			Query(1, 1, n, dfn[top[x]], dfn[x]);
			reverse(ops.begin(), ops.end());
			for(int i : ops)
				tot += _Tree[lst][i], lst = _Left[lst][i];
			x = fa[top[x]];
		}
	}
	if(dep[x] < dep[y]) {
		ops.clear();
		Query(1, 1, n, dfn[x], dfn[y]);
		yousa.insert(yousa.begin(), ops.begin(), ops.end());
	} else {
		ops.clear();
		Query(1, 1, n, dfn[y], dfn[x]);
		reverse(ops.begin(), ops.end());
		for(int i : ops)
			tot += _Tree[lst][i], lst = _Left[lst][i];
	}
	for(int i : yousa)
		tot += Tree[lst][i], lst = Left[lst][i];
	return tot;
	
}
 
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);

	cin >> n >> _;
	F(i, 1, n) cin >> num[i];
	F(i, 1, n - 1) {
		int u, v; cin >> u >> v;
		G[u].push_back(v);
	}
	dfs1(1, 0);
	dfs2(1, 1);
	Build(1, 1, n);
	while(_--) {
		int op, u, v; cin >> op >> u;
		if(op == 1) Modify(1, 1, n, dfn[u]);
		else {
			cin >> v;
			cout << QueryPath(u, v) << '\n';
		}
	}

	return 0;
}
```
