## 【模板】重链剖分/树链剖分

### 预备知识
1. 知道什么是树，会存图，遍历图。
2. 会[【模板】线段树 1](https://www.luogu.com.cn/problem/P3372)。

知道这两个知识，我们就能来学树剖了。

### 一些概念
重儿子：子树大小最大的儿子。

轻儿子：非重儿子的所有儿子节点。

重边：连接当前节点与重儿子节点的边。

轻边：连接当前节点与轻儿子节点的边。

重链：若干条首尾衔接的重边。

重链剖分：先遍历每个点的重儿子，再遍历轻儿子得到的 DFS 序。

具有如下性质：

1. 整棵树在树剖后被分为若干条链，每条链中的节点在 DFS 序中连续且按深度递增（父亲一定在儿子之前）。
2. 有普通 DFS 序的性质，一个点的子树区间在 DFS 序中可以表示成 $dfn_i→dfn_i+siz_i-1$ 。
### 具体实现
接下来就是如何把一棵树剖成链。

观察上面的概念，发现重儿子与子树大小有关，所以需要一个保存子树大小的数组 $siz$ 。要记录 DFS 序，所以需要个数组 $dfn$ ，与计数变量 $dfx$ 。需要记录每个节点的重儿子，需要数组 $hson$。需要存图，可以用链式前向星。

此时我们已经可以把树剖成链了，但是链与链之间没有关联，而且我们也不知道这条链有多长（或者说到哪结束）

所以我们需要另一些信息，每条链的链顶（深度最小的节点） $top$ 数组，和每个节点的父亲 $fa$ 数组，以及每个节点的深度 $dep$ 数组。

这时候我们第一遍 DFS 数组处理第一段说的，第二遍 DFS 处理第二段说的，就可以把树剖成一个完美的，可用的链了。

code：
```cpp
int siz[N],fa[N],top[N],dep[N],dis[N],hson[N],dfn[N],dfx,dist[N];
void dfs1(int u,int f){
	dep[u]=dep[f]+1;
	siz[u]=1;
	fa[u]=f;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==f) continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>siz[hson[u]]){
			hson[u]=v;
		}
	}
	return ;
}
void dfs2(int u,int tp){
	top[u]=tp;
	dfn[u]=++dfx;
	dist[dfx]=dis[u];
	if(hson[u]) dfs2(hson[u],tp);
	else return;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==fa[u] || v==hson[u]) continue;
		dfs2(v,v);
	}
	return ;
}
```
**补充**：在本题种因为点带权，所以需要保留下来这些点在 DFS 序中的位置以及大小，也就是 $dist$ 数组。

这些代码是不是非常好懂而且形象，如果有不懂得可以私信或者回复问我。

### 维护序列
然后我们得到了一个序列，直接拿线段树维护就行了。

修改或者查询子树是简单的，我们有上述规律：$dfn_i→dfn_i+siz_i-1$ ，直接像正常线段树一样修改或者查询这一段区间即可。

代码形如这样，code：

```cpp
void changeson(int x,int k){
	modify(1,1,n,dfn[x],dfn[x]+siz[x]-1,k);
}
int askson(int x){
	return query(1,1,n,dfn[x],dfn[x]+siz[x]-1)%p;
}
```

但是怎么修改一条简单路径呢？

我们知道树上路径是唯一的，所以两点路径必定是经过若干条完整的链，然后到达了相同的链，或者本来就在相同的链。

那么对于一条链上的，我们有上述规律：每条链中的节点在 DFS 序中连续且按深度递增

所以说我们直接令 $dfn_x<dfn_y$ 然后修改 $dfn_x→dfn_y$ 这个区间就行。

然后怎么跨链修改？

可以考虑修改完一条链后跳到另一条链上去修改，就是我们先修改 $dfn_{top_x}→dfn_x$ ，然后令 $x=fa_{top_x}$ 跳到下一条链。

但是会出现我们跳到根节点了两个点还不在同一条链，所以我们应当先处理链顶深度较大的点，也就是 $dep_{top_x}>dep_{top_y}$ 。

所以代码像下面这样写，code：
```cpp
void change(int x,int y,int k){
	k%=p;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		modify(1,1,n,dfn[top[x]],dfn[x],k);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	modify(1,1,n,dfn[x],dfn[y],k);
	return ;
}
int ask1(int x,int y){
	int res=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		res+=query(1,1,n,dfn[top[x]],dfn[x])%p;res%=p;
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	res+=query(1,1,n,dfn[x],dfn[y])%p;
	return res%p;
}
```
最后拼上[【模板】线段树 1](https://www.luogu.com.cn/problem/P3372) 的代码，就得到了本题的代码，code：

```cpp
#include<iostream>
#include<queue>
#include<algorithm>
#include<cstring>
#include<vector>
#define lc u*2
#define rc u*2+1
using namespace std;
const int N=1e5+50;
const int M=1e5+50;
int n,m,root,p;
struct Edge{
	int to,nxt;
}e[2*N];
int head[2*N],tot;
void add(int u,int v){
	e[++tot].to=v;
	e[tot].nxt=head[u];
	head[u]=tot;
	return ;
}
int tr[4*N],tag[4*N];
int siz[N],fa[N],top[N],dep[N],dis[N],hson[N],dfn[N],dfx,dist[N];
void dfs1(int u,int f){
	dep[u]=dep[f]+1;
	siz[u]=1;
	fa[u]=f;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==f) continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>siz[hson[u]]){
			hson[u]=v;
		}
	}
	return ;
}
void dfs2(int u,int tp){
	top[u]=tp;
	dfn[u]=++dfx;
	dist[dfx]=dis[u];
	if(hson[u]) dfs2(hson[u],tp);
	else return;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==fa[u] || v==hson[u]) continue;
		dfs2(v,v);
	}
	return ;
}
void pushup(int u){
	tr[u]=(tr[lc]%p+tr[rc]%p)%p;
}
void pushdown(int u,int l,int r){
	int mid=(l+r)>>1;
	tr[lc]+=tag[u]*(mid-l+1)%p;tr[lc]%=p;
	tag[lc]+=tag[u]%p;tag[lc]%=p;
	tr[rc]+=tag[u]*(r-mid)%p;tr[rc]%=p;
	tag[rc]+=tag[u]%p;tag[rc]%=p;
	tag[u]=0;
}
void build(int u,int l,int r){
	tag[u]=0;
	if(l==r){
		tr[u]=dist[l]%p;
		return ;
	}
	int mid=(l+r)>>1;
	build(lc,l,mid);
	build(rc,mid+1,r);
	pushup(u);
	return ;
}
void modify(int u,int l,int r,int x,int y,int k){
	if(l>=x && r<=y){
		tr[u]+=k*(r-l+1)%p;tr[u]%=p;
		tag[u]+=k%p;tag[u]%=p;
		return;
	}
	pushdown(u,l,r);
	int mid=(l+r)>>1;
	if(x<=mid) modify(lc,l,mid,x,y,k);
	if(mid<y) modify(rc,mid+1,r,x,y,k);
	pushup(u);
	return ;
}
int query(int u,int l,int r,int x,int y){
	int res=0;
	if(l>=x && r<=y){
		return tr[u]%p;
	}
	pushdown(u,l,r);
	int mid=(l+r)>>1;
	if(x<=mid) res+=query(lc,l,mid,x,y)%p,res%=p;
	if(mid<y) res+=query(rc,mid+1,r,x,y)%p,res%=p;
	return res%p;
}
void change(int x,int y,int k){
	k%=p;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		modify(1,1,n,dfn[top[x]],dfn[x],k);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	modify(1,1,n,dfn[x],dfn[y],k);
	return ;
}
void changeson(int x,int k){
	modify(1,1,n,dfn[x],dfn[x]+siz[x]-1,k);
}
int ask1(int x,int y){
	int res=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		res+=query(1,1,n,dfn[top[x]],dfn[x])%p;res%=p;
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	res+=query(1,1,n,dfn[x],dfn[y])%p;
	return res%p;
}
int askson(int x){
	return query(1,1,n,dfn[x],dfn[x]+siz[x]-1)%p;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>root>>p;
	for(int i=1;i<=n;i++){
		cin>>dis[i];
	}
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		add(u,v);
		add(v,u);
	}
	dfs1(root,-1);
	dfs2(root,root);
	build(1,1,n);
	for(int i=1;i<=m;i++){
		int op;
		cin>>op;
		if(op==1){
			int x,y,z;
			cin>>x>>y>>z;
			change(x,y,z%p);
		}else if(op==2){
			int x,y;
			cin>>x>>y;
			cout<<ask1(x,y)%p<<'\n';
		}else if(op==3){
			int x,z;
			cin>>x>>z;
			changeson(x,z%p);
		}else if(op==4){
			int x;
			cin>>x;
			cout<<askson(x)%p<<'\n';
		}
	}
	return 0;
}
```
算是一些比较形象的算法了，如果有不懂得欢迎提问，如果有错误的地方请 @ 我改正，谢谢！
