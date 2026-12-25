~~从点分治标签找到的这题，但是被骗了。~~

### 链

如果 B 是一条链的话，问题就是统计 A 上连通的区间数。

这类区间问题有经典做法：**右端点从左到右遍历，数据结构维护左端点的情况**。

具体的，对于这题：现在右端点为 $r$，我们对每个 $l$ 维护 $[l,r]$ 内的点在 A 上构成了几个连通块。

对于连通块数量的维护，有一个经典的点减边技巧：对于一个森林，其连通块数 $=|V|-|E|$。所以我们转化为了对于每个 $l$ 维护点数$-$边数。
> 我们并不关心具体连同情况，只关心连通块数量，若数量 $=1$ 则为连通。

因为 A 内部是无环的，所以可以直接线段树维护，区间加，区间查最小值和最小值的个数。

对于每个 $r$：
- 先将 $1\sim r$ 的位置都 $+1$（$l\sim r$ 路径上增加了点 $r$）；
- 然后对于每条和 $r$ 相连的边 $(x,r)$，$1\sim x$ 内的位置都可以 $-1$（增加了一条边）；
- 然后考虑 $1\sim r$ 内的最小值 $x$ 和其个数 $c$，显然 $x\ge1$，所以若 $x=1$ 则让 $ans\gets ans+c$ 即可。

这样就是 $O(n\log n)$ 的链的做法。
### 树
顺着这个思路，考虑按照 B 树上的 dfs 序，一个端点从 $u$ 变成相邻的点 $v$，然后在其过程中维护 $u$ 到另一个端点**路径上的点减边**信息（指路径上的点的生成子图内的点数$-$边数）。

为了不重复统计，这里要求另一个点的 $\text{dfn}\le\text{dfn}_u$。

那么和 $u$ 相连的 A 树边 $(u,v)$ 就分为 3 类：
1. $v$ 在 $u$ 子树外部且 $\text{dfn}_v<\text{dfn}_u$。
2. $v$ 在 $u$ 子树内部（$\text{dfn}_v\ge \text{dfn}_u$）。
3. $v$ 在 $u$ 子树外部且 $\text{dfn}_v>\text{dfn}_u$：在 $v$ 处会重复统计，所以 $u$ 不去管它。

