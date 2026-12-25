## 题解：P10208 [JOI 2024 Final] 礼物交换 / Gift Exchange

模拟赛搬了，想到了霍尔定理不会优化，糖丸了。

先进行图论建模，观察到如果存在一种排列方案满足题意，等价于如下二分图存在完美匹配：

所有左部点为 $a_{l \dots r}$，右部点为 $b_{l \dots r}$，每个 $a_i$ 向所有 $j$ 满足 $i \ne j \wedge a_i>b_j$ 的 $j$ 连边。

根据霍尔定理，如果这个二分图不存在完美匹配，那么存在一个左部点集 $S$，使它与它在右部点集中的邻域 $N(S)$，满足 $|S| < |N(S)|$。

考虑将 $b$ 排序，发现如果 $S$ 中最大编号为 $mx$，它肯定能向 $1,\dots,mx-1$ 连边，故 $|N(S)| \ge mx-1$，此时 $|S| \ge mx$，因此要将 $1,\dots,mx$ 全部选上。

此时不能有点向 $mx,mx+1$ 连边，故有 $a_{mx-1} < b_{mx} \wedge a_{mx} < b_{mx+1}$，转化一下就是对于每个点，令它对应的区间为 $[B_i,A_i]$，如果存在一个点对应的区间与区间内其他区间均无交，那么就无解。

考虑对于每个点，预处理出 $L_i,R_i$ 表示左/右边最近的一个与它有交的区间。将所有的询问离线下来，扫描线处理右端点，线段树处理区间内最小的 $L$，如果一个点的 $R$ 小于等于 $r$，将他的 $L$ 改为 $\infty$。如果最小值小于 $l$，答案是不存在，否则存在。

下面给出代码
:::success[code]
```
#include<bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/hash_policy.hpp>
#include <ext/pb_ds/tree_policy.hpp>
#include <ext/pb_ds/trie_policy.hpp>
#include <ext/pb_ds/priority_queue.hpp>
using namespace std;

#define int long long
#define PII pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define pb push_back
#define ivoid inline void
ivoid wsp(int x){
	cout<<x<<" ";
}
ivoid wln(int x){
	cout<<x<<"\n";
}
ivoid wstr(string s){
	cout<<s<<"\n";
}
#define cout cerr

const int maxn=1e6+10;
const int inf=1e18;
int n,q,L[maxn],R[maxn],ans[maxn];
PII sec[maxn];
vector<PII> query[maxn];
vector<int> del[maxn];

struct SegMentTree{
	#define ls u<<1
	#define rs u<<1|1
	#define m0 ((l[u]+r[u])>>1)
	int l[maxn<<2],r[maxn<<2],mi[maxn<<2],ma[maxn<<2],tag[maxn<<2];
	ivoid pushdown(int u){
		if(tag[u]){
			mi[ls]=ma[ls]=mi[rs]=ma[rs]=tag[u];
			tag[ls]=tag[rs]=tag[u];
			tag[u]=0;
		}
	}
	ivoid pushup(int u){
		mi[u]=min(mi[ls],mi[rs]);
		ma[u]=max(ma[ls],ma[rs]);
	}
	void build(int u,int l0,int r0){
		l[u]=l0,r[u]=r0,mi[u]=inf,ma[u]=-inf;
		if(l0==r0) return;
		build(ls,l0,m0);
		build(rs,m0+1,r0);
	}
	void modify(int u,int l0,int r0,int x){
		if(l[u]==l0&&r[u]==r0){
			tag[u]=ma[u]=mi[u]=x;
			return;
		}
		pushdown(u);
		if(r0<=m0) modify(ls,l0,r0,x);
		else if(l0>m0) modify(rs,l0,r0,x);
		else modify(ls,l0,m0,x),modify(rs,m0+1,r0,x);
		pushup(u);
	}
	int querymin(int u,int l0,int r0){
		if(l[u]==l0&&r[u]==r0) return mi[u];
		pushdown(u);
		if(r0<=m0) return querymin(ls,l0,r0);
		else if(l0>m0) return querymin(rs,l0,r0);
		else return min(querymin(ls,l0,m0),querymin(rs,m0+1,r0));
	}
	int querymax(int u,int l0,int r0){
		if(l[u]==l0&&r[u]==r0) return ma[u];
		pushdown(u);
		if(r0<=m0) return querymax(ls,l0,r0);
		else if(l0>m0) return querymax(rs,l0,r0);
		else return max(querymax(ls,l0,m0),querymax(rs,m0+1,r0));
	}
}t;

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>sec[i].se;
	for(int i=1;i<=n;i++) cin>>sec[i].fi;
	t.build(1,1,2*n);
	for(int i=1;i<=n;i++){
		L[i]=t.querymax(1,sec[i].fi,sec[i].se);
		t.modify(1,sec[i].fi,sec[i].se,i);
	}
	t.build(1,1,2*n);
	for(int i=n;i>=1;i--){
		R[i]=t.querymin(1,sec[i].fi,sec[i].se);
		t.modify(1,sec[i].fi,sec[i].se,i);
	}
//	for(int i=1;i<=n;i++) cout<<L[i]<<" "<<R[i]<<"\n";
	cin>>q;
	for(int i=1;i<=q;i++){
		int l,r;cin>>l>>r;
		query[r].pb(mk(l,i));
	}
	t.build(1,1,n);
	for(int i=1;i<=n;i++){
		if(abs(R[i])<=n) del[R[i]].pb(i);
	}
	for(int i=1;i<=n;i++){
		t.modify(1,i,i,L[i]);
		for(auto u:del[i]) t.modify(1,u,u,inf);
		for(auto v:query[i]){
			if(t.querymin(1,v.fi,i)>=v.fi) ans[v.se]=1;
		}
	}
	for(int i=1;i<=q;i++){
		if(ans[i]) wstr("Yes");
		else wstr("No");
	}
	return 0;
}


```
:::
