集训 T2，发题解纪念一下爆零。

大致题意：给定 $n$ 个点 $m$ 条边的无向图，求一个长度至少为 $4$ 的环，使得点集导出子图只含该环。

$n\leq10^3,m\leq10^5$。

对于导出子图的限制要求**环是极小的**，即点集不能构成更小的环。找环显然只需在 dfs 搜索树上找到 $u$ 的返祖边 $(u,v)$ 中 $v$ **最深的那条**，以 $(u,v)$ 和树上路径 $u\rightarrow v$ 就能构成环。

找最深的返祖边是因为最深的可能使得更浅的不合法。但是随便找一个也能通过这题？可能是数据过水，也有可能是我犯糖了。

回到题目，现在问题**转换为去除三元环**。

考虑图重构，将原图中的无向边拆成两条有向边作为新图中的点：新图中 $(u,v)$ 向 $(v,w)$ 连边，代表原图从 $u$ 经过 $v$ 到达 $w$。

同时将有向三元环 $(u,v,w)$ 的边 $(u,v),(v,w),(w,u)$ 对应点之间的边删去。因为经过了 $u,v,w$，必然存在三元环 $(u,v,w)$。

原图中长度大于 $3$ 的环依然会对应出现在新图中。因此在新图中用 dfs 找到环，并找出原图中对应路径即可。

时间复杂度 $O(nm)$，瓶颈在图重构。

```cpp
void dfs(int u,int f){
	vst[u]=1;
	fa[u]=f;
	dpt[u]=dpt[f]+1;
	int vec=-1;
	for(int i=0;i<g[u].size();++i){
		int v=g[u][i];if(v==f)continue;
		if(vst[v]&&(vec==-1||dpt[vec]<dpt[v]))vec=v;
	}
	if(vec!=-1){
		for(int w=u;;w=fa[w]){
			printf("%d ",ev[w]);
			if(vec==w)exit(0);
		}
	}
	for(int i=0;i<g[u].size();++i){
		int v=g[u][i];if(v==f)continue;
		if(!dpt[v])dfs(v,u);
	}
	vst[u]=0;
}

for(int i=1;i<=m;++i){
    int u,v;
    scanf("%d%d",&u,&v);
    ed[v].push_back({u,++cnt});
    ev[cnt]=u,eu[cnt]=v;
    ed[u].push_back({v,++cnt});
    ev[cnt]=v,eu[cnt]=u; 
    e[u][v]=e[v][u]=1;
}
for(int v=1;v<=n;++v){
	for(int i=0;i<ed[v].size();++i){
		for(int j=0;j<ed[v].size();++j){
			if(i==j)continue;
			int u=ed[v][i].first; //v->u
			int w=ed[v][j].first; //v->w
			int idx1=ed[v][i].second;
			int idx2=ed[v][j].second;
			if(!e[u][w]){
				g[idx1^1].push_back(idx2); //(u,v)->(v,w)
				g[idx2^1].push_back(idx1); //(w,v)->(v,u)
			}
		}	
	} 
}
for(int i=2;i<=cnt;++i)if(!dpt[i])dfs(i,0);
```
