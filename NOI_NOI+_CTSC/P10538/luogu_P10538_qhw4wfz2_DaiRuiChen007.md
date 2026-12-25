[Problem Link](https://www.luogu.com.cn/problem/P10538)

**题目大意**

> $n$ 个点的城市，$m$ 条线路有起点、终点、开始时间、结束时间、费用，还有 $q$ 个限制表示 $[l,r]$ 时间段内，可以在某条线路上免费吃饭，或者在某个城市 $u$ 以 $w_u$ 的代价吃饭，求 $1\to n$ 的最短路（所有限制都要满足）。
>
> 数据范围：$n,m,q\le10^5$。

**思路分析**

直接建图最短路较为困难，考虑 dp，用 $f_e$ 表示走到 $e$ 的最短花费。

按每条路径的开始时间或结束时间排序，那么转移一定是从前到后的，对于每条边 $i$，设其起点为 $x$，开始时间为 $s$。

我们就要在所有以 $x$ 为终点的边 $j$ 中求出一条，设其结束时间为 $t$，那么 $j\to i$ 的转移系数就是 $f_j$ 加上 $w_x$ 倍的 $(s,t)$ 范围内限制个数。

暴力转移复杂度是平方的，考虑优化。

我们发现转移的代价函数是区间内限制数个数，这显然满足四边形不等式，故有决策单调性。

考虑二分优化，每次求出一条新的边 $i$ 的 $f_i$ 后，就在 $i$ 终点对应的数据结构上插入 $f_i$ 这个决策，在值域上二分出最小的 $x$ 使得 $i$ 是 $x$ 的最优决策，这是简单的。

查询一条边的 $f_i$ 就在其起点的数据结构上二分出开始时间所属的决策。

二分的时候要做一个静态二维数点，主席树维护即可。

时间复杂度 $\mathcal O(m\log^2 V)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
typedef vector<int> vi;
const int MAXN=1e5+5,V=1e9+5;
const ll inf=1e18;
struct SegmentTree {
	int tot,sum[MAXN*32],ls[MAXN*32],rs[MAXN*32];
	void ins(int u,int l,int r,int q,int &p) {
		sum[p=++tot]=sum[q]+1;
		if(l==r) return ;
		int mid=(l+r)>>1;
		if(u<=mid) ins(u,l,mid,ls[q],ls[p]),rs[p]=rs[q];
		else ins(u,mid+1,r,rs[q],rs[p]),ls[p]=ls[q];
	}
	int qry(int u,int l,int r,int p) {
		if(!p||u<=l) return sum[p];
		int mid=(l+r)>>1,s=0;
		if(u<=mid) s=qry(u,l,mid,ls[p]);
		return s+qry(u,mid+1,r,rs[p]);
	}
}	TR;
int n,m,q,rt[MAXN];
struct Seg {
	int l,r;
	bool operator <(const Seg &oth) const { return r<oth.r; }
}	o[MAXN];
struct Edge {
	int u,v,a,b,w;
}	e[MAXN];
int qry(int l,int r) {
	if(l>r) return 0;
	int i=upper_bound(o+1,o+q+1,Seg{l,r})-o-1;
	return TR.qry(l,1,V,rt[i]);
}
struct ds {
	int w;
	struct info {
		int l,r,x; ll d;
	};
	vector <info> q;
	ll f(const info&p,int x) {
		if(p.x>x) return inf;
		return p.d+1ll*w*qry(p.x+1,x-1);
	}
	#define tl (q.back())
	void ins(int x,ll d) {
		info z={0,0,x,d};
		while(q.size()&&f(tl,tl.l)>=f(z,tl.l)) q.pop_back();
		if(q.empty()) return q.push_back({x,V,x,d});
		int l=tl.l,r=tl.r,s=r+1;
		while(l<=r) {
			int mid=(l+r)>>1;
			if(f(tl,mid)>=f(z,mid)) s=mid,r=mid-1;
			else l=mid+1;
		}
		if(s<=V) q.back().r=s-1,q.push_back({s,V,x,d});
	}
	#undef tl
	ll calc(int x) {
		if(q.empty()) return -1;
		int l=0,r=q.size()-1,i=r;
		while(l<=r) {
			int mid=(l+r)>>1;
			if(x<=q[mid].r) i=mid,r=mid-1;
			else l=mid+1;
		}
		if(x<q[i].x) return -1;
		return f(q[i],x);
	}
}	dp[MAXN];
ll Main() {
	sort(o+1,o+q+1);
	for(int i=1;i<=q;++i) TR.ins(o[i].l,1,V,rt[i-1],rt[i]);
	sort(e+1,e+m+1,[&](auto s,auto t){ return s.b<t.b; });
	dp[1].ins(0,0);
	for(int i=1;i<=m;++i) {
		ll f=dp[e[i].u].calc(e[i].a);
		if(~f) dp[e[i].v].ins(e[i].b,f+e[i].w);
	}
	return dp[n].calc(V);
}
ll solve(int N,int M,int W,vi T,vi X,vi Y,vi A,vi B,vi C,vi L,vi R) {
	n=N,m=M,q=W;
	for(int i=1;i<=n;++i) dp[i].w=T[i-1];
	for(int i=0;i<m;++i) e[i+1]={X[i]+1,Y[i]+1,A[i],B[i],C[i]};
	for(int i=0;i<q;++i) o[i+1]={L[i],R[i]};
	return Main();
}
```
