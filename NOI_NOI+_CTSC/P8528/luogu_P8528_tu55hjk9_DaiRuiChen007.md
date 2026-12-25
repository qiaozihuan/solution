[Problem Link](https://www.luogu.com.cn/problem/P8528)

**题目大意**

> 给定 $n$ 个点的树，$m$ 次询问 $[l,r]$ 中有多少个子区间构成虚树。
>
> 数据范围：$n,m\le 2\times 10^5$。

**思路分析**

对于三个点 $\mathrm{LCA}(u,v)=w$：

- 如果 $u<w<v$ 没有影响。
- 如果 $u<v<w$ 那么会把 $l\le u,r\in[v,w)$ 的区间删除。
- 如果 $w<u<v$ 那么会删除 $w<l,r\ge v$ 的区间删除。

很显然对于 LCA 相同的若干点对，如果 $[u,v]$ 构成包含关系，那么只保留被包含的一个一定不劣。

那么根据第一类支配点对的结论，dsu on tree 合并时，只插入每个点的前驱后继线段，可以得到 $\mathcal O(n\log n)$ 对点。

然后就是一个形如数矩形面积并的问题，线段树维护区间删除次数 $\pm 1$，删除次数最小值权值 $+1$，求区间权值和。

时间复杂度 $\mathcal O(n\log^2n+m\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=2e5+5;
int n,m,a[MAXN];
ll ans[MAXN];
vector <int> G[MAXN];
set <int> F[MAXN];
vector <array<int,3>> op[MAXN];
vector <array<int,2>> qy[MAXN];
void ins(int u,int v,int r) {
	if(r<u) op[v].push_back({r+1,u,1});
	if(v<r) op[v].push_back({1,u,1}),op[r].push_back({1,u,-1});
}
void dfs(int u) {
	for(int v:G[u]) {
		dfs(v);
		if(F[v].size()>F[u].size()) swap(F[u],F[v]);
		for(int x:F[v]) {
			auto it=F[u].upper_bound(x);
			if(it!=F[u].end()) ins(x,*it,a[u]);
			if(it!=F[u].begin()) ins(*--it,x,a[u]);
		}
		for(int x:F[v]) F[u].insert(x);
	}
	F[u].insert(a[u]);
}
struct SegmentTree {
	ll sum[MAXN<<2];
	int btg[MAXN<<2],stg[MAXN<<2],mn[MAXN<<2],mc[MAXN<<2];
	void psu(int p) {
		mn[p]=min(mn[p<<1],mn[p<<1|1]),sum[p]=sum[p<<1]+sum[p<<1|1];
		mc[p]=(mn[p<<1]==mn[p]?mc[p<<1]:0)+(mn[p<<1|1]==mn[p]?mc[p<<1|1]:0);
	}
	void adtb(int p,int k) { btg[p]+=k,mn[p]+=k; }
	void adts(int p,int k) { stg[p]+=k,sum[p]+=1ll*k*mc[p]; }
	void psd(int p) {
		if(btg[p]) adtb(p<<1,btg[p]),adtb(p<<1|1,btg[p]),btg[p]=0;
		if(stg[p]) {
			if(mn[p<<1]==mn[p]) adts(p<<1,stg[p]);
			if(mn[p<<1|1]==mn[p]) adts(p<<1|1,stg[p]);
			stg[p]=0;
		}
	}
	void init(int l=1,int r=n,int p=1) {
		mc[p]=r-l+1;
		if(l==r) return ;
		int mid=(l+r)>>1;
		init(l,mid,p<<1),init(mid+1,r,p<<1|1);
		psu(p);
	}
	void add(int ul,int ur,int z,int l=1,int r=n,int p=1) {
		if(ul<=l&&r<=ur) {
			if(z) adtb(p,z);
			else if(!mn[p]) adts(p,1);
			return ;
		}
		int mid=(l+r)>>1; psd(p);
		if(ul<=mid) add(ul,ur,z,l,mid,p<<1);
		if(mid<ur) add(ul,ur,z,mid+1,r,p<<1|1);
		psu(p);
	}
	ll qry(int ul,int ur,int l=1,int r=n,int p=1) {
		if(ul<=l&&r<=ur) return sum[p];
		int mid=(l+r)>>1; ll s=0; psd(p);
		if(ul<=mid) s+=qry(ul,ur,l,mid,p<<1);
		if(mid<ur) s+=qry(ul,ur,mid+1,r,p<<1|1);
		return s;
	}
}	T;
signed main() {
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;++i) cin>>a[i];
	for(int i=2,fz;i<=n;++i) cin>>fz,G[fz].push_back(i);
	dfs(1);
	for(int i=1,l,r;i<=m;++i) cin>>l>>r,qy[r].push_back({l,i});
	T.init();
	for(int i=1;i<=n;++i) {
		for(auto o:op[i]) T.add(o[0],o[1],o[2]);
		T.add(1,i,0);
		for(auto o:qy[i]) ans[o[1]]=T.qry(o[0],i);
	}
	for(int i=1;i<=m;++i) cout<<ans[i]<<"\n";
	return 0;
}
```
