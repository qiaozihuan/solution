四个月前模拟赛原题今天才找到，真服了。

提供一个单 $\log$ 做法，**不需要**高级数据结构。

## Solution

>二分时，如果要减小复杂度，每次二分可以保留确定部分的信息。


记原题的 $d$ 在下文中为 $m$。


考虑求出 $t_i$ 表示 $i$ 号点被取完的时刻。如果有了所有的 $t_i$，由于颜色相同的只能计入一次贡献，我们要求一个点在某个时刻被激活当且仅当祖先同色点都被取完，此时可以有贡献。那么可以 dfs 序来刻画一个子树。以横轴为时间，纵轴为 dfs 序，此时就可以在 dfs 来插入若干矩形表示矩形 $+1$，对于一个操作的答案就是二维平面上单点的和，可以用扫描线加树状数组维护。

考虑如何求 $t_i$，我们可以整体二分，设当前二分的时间为 $[l,r]$。如果单层使用树状数组维护，常数虽然很小，但是复杂度是双 $\log$，无法通过模拟赛原题。整体二分就需要在 $mid$ 时刻计算出每个点被经过的次数。判断哪些点被取完。如果被取完就染黑，否则染为白色。我们希望单层做到线性 check。所有商人都是从根往下走，考虑将整棵树分为两棵，$T_1$ 只包含黑点，$T_2$ 只包含白点：将所有白点找到祖先中首个白点；所有黑点找到祖先中首个黑点。对于 $[l,mid]$ 时刻每个操作的终点 $h$ 可以直接改为 $h$ 祖先中首个黑点；对于 $[mid+1,r]$ 每个操作终点改为 $h$ 祖先中首个白点。直接递归做即可。同时需要维护 $T_1,T_2$ 上每个点的父亲，统计经过次数可以使用树上差分的思想，对于二分对象保持原树的 dfs 序的偏序关系。这样减小复杂度的主要思想如开头所示。

时间复杂度 $\mathcal O((n+m)\log m)$。

## Code
```cpp
// 私は猫です

#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define pb push_back
#define mkp make_pair
#define fi first
#define se second
#define inf 1000000000
#define infll 1000000000000000000ll
#define pii pair<int,int>
#define rep(i,a,b,c) for(int i=(a);i<=(b);i+=(c))
#define per(i,a,b,c) for(int i=(a);i>=(b);i-=(c))
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define dF(i,a,b) for(int i=(a);i>=(b);i--)
#define cmh(sjy) while(sjy--)
#define lowbit(x) (x&(-x))
#define HH printf("\n")
#define eb emplace_back
#define poly vector<int>
using namespace std;
int read(){
	int x=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return x*f;
}
inline void chkmax(int &x,int y){ x=max(x,y); }
inline void chkmin(int &x,int y){ x=min(x,y); }
const int mod=998244353,maxn=800005;
vector<int>g[maxn];
int a[maxn],col[maxn],ans[2000005],h[2000005],n,m,rev[maxn],dfn[maxn],siz[maxn],tim;
int qwq[maxn],fa[maxn];
void init_dfs(int u,int f=0){
	rev[dfn[u]=++tim]=u,siz[u]=1,fa[u]=f;
	for(int v:g[u])if(v^f)init_dfs(v,u),siz[u]+=siz[v];
}
struct DS1{
	int t[2000005],N;
	void clear(){ F(i,1,N)t[i]=0; }
	void add(int x,int y){ if(!x)return; for(;x<=N;x+=lowbit(x))t[x]+=y; }
	void add(int l,int r,int x){ add(l,x),add(r+1,-x); }
	int query(int x){ int R=0; for(;x;x^=lowbit(x))R+=t[x]; return R; }
	int query(int l,int r){ return query(r)-query(l-1); }
}t1;
int V[maxn],Vl[maxn],Vr[maxn],cnt[maxn],up[2000005];
pii tmp[maxn];
void find(int l,int r,int x,int y){
	if(x>y)return;
	if(l==r){
		F(i,x,y)qwq[V[i]]=l;
		return;
	}
	int mid=(l+r)>>1;
	F(i,x,y)cnt[V[i]]=0;
	F(i,l,mid)++cnt[up[i]];
	dF(i,y,x)cnt[fa[V[i]]]+=cnt[V[i]];
	auto chk=[&](int u){ return cnt[u]<a[u]; };
	F(i,x,y){
		const int u=V[i];
		if(chk(fa[u]))tmp[u]=mkp(fa[u],tmp[fa[u]].se);
		else tmp[u]=mkp(tmp[fa[u]].fi,fa[u]);
	}
	F(i,l,mid)if(chk(up[i]))up[i]=tmp[up[i]].se;
	F(i,mid+1,r)if(!chk(up[i]))up[i]=tmp[up[i]].fi;
	int cnt1=0,cnt2=0;
	F(i,x,y){
		const int u=V[i];
		if(!chk(u))Vl[++cnt1]=u,fa[u]=tmp[u].se;
		else Vr[++cnt2]=u,fa[u]=tmp[u].fi,a[u]-=cnt[u];
	}
	F(i,1,cnt1)V[x+i-1]=Vl[i];
	F(i,1,cnt2)V[x+cnt1+i-1]=Vr[i];
	find(l,mid,x,x+cnt1-1);
	find(mid+1,r,x+cnt1,y);
}
vector<array<int,3>>qu[maxn];
void ins_mat(int l1,int r1,int l2,int r2){
	if(l1>r1||l2>r2)return;
	qu[l2].push_back({l1,r1,1});
	qu[r2+1].push_back({l1,r1,-1});
}
int lst[maxn];
void dfs(int u,int f=0){
	int t=lst[col[u]];
	ins_mat(t+1,qwq[u],dfn[u],dfn[u]+siz[u]-1);
	chkmax(lst[col[u]],qwq[u]);
	for(int v:g[u])if(v^f)dfs(v,u);
	lst[col[u]]=t;
}
void solve(){
	n=read(),m=read();
	F(i,1,n)a[i]=read();
	F(i,1,n)col[i]=read();
	F(i,1,m)up[i]=h[i]=read();
	F(i,1,n-1){
		int u=read(),v=read();
		g[u].push_back(v),g[v].push_back(u);
	}init_dfs(1);
	F(i,1,n)V[i]=rev[i];
	find(0,m+1,1,n),dfs(1);
	t1.N=m;
	F(i,1,n)g[i].clear();
	F(i,1,m)g[h[i]].push_back(i);
	F(i,1,n){
		for(auto [l,r,x]:qu[i])t1.add(l,r,x);
		for(int x:g[rev[i]])ans[x]=t1.query(x);
	}
	F(i,1,m)printf("%d ",ans[i]);
}
```
