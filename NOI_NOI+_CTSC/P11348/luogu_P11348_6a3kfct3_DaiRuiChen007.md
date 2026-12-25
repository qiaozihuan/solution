[Problem Link](https://www.luogu.com.cn/problem/P11348)

**题目大意**

> 给定 $\{a_n\},\{b_n\},\{c_m\},\{d_m\}$，其中 $a,c$ 递增，$b,d$ 递减，$q$ 次询问 $\max_{l_1\le i\le r_1}\max_{l_2\le j\le r_2}(a_i+c_j)(b_i+d_j)$。
>
> 数据范围：$n,m,q\le 10^5$。

**思路分析**

首先考虑全局询问，容易发现对于每个 $i$，最优的 $j$ 具有决策单调性，即 $a_i$ 越大匹配的 $c_j$ 越小。

那么我们可以考虑对序列 $c,d$ 分块，设块长为 $B$。

对于 $[l_2,r_2]$ 内部的每个整块，我们离线逐块处理，用单调队列优化决策单调性 dp，可以做到 $\mathcal O(n+B\log n)$ 的复杂度求出每个 $i$ 在当前块内匹配 $j$ 得到的最大权值，然后静态 RMQ 即可。

然后考虑散块，可以看作 $\mathcal O(qB)$ 个 $l_2=r_2$ 的询问，此时对 $[l_1,r_1]$ CDQ 分治。

如果 $l_1\le mid<r_1$，那么分成 $[l_1,mid],(mid,r_1]$ 两个部分，分别扫描线，动态维护单调队列优化 dp，查询的时候直接在单调队列上二分 $l_2$ 所属的决策即可。

注意到 $\mathcal O(qB)$ 个询问实际上是 $\mathcal O(q)$ 个长度和 $\mathcal O(qB)$ 的区间，那么对于每个区间二分 $l_2$ 所属的决策，$l_2+1\sim r_2$ 所属的决策可以直接算出。

时间复杂度 $\mathcal O(n\log^2n+qB)$。

假设 $n,m,q$ 同阶，瓶颈在于整块处理处的静态 RMQ，代码中采用 zkw 线段树。

时间复杂度 $\mathcal O(n\log^2n+n\sqrt {n\log n})$。

如果使用 $\mathcal O(n)-\mathcal O(1)$ RMQ 可以做到 $\mathcal O(n\log^2n+n\sqrt n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=1e5+5,B=500;
int n,m,q;
ll a1[MAXN],b1[MAXN],a2[MAXN],b2[MAXN],ans[MAXN];
int bl[MAXN],lp[MAXN],rp[MAXN];
ll w(int i,int j) { return (a1[i]+a2[j])*(b1[i]+b2[j]); }
int l1[MAXN],r1[MAXN],l2[MAXN],r2[MAXN];
struct info { int l,r,x; } st[MAXN];
vector <int> qy[MAXN];
void cdq(int l,int r,vector<int>&qid) {
	if(l==r) {
		for(int o:qid) {
			int ql=l2[o],qr=r2[o];
			if(bl[ql]==bl[qr]) for(int j=l2[o];j<=r2[o];++j) ans[o]=max(ans[o],w(l,j));
			else {
				for(int j=ql;j<=rp[bl[ql]];++j) ans[o]=max(ans[o],w(l,j));
				for(int j=lp[bl[qr]];j<=qr;++j) ans[o]=max(ans[o],w(l,j));
			}
		}
		return ;
	}
	int mid=(l+r)>>1;
	vector <int> QL,QR;
	for(int i=l;i<=r;++i) qy[i].clear();
	for(int o:qid) {
		if(r1[o]<=mid) QL.push_back(o);
		else if(mid<l1[o]) QR.push_back(o);
		else qy[l1[o]].push_back(o),qy[r1[o]].push_back(o);
	}
	for(int i=mid,tp=0;i>=l;--i) {
		while(tp&&w(st[tp].x,st[tp].l)<=w(i,st[tp].l)) --tp;
		if(!tp) st[++tp]={1,m,i};
		else {
			int ul=st[tp].l,ur=st[tp].r,p=ul;
			while(ul<=ur) {
				int um=(ul+ur)>>1;
				if(w(st[tp].x,um)>w(i,um)) p=um,ul=um+1;
				else ur=um-1;
			}
			st[tp].r=p;
			if(p<m) st[++tp]={p+1,m,i};
		}
		auto qry=[&](int o,int L,int R) {
			int ul=1,ur=tp,p=1;
			while(ul<=ur) {
				int um=(ul+ur)>>1;
				if(st[um].l<=L) p=um,ul=um+1;
				else ur=um-1;
			}
			for(int j=L;j<=R;++j) {
				while(st[p].r<j) ++p;
				ans[o]=max(ans[o],w(st[p].x,j));
			}
		};
		for(auto o:qy[i]) {
			int ql=l2[o],qr=r2[o];
			if(bl[ql]==bl[qr]) qry(o,ql,qr);
			else qry(o,ql,rp[bl[ql]]),qry(o,lp[bl[qr]],qr);
		}
	}
	for(int i=mid+1,tp=0;i<=r;++i) {
		while(tp&&w(st[tp].x,st[tp].r)<=w(i,st[tp].r)) --tp;
		if(!tp) st[++tp]={1,m,i};
		else {
			int ul=st[tp].l,ur=st[tp].r,p=ur;
			while(ul<=ur) {
				int um=(ul+ur)>>1;
				if(w(st[tp].x,um)>w(i,um)) p=um,ur=um-1;
				else ul=um+1;
			}
			st[tp].l=p;
			if(p>1) st[++tp]={1,p-1,i};
		}
		auto qry=[&](int o,int L,int R) {
			int ul=1,ur=tp,p=tp;
			while(ul<=ur) {
				int um=(ul+ur)>>1;
				if(R<=st[um].r) p=um,ul=um+1;
				else ur=um-1;
			}
			for(int j=R;j>=L;--j) {
				while(j<st[p].l) ++p;
				ans[o]=max(ans[o],w(st[p].x,j));
			}
		};
		for(auto o:qy[i]) {
			int ql=l2[o],qr=r2[o];
			if(bl[ql]==bl[qr]) qry(o,ql,qr);
			else qry(o,ql,rp[bl[ql]]),qry(o,lp[bl[qr]],qr);
		}
	}
	cdq(l,mid,QL),cdq(mid+1,r,QR);
}
const int N=1<<17;
ll tr[N<<1];
vector <ll> build_teams(vector<int>A1,vector<int>B1,vector<int>A2,vector<int>B2,
						vector<int>L1,vector<int>R1,vector<int>L2,vector<int>R2) {
	n=A1.size(),m=A2.size(),q=L1.size();
	for(int i=1;i<=n;++i) a1[i]=A1[i-1],b1[i]=B1[i-1];
	for(int i=1;i<=m;++i) a2[i]=A2[i-1],b2[i]=B2[i-1];
	for(int i=1;(i-1)*B+1<=m;++i) {
		lp[i]=(i-1)*B+1,rp[i]=min(i*B,m);
		fill(bl+lp[i],bl+rp[i]+1,i);
	}
	vector <int> qid;
	for(int i=1;i<=q;++i) l1[i]=L1[i-1]+1,r1[i]=R1[i-1]+1,l2[i]=L2[i-1]+1,r2[i]=R2[i-1]+1,qid.push_back(i);
	cdq(1,n,qid);
	for(int x=1;x<=bl[m];++x) {
		int tp=0;
		for(int i=rp[x];i>=lp[x];--i) {
			while(tp&&w(st[tp].l,st[tp].x)<=w(st[tp].l,i)) --tp;
			if(!tp) st[++tp]={1,n,i};
			else {
				int ul=st[tp].l,ur=st[tp].r,p=ul;
				while(ul<=ur) {
					int um=(ul+ur)>>1;
					if(w(um,st[tp].x)>w(um,i)) p=um,ul=um+1;
					else ur=um-1;
				}
				st[tp].r=p;
				if(p<n) st[++tp]={p+1,n,i};
			}
		}
		memset(tr,0,sizeof(tr));
		for(int i=1;i<=tp;++i) for(int j=st[i].l;j<=st[i].r;++j) {
			tr[j+N]=w(j,st[i].x);
		}
		for(int i=N-1;i;--i) tr[i]=max(tr[i<<1],tr[i<<1|1]);
		for(int i=1;i<=q;++i) if(bl[l2[i]]<x&&x<bl[r2[i]]) {
			for(int ql=l1[i]+N-1,qr=r1[i]+N+1;ql^qr^1;ql>>=1,qr>>=1) {
				if(~ql&1) ans[i]=max(ans[i],tr[ql^1]);
				if(qr&1) ans[i]=max(ans[i],tr[qr^1]);
			}
		}
	}
	return vector<ll>(ans+1,ans+q+1);
}
```
