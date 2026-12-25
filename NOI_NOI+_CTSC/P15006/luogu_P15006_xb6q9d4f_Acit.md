**思路**

先将节日按 $t$ 从小到大排序，并记 $f_i$ 表示在前 $i$ 个节日中庆祝了第 $i$ 个节日时的答案，则最终答案为 $f_i$ 的最大值。

考虑转移：$j$ 能对 $i$ 产生贡献，当且仅当 $t_i-t_j \ge dis_{i,j}$，直接暴力枚举 $j$ 可以做到 $O(n^2)$。

考虑优化：如果我们令 $j$ 到 $i$ 的路径经过某个特定点 $s$，那么上面的式子可以化为 $t_i-dis_{i,s} \ge t_j + dis_{s,j}$，我们可以用平衡树维护所有可能的转移点对应的右式，这样单次查询就是 $O(\log n)$ 的。

但是计算 $f_i$ 时我们不能枚举所有的 $s$，那有没有什么办法可以在保持正确性的前提下枚举尽量少的 $s$ 呢？建出点分树，将 $i$ 的所有祖先和 $i$ 自身当作关键点即可。不难证明，对于任意 $j$，$i$ 和 $j$ 间的简单路径一定至少经过上述点之一，因此这样做是对的。

时间复杂度 $O(n \log^2 n)$，空间复杂度 $O(n\log n)$。

**Code**

```cpp
#include<bits/stdc++.h>
#define int long long
#define forr(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
#define PII pair<int,int>
#define fi first
#define se second
#define mid ((l+r)>>1)
using namespace std;
const int N=2e5+10;
int n,q,sz[N],cnt=0,root[N],fa[N],vis[N],mn,pl,ts,rrot,f[N],anss,ssz[N],sn[N],top[N],ff[N],dep[N],ssum[N];
vector<int> e[N];
vector<PII> g[N];
PII ask[N];
int rd() {
	return 1ll*rand()*rand()%1000000007+1;
}
struct Node {
	int ls,rs,v,key,s,smx;
} tree[N<<5];
#define ls(k) tree[k].ls
#define rs(k) tree[k].rs
#define v(k) tree[k].v
#define key(k) tree[k].key
#define s(k) tree[k].s
#define smx(k) tree[k].smx
void mt(int k) {smx(k)=max(smx(ls(k)),max(smx(rs(k)),s(k)));}
int nd(int uu,int vv) {
	cnt++;
	key(cnt)=rd();
	v(cnt)=uu;
	smx(cnt)=s(cnt)=vv;
	return cnt;
}
void split(int k,int vv,int &x,int &y) {
	if(!k)return x=y=0,void();
	if(v(k)<=vv) {
		x=k;
		split(rs(k),vv,rs(k),y);
	} else {
		y=k;
		split(ls(k),vv,x,ls(k));
	}
	mt(k);
}
int merge(int x,int y) {
	if(!x||!y)return x+y;
	if(key(x)<key(y)) {
		rs(x)=merge(rs(x),y);
		mt(x);
		return x;
	} else {
		ls(y)=merge(x,ls(y));
		mt(y);
		return y;
	}
}
void getsz(int nw,int fr) {
	sz[nw]=1;
	for(auto i:e[nw]) {
		if(i==fr||vis[i])continue;
		getsz(i,nw);
		sz[nw]+=sz[i];
	}
}
void findc(int nw,int fr) {
	int mx=0;
	for(auto i:e[nw]) {
		if(i==fr||vis[i])continue;
		findc(i,nw);
		mx=max(mx,sz[i]);
	}
	mx=max(mx,ts-sz[nw]);
	if(mx<mn)mn=mx,pl=nw;
}
int getans(int rt,int vv) {
	int k1,k2;
	split(root[rt],vv,k1,k2);
	int aas=smx(k1);
	root[rt]=merge(k1,k2);
	return aas;
}
void ins(int rt,int vv,int ss) {
	int k1,k2;
	split(root[rt],vv,k1,k2);
	root[rt]=merge(merge(k1,nd(vv,ss)),k2);
}
int solve(int nw) {
	mn=0x3f3f3f3f;
	getsz(nw,nw);
	ts=sz[nw];
	findc(nw,nw);
	nw=pl;vis[nw]=1;
	for(auto i:e[nw]) 
		if(!vis[i]) 
			fa[solve(i)]=nw;
	return nw;
}
void dfs1(int nw,int ffa,int dp) {
	dep[nw]=dp;ff[nw]=ffa;ssz[nw]=1;int mx=0;
	for(auto i:e[nw]) {
		if(i==ffa)continue;
		dfs1(i,nw,dp+1);
		if(ssz[i]>mx)mx=ssz[i],sn[nw]=i;
		ssz[nw]+=ssz[i];
	}
}
void dfs2(int nw,int ffa,int tp) {
	top[nw]=tp;
	if(sn[nw])dfs2(sn[nw],nw,tp);
	for(auto i:e[nw]) {
		if(i==ffa||i==sn[nw])continue;
		dfs2(i,nw,i);
	}
}
int getlca(int u,int v) {
	while(top[u]!=top[v]) {
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		u=ff[top[u]];
	}
	if(dep[u]<dep[v])swap(u,v);
	return v;
}
void df3(int nw,int ffa) {
	for(auto i:g[nw]) {
		if(i.fi==ffa)continue;
		ssum[i.fi]=ssum[nw]+i.se;
		df3(i.fi,nw);
	}
}
int getdis(int u,int v) {return ssum[u]+ssum[v]-2*ssum[getlca(u,v)];}
signed main() {
	ios::sync_with_stdio(0);
	srand(time(0));
	cin>>n;
	forr(i,1,n-1) {
		int u,v,w;
		cin>>u>>v>>w;
		e[u].push_back(v);e[v].push_back(u);
		g[u].push_back({v,w});g[v].push_back({u,w});
	}
	dfs1(1,1,1);dfs2(1,1,1);df3(1,1);
	rrot=solve(1);
	cin>>q;
	forr(i,1,q)cin>>ask[i].se>>ask[i].fi;
	sort(ask+1,ask+1+q);
	forr(i,1,q) {
		int nw=ask[i].se,mxx=0;
		while(1) {
			mxx=max(mxx,getans(nw,ask[i].fi-getdis(ask[i].se,nw)));
			if(nw==rrot)break;
			nw=fa[nw];
		}
		f[ask[i].se]=mxx+1;
		anss=max(anss,f[ask[i].se]);
		nw=ask[i].se;
		while(1) {
			ins(nw,ask[i].fi+getdis(ask[i].se,nw),f[ask[i].se]);
			if(nw==rrot)break;
			nw=fa[nw];
		}
	}
	cout<<anss;
	return 0;
}

```
