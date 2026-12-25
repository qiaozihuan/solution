## 题面

[题目传送门](https://www.luogu.com.cn/problem/P10599)

## 前言

好好读题捏。

## 正文

先看查询，这里可以分为两个部分考虑。

1. $u$ 的子树部分。
2. 从 $v$ 到 $fa[u]$ 的部分。

我们一个一个看。

子树部分直接树形背包：设 $f_i$ 为选 $i$ 个人的收益之和，发现 $m$ 很小，$m^2\log n$ 能过（在代码中，我直接做了一个 `dp` 矩阵）。

链部分，让求最大值，树剖就完了。

那么修改就好办了，用线段树修改就行力。

## 代码

```
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e4+4;
int n,m,A,B,Q,fa[N],cnt,head[N],X=1<<16,Y=(1ll<<31)-1;
struct node{
	int f[55];
	void init(){memset(f,0,sizeof(f));}
}treemax[N<<2],treesum[N<<2],E,a[N],oo;
struct Node{int to,nxt;}e[N];
void add(int u,int v){
	e[++cnt].nxt=head[u];
	head[u]=cnt;
	e[cnt].to=v;	
}
int siz[N],deep[N],top[N],id[N],son[N];
void dfs1(int x){
	//cout<<x<<endl;
	siz[x]=1;
	deep[x]=deep[fa[x]]+1;
	for(int i=head[x];i;i=e[i].nxt){
		int y=e[i].to;
	//	cout<<x<<" "<<y<<endl;
		if(y==fa[x])continue;
		dfs1(y);
		siz[x]+=siz[y];
		if(siz[y]>siz[son[x]])son[x]=y;
	}
}
int ans,w[N];
void dfs2(int x,int topx){
	id[x]=++ans;
	top[x]=topx;
	w[ans]=x;
	if(!son[x])return;
	dfs2(son[x],topx);
	for(int i=head[x];i;i=e[i].nxt){
		int y=e[i].to;
		if(fa[x]==y||y==son[x])continue;
		dfs2(y,y);
	}
}
inline int op(){
    A=((A^B)+B/X+B*X)&Y;
    B=((A^B)+A/X+A*X)&Y;
    return (A^B)%Q;
}
void get(){
	for(int i=1;i<=m;i++){
		E.f[i]=op();
	}
	sort(E.f+1,E.f+m+1);
}
int ls(int p){return p<<1;}
int rs(int p){return p<<1|1;}
inline node operator +(node p,node q){
    for(int i=0;i<=m;i++)p.f[i]=max(p.f[i],q.f[i]);
    return p;
}
inline node operator *(node p,node q){
    node ret;ret.init();
    for(int i=0;i<=m;i++)
        for(int j=0;i+j<=m;j++)ret.f[i+j]=max(ret.f[i+j],p.f[i]+q.f[j]);
    return ret;
}
void pushup(int p){
	treemax[p]=treemax[ls(p)]+treemax[rs(p)];
	treesum[p]=treesum[ls(p)]*treesum[rs(p)];
}
void build(int p,int pl,int pr){
	if(pl==pr){
		treemax[p]=treesum[p]=a[w[pl]];
		return;
	}
	int mid=(pl+pr)>>1;
	build(ls(p),pl,mid);
	build(rs(p),mid+1,pr);
	pushup(p);
}
void update(int p,int pl,int pr,int L){
	if(pl==pr){
		treesum[p]=treemax[p]=E;
		return;
	}
	int mid=(pl+pr)>>1;
	if(L<=mid)update(ls(p),pl,mid,L);
	else update(rs(p),mid+1,pr,L);
	pushup(p);
}
node querysum(int p,int pl,int pr,int L,int R){
	if(L<=pl&&pr<=R)return treesum[p];
	int mid=(pl+pr)>>1;
	if(R<=mid)return querysum(ls(p),pl,mid,L,R);
    if(L>mid)return querysum(rs(p),mid+1,pr,L,R);
    return querysum(ls(p),pl,mid,L,R)*querysum(rs(p),mid+1,pr,L,R);
}
node querymax(int p,int pl,int pr,int L,int R){
	if(L<=pl&&pr<=R)return treemax[p];
	int mid=(pl+pr)>>1;
	if(R<=mid)return querymax(ls(p),pl,mid,L,R);
    if(L>mid)return querymax(rs(p),mid+1,pr,L,R);
    return querymax(ls(p),pl,mid,L,R)+querymax(rs(p),mid+1,pr,L,R);
}
node query(int x,int y){
	node res;res.init();
	if(x==y)return res;
	x=fa[x];
	while(top[x]!=top[y]){
		if(deep[top[x]]<deep[top[y]])swap(x,y);
		res=res+querymax(1,1,n,id[top[x]],id[x]);
		x=fa[top[x]];
	}
	if(deep[x]>deep[y])swap(x,y);
	res=res+querymax(1,1,n,id[x],id[y]);
	return res;
}
signed main(){
	cin>>n>>m>>A>>B>>Q;
	for(int i=2;i<=n;i++){
		cin>>fa[i];
		add(fa[i],i);
	//	cout<<fa[i]<<" "<<i<<endl;
	}
	//cout<<1;
	dfs1(1);
//	cout<<1;
	dfs2(1,1);
//	cout<<2;
	for(int i=1;i<=n;i++){
		get();
		a[i]=E;
	}
//	cout<<3;
	build(1,1,n);
//	cout<<4;
	int C;
	cin>>C;
	while(C--){
		int op,x,y;
		cin>>op>>x;
		if(op==0)get(),update(1,1,n,id[x]);
		else{
			cin>>y;
			oo=querysum(1,1,n,id[x],id[x]+siz[x]-1)*query(x,y);
			cout<<oo.f[m]<<endl;
		}
	}
	return 0;
}
```

## 后记

不要把链前写错了。

本蒟蒻链前写成了。

```
void add(int u,int v){
    e[++cnt].to=v;	
	head[u]=cnt;
    e[cnt].nxt=head[u];
}
```

调了一下午。
