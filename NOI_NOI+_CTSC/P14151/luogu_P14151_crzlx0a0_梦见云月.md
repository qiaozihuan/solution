首先为此题向所有参赛选手致歉。

我们考虑题目让我们求什么。

敏锐观察后，发现是对每一条边，考虑忽略掉它之后，从 $1$ 到 $n$ 的最短路。

理清题意之后，考虑做法。

我们首先建立一棵以 $1$ 为起点的最短路树。

有一点显然，如果断边不在原最短路上，则答案还是原最短路。

我们接下来考虑破坏掉的是最短路上的边 $e(u,v,w)$。

此时原树被分成两个连通块 $A$ 和 $B$。

此时对于 $e$，每个非树边 $d(x,y,z)$ 满足 $x \in A$ 且 $y \in B$ 都有可能对其产生贡献，贡献记作 $dis1(x)+disn(y)+z$。

其中 $dis1,disn$ 是分别以 $1,n$ 为起点的最短路。

所以我们知道：如果 $e$ 分离出了两个点 $x,y$ 能够对其产生贡献，且 $(x,y)$ 之间存在边 $d(x,y,z)$，则其答案能被 $dis1(x)+disn(y)+z$ 更新。

所以我们枚举每条非树边 $d(x,y,z)$，记录 $l=lca(x,y)$，用$dis1(x)+disn(y)+z$ 更新 $l$ 到 $y$ 的路径答案，用 $dis1(y)+disn(x)+z$ 更新 $l$ 到 $x$ 的答案。

有些繁琐对吧，有没有简洁而美好的解法呢？

有的兄弟，有的。

我们记录  $C_{d(u,v,w)}=\min(dis1(u)+disn(v)+w,dis1(v)+disn(u)+w)$，直接用 $C_{d(u,v,w)}$ 更新上述两端答案即可。

你可能第一反应是这玩意错得离谱，但是仔细想想，真的是吗？

参考下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/uprsa8o9.png)

对于红色边，记录从左面进入，经过绿边到达 $n$ 路径长为 $p$；从右面进入，随后直接到达 $n$ 路径长为 $q$。

若 $q<p$，直接拿 $q$ 更新显然没啥问题，因为此时会产生错误的在右侧，那些边都不在最短路上，到时候的答案直接就是最短路，不会产生问题。

考虑 $q>p$，这个时候会用 $p$ 来更新答案，但是 $p$ 是无法更新红色边左侧的点的，看上去很错，对吧？

但是我们注意关键一点，容易证明这种时候一定会再经过一条非树边，也就是说，我们至少会经过两条非树边。

有一个重要引理，如果在最短路树上某条路径 $P$ 要经过两条非树边，总能找到另一条路径 $P'$，比它更短，且有一段部分不交。

比较绕，我们还是看上图，$p=dis1(u)+w+disn(v)$，前半部分 $dis1(u)+w$ 这一块其实是可以用右侧最短路树上的边来代替，根据是最短路树的定义。

因此，每一条包含了一条非树边以上的路径，总能被恰好包含一条非树边的路径所取消贡献。

也就是说，如果 $p$ 要造成错误，就意味着它将会经过至少两条非树边，此时它必然会被恰好经过一条非树边的路径顶替，所以相当于它从来没有造成过贡献。

如果你还想举一些反例，你总能发现，要么这些反例不符合最短路树的定义，要么形式都和我们上面的例子相似。

所以我们直接拿 $C_{d(u,v,w)}$ 在本题中其实是正确的。

在考虑接下来咋做。

既然是对一段段路径处理答案，不太方便，我们把每个路径的答案，转移到它所指向的在最短路树上、深度更大的点来记录。

这样就可以树链剖分维护最小值了。

本题就完成了。

## 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int inf=1e18;

int n,m;
struct node{
	int nex,to,val,id;
}e[5000005];//原图 
int tot=1;
int he[1000005];
inline void add(int x,int y,int w,int id){
	e[++tot].nex=he[x];
	e[tot].to=y;
	e[tot].val=w;
	e[tot].id=id;
	he[x]=tot;
}

int fa[1000005];

int dis1[1000005];
int disn[1000005];
int vis[1000005];

int pre[1000005];// 由何边而来 
int rt;

int minn;

int tag[1000005];//边是否在最短路树上。 



int insp[1000005];// 边是否在最短路上 



int To[1000005];

vector<int>spt[1000005];// 最短路树。
 


