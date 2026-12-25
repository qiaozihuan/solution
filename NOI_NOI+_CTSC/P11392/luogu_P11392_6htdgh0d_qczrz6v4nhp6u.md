偶遇联考原题。感觉这个题分析错方向就没救了。

### Solution

考虑一对 $a,b$。如果 $\min(A_a,A_b)\le \max_{i=a+1}^{b-1}A_i$，则将 $a$ 或 $b$ 的其中一个调整为 $\arg\max_{i=a+1}^{b-1}A_i$ 一定不劣。

所以说 $\min(A_a,A_b)>\max_{i=a+1}^{b-1}A_i$，考虑分析这样的 $(a,b)$ 数量。若 $A_a\le A_b$，那么 $b$ 只能为 $(a,n]$ 中第一个 $\ge A_a$ 的数；否则，$a$ 只能为 $[1,b)$ 中最后一个 $>A_b$ 的数。于是这样的 $(a,b)$ 一共只有 $O(n)$ 对。

我们已经把可能有贡献的 $(a,b)$ 找出来了，剩下的条件就是 $2b-a\le c$ 与 $l\le a$。考虑新序列 $B_i=\max\limits_{(a,b),2b-a=i}A_a+A_b$，则答案就是 $\max\limits_{l\le i\le j\le r}B_i+A_j$。对左端点扫描线，动态加入合法的 $(a,b)$，线段树做即可。

### Code

```cpp
bool Mst;
#include<bits/stdc++.h>
using namespace std;
using ui=unsigned int;
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using u128=__uint128_t;
using pii=pair<int,int>;
#define fi first
#define se second
constexpr int N=5e5+5;
constexpr ll INF=1e15;
int n,q,a[N];
int st[20][N],lg[N];
void initST(){
	lg[1]=0;
	for(int i=2;i<=n;i++)lg[i]=lg[i>>1]+1;
	for(int i=1;i<=n;i++)st[0][i]=a[i];
	for(int i=1;i<=19;i++)
		for(int j=1;j+(1<<i)-1<=n;j++)
			st[i][j]=max(st[i-1][j],st[i-1][j+(1<<(i-1))]);
}
inline int askmax(int l,int r){
	int lim=lg[r-l+1];
	return max(st[lim][l],st[lim][r-(1<<lim)+1]);
}
struct node{
	int x,v;
	node(){x=v=0;}
	node(int _x,int _v){x=_x,v=_v;}
};
vector<node> mdf[N],qry[N];
struct Tnode{
	ll a,b,ab;
	Tnode(){a=b=ab=0;}
	Tnode(ll _a,ll _b,ll _ab){a=_a,b=_b,ab=_ab;}
	Tnode operator +(const Tnode &_)const{
		return Tnode(max(a,_.a),max(b,_.b),max({ab,_.ab,a+_.b}));
	}
};
int L[N<<2],R[N<<2],M[N<<2];Tnode Max[N<<2];
void build(int l,int r,int p=1){
	L[p]=l,R[p]=r,M[p]=(l+r)>>1;
	if(l==r){
		Max[p]=Tnode(-INF,a[l],-INF);
		return;
	}
	build(L[p],M[p],p<<1);
	build(M[p]+1,R[p],p<<1|1);
	Max[p]=Max[p<<1]+Max[p<<1|1];
}
void modify(int x,int v,int p=1){
	if(L[p]==R[p]){
		Max[p].a=max(Max[p].a,(ll)v);
		Max[p].ab=Max[p].a+Max[p].b;
		return;
	}
	if(x<=M[p])modify(x,v,p<<1);
	else modify(x,v,p<<1|1);
	Max[p]=Max[p<<1]+Max[p<<1|1];
}
Tnode query(int l,int r,int p=1){
	if(l<=L[p]&&R[p]<=r)return Max[p];
	Tnode res(-INF,-INF,-INF);
	if(l<=M[p])res=query(l,r,p<<1)+res;
	if(M[p]<r)res=res+query(l,r,p<<1|1);
	return res;
}
ll ans[N];
bool Med;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cerr<<abs(&Mst-&Med)/1048576.0<<'\n';
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	initST();
	for(int i=1;i<=n;i++){
		if(i>1){
			int l=0,r=i-1,mid;
			while(l<r){
				mid=(l+r+1)>>1;
				if(askmax(mid,i-1)>=a[i])l=mid;
				else r=mid-1;
			}
			if(i*2-l<=n)
				mdf[l].emplace_back(i*2-l,a[l]+a[i]);
		}
		if(i<n){
			int l=i+1,r=n+1,mid;
			while(l<r){
				mid=(l+r)>>1;
				if(askmax(i+1,mid)>=a[i])r=mid;
				else l=mid+1;
			}
			if(r*2-i<=n)
				mdf[i].emplace_back(r*2-i,a[i]+a[r]);
		}
	}
	cin>>q;
	for(int i=1;i<=q;i++){
		int l,r;cin>>l>>r;
		qry[l].emplace_back(r,i);
	}
	build(1,n);
	for(int i=n;i>=1;i--){
		for(auto &o:mdf[i])modify(o.x,o.v);
		for(auto &o:qry[i])ans[o.v]=query(i,o.x).ab;
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
	cerr<<1000.0*clock()/CLOCKS_PER_SEC<<'\n';
	return 0;
}
```
