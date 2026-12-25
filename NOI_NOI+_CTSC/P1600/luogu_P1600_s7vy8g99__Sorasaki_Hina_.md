提供一种题解区没有且思路非常简单的做法，个人认为十分好想。

没有用到任何数据结构，只需要用到树剖（~~个人认为树剖不是数据结构~~）。

### sol

考虑一个玩家 $i$（路径为 $s_i\to \operatorname{lca} \to t_i$）和一个观察员 $u$ 满足什么条件时，玩家 $i$ 能对 $u$ 产生贡献：

- 在 $s_i\to \operatorname{lca}$ 的上行路中，如果 $dep_{s_i}=dep_u+w_u$，那么能产生贡献；
- 在 $\operatorname{lca} \to t_i$ 的下行路中，如果 $len-dep_{t_i}=w_u-dep_u$（其中 $len$ 为路径长度），那么能产生贡献。

以上行路为例，实际上我们需要做的事情就是在一条不弯折的路径上，把所有满足 $dep_{s_i}=dep_u+w_u$ 的点 $u$ 的计数器 $cnt \gets cnt + 1$。

然后树剖可以把这条不弯折路径拆分成 $O(\log n)$ 条 $\operatorname{dfn}$ 序连续的路径，相当于在一个 $\operatorname{dfn}$ 区间里，要把满足 $dep_{s_i}=dep_u+w_u$ 的所有 $u$ 的计数器 $+1$，这就是我们转化出来的**子问题**。

接下来就是这个做法最精妙的地方（还是以上行路为例）：

考虑把每个点转化成 $(dep_u+w_u,\operatorname{dfn}_u)$ 的 `pair` 序列 $b$ 并排序，这样序列 $b$ 在第一关键字相同的时候，还能保证第二关键字 $\operatorname{dfn}$ 是单调递增的。

于是问题转化成对符合下面限制的点的计数器 $+1$：

1. $dep_{s_i}=dep_u+w_u$，这可以通过第一关键字二分出一个区间 $[L_1,R_1]$；
2. $\operatorname{dfn}_u\in[l,r]$（其中 $[l,r]$ 对应树剖拆分出来的 $\operatorname{dfn}$ 连续区间），这可以进一步从 $[L_1,R_1]$ 中通过第二关键字二分出最终区间 $[L_2,R_2]$。

我们要做的就是对下标在 $[L_2,R_2]$ 内的 $b$ 数组元素的计数器 $+1$，显然只需要差分打标记即可。最后只需要对差分数组做前缀和，并且由于 $b$ 中记录了 $\operatorname{dfn}$，直接将其填回答案数组 `ans` 即可。

对于下行路的处理同理。

另外，这个思路也不用考虑 $\operatorname{lca}$ 算重的问题。注意到树剖找 $\operatorname{lca}$ 时 `while` 循环的停止条件和跳重链的方式：当执行 $u\gets fa_{top_u}$ 触发了 $top_u=top_v$ 而停止循环时，此时是没有在 `while` 里处理 $\operatorname{lca}$ 的，所以 $\operatorname{lca}$ 都是在循环外面被唯一处理一次，不需要考虑 $\operatorname{dfn}$ 区间 $+1$ 或 $-1$ 的边界情况。

时间复杂度 $O((n+m)\log^2 n)$。代码也不难写，直接利用 `pair` 自带的比较 `lower_bound` 和 `upper_bound` 二分即可。

### code

```cpp
#define re register
#define fi const int&
const int N = 3e5 + 2 ;
int n,m ;
int w[N],ans[N] ;
vector<int> t[N] ;
int fa[N],dep[N],siz[N],son[N],dfn[N],rnk[N],top[N],tot ;
pair<int,int> b1[N],b2[N] ;
int d1[N],d2[N] ;
inline void dfs1 (fi u,fi f) {
	fa[u] = f,dep[u] = dep[f] + 1,siz[u] = 1 ;
	for (re int v : t[u]) if (v != f) {dfs1(v,u),siz[u] += siz[v] ;if (!son[u] || siz[son[u]] < siz[v]) son[u] = v ;}
}
inline void dfs2 (fi u,fi tp) {
	top[u] = tp,dfn[u] = ++tot,rnk[tot] = u ;
	if (son[u]) dfs2(son[u],tp) ;
	for (re int v : t[u]) if (v != fa[u] && v != son[u]) dfs2(v,v) ;
}
inline void upd (fi l,fi r,fi val,pair<int,int> *b,int *d) {
	if (l > r) return ;
	re int L = lower_bound(b + 1,b + 1 + n,make_pair(val,l)) - b ;
	re int R = upper_bound(b + 1,b + 1 + n,make_pair(val,r)) - b ;
	++d[L],--d[R] ;
}
inline int LCA (int u,int v) {
	while (top[u] != top[v]) {
		if (dep[top[u]] < dep[top[v]]) swap(u,v) ;
		u = fa[top[u]] ;
	}
	if (dep[u] < dep[v]) swap(u,v) ;
	return v ;
}
inline void work (int u,int v,fi len) {
	re int s = dep[u],t = len - dep[v] ;
	while (top[u] != top[v]) {
		if (dep[top[u]] > dep[top[v]]) upd(dfn[top[u]],dfn[u],s,b1,d1),u = fa[top[u]] ;
		else upd(dfn[top[v]],dfn[v],t,b2,d2),v = fa[top[v]] ;
	}
	if (dep[u] >= dep[v]) upd(dfn[v],dfn[u],s,b1,d1) ;
	else upd(dfn[u],dfn[v],t,b2,d2) ;
}
inline void solve () {
	read(n,m) ;
	for (re int i = 2,u,v ; i <= n ; ++i) read(u,v),t[u].push_back(v),t[v].push_back(u) ;
	dfs1(1,0),dfs2(1,1) ;
	for (re int i = 1 ; i <= n ; ++i) {
		read(w[i]) ;
		b1[i] = {w[i] + dep[i],dfn[i]} ;
		b2[i] = {w[i] - dep[i],dfn[i]} ;
	}
	sort(b1 + 1,b1 + 1 + n),sort(b2 + 1,b2 + 1 + n) ;
	while (m--) {
		re int u,v,lca ;
		read(u,v),lca = LCA(u,v),work(u,v,dep[u] + dep[v] - 2 * dep[lca]) ;
	}
	for (re int i = 1 ; i <= n ; ++i) {
		d1[i] += d1[i - 1],d2[i] += d2[i - 1] ;
		ans[rnk[b1[i].second]] += d1[i] ;
		ans[rnk[b2[i].second]] += d2[i] ;
	}
	for (re int i = 1 ; i <= n ; ++i) write(ans[i],' ') ;
}
int main () {
	solve() ;
	return 0 ;
}
```
