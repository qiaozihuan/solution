题解摘自[做题记录](https://www.luogu.com.cn/article/7iw3x35p)。

### 分析

注意到 $1 \le x_i,y_i \le 2$，说明只会有：$(1,1),(2,2),(1,2),(2,1)$ 这 $4$ 种覆盖情况。

考虑时光倒流，那么对于 $(2,2)$ 这种覆盖，优先操作是不劣的；对于 $(1,1)$ 这种覆盖，优先操作是不优的。那么我们可以先把所有的 $(2,2)$ 操作做了，再在解决 $(1,2)$ 和 $(2,1)$ 操作后做 $(1,1)$ 操作。

现在考虑解决 $(1,2)$ 和 $(2,1)$ 两个操作。不难发现这俩是等价的，因为我们可以通过交换 $(2,1)$ 操作的 $l,r$ 得到 $(1,2)$ 操作。所以只需要求 $(1,2)$ 操作的最优方案了。注意到，当我们有：$l_i=x,r_i=y,l_j=y,r_j=z$，先操作 $i$ 再操作 $j$ 可以得到 $y$ 必定是 $2$。那么我们将所有的 $l_i$ 连向 $r_i$，得到一个有向图。则在这个图上的任意一个强连通分量，都能满足其**最多**只有 $1$ 个点为 $1$。缩点之后跑拓扑就行了。时间复杂度 $O(n+m)$。

### 代码

```cpp
il void solve(){
	n=rd,m=rd,clear();
	for(re int i=1;i<=m;++i){
		c[i]={rd,rd,rd,rd};
		if(c[i].x==2&&c[i].y==2) ans.push_back(i),flag[c[i].l]=flag[c[i].r]=1;
		else if(c[i].x==1&&c[i].y==1) ans_.push_back(i);
		else{
			if(c[i].x==2) swap(c[i].l,c[i].r);
			e[c[i].l].push_back({c[i].r,i});
		}
	}
	for(re int i=1;i<=n;++i) if(!dfn[i]) tj(i);
	for(re int u=1;u<=n;++u)
	for(auto i:e[u]){
		int v=i.x;
		d[col[v]]+=(col[u]!=col[v]);
	}
	for(re int i=1;i<=n;++i)
	if( flag[i]&&!Vis[i]&&!d[col[i]]) dfs(i);
	for(re int i=1;i<=n;++i)
	if(!flag[i]&&!Vis[i]&&!d[col[i]]) dfs(i);
	for(auto x:ans_) a[c[x].l]=a[c[x].r]=1;
	reverse(ans.begin(),ans.end());
	for(auto x:ans ){
		if(c[x].x==2&&c[x].y==2) a[c[x].l]=a[c[x].r]=2;
		else a[c[x].l]=1,a[c[x].r]=2;
	}	
    return print(),void(0);
}
```
