## P3248 [HNOI2016] 树



#### 题意：

​	初始时你有一个模板树以及当前大树，他们初始时是一样的。

​	你会进行 $M$ 轮操作，每次将模板树的某个子树复制并挂在大树中某个节点的下方。

​	将新加入大树的结点按照在模板树中编号的顺序重新编号。假设在进行操作前大数有 $L$ 个节点，模板树中以 $a$ 为根的子树共有 $C$ 个结点，那么新加入模板树的 $C$ 个结点在大树中的编号将是 $L+1,L+2,\cdots,L+C$。大树中这 $C$ 个结点编号的大小顺序和模板树中对应的 $C$ 个结点的大小顺序是一致的。

​	接下来是 $Q$ 次询问，每次询问两点在大树上的距离。



#### 解法：

- 我们将每一轮新加入大树的位置记作一个**块**，同个块内的编号是连续的，这些块也形成了一个树形结构：

![](https://cdn.luogu.com.cn/upload/image_hosting/mloyl7x0.png)

  例如蓝色是初始的大树，红色是每次接入的子树，三角形就是块，紫色的边就是块形成的树。

  我们将边权设为当前块最顶端到父亲块最顶端的距离，那么两个不同块之间的距离可以通过跳紫边变成同个块之间两点的距离，这部分可以倍增。

  然后我们还有问题，如何求紫边的长度。

  我们对模板树做一个 dfs，使用可持久化线段树来维护每个子树内存在哪些点，那么询问大树上同块点之间的距离就可以线段树二分求出对应模板树上的点，再求模板树上点的距离即可。

  复杂度 $O(n\log n)$。



#### 代码：

```cpp
#include <cstdio>
#include <algorithm>
#include <cstring>
#include <iostream>
#include <vector>
#include <set>
#include <queue>
#include <map>
#include <ctime>
#include <random>
#include <cassert>
#include <numeric>
#include <cmath>
#include <bitset>
#include <ext/pb_ds/assoc_container.hpp>
#define pii pair<int, int>
#define fi first
#define se second
#define MP make_pair
#define ep emplace
#define eb emplace_back
#define int long long
#define rep(i, j, k) for (int i = (j); i <= (k); i++)
#define per(i, j, k) for (int i = (j); i >= (k); i--)
typedef double db;
typedef long double ldb;
typedef long long ll;
//typedef __int128 lll;
typedef unsigned long long ull;
typedef unsigned int ui;
using namespace std;
using namespace __gnu_pbds;
bool Mbe;

//char buf[1<<20],*p1,*p2;
//#define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf,1,1<<20,stdin), p1 == p2) ? 0 : *p1++)
int read() {
	int s = 0, f = 1;
	char c = getchar();
	while (c < '0' || c > '9') f ^= (c == '-'), c = getchar();
	while (c >= '0' && c <= '9') s = s * 10 + c - '0', c = getchar();
	return f ? s : -s;
}
template<typename T>void chkmax(T&x,const T&y){if(x<y)x=y;}
template<typename T>void chkmin(T&x,const T&y){if(x>y)x=y;}

const int N=100005;
int n,m,q,rt[N],sz[N],depe[N],depg[N],ru[N],dis[N],fag[N][20],fae[N][20];
vector<int>e[N];
struct SGT{
	int tot,ls[N<<7],rs[N<<7],sz[N<<7];
	void upd(int l,int r,int p,int&u){
		sz[u=++tot]++;
		if(l==r)return;
		int mid=(l+r)>>1;
		if(mid>=p)upd(l,mid,p,ls[u]);
		else upd(mid+1,r,p,rs[u]);
	}
	void merge(int l,int r,int u,int&x,int v){
		if(!u||!v)return x=u|v,void();
		sz[x=++tot]=sz[u]+sz[v];
		int mid=(l+r)>>1;
		merge(l,mid,ls[u],ls[x],ls[v]);
		merge(mid+1,r,rs[u],rs[x],rs[v]);
	}
	int query(int l,int r,int k,int u){
		if(l==r)return l;
		int mid=(l+r)>>1;
		if(sz[ls[u]]>=k)return query(l,mid,k,ls[u]);
		return query(mid+1,r,k-sz[ls[u]],rs[u]);
	}
}sgt;
void dfs(int u,int fat){
	sz[u]=1,depe[u]=depe[fat]+1,fae[u][0]=fat;
	rep(i,1,17)fae[u][i]=fae[fae[u][i-1]][i-1];
	sgt.upd(1,n,u,rt[u]);
	for(int v:e[u])if(v^fat)dfs(v,u),sz[u]+=sz[v];
	if(fat)sgt.merge(1,n,rt[fat],rt[fat],rt[u]);
}
vector<pii>g[N];
int b[N],pos[N],mm;
int find(int x){
	return lower_bound(b+1,b+mm+1,x)-b;
}
int get(int x){
	int id=find(x);
	return sgt.query(1,n,x-b[id-1],rt[pos[id]]);
}
int getdep(int x){
	int id=find(x);
	return depe[get(x)]-depe[pos[id]]+1;
}
void dfs2(int u,int fat){
	fag[u][0]=fat,depg[u]=depg[fat]+1;
	rep(i,1,17)fag[u][i]=fag[fag[u][i-1]][i-1];
	for(pii p:g[u]){
		int v=p.fi,w=p.se;
		dis[v]=dis[u]+w;
		dfs2(v,u);
	}
}
int LCAG(int u,int v){
	if(depg[u]<depg[v])swap(u,v);
	per(i,17,0)if(depg[fag[u][i]]>=depg[v])u=fag[u][i];
	if(u==v)return u;
	per(i,17,0)if(fag[u][i]^fag[v][i])u=fag[u][i],v=fag[v][i];
	return fag[u][0];
}
int LCAE(int u,int v){
	if(depe[u]<depe[v])swap(u,v);
	per(i,17,0)if(depe[fae[u][i]]>=depe[v])u=fae[u][i];
	if(u==v)return u;
	per(i,17,0)if(fae[u][i]^fae[v][i])u=fae[u][i],v=fae[v][i];
	return fae[u][0];
}
int jump(int u,int v){
	int d=depg[u]-depg[v]-1;
	per(i,17,0)if(d>>i&1)u=fag[u][i];
	return u;
}

signed main() {
//	freopen("tree1.in","r",stdin);
//	freopen("my.out","w",stdout);
	n=read(),m=read()+1,q=read();
	rep(i,1,n-1){
		int u=read(),v=read();
		e[u].eb(v),e[v].eb(u);
	}
	dfs(1,0);
	b[mm=1]=n,pos[1]=1;
	rep(i,2,m){
		int u=read(),v=read();
		b[i]=b[i-1]+sz[u];
		pos[mm=i]=u,ru[i]=get(v);
		g[find(v)].eb(i,getdep(v));
	}
	dfs2(1,0);
	rep(i,1,q){
		int u=read(),v=read();
		int idu=find(u),idv=find(v);
		int uu=get(u),vv=get(v);
		int lca=LCAG(idu,idv);
		int ans=dis[idu]+dis[idv]-2*dis[lca];
		ans+=depe[uu]-depe[pos[idu]]+depe[vv]-depe[pos[idv]];
		if(idu^lca)uu=ru[jump(idu,lca)];
		if(idv^lca)vv=ru[jump(idv,lca)];
		ans-=2*(depe[LCAE(uu,vv)]-depe[pos[lca]]);
		printf("%lld\n",ans);
	}
	return 0;
}
```
