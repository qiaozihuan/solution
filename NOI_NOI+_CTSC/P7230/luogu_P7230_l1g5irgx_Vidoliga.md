**提供在线做法/复杂度较优做法**。

设数组为 $a$。

考虑 $O(qn)$ 怎么做，暴力双指针计算每个点作为右端点时，可行的最靠右左端点。

然后考虑优化，首先需要观察出一个比较关键的性质：

最优区间一定满足，左端点/右端点值在区间中**至多出现一次**。

证明，不然左端点向右/右端点向左移一定更优。

接下来考虑如何找一个点作为右端点的答案。

设当前点位于 $i$，首先一个必要条件是 $a_{1},\dots,a_{i}$ 包含 $[1,m]$。

然后考虑这样一个过程求解 $f_{i}$ 即 $i$ 作为右端点时，可行的最靠右左端点。

初始设 $f_{i}=1$，如果 $f_i$ 在 $a_{f_i},\dots,a_{i}$ 中出现超过 $2$ 次，则将 $f_i$ 加 $1$，否则停止。

这个显然是正确的，形式化得求解 $f_i$：

设 $r_i$ 表示最小的 $j\in[i+1,n]$，满足 $a_j=a_i$，若不存在，则 $r_i=n+1$。

有 $f_i=\min_{r_j>i}\{j\}$。

设 $R$ 为最小的 $i$，满足 $a_{1},\dots,a_{i}$ 包含 $[1,m]$，若不存在则 $R=n+1$。

此时答案即为求解 $\min_{i=R}^{n}\{i-f_{i}+1\}$

考虑设 $A_{r_i-1}=i$，若有多个 $i$ 的 $r_i$ 相同，则取最小的 $i$。

若没有 $r_i-1=j$，则 $A_j=-n$。

不难发现，答案即为求解 $\min_{i=R}^{n}\{i-\min_{j=i}^{n} \{ A_j\}+1\}$。

带修的话，运用”楼房重构“的套路可以做到 $O(q \log ^2 n)$。

具体维护细节可以参考我代码（？）

一个有趣的事情是，正常做区间查询的话常数可能很大，然后发现特判不存在某个值，再直接查询全局就是对的。

原因是因为 把某些没有 $r_i-1=j$ 的 $A_j$ 设成 $-n$，这样不难发现 $R$ 一定是最后一个 $A_j=-n$ 的后一个位置，这样就很对了。

code：

```cpp
#include<bits/stdc++.h>
#define ll long long
//#define int ll
#define pb push_back
#define pii pair<int,int>
#define MP make_pair
#define fi first
#define se second
using namespace std;
const int N=1e5+10,M=1e6+10,mod=998244353;
set<int> A[N]; 
int n,m,p[N],a[N],q;
set<int> st[N];
int cnt=0;
struct Seg{
	int s[N<<2],t[N<<2],L[N<<2],R[N<<2];
	inline int F(int rt,int x){
		if(x<=s[rt]) return L[rt]-x+1;
		if(L[rt]==R[rt]) return L[rt]-min(s[rt],x)+1;
		int mid=(L[rt]+R[rt])>>1;
		if(s[rt<<1|1]<x) return min(t[rt],F(rt<<1|1,x));
		else return min(mid+1-x+1,F(rt<<1,x));
	}
	inline void ph(int rt){s[rt]=min(s[rt<<1],s[rt<<1|1]),t[rt]=F(rt<<1,s[rt<<1|1]);}
	inline void build(int rt,int l,int r){
		L[rt]=l,R[rt]=r;
		if(l==r) return s[rt]=A[l].empty()?-n:*A[l].begin(),t[rt]=n+1,void();
		int mid=(l+r)>>1;
		build(rt<<1,l,mid),build(rt<<1|1,mid+1,r),ph(rt);
	}
	inline void upd(int rt,int x){
		if(L[rt]==R[rt]) return s[rt]=A[L[rt]].empty()?-n:*A[L[rt]].begin(),t[rt]=n+1,void();
		int mid=(L[rt]+R[rt])>>1;
		if(x<=mid) upd(rt<<1,x);else upd(rt<<1|1,x);
		ph(rt);	
	}
	inline int qry(int rt){return L[rt]==R[rt]?t[rt]:min(t[rt],qry(rt<<1|1));}
}t;
void ins(int v,int x){
	int l=*(--st[v].lower_bound(x)),r=*st[v].upper_bound(x);
	cnt-=st[v].size()==2;
	st[v].insert(x);
	if(l) A[p[l]-1].erase(l),t.upd(1,p[l]-1),p[l]=x,A[p[l]-1].insert(l),t.upd(1,p[l]-1);
	A[p[x]-1].erase(x),t.upd(1,p[x]-1),p[x]=r,A[p[x]-1].insert(x),t.upd(1,p[x]-1);
}
void era(int v,int x){
	int l=*(--st[v].lower_bound(x)),r=*st[v].upper_bound(x);
	st[v].erase(x);
	cnt+=st[v].size()==2;
	if(l) A[p[l]-1].erase(l),t.upd(1,p[l]-1),p[l]=r,A[p[l]-1].insert(l),t.upd(1,p[l]-1);
	A[p[x]-1].erase(x),t.upd(1,p[x]-1),p[x]=n+1,A[p[x]-1].insert(x),t.upd(1,p[x]-1);
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=m;i++) st[i].insert(0),st[i].insert(n+1);
	for(int i=1;i<=n;i++) cin>>a[i];
	if(n==1){
		while(q--){int x,v;cin>>x>>v;cout<<1<<'\n';}
		return 0;
	}
	for(int i=n;i;i--) p[i]=*st[a[i]].lower_bound(i),st[a[i]].insert(i);
	for(int i=1;i<=n;i++) A[p[i]-1].insert(i);
	for(int i=1;i<=m;i++) cnt+=st[i].size()==2;
	t.build(1,1,n);
	for(int i=1,op,x,v;i<=q;i++){
		cin>>op;
		if(op==1){
			cin>>x>>v;
			if(a[x]!=v) era(a[x],x),ins(v,x),a[x]=v;
		}
		else{
			if(cnt){cout<<-1<<'\n';continue;}
			int as=t.qry(1),val=(A[n].empty()?-n:*A[n].begin());
			as=min(as,n-val+1);
			cout<<(as>=n+1?-1:as)<<'\n'; 
		}
	}
	return 0;
}

```
