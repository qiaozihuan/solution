~~你这题怎么紫的发黑啊。~~

## 前置知识
虚树、线段树合并。

## 问题转化
由于选点编号最大公约数 $d$ 的值不同时，方案产生的贡献 $b_{d}$ 不同，并且选点方案过多，无法简单实现对最大公约数的维护。所以我们考虑枚举最大公约数 $d$，每次只选编号为 $d$ 的倍数的结点，这样我们算出的方案的最大公约数只会是 $d$ 的倍数。

不过这样会产生多余贡献。~~简单~~，直接将 $d$ 减去他的所有除本身外因子的贡献即可。即：$ b_{d}\gets b_{d}- \begin{aligned} \sum _ {x | d} ^ {d-1} b_{x}\end{aligned}$。

考虑到在直接原树上计算会超时，我们只需要建出虚树即可。总点数为 $\begin{aligned} \sum _ {i=1} ^ {n} \operatorname{d}(i)\end{aligned}$，$n=10^{5}$ 时约为 $10^{6}$。（$\operatorname{d}(i)$ 表示 $i$ 的因子个数）

但这样我们又会出现一个问题：对于那些未建出的结点，我们如何更新他们的答案。注意到，若结点 $v$ 的原树父亲 $u$ 未建出，那么节点 $u$ 的本轮答案和节点 $v$ 是一样的。

简单证明一下：节点 $u$ 不能选本身和它其他儿子的子树中的点，否则它一定被建出。那么节点 $u$ 和 $v$ 可选的点集是一样的，所以它们的选法方案数和答案一定一样。

这样，我们在最后只需要将节点 $v$ 的答案传递给它的 $u$ 即可。但是这样 $u$ 虚树中的父亲 $w$ 答案会重复计算，~~简单，~~ 将 $w$ 的当轮答案减去 $u$ 的当轮答案即可。

## 计算贡献

建好虚树后，我们接下来需要考虑如何计算贡献。我们考虑枚举所选点集的点权最大值 $x$，显然，需满足 $k\mid x$。 记 $u$ 子树内点权小于 $x$ 的点的个数为 $y$ , 那么可行选法就是 $2^{y}$ 。结点 $u$ 的答案就是这些可行选法的和。

一种简单的想法是，按 $a_{u}$ 从小到大枚举 $u$，$u$ 暴力跳父亲，将沿途上的点的 $sz$ 值加一。若 $k\mid u$，暴力跳父亲，更新沿途上的点的答案。由于随机数据树的深度为 $\log N$，特判掉 $k=1$ 的点可以获得 60pts ~~和一份对拍代码~~。

鉴于我们只关心点的数量，而且加入一个点相当于将其到根路径上的点的答案 $\times 2$。我们可以考虑线段树合并。

具体的，记 $sum_{p}$ 为 $p$ 子树内的点数，$sun_{p}$ 为 $p$ 子树内满足 $k\mid a_{x}$ 的点 $x$ 的总答案。合并结点 $u$ 和 $v$ 时，记 $suma$ 为 $u$ 结点内值小于当前合并值的点的个数，$sumb$ 为 $v$ 节点内值小于当前合并值的点的个数。合并子树 $a$ 和 $b$ 时，若没有 $a$ 子树，那么就有 $sun_{b}\gets sun_{b} \times 2^{suma}$，没有 $b$ 子树时同理。否则为 $sun_{a} \gets sun_{a} \times 2^{ sumb+sum_{b} }+sun_{b} \times 2^{suma}$。同时更新 $suma$、$sumb$、$sum_{a}$ 即可。

但这样我们仍然存在一个问题。当我们更新区间 $l\sim r$ 时，它的子区间没有被更新，若后续需要子区间进行更新的时候会出问题，所以我们需要懒标记下传。~~没想到吧，还要懒标记。~~

最后，注意下初始化的细节已经空间大小，~~就可以创造你的最长 $AC$ 代码了。~~

记 $M=\begin{aligned} \sum _ {i=1} ^ {n}\operatorname{d}(i)\end{aligned}$，总时间复杂度为 $O(M \log N+N \sqrt{N})$。

## Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N=1e5+3,M=5e6+3,MOD=998244353;
int n,k,a[N],h[N],idx;
int fa[N],d[N],dfn[N],now;
int seq[N<<1],deep[N<<1],first[N],num,st[N<<1][20];
int stk[N],tp;
int node,sum[M],suma,sumb,rt[N],ls[M],rs[M];
LL sun[M],tag[M];
LL b[N],p[N],ans[N];
vector<int>V[N];
bool _;
struct node{
	int v,ne;
}e[N<<1];
void add(int x,int y,bool op){
	e[++idx]={y,h[x]};
	h[x]=idx;
} 
bool cmp(int X,int Y){
	return dfn[X]<dfn[Y];
}
bool tmp(int X,int Y){
	return a[X]<a[Y];
}
void qm(LL &x){
	if(x>=MOD||x<=-MOD) x%=MOD;
	if(x<0) x+=MOD;
}
void dfs1(int u){
	dfn[u]=++now;
	for(int i=h[u];i;i=e[i].ne){
		int v=e[i].v;
		if(fa[u]==v) continue;
		fa[v]=u;d[v]=d[u]+1;
		dfs1(v);
	}
}
void dfs2(int u){
	seq[++num]=u;deep[num]=d[u];first[u]=num;
	for(int i=h[u];i;i=e[i].ne){
		int v=e[i].v;
		if(fa[u]==v) continue;
		dfs2(v);
		seq[++num]=u;
		deep[num]=d[u];
	}
}
void up(int p){
	sum[p]=sum[ls[p]]+sum[rs[p]];
	sun[p]=sun[ls[p]]+sun[rs[p]];
	qm(sun[p]);
}
void down(int u){
	if(tag[u]){
		if(ls[u]) tag[ls[u]]+=tag[u],sun[ls[u]]=sun[ls[u]]*p[tag[u]]%MOD;
		if(rs[u]) tag[rs[u]]+=tag[u],sun[rs[u]]=sun[rs[u]]*p[tag[u]]%MOD;
		tag[u]=0;
	}
}
int modify(int p,int l,int r,int z){
	if(!p) p=++node;
	if(l==r){
    	sum[p]++;
    	if(z%k==0) sun[p]++;
    	return p;
    }
	int mid=l+r>>1;
	if(z<=mid) ls[p]=modify(ls[p],l,mid,z);
	else rs[p]=modify(rs[p],mid+1,r,z);
	up(p);
	return p;
}
int merge(int a,int b,int l,int r){
	down(a),down(b);
	if(!a){
		sumb+=sum[b];
		sun[b]=sun[b]*p[suma]%MOD;
		tag[b]+=suma;
		return b;
	}
	if(!b){
		suma+=sum[a];
		sun[a]=sun[a]*p[sumb]%MOD;
		tag[a]+=sumb;
		return a;
	}
	if(l==r){
        sun[a]=sun[a]*p[sumb+sum[b]]%MOD;
		sun[b]=sun[b]*p[suma]%MOD;
    	suma+=sum[a];
    	sumb+=sum[b];
		sum[a]+=sum[b];
		sun[a]+=sun[b];
		qm(sun[a]);
		tag[a]+=sumb;
		return a;
	}
	int mid=l+r>>1;
	ls[a]=merge(ls[a],ls[b],l,mid);
	rs[a]=merge(rs[a],rs[b],mid+1,r);
	up(a);
	return a;
}
void clac(int u,LL val){
	for(int i=h[u];i;i=e[i].ne){
		int v=e[i].v;
		clac(v,val);
		suma=sumb=0;
		ans[u]-=sun[rt[v]]*val;
		qm(ans[u]);
		rt[u]=merge(rt[u],rt[v],1,n);
		if(!_) h[v]=rt[v]=0; 
	}
	ans[u]+=sun[rt[u]]*val;
	qm(ans[u]);
}
void upd(int u){
	for(int i=h[u];i;i=e[i].ne){
		int v=e[i].v;
		upd(v);
		ans[u]+=ans[v];
	}
	qm(ans[u]);
}
int LCA(int x,int y){
	int l=first[x],r=first[y];
	if(l>r) swap(l,r);
	int len=__lg(r-l+1);
	int L=st[l][len],R=st[r-(1<<len)+1][len];
	return deep[L]<deep[R]?seq[L]:seq[R];
}
void insert(int u){
	if(!tp){
		stk[++tp]=u;
		return;
	}
	int lca=LCA(u,stk[tp]);
	while(tp>1&&d[lca]<d[stk[tp-1]])
		add(stk[tp-1],stk[tp],1),tp--;
	if(d[lca]<d[stk[tp]]) add(lca,stk[tp--],1);
	if(stk[tp]!=lca) stk[++tp]=lca;
	stk[++tp]=u;
}
void work(int x){//将结点x推入其因数的vector，以及处理b[x] 
	for(int i=1;i*i<=x;i++)
	    if(x%i==0){
	    	V[i].emplace_back(x);
			if(x!=1) b[x]-=b[i];
			if(i!=x/i){
	     		V[x/i].emplace_back(x);
				if(i!=1) b[x]-=b[x/i];
	    	}
    	}
}
void clear(){//初始化别写错了 
    for(int i=1;i<=node;i++) rt[i]=ls[i]=rs[i]=sum[i]=sun[i]=tag[i]=0;
	idx=node=h[1]=rt[1]=0;
}
int main()
{
    scanf("%d%d",&n,&k);
	p[0]=1;
    for(int i=1;i<=n;i++) p[i]=p[i-1]*2%MOD;
	for(int i=1;i<n;i++){
		int x,y;
		scanf("%d%d",&x,&y);
		add(x,y,0);add(y,x,0);
	} 
	for(int i=1;i<=n;i++) scanf("%d",&a[i]);
	for(int i=1;i<=n;i++) scanf("%lld",&b[i]);
	for(int i=1;i<=n;i++) work(i),qm(b[i]); //更新 bi 
	dfs1(1);
	dfs2(1);
	for(int i=1;i<=num;i++) st[i][0]=i;
	for(int i=1;i<=__lg(num);i++)
	    for(int j=1;j+(1<<i)-1<=num;j++){
	    	int l=st[j][i-1],r=st[j+(1<<i-1)][i-1];
	    	if(deep[l]<deep[r]) st[j][i]=l;
	    	else st[j][i]=r;
		}
	memset(h,0,sizeof h);
	idx=0;
	for(int i=n;i>=1;i--){//从后往前处理，这样最后就不用重新建原树了 
		if(i==1) _=1;
		sort(V[i].begin(),V[i].end(),cmp);
		if(V[i][0]!=1) stk[++tp]=1;
		for(int j=0;j<V[i].size();j++) insert(V[i][j]);
		while(--tp) add(stk[tp],stk[tp+1],1);
		for(int j=0;j<V[i].size();j++) rt[V[i][j]]=modify(rt[V[i][j]],1,n,a[V[i][j]]);
		clac(1,b[i]);
		if(i==1) upd(1);//最后将儿子的贡献传给父亲 
		clear();
	}
	for(int i=1;i<=n;i++) printf("%lld ",ans[i]);
	return 0;
}
```
