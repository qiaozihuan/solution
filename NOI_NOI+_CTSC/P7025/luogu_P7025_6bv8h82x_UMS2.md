### 题目概述
对于一个有 $n$ 个点，$m$ 条边的无向图，找到两个点 $S$ 与 $T$，存在三条**完全不同**的路径。

$1\le \sum n, \sum m \le 1\times 10^5$。

### 思路
先考虑图为一颗树的情况，此时任意两点间只有一条路径。若存在一条额外的边 $(u,v)$，则除 $u,v$ 之外，处于环内的点对于其他点都有两条不相交的路径。而扩展到第二个环，即可得到第三条路径，所以，问题就转化为找到被同时处于两个环内的边。

由于一个图的 `dfs` 树除树边外不存在横叉边，只存在返祖边，所以可以只考虑两条额外的边均为返祖边的情况。

![](https://cdn.luogu.com.cn/upload/image_hosting/ehu636ps.png)

由于一个环可以由额外边确定，可使用边 $(u,v)$ 来指代环，其中 $u$ 为 $v$ 的祖先。若用 $(u,v)$ 指代祖先深度更小的环，$(x,y)$指代深度更大的环，则不难发现三条路径分别是：

1. $x$ -> $y$ -> $lca(v,y)$。
2. $x$ -> $u$ -> $v$ -> $lca(v,y)$。
3. $x$ -> $lca(v,y)$。

这样就找到了符合条件的方案，可以在 dfs 时同时记录边的覆盖情况，发现合法方案后直接记录输出即可。

### Code
这里只展示 dfs 过程和方案的输出。
```cpp
void gpath(int lu,int ru,int lv,int rv){
	int lca=glca(lu,ru);
	if(dep[lv]<dep[rv]){
		swap(lv,rv);
		swap(lu,ru);
	}
	
	t=0;
	int tp=lca;
	cout<<lv<<' '<<lca<<endl;

	while(tp!=lv){
		res[++t]=tp;
		tp=fa[tp];
	}
	res[++t]=tp;

	cout<<t<<' ';
	for(int i=t;i;i--)cout<<res[i]<<' ';
	cout<<endl;
	t=0;
	
	tp=lv;
	while(tp!=rv){
		res[++t]=tp;
		tp=fa[tp];
	}
	res[++t]=tp;
	tp=ru;
	while(tp!=lca){
		res[++t]=tp;
		tp=fa[tp];
	}
	res[++t]=tp;
	
	cout<<t<<' ';
	for(int i=1;i<=t;i++)cout<<res[i]<<' ';
	cout<<endl;
	t=0;
	
	tp=lu;
	while(tp!=lca){
		res[++t]=tp;
		tp=fa[tp];
	}
	res[++t]=tp;
	
	cout<<(t+1)<<' '<<lv<<' ';
	for(int i=1;i<=t;i++)cout<<res[i]<<' ';
	cout<<endl;
	ed=1;
}

void dfs(int u){
	if(ed)return;
	dep[u]=dep[fa[u]]+1;
	vis[u]=inst[u]=1;
	for(int i=h[u],v;i&&!ed;i=e[i].u){
		v=e[i].v;
		if(v==fa[u])continue;
		if(!vis[v]){//未记录的点
			fa[v]=u;
			dfs(v);
		}
		else if(inst[v]){//发现环
			for(int p=u;p!=v;p=fa[p]){
				if(covu[p]&&covv[p]){
					gpath(covu[p],u,covv[p],v);
					break;
				}
				covu[p]=u;//标记环的两端点
				covv[p]=v;
			}
		}
	}
	inst[u]=0;
}
```
