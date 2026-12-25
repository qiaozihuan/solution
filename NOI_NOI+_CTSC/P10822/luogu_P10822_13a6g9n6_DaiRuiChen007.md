[Problem Link](https://www.luogu.com.cn/problem/P10822)

**题目大意**

> 给定 $a_1\sim a_n$，$q$ 次询问 $[l,r]$ 有多少子区间本质不同颜色数为奇数。
>
> 数据范围：$n,q\le 5\times 10^5$。

**思路分析**

设 $a_I$ 上一次出现为 $pre_i$，那么扫描线 $i-1\to i$ 时就会把 $l\in(pre_i,i]$ 范围的区间颜色数 $+1$。

维护奇偶性，我们要支持区间反转区间历史和。

类似区间加区间历史和，构造一个历史和标记，每个线段树节点维护：每次打历史标记时，当前节点的懒标记是处于反转还是未反转状态，对这两种情况分别记录次数即可。

信息合并和标记下传都是容易的。

时间复杂度：$\mathcal O((n+q)\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=5e5+5;
int n,q;
struct SegmentTree {
	int sum[MAXN<<2],len[MAXN<<2];
	bool tg[MAXN<<2];
	int t0[MAXN<<2],t1[MAXN<<2];
	ll hsum[MAXN<<2];
	void adt(int p,int z0,int z1,int rv) {
		hsum[p]+=1ll*z0*sum[p]+1ll*z1*(len[p]-sum[p]);
		if(tg[p]) t0[p]+=z1,t1[p]+=z0;
		else t0[p]+=z0,t1[p]+=z1;
		if(rv) tg[p]^=1,sum[p]=len[p]-sum[p];
	}
	void psd(int p) { adt(p<<1,t0[p],t1[p],tg[p]),adt(p<<1|1,t0[p],t1[p],tg[p]),t0[p]=t1[p]=tg[p]=0; }
	void psu(int p) { sum[p]=sum[p<<1]+sum[p<<1|1],hsum[p]=hsum[p<<1]+hsum[p<<1|1]; }
	void init(int l=1,int r=n,int p=1) {
		len[p]=r-l+1;
		if(l==r) return ;
		int mid=(l+r)>>1;
		init(l,mid,p<<1),init(mid+1,r,p<<1|1);
	}
	void upd(int ul,int ur,int l=1,int r=n,int p=1) {
		if(ul<=l&&r<=ur) return adt(p,0,0,1),void();
		int mid=(l+r)>>1; psd(p);
		if(ul<=mid) upd(ul,ur,l,mid,p<<1);
		if(mid<ur) upd(ul,ur,mid+1,r,p<<1|1);
		psu(p);
	}
	ll qry(int ul,int ur,int l=1,int r=n,int p=1) {
		if(ul<=l&&r<=ur) return hsum[p];
		int mid=(l+r)>>1; psd(p);
		if(ur<=mid) return qry(ul,ur,l,mid,p<<1);
		if(mid<ul) return qry(ul,ur,mid+1,r,p<<1|1);
		return qry(ul,ur,l,mid,p<<1)+qry(ul,ur,mid+1,r,p<<1|1);
	}
}	T;
ll ans[MAXN];
int a[MAXN],p[MAXN];
vector <array<int,2>> Q[MAXN];
signed main() {
	ios::sync_with_stdio(false);
	cin>>n,T.init();
	for(int i=1;i<=n;++i) cin>>a[i];
	cin>>q;
	for(int i=1,l,r;i<=q;++i) cin>>l>>r,Q[r].push_back({l,i});
	for(int i=1;i<=n;++i) {
		T.upd(p[a[i]]+1,i),p[a[i]]=i,T.adt(1,1,0,0);
		for(auto z:Q[i]) ans[z[1]]=T.qry(z[0],i);
	}
	for(int i=1;i<=q;++i) cout<<ans[i]<<"\n";
	return 0;
}
```
