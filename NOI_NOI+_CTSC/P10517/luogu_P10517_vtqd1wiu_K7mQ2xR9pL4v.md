无向图连通问题一类的问题，考虑建出圆方树。

显然原问题等价于求总点数减去符合条件的点个数，也就是不符合条件的点集大小。

不妨称 $a_i=1$ 的 $i$ 为关键点，原问题相当于是求关键点组成的虚树的点权和（圆点为 $1$，方点为 $0$）。

这其实就是 [P3320 [SDOI2015] 寻宝游戏](https://www.luogu.com.cn/problem/P3320)。

有结论，dfn 序相邻点路径边权之和的等于虚树的边权和的两倍（此时认为 $p_1$ 和 $p_m$ 相邻）。直接把边权看作儿子的点权就好了，最后要加入一个 LCA 的点权，因为他到父亲的边没被求到。

直接用 `set` 维护 dfn 序的加入与删除，细节不多的。怎么其他题解写了一坨。

复杂度 $O(n \log n)$。

```cpp
const int N = 2e5 + 19;
vector<int> e[N], G[N];
int n, m, q, dep[N], dis[N], f[20][N], dfn[N], low[N], stk[N], top, cnt, P;
void tarjan(int u) {
	stk[++top]=u; dfn[u]=low[u]=++cnt;
	for (int v:e[u]) {
		if (!dfn[v]) {
			tarjan(v);
			smin(low[u], low[v]);
			if (low[v]==dfn[u]) {
				++P; G[P].eb(u); G[u].eb(P);
				do {
					G[P].eb(stk[top]);
					G[stk[top]].eb(P);
				} while (stk[top--] != v);
			}
		} else smin(low[u], dfn[v]);
	}
} void dfs(int u,int fa=0) { dfn[u]=++cnt;
	dep[u]=dep[fa]+1; dis[u]=dis[fa]+(u<=n);
	f[0][u]=fa; for (int i=1;i<20;++i) f[i][u]=f[i-1][f[i-1][u]];
	for (int v:G[u]) if (v^fa) {
		dfs(v,u);
	}
} int LCA(int u,int v) {
	if (dep[v]<dep[u]) swap(u,v);
	for (int s=dep[v]-dep[u],i=0;i<20;++i) if (s>>i&1) v=f[i][v];
	if (u==v) return u;
	for (int i=19;~i;--i) if (f[i][u]!=f[i][v]) u=f[i][u],v=f[i][v];
	return f[0][u];
} int a[N],ans; set<int,decltype([](int a, int b) { return dfn[a] < dfn[b]; })> st;
int dist(int u,int v) {
	return dis[u]+dis[v]-2*dis[LCA(u,v)];
} int solve(int u,int op) {
	if (op==1) st.insert(u);
	auto it=st.lower_bound(u);
	auto pre=it,nxt=it;
	if (it==st.begin()) pre=(--st.end());
	else --pre;
	if (it==(--st.end())) nxt=st.begin();
	else ++nxt;
	ans+=op*(dist(*pre,*it)+dist(*it,*nxt)-dist(*pre,*nxt));
	if (op==-1) st.erase(u);
	if (st.size()==0) return 0;
	return ans/2+(LCA(*st.begin(),*st.rbegin())<=n);
}
signed main() {
	read(n,m,q); P=n;
	for (int i=1,u,v;i<=m;++i) {
		read(u,v); e[u].eb(v); e[v].eb(u);
	} tarjan(1); cnt=0; dfs(1);
	while (q--) {
		int u=read();
		a[u]^=1;
		write(n-solve(u,a[u]?1:-1));
	}
	return 0;
}
```
