首先很容易发现的是，一个连通块内只能选一种答案，而且在最优解情况下，我们肯定是选择这个连通块的众数。

因为在手模样例时，以为保证是一个**森林**，所以有了如下想法。

我们考虑一个块内拆掉一条边，对答案的影响。很简单的就是，子树内外可以选择不一样的数了。所以我们先减去原来整个连通块的贡献，然后求出分别子树内外的众数的出现次数，加上即可。

一开始因为有子树内的部分，可以使用线段树合并，但是发现线段树合并无法处理子树外的情况，所以放弃了。考虑到这种出现次数的问题十分的 DSU on Tree，所以我们考虑如何使用 DSU on Tree 解决这题。

> 作者提醒，以下部分为 DSU on Tree 的部分，如果会了请移步至后。

首先是子树内，很简单的就是，我们直接先跑轻儿子，每次跑完轻儿子就清空，最后跑重儿子，重儿子不用清空。跑完重儿子之后，再把轻儿子的子树内加回来。这样子时间复杂度就是 $O(n\log n)$ 的。

然后是子树外的，这一部分也比较经典，因为我们需要存子树外但不包括子树内的信息，所以我们每次先跑重儿子，求答案的同时把重儿子子树内的信息加上。然后处理轻儿子，在进入轻儿子子树之前把子树内的信息先删掉，然后再跑。时间复杂度同样是 $O(n\log n)$ 的。

