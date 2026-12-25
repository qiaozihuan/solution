+ 关键词：树上状压 DP。

首先把原树拎起来，于是你获得了很多在树上随便连接两个点的带权边。

直接求使得图中不存在偶环需要删的边权之和似乎有点难搞啊，不如反过来，求最多能加多少边权使得图中不存在偶环。

首先如果一条带权边连接的两个点距离为奇数，那这条边加上就会出偶环，肯定得删掉，于是不管它。

然后就要求剩下的边形成的奇环互不相交，也就是没有任何一条边被多个奇环经过，否则就会出偶环。

这怎么搞啊。发现还有个条件没用：每个点度数不超过 $10$。

考虑把每个带权边拿到两点的 LCA 上处理，然后状压每个点还有哪些边没有被奇环经过。设 $dp_{i,S}$ 为点 $i$ 的出边集合状态 $S$ 还没有被奇环经过时，$i$ 子树内对答案产生的贡献。

那么初值为 $dp_{u,S}=\sum\limits_{v\in son(u),v\notin S}dp_{v,0}$。

转移时，枚举所有 LCA 为点 $u$ 的带权边。考虑这条边被选中时能给 $u$ 的答案带来多少贡献。设其为 $res$，带权边两端为 $x,y$。

则首先 $res$ 要加上 $dp_{x,0}+dp_{y,0}$。然后对于 $x,y$ 间的路径 $path(x,y)$，$res$ 要加上 $\sum\limits_{c\in path(x,y)c\neq u}dp_{fa_c,2^{num_c}}$，其中 $fa_c$ 为 $c$ 的父亲，$num_c$ 为从 $c$ 的父亲到 $c$ 经过的父亲的出边的编号。根据定义不难理解。

这个过程就是求在选了这条带权边的情况下，这一条路径上还能再加的贡献。然后用这个算出来的 $res$ 把 $dp_{u,S}$ 一路往下转移即可。

最后答案是 $\sum C-dp_{1,0}$。

```cpp
int n,m,a[W],b[W],c[W];
int fa[N][12],dep[N];
int dp[N][1<<10],cnt[N],tnc[N];
vector<int> e[N],me[N];
vector<pair<pii,int> > ee;
void dfs(int p,int f) {
	fa[p][0]=f,dep[p]=dep[f]+1;
	for (int i=1;i<=10;i++) fa[p][i]=fa[fa[p][i-1]][i-1];
	for (int i:e[p]) if (i!=f) dfs(i,p);
}
int lca(int x,int y) {
	if (dep[x]<dep[y]) swap(x,y);
	for (int i=10;~i;i--) if (dep[x]-dep[y]>=1<<i) x=fa[x][i];
	if (x==y) return x;
	for (int i=10;~i;i--) if (fa[x][i]!=fa[y][i]) x=fa[x][i],y=fa[y][i];
	return fa[x][0];
}
void cal(int p,int f) {
	int tmp=0;
	for (int i:e[p]) if (i!=f) cal(i,p),cnt[i]=tmp++,tnc[i]=1<<cnt[i];
	for (int i=0;i<1<<tmp;i++) for (int j:e[p]) if (j!=f&&i>>cnt[j]&1^1) dp[p][i]+=dp[j][0];
	for (int i:me[p]) {
		int x=a[i],y=b[i],z=c[i];
		if (x!=p) {
			z+=dp[x][0];
			while (fa[x][0]!=p) z+=dp[fa[x][0]][tnc[x]],x=fa[x][0];
		}
		if (y!=p) {
			z+=dp[y][0];
			while (fa[y][0]!=p) z+=dp[fa[y][0]][tnc[y]],y=fa[y][0];
		}
		for (int j=0;j<1<<tmp;j++) if ((x==p||j>>cnt[x]&1^1)&&(y==p||j>>cnt[y]&1^1))
			dp[p][j]=max(dp[p][j],dp[p][j|tnc[x]|tnc[y]]+z);
	}
}
void mian() {
	scanf("%d%d",&n,&m);
	for (int i=1,x,y,z;i<=m;i++) {
		scanf("%d%d%d",&x,&y,&z);
		if (!z) e[x].pb(y),e[y].pb(x);
		else ee.pb({{x,y},z});
	}
	dfs(1,0);
	for (int i=0;i<m-n+1;i++) {
		a[i]=ee[i].first.first,b[i]=ee[i].first.second,c[i]=ee[i].second;
		if (dep[a[i]]+dep[b[i]]&1^1) me[lca(a[i],b[i])].pb(i);
	}
	cal(1,0);
	cout<<accumulate(c,c+m-n+1,0)-dp[1][0];
}
```
