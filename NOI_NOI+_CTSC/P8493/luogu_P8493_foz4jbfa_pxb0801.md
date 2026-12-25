很好的题！

题目每次有关于编号的区间修改，而显然编号和树结构没有任何关系，这提示我们要把贡献拆到每个点上。

先考虑不带修的情况。

考虑朴素的 dp，设 $f_x$ 表示节点 $x$ 为 $1$ 的方案数，$g_x$ 为节点 $x$ 的总方案数。

这里有一步重要的转化，对于一个节点，如果他的孩子有 $k$ 个 $1$，那么他本身就有 $k$ 种选法使他为 $1$。

于是我们就可以将贡献拆到每个为 $1$ 的孩子上，容易得到 $f_x=\sum_{y\in child_x} (f_y\times \sum_{z\in child_x\cap z\neq y} g_z)$。

再具体一些，将贡献分给叶子节点，那么答案实际上，就是每个叶子节点，把他到根的每个祖先，除了到他这个方向的孩子以外的孩子的 $g$ 之积的乘积。

很显然 $g$ 数组是可以预处理的，而由于模数不是质数，再对每个节点维护孩子 $g$ 值的前缀积和后缀积即可。

这样就可以求出每个叶子节点的贡献了，用线段树维护，支持区间反转即可。

::::success[code]

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int mod=1000002022;
int n,m,fa[200005],a[100005];
ll sz[200005],c[100005];
vector<int> g[200005];
vector<ll> cntl[200005],cntr[200005];
struct segtree{
	ll sum[400005],tr[400005];
	bool rev[400005];
	void push_up(int x){
		sum[x]=(sum[x<<1]+sum[x<<1|1])%mod;
		tr[x]=(tr[x<<1]+tr[x<<1|1])%mod;
	}
	void push_down(int x){
		if(!rev[x]) return;
		rev[x<<1]^=1,rev[x<<1|1]^=1;
		tr[x<<1]=(sum[x<<1]-tr[x<<1]+mod)%mod;
		tr[x<<1|1]=(sum[x<<1|1]-tr[x<<1|1]+mod)%mod;
		rev[x]=0;
	}
	void build(int x,int l,int r){
		if(l==r){
			sum[x]=c[l];
			if(a[l]) tr[x]=c[l];
			return;
		}
		int mid=l+r>>1;
		build(x<<1,l,mid);
		build(x<<1|1,mid+1,r);
		push_up(x);
	}
	void update(int x,int l,int r,int L,int R){
		if(l>=L&&r<=R){
			rev[x]^=1;
			tr[x]=(sum[x]-tr[x]+mod)%mod;
			return;
		}
		push_down(x);
		int mid=l+r>>1;
		if(mid>=L) update(x<<1,l,mid,L,R);
		if(mid<R) update(x<<1|1,mid+1,r,L,R);
		push_up(x);
	}
}seg;
void dfs(int x){
	cntl[x].push_back(1);
	sz[x]=(g[x].size()? g[x].size():1);
	int l=g[x].size();
	for(int y:g[x]){
		dfs(y);
		cntl[x].push_back(cntl[x].back()*sz[y]%mod);
		sz[x]=sz[x]*sz[y]%mod;
	}
	cntr[x].resize(l+1);
	cntr[x][l]=1;
	for(int i=l-1;i>=0;i--){
		cntr[x][i]=cntr[x][i+1]*sz[g[x][i]]%mod;
	}
}
void dfs2(int x,ll nw){
	int l=g[x].size();
	if(!l) c[x-n]=nw;
	for(int i=0;i<l;i++){
		dfs2(g[x][i],nw*cntl[x][i]%mod*cntr[x][i+1]%mod);
	}
}
void init(int n,int m,vector<int> p,vector<int> a){
	::n=n,::m=m;
	for(int i=2;i<=n+m;i++){
		fa[i]=p[i-1]+1;
		g[fa[i]].push_back(i);
	}
	for(int i=1;i<=m;i++){
		::a[i]=a[i-1];
	}
	dfs(1);
	dfs2(1,1);
	seg.build(1,1,m);
}
int count_ways(int l,int r){
	seg.update(1,1,m,l-n+1,r-n+1);
	return seg.tr[1];
}
```

::::