![](https://cdn.luogu.com.cn/upload/image_hosting/26dtrf8h.png?x-oss-process=image/resize,m_lfit,h_300)

这里举个例子，比如这个数据。红色的是树 A。

如果现在进入 $6$，那么：
- 先将 $1\sim 6$ 的值 $+1$。
- 边 $(4,6)$：将到 $x\to u$ 的路径上包含 $4$ 的 $x$ 加一，即 $4$ 的子树。
- 边 $(1,6)$：这里需要将 $1$ 及其 $3$ 子树之前的子树内的点加一：
  - 即 $1,2$，不包含 $10$，因为维护的是 $\text{dfn}$ 在 $u$ 之前的；
  - 这里需要实现一个**倍增跳 $k$ 级祖先**。
- 边 $(3,6)$：与 $(1,6)$ 相同。
- 边 $(6,7)$：暂时用不到，但是等一下会用到。
- 边 $(6,9)$：不用管它。

然后考虑跳转到 $7$，过程类似，这里就不细讲了。

考虑回溯到 $6$。由于现在已经处理过了 $7$，所以边 $(6,7)$ 又有用了。这时我们将 $7$ 子树内的点权值 $+1$，以便 $8$ 的地方用到。
> 暴力找复杂度会退化为 $\sum \deg_i^2$，所以先将边按照 $\text{dfn}$ 排序，这样要找的边就是连续的一段区间。

对于回溯，比如从 $6$ 回溯到 $3$，哪些边的贡献需要恢复：
- 向子树外的边：删除贡献，否则在 $9$ 处就算不对了。但是比如图中的边 $(1,6)$ 在 $10$ 处还会用到，怎么办呢？在 $1$ 处加回来即可，就是我前面说的过程。
- 向子树内的边：因为接下来的点都在子树外，如果想到达子树内的点**必然经过 $u$**，所以该边的贡献不要删除。

然后就解决了，复杂度 $O(n\log n)$。

### 实现
要写的数据结构：
- 线段树，支持区间加，区间查最小值和最小值个数；
- 树上 $k$ 级祖先，可以 $O(1)$ 或 $O(\log n)$ 的实现。

点 $u$ 的过程：
- $1\sim u$ 加一；
- 加入向外的边的贡献；
- 每次处理一个子树，然后加入 $u$ 向该子树内的边（找边的过程，先将点按照 $\text{dfn}$ 排序）；
- 回溯，删除向外的边的贡献。

代码还是有点复杂。

```cpp
#include <bits/stdc++.h>
#define F(i,l,r) for(int i=l;i<=r;i++)
using namespace std;const int A=1e5+5;
int rd(){int x=0,f=1;char c=getchar();
	while(!isdigit(c)){if(c=='-')f=-1;c=getchar();}
	while(isdigit(c))x=x*10+c-'0',c=getchar();return x*f;}
int n,p[A],sz[A],pos,fa[A][20],de[A];long long ans;
vector<int> e[A],g[A];
struct dat{int t,mi,c;}t[A*4];
void bud(int l,int r,int p){
	t[p]={0,0,r-l+1};
	if(l<r){int mid=l+r>>1;bud(l,mid,p*2),bud(mid+1,r,p*2+1);}
}
dat operator+(dat a,dat b){
	a.t=b.t=0;
	if(a.mi==b.mi){a.c+=b.c;return a;}
	return a.mi<b.mi?a:b;
}
void tag(int p,int x){t[p].t+=x,t[p].mi+=x;}
void down(int p){if(t[p].t)tag(p*2,t[p].t),tag(p*2+1,t[p].t),t[p].t=0;}
void upd(int ql,int qr,int x,int cl=1,int cr=n,int p=1){
	if(ql>qr)return;
	if(ql==cl&&qr==cr)return tag(p,x);
	int mid=cl+cr>>1;down(p);
	if(ql<=mid)upd(ql,min(qr,mid),x,cl,mid,p*2);
	if(qr>mid)upd(max(ql,mid+1),qr,x,mid+1,cr,p*2+1);
	t[p]=t[p*2]+t[p*2+1];
}
dat chk(int ql,int qr,int cl,int cr,int p){
	if(ql==cl&&qr==cr)return t[p];
	int mid=cl+cr>>1;down(p);
	if(qr<=mid)return chk(ql,qr,cl,mid,p*2);
	if(ql>mid)return chk(ql,qr,mid+1,cr,p*2+1);
	return chk(ql,mid,cl,mid,p*2)+chk(mid+1,qr,mid+1,cr,p*2+1);
}
void DFS(int u,int f){
	p[u]=++pos,sz[u]=1,fa[u][0]=f,de[u]=de[f]+1;
	F(i,1,18)fa[u][i]=fa[fa[u][i-1]][i-1];
	for(int v:g[u])if(v!=f)DFS(v,u),sz[u]+=sz[v];
}
int kfa(int u,int k){F(i,0,18)if(k>>i&1)u=fa[u][i];return u;}
int LCA(int u,int v){
	if(de[u]<de[v])swap(u,v);
	for(int i=18;i>=0;i--)if(de[fa[u][i]]>=de[v])u=fa[u][i];
	if(u==v)return u;
	for(int i=18;i>=0;i--)if(fa[u][i]!=fa[v][i])u=fa[u][i],v=fa[v][i];
	return fa[u][0];
}
void dfs(int u,int fa){
	sort(e[u].begin(),e[u].end(),[](int x,int y){return p[x]<p[y];});
	upd(1,p[u],1);
	for(int v:e[u])if(p[v]<p[u]){
		if(LCA(u,v)!=v)upd(p[v],p[v]+sz[v]-1,-1);
		else upd(1,p[kfa(u,de[u]-de[v]-1)]-1,-1);//以u为根时的v的子树 
	}
	dat o=chk(1,p[u],1,n,1);if(o.mi==1)ans+=o.c;
	int z=0;
	for(int vv:g[u])if(vv!=fa){
		dfs(vv,u);
		upd(p[vv],p[vv]+sz[vv]-1,1);///
		while(z<e[u].size()&&p[e[u][z]]<p[vv])z++;
		while(z<e[u].size()&&p[e[u][z]]<p[vv]+sz[vv]){
			int x=e[u][z];
			upd(p[x],p[x]+sz[x]-1,-1);
			z++;
		}
	}upd(1,p[u]-1,-1);
	for(int v:e[u])if(p[v]<p[u]){////只删除向上的边,不删除向子树内的边(上面还要用) 
		if(LCA(u,v)!=v)upd(p[v],p[v]+sz[v]-1,1);
		else upd(1,p[kfa(u,de[u]-de[v]-1)]-1,1);
	}
}
void sov(){
	n=rd(),ans=pos=0;
	F(i,1,n)e[i].clear(),g[i].clear();
	bud(1,n,1);
	F(i,2,n){int u=rd(),v=rd();e[u].push_back(v),e[v].push_back(u);}
	F(i,2,n){int u=rd(),v=rd();g[u].push_back(v),g[v].push_back(u);}
	DFS(1,0),dfs(1,0);
	cout<<ans<<"\n";
}
int main(){int t=rd();F(i,1,t)sov();return 0;}
```
