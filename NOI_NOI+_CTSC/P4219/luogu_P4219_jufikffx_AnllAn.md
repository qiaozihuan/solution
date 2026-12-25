看了一眼没见到一样的做法，思路差不多的那篇用的是树状数组，这里提供一篇树剖线段树+并查集的思路。

## 思路
比较容易发现这道题维护出**当前**时刻的自身子树大小即根节点编号就可以结束了。我们知道它最后会形成一片森林，所以不妨先离线把最后的模样勾勒出。

初始时每个点都是孤立的，即我们有 $n$ 棵树。每新出现一条边，就会将某两棵树合并。对于一条边 $(x,y)$ 而言，我们不妨钦定 $x$ 是父节点，$y$ 是子节点。对于一次合并，我们需要更新部分节点的子树大小，即 $y$ 到 $rt_y$ 的路径上的所有节点都加上 $siz_x$。路径加是树剖线段树很擅长的事情，我们直接在最开始建出的树上进行树剖线段树即可。

除此以外，我们还需要将 $x$ 的整棵子树的 $rt$ 进行更新。如果直接用线段树的话会出问题，因为没办法很好地用一个区间维护当前在 $x$ 子树内的点，原因是 dfn 序和处理当前哪些点联通的关系不大。至于连通性，我们可以拿并查集进行维护。不妨在每次合并 $x,y$ 时额外将它们并到一起，就说明它们是一颗子树上的了。至于如何快速得到根节点编号，我们每次将 $x$ 所在的连通块并入 $y$ 所在的连通块中，因为在森林里 $y$ 是 $x$ 的父亲，所以这样合并后 $Findfa(x)$ 一定就是当前 $rt_x$。

处理完以上这道题就做完了，并查集的时间复杂度远小于树剖线段树，又因 $n,q$ 同级，因此时间复杂度应是 $O(n\log^2n)$。

## 代码
```cpp
#include<vector>
#include<iostream>
#define lc p<<1
#define rc p<<1|1
#define int long long
#define mid (tr[p].l+tr[p].r)/2
using namespace std;
const int N=1e5+5;
struct X{int l,x;};
struct Y{int f,l;};
struct Tr{
	int l,r,sum,laz;
}tr[N*6];
int n,m,tid,ed[N],faa[N];
int fas[N],siz[N],dep[N],son[N];
int tot,top[N],cnt[N],id[N];
vector<Y> que[N];
vector<X> edges[N];
void dfs1(int x,int fa){
	fas[x]=fa,dep[x]=dep[fa]+1,siz[x]=1;
	for(auto p:edges[x]){
		int l=p.l,a=p.x;if(l==fa) continue;
		ed[a]=l;dfs1(l,x);siz[x]+=siz[l];
		if(siz[l]>siz[son[x]]) son[x]=l;
	}
}
void dfs2(int x,int y){
	top[x]=y;id[x]=++tot;
	if(son[x]) dfs2(son[x],y);
	for(auto p:edges[x])
		if(p.l!=son[x]&&p.l!=fas[x]) dfs2(p.l,p.l);
}
void pushup(int p){
	tr[p].sum=tr[lc].sum+tr[rc].sum;
}
void build(int l,int r,int p){
	tr[p]={l,r};
	if(l==r){
		tr[p].sum=1;
		return;
	}
	build(l,mid,lc);build(mid+1,r,rc);
	pushup(p);
}
void uplz(int p,int k){
	tr[p].laz+=k;
	tr[p].sum+=(tr[p].r-tr[p].l+1)*k;
}
void pushdown(int p){
	int k=tr[p].laz;tr[p].laz=0;
	if(k) uplz(lc,k),uplz(rc,k);
}
void update(int l,int r,int p,int k){
	if(l<=tr[p].l&&tr[p].r<=r)
		return uplz(p,k);
	pushdown(p);
	if(l<=mid) update(l,r,lc,k);
	if(mid<r) update(l,r,rc,k);
	pushup(p);
}
int Find(int a,int p){
	if(tr[p].l==tr[p].r) return tr[p].sum;
	pushdown(p);
	if(a<=mid) return Find(a,lc);
	return Find(a,rc);
}
void add(int x,int fa,int k){
	while(top[x]!=top[fa]){
		update(id[top[x]],id[x],1,k);
		x=fas[top[x]];
	}
	update(id[fa],id[x],1,k);
}
int Findfa(int x){
	if(x!=faa[x]) faa[x]=Findfa(faa[x]);
	return faa[x];
}
void HB(int x,int y){
	int fx=Findfa(x),fy=Findfa(y);
	faa[fx]=fy;
	add(fas[x],fy,Find(id[x],1));
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;char op;int x,y;
	for(int i=1;i<=m;i++){
		cin>>op>>x>>y;
		if(op=='A'){
			edges[x].push_back({y,++tid});
			edges[y].push_back({x,tid});
		}
		else que[tid].push_back({x,y});
	}
	for(int i=1;i<=n;i++) faa[i]=i;
	for(int i=1;i<=n;i++){
		if(fas[i]) continue;
		dfs1(i,0);dfs2(i,i);
	}
	build(1,n,1);
	for(int i=1;i<=tid;i++){
		HB(ed[i],fas[ed[i]]);
		for(auto p:que[i]){
			int f=p.f,l=p.l;
			if(dep[f]<dep[l]) swap(f,l);
			int rt=Findfa(f);
			int a=Find(id[f],1),b=Find(id[rt],1);
			cout<<a*(b-a)<<'\n';
		}
	}
	return 0;
}
```
