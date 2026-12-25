给定一张无向图，以及一些路径，要求给这张无向图定向之后满足这些路径要求。

先考虑这个问题的简化版，如果每两个点之间的路径是唯一的，即这是一颗树，该如何处理？

这个问题非常简单，因为 $a_i$ 到 $b_i$ 的路径上经过的边是唯一确定的，所以我们只需将 $a_i$ 到 $b_i$ 的唯一路径上的所有边都指向 $b_i$ 即可。最后没有被定向的边就是无法唯一确定的。

而原题中给定的是一张无向图，与树不同的地方就在于 $a_i$ 到 $b_i$ 的路径不是唯一的，所以我们无法确定一些边的方向。重点：我们无法确认一条边的方向，因为 $a_i$ 到 $b_i$ 可能不经过它，也就是说**我们只能确定 $a_i$ 到 $b_i$ 的路径中必定经过的边，这些边就是图中的“桥”**，（仔细思考一下“桥”的定义）。

这样一来问题就变得简单了，我们用 tarjan 边双缩点，得到了一片森林，森林中每一棵树上的每一条边都是“桥”，这样一来，问题就变成了刚才提到的树上的版本。注意，如果两个点在同一个边双中，说明它们之间没有任何“桥”，直接不作处理。

又因为路径的数量特别多，我们无法暴力处理，于是考虑使用树上差分（树上差分是真的方便）。对于一个节点我们用 $d_i$ 记录它与它父亲之间的边的状态，0 为无法唯一确定，1 为指向父亲，-1 为指向它自己。我们只需将 $d_{a_i}$ 加一，$d_{b_i}$ 减一即可，这里甚至不需要做 LCA，因为这两个点的影响会在 LCA 抵消（1+(-1)=0 嘛）。

具体实现见代码，时间复杂度为 $O(n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,m,p,u[N],v[N],d[N],dfn[N],low[N],cnt_dfn;
int st[N],top,fa[N],tot,dep[N];//fa[i] 记录的其实是 i 在哪个边双中（实在不知道要起什么名字了）
vector<int> e[N];
struct kk{
	int to,id;
};
vector<kk> edge[N];
void tarjan(int now,int las){
	dfn[now]=low[now]=++cnt_dfn;
	st[++top]=now;
	for(int i=0;i<edge[now].size();i++){
		int to=edge[now][i].to,id=edge[now][i].id;
		if(id==las)continue;
		if(!dfn[to]){
			tarjan(to,id);
			low[now]=min(low[now],low[to]);
		}
		else low[now]=min(low[now],dfn[to]);
	}
	if(dfn[now]==low[now]){
		tot++;
		while(st[top]!=now)fa[st[top--]]=tot;
		fa[st[top--]]=tot;
	}
	return;
}
void dfs(int now,int las){
	dep[now]=dep[las]+1;
	for(int i=0;i<e[now].size();i++){
		int to=e[now][i];
		if(to==las)continue;
		dfs(to,now);
		d[now]+=d[to];
	}
	return;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++){
		scanf("%d%d",&u[i],&v[i]);
		edge[u[i]].push_back({v[i],i});
		edge[v[i]].push_back({u[i],i});
	}
	for(int i=1;i<=n;i++){
		if(!dfn[i])tarjan(i,0);
	}
	for(int i=1;i<=m;i++){
		int uu=fa[u[i]],vv=fa[v[i]];
		if(uu==vv)continue;
		e[uu].push_back(vv);
		e[vv].push_back(uu);
	}
	scanf("%d",&p);
	while(p--){
		int u,v;
		scanf("%d%d",&u,&v);
		d[fa[u]]++,d[fa[v]]--;
	}
	for(int i=1;i<=tot;i++){
		if(!dep[i])dfs(i,0);
	}
	for(int i=1;i<=m;i++){
		int uu=fa[u[i]],vv=fa[v[i]];
		if(uu==vv){
			printf("B");
			continue;
		}
		if(dep[uu]>dep[vv]){
			if(d[uu]>0)printf("R");
			if(d[uu]<0)printf("L");
			if(d[uu]==0)printf("B");
		}
		if(dep[vv]>dep[uu]){
			if(d[vv]>0)printf("L");
			if(d[vv]<0)printf("R");
			if(d[vv]==0)printf("B");
		}
	}
	return 0;
}
```
不是很会写题解，希望讲明白了 QwQ。