inline void dij(int s,int *dis){
	priority_queue< pair<int,int> >q;
	for (int i=1;i<=n;i++){
		vis[i]=0;
		dis[i]=inf;
	}
	dis[s]=0;
	q.push(make_pair(0,s));
	
	while (q.size()){
		int x=q.top().second;
		q.pop();
		if (vis[x]){
			continue;
		}
		vis[x]=1;
		for (int i=he[x];i;i=e[i].nex){
			int v=e[i].to;
			int w=e[i].val;
			if (dis[v]>dis[x]+w){
				dis[v]=dis[x]+w;
				if (rt==1){
					pre[v]=i;
				}
				q.push(make_pair(-dis[v],v));
			}
		}
	}
}



int dep[1000005];
int siz[1000005];
int son[1000005];
int Id;
int t[1000005];
int dfn[1000005];


struct Tree{
	int val;
}tree[1200005];



inline void dfs1(int x){
	siz[x]=1;
	son[x]=0;
	for (int i=0;i<spt[x].size();i++){
		int v=spt[x][i];
		dep[v]=dep[x]+1;
		fa[v]=x;
		dfs1(v);
		siz[x]+=siz[v];
		if (siz[v]>siz[son[x]]){
			son[x]=v;
		}
	}
}

inline void dfs2(int x,int top){
	t[x]=top;
	dfn[x]=++Id;
	if (son[x]){
		dfs2(son[x],top);
	}
	for (int i=0;i<spt[x].size();i++){
		int v=spt[x][i];
		if (v==son[x]) continue;
		dfs2(v,v);
	}
}


inline void build(int p,int l,int r){
	tree[p].val=inf;
	if (l==r){
		return;
	}
	int mid=(l+r)/2;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
}
inline void change(int p,int l,int r,int L,int R,int w){
	if (l>R || L>r){
		return;
	}
	if (L<=l && r<=R){
		tree[p].val=min(tree[p].val,w);
		return;
	}
	int mid=(l+r)/2;
	change(p<<1,l,mid,L,R,w);
	change(p<<1|1,mid+1,r,L,R,w);
}

inline int query(int p,int l,int r,int pos){
	if (l==r){
		return tree[p].val;
	}
	int mid=(l+r)/2;
	int res=tree[p].val;
	if (pos<=mid){
		res=min(res,query(p<<1,l,mid,pos));
	}
	else{
		res=min(res,query(p<<1|1,mid+1,r,pos));
	}
	return res;
}

inline void update(int x,int y,int w){
	while(t[x]!=t[y]){
		if (dep[t[x]]<dep[t[y]]){
			swap(x,y);
		}
		change(1,1,n,dfn[t[x]],dfn[x],w);
		x=fa[t[x]];
	}
	if (dep[x]<dep[y]){
		swap(x,y);
	}
	if (x!=y){
		change(1,1,n,dfn[y]+1,dfn[x],w);
	}
}


signed main(){
	cin>>n>>m;
	for (int i=1;i<=m;i++){
		int x,y,z;
		cin>>x>>y>>z;
		add(x,y,z,i);
		add(y,x,z,i);
	}
	rt=1;
	dij(1,dis1);
	minn=dis1[n];
	rt=n;
	dij(n,disn);
	if (dis1[n]==inf){
		for (int i=1;i<=m;i++){
			cout<<"T_T\n";
		}
		return 0;
	}
	for (int i=2;i<=n;i++){
		int u=e[pre[i]].id;
		int x=e[pre[i]^1].to;
		tag[u]=1;
		spt[x].push_back(i);
		To[u]=i;
	} 
	
	int now=n;
	while (now!=1){
		insp[e[pre[now]].id]=1;
		now=e[pre[now]^1].to;
	}
	
	dep[1]=1;
	dfs1(1);
	dfs2(1,1);
	build(1,1,n);
	for (int x=1;x<=n;x++){
		for (int i=he[x];i;i=e[i].nex){
			int v=e[i].to;
			int w=e[i].val;
			int id=e[i].id;
			if (tag[id]) continue;
			update(x,v,min(dis1[x]+disn[v]+w,dis1[v]+disn[x]+w));
		}
	}
	for (int i=1;i<=m;i++){
		if (!insp[i]){
			cout<<dis1[n]<<"\n";
		}
		else{
			int x=To[i];
			int res=query(1,1,n,dfn[x]);
			if (res>=inf){
				cout<<"T_T\n";
			}
			else{
				cout<<res<<"\n";
			}
		}
	}
	 
	return 0;
}
```
