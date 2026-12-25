记第 $i$ 个人给第 $p_i$ 个人礼物。

考虑直接构造方案，当两个人的 $[B,A]$ 有交时令他们连边，一开始 $p_i=i$。

对于每个连通块，将其内部的人按 $B$ 排序，那么从小到大扫的时候第一个人之外的人前面都存在至少一个人和他有交。

证明：若存在一个人和前面的人无交，因为 $B$ 单调，所以后面的人与前面的人也无交，与连通矛盾。证毕。

那么可以直接让这两个人的 $p$ 互换，显然是合法的。唯一不合法的就是这个连通块里面只有一个人，因为前面需要配完且他不能和后面配，所以这种情况确实是不合法的。

于是原问题变为了判断区间 $[l,r]$ 中是否所有 $[B,A]$ 都与另外至少一个 $[B,A]$ 有交。

考虑先用值域线段树求出每个 $[B_i,A_i]$ 左边和右边第一个与它有交的 $l_i,r_i$，那么合法等价于 $\nexists l_x<l\le x\le r<r_x$。

考虑每个 $x$ 的限制：$\forall r\in[x,r_x),l\not\in(l_x,x]$。相当于在二维平面内限制了一个矩形中的点不合法。

于是扫描线即可，时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define repll(i,l,r) for(ll i=(l);i<=(r);i++)
#define perll(i,r,l) for(ll i=(r);i>=(l);i--)
#define pb push_back
#define ins insert
#define clr clear
using namespace std; 
namespace ax_by_c{
typedef long long ll;
typedef pair<int,int> pii;
const int intinf=1e9;
const int N=1e6+5;
struct DS1{
	struct node{
		int mx,z;
	}tr[N*4];
	void pu(int u){
		tr[u].mx=max(tr[u<<1].mx,tr[u<<1|1].mx);
	}
	void pd_(int u,int z){
		tr[u].mx=max(tr[u].mx,z);
		tr[u].z=max(tr[u].z,z);
	}
	void pd(int u){
		pd_(u<<1,tr[u].z);
		pd_(u<<1|1,tr[u].z);
		tr[u].z=-intinf;
	}
	void bld(int u,int l,int r){
		tr[u].z=-intinf;
		if(l==r){
			tr[u].mx=-intinf;
			return ;
		}
		int mid=l+((r-l)>>1);
		bld(u<<1,l,mid);
		bld(u<<1|1,mid+1,r);
		pu(u);
	}
	void upd(int u,int l,int r,int ql,int qr,int z){
		if(ql<=l&&r<=qr){
			pd_(u,z);
			return ;
		}
		pd(u);
		int mid=l+((r-l)>>1);
		if(ql<=mid)upd(u<<1,l,mid,ql,qr,z);
		if(mid+1<=qr)upd(u<<1|1,mid+1,r,ql,qr,z);
		pu(u);
	}
	int Q(int u,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr)return tr[u].mx;
		pd(u);
		int res=-intinf,mid=l+((r-l)>>1);
		if(ql<=mid)res=max(res,Q(u<<1,l,mid,ql,qr));
		if(mid+1<=qr)res=max(res,Q(u<<1|1,mid+1,r,ql,qr));
		return res;
	}
}tr;
struct BIT{
	int lb(int x){
		return x&(-x);
	}
	int n,tr[N];
	void clr(int n_){
		n=n_;
		rep(i,1,n)tr[i]=0;
	}
	void Add(int i,int x){
		for(;i<=n;i+=lb(i))tr[i]+=x;
	}
	void upd(int l,int r,int x){
		Add(l,x),Add(r+1,-x);
	}
	int q(int i){
		int r=0;
		for(;i;i-=lb(i))r+=tr[i];
		return r;
	}
}tr_;
int n,q,L[N],R[N];
int l[N],r[N];
vector<int>ad[N],rm[N];
vector<pii>qs[N];
bool ans[N];
void slv(int _csid,int _csi){
	scanf("%d",&n);
	rep(i,1,n)scanf("%d",&R[i]);
	rep(i,1,n)scanf("%d",&L[i]);
	tr.bld(1,1,n*2);
	rep(i,1,n){
		l[i]=max(0,tr.Q(1,1,n*2,L[i],R[i]));
		tr.upd(1,1,n*2,L[i],R[i],i);
	}
	tr.bld(1,1,n*2);
	per(i,n,1){
		r[i]=min(n+1,-tr.Q(1,1,n*2,L[i],R[i]));
		tr.upd(1,1,n*2,L[i],R[i],-i);
	}
	rep(i,1,n)ad[i].pb(i),rm[r[i]].pb(i);
	scanf("%d",&q);
	rep(i,1,q){
		int l,r;
		scanf("%d %d",&l,&r);
		qs[r].pb({l,i});
	}
	tr_.clr(n);
	rep(i,1,n){
		for(auto x:ad[i])tr_.upd(l[x]+1,x,1);
		for(auto x:rm[i])tr_.upd(l[x]+1,x,-1);
		for(auto it:qs[i])ans[it.second]=!tr_.q(it.first);
	}
	rep(i,1,q){
		if(ans[i])puts("Yes");
		else puts("No");
	}
}
void main(){
//	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=0;
//	scanf("%d",&csid);
//	scanf("%d",&T);
	rep(i,1,T)slv(csid,i);
}
}
int main(){
	string __name="";
	if(__name!=""){
		freopen((__name+".in").c_str(),"r",stdin);
		freopen((__name+".out").c_str(),"w",stdout);
	}
	ax_by_c::main();
	return 0;
}
```
