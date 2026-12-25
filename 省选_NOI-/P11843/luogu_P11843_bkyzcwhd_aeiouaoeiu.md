先将 $m$ 次操作离线下来用类似差分的方式处理，得到所有的极长 $0$ 区间与极长 $1$ 区间。

一个明显的贪心方法：先加尽可能多的 $1$，如果没有 $1$ 了，那就从右往左找 $0$ 加，可以证明这是最优的。

考虑答案的最终形态，形成这样一个结构：一个 $1$ 块后缀，数个 $1$ 整块，一个 $0$ 块前缀，由 $0$ 整块与 $1$ 整块构成的一个大块，一个 $0$ 块或 $1$ 块后缀。

首先特判 $l,r$ 在同一个块内的情况。

按块做 $1$ 数量前缀和，处理 $1$ 数量超过 $k$ 的情况。

按块做后缀转为十进制的结果，可以求出任意块之间构成的二进制串的值。

按块做 $0$ 数量后缀和，用二分找到 $0$ 块前缀所在块编号，注意当 $r$ 位于 $0$ 块时有细节。根据这个编号就可以求出由 $0$ 整块与 $1$ 整块构成的大块的值。

把答案拼一起即可，时间复杂度 $\mathcal{O}((m+q)\log n)$。

```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define mp make_pair 
#define pob pop_back
using namespace std;
typedef long long ll;
const ll maxn=500007,ee=1e18,p=1e9+7;
ll n,m,q,k,L[maxn],val[maxn],c[maxn],s[maxn],c1[maxn],c0[maxn];
ll qpow(ll a,ll b){ll E=1; for(;b;b>>=1,a=a*a%p)if(b&1) E=E*a%p; return E;}
ll ask01(ll l,ll r){
	if(l>r) return 0;
	return (s[l]-s[r+1]+p)%p*qpow(qpow(2,n-L[r+1]+1),p-2)%p;
}
ll ask1(ll l,ll r){return (l>r)?0:(c1[r]-c1[l-1]);}
ll qry(ll l,ll r,ll x){
	ll idl,idr;
	idl=upper_bound(L+1,L+1+k,l)-L-1,idr=upper_bound(L+1,L+1+k,r)-L-1;
	if(idl==idr) return val[idl]*(qpow(2,x)-1+p)%p;

	ll b1=0,b4=0,s1,idz,sufz=c0[k-(idr+1)+1];
	if(val[idl]) b1=L[idl+1]-l;
	if(val[idr]) b4=r-L[idr]+1;
	s1=b1+b4+ask1(idl+1,idr-1);
	if(s1>=x) return (qpow(2,x)-1+p)%p;

	if(val[idr]==0) sufz+=L[idr+1]-r-1;
	idz=lower_bound(c0+1,c0+1+k,x-s1+sufz)-c0; idz=k-idz+1;
	b1=b1+ask1(idl+1,idz-1);

	return ((qpow(2,b1)-1+p)%p*qpow(2,x-b1)%p+ask01(idz+1,idr-1)*qpow(2,r-L[idr]+1)%p+qpow(2,b4)-1+p)%p;
}
int main(void){
    //freopen("data.in","r",stdin); 
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0),cin.tie(0);
    cin>>n>>m>>q;
    for(ll i=1,l,r;i<=m;i++) cin>>l>>r,c[2*i-1]=l,c[2*i]=r+1;
    sort(c+1,c+1+2*m); k++;
	for(ll i=1,cnt=1,cv=0;i<=2*m;i++){
		cv^=1;
		if((c[i]!=c[i+1]||i==2*m)&&c[i]<=n&&cv!=val[k]) L[++k]=c[i],val[k]=cv;
	}
	if(k>=2&&L[2]!=1) L[1]=1;

	L[k+1]=n+1;
	for(ll i=k;i>=1;i--){
		c0[i]=c0[i+1],s[i]=s[i+1];
		if(val[i]) s[i]=(s[i+1]+(qpow(2,L[i+1]-L[i])-1+p)%p*qpow(2,n-L[i+1]+1)%p)%p; 
		else c0[i]+=L[i+1]-L[i];
	}
    reverse(c0+1,c0+1+k);
	
	for(ll i=1;i<=k;i++){
		c1[i]=c1[i-1];
		if(val[i]) c1[i]+=L[i+1]-L[i];
	}
	for(ll i=1,l,r,k1;i<=q;i++) cin>>l>>r>>k1,cout<<qry(l,r,k1)<<"\n";
    return 0;
}
```