如果不会加入和删除的话，可以学习一下 [P3709 大爷的字符串题](https://www.luogu.com.cn/problem/P3709) 的非回滚莫队和值域分块做法。这图就是求静态区间众数的出现次数。简单说就是存一下 $t_i$ 表示 $i$ 这个数出现了几次，$cnt_i$ 表示满足 $t_j = i$ 的 $j$ 出现了几次，然后删除的时候特判一下，因为每次修改都只会有至多 $1$ 的变动。

---

这样子我们就会做**森林**的情况了，但是我们发现，题目有可能是一张普通的图，还会有重边和自环，怎么办？不能浪费前面的思路，那就把它转化成**森林**吧。

我们按照边双缩点，这样子就是森林了。值得注意的是，这题会有重边和自环，缩点的时候记得处理。

还有一个点，我们缩点之后暴力修改轻儿子子树时的时间复杂度是和原图上点的数量有关的，所以缩点的点大小初始值应该是该边双内的点的数量，不能直接设成 $1$。~~虽然好像也能过。~~

最后一点提醒，如果一条边的两个点在同一个边双内，那么删除后答案不变，因为连通性不变。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
#define N 100005
#define M 200005
#define rep(u, v) for (int ii = hd[u], v = to[ii]; ii; ii = nxt[ii], v = to[ii])
#define cut(u, v) ((fat[u] == (v) && isb[u]) || (fat[v] == (u) && isb[v]))
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
int n, m, a[N], u, v, col[N], dfn[N], low[N], isb[N], fat[N], ex, edcc, sz[N], dep[N];
int t[N], cnt[N], res, rt[N], tu[N], tv[N], sum[N], ans_son[N], ans_outson[N], son[N], ans;
vector <int> ed[N];
int hd[N], nxt[M], to[M], en;
il void add(int u, int v){nxt[++en] = hd[u], to[en] = v, hd[u] = en;}


void tarjan(int u, int fa){
	dfn[u] = low[u] = ++ex, fat[u] = fa;
	bool flag = 0;
	rep(u, v){
		if (!dfn[v]){
			tarjan(v, u), low[u] = min(low[u], low[v]);
			if (low[v] > dfn[u]) isb[v] = 1;
		}else if (v != fa || flag) low[u] = min(low[u], dfn[v]);
		else if (v == fa) flag = 1;
	}
}void cover(int u, int c){
	sz[c]++, col[u] = c, ed[c].push_back(u);
	rep(u, v) if (!cut(u, v) && !col[v]) cover(v, c);
}
// tarjan 求边双 


il void insert(int u){
	for (int i : ed[u]){
		cnt[t[a[i]]]--, t[a[i]]++, cnt[t[a[i]]]++;
		if (cnt[t[a[i]]] == 1 && res < t[a[i]]) res++;
	}
}
il void del(int u){
	for (int i : ed[u]){
		if (cnt[t[a[i]]] == 1 && res == t[a[i]]) res--;
		cnt[t[a[i]]]--, t[a[i]]--, cnt[t[a[i]]]++;
	}
}
void add_son(int u, int fa){
	insert(u);
	rep(u, v) if (v != fa) add_son(v, u);
}
void del_son(int u, int fa){
	del(u);
	rep(u, v) if (v != fa) del_son(v, u);
}
// DSU 的加点和删点


void dfs_init(int u, int fa, int root){
	rt[u] = root, dep[u] = dep[fa] + 1, insert(u);
	rep(u, v) if (v != fa) dfs_init(v, u, root), sz[u] += sz[v], son[u] = (sz[son[u]] > sz[v] ? son[u] : v);
}// 预处理树 
void dfs_son(int u, int fa, bool light){
	rep(u, v) if (v != fa && v != son[u]) dfs_son(v, u, 1);
	if (son[u]) dfs_son(son[u], u, 0);
	rep(u, v) if (v != fa && v != son[u]) add_son(v, u);
	insert(u), ans_son[u] = res;
	if (light) del_son(u, fa);
}// DSU on Tree 1 -- 子树内 
void dfs_outson(int u, int fa){
	ans_outson[u] = res, insert(u);
	rep(u, v) if (v != fa && v != son[u]) add_son(v, u);
	if (son[u]) dfs_outson(son[u], u);
	rep(u, v) if (v != fa && v != son[u]) del_son(v, u), dfs_outson(v, u);
}// DSU on Tree 2 -- 子树外 


il void G_init(){
	for (int i = 1; i <= n; i++) hd[i] = 0;
	for (int i = 1; i <= en; i++) nxt[i] = to[i] = 0;
	en = 0;
}
il void init(){
	for (int i = 1; i <= n; i++) cnt[t[a[i]]] = 0, t[a[i]] = 0;
	for (int i = 1; i <= n; i++) a[i] = col[i] = dfn[i] = low[i] = isb[i] = fat[i] = sz[i] = dep[i] = 0;
	for (int i = 1; i <= n; i++) rt[i] = tu[i] = tv[i] = sum[i] = ans_son[i] = ans_outson[i] = son[i] = 0, ed[i].clear();
	ex = edcc = res = ans = 0, G_init();
}// 预处理


void solve(){
	n = rd(), m = rd();
	for (int i = 1; i <= n; i++) a[i] = rd();
	for (int i = 1; i <= m; i++) tu[i] = u = rd(), tv[i] = v = rd(), add(u, v), add(v, u);
	
	
	for (int i = 1; i <= n; i++) if (!dfn[i]) tarjan(i, 0);
	for (int i = 1; i <= n; i++) if (!col[i]) cover(i, ++edcc);// 处理边双 
	G_init();
	for (int i = 1; i <= m; i++){
		int u = tu[i], v = tv[i];
		if (col[u] != col[v]) add(col[u], col[v]), add(col[v], col[u]);
	}// 缩点
	for (int i = 1; i <= edcc; i++) if (!rt[i]) dfs_init(i, 0, i), sum[i] = res, ans += sum[i], del_son(i, 0);// 预处理树 
	for (int i = 1; i <= edcc; i++) if (rt[i] == i) dfs_son(i, 0, 1);// DSU on Tree 1 
	for (int i = 1; i <= edcc; i++) if (rt[i] == i) dfs_outson(i, 0), del_son(i, 0);// DSU on Tree 2
	
	
	for (int i = 1; i <= m; i++){
		u = tu[i], v = tv[i];
		if (col[u] == col[v]) printf ("%d", ans);
		else{
			u = col[u], v = col[v];
			if (dep[u] > dep[v]) swap(u, v);
			printf ("%d", ans - sum[rt[v]] + ans_son[v] + ans_outson[v]);
		}putchar(i == m ? '\n' : ' ');
	}
	
	init();
}
int main(){
	for (int T = rd(); T--;) solve();
	return 0;
}
```
