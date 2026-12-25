### Solution

本文的讨论不计算不同染色方案的贡献，即本文讨论的“答案”是原问题答案的 $\dfrac 12$。同时，我们认为问题中描述的直线仅包含形如 $y=a+0.5$ 与 $x=b+0.5$（$a,b\in\mathbb N\cap[1,n)$）的直线。

显然考虑枚举分割线。不难发现这样会算重，考虑分别计算平行于 $x$ 轴和 $y$ 轴分割的方案数，再减去既能平行于 $x$ 轴分割也能平行于 $y$ 轴分割的方案数。

首先考虑第一个部分。以下只讨论平行于 $y$ 轴分割的方案数，$x$ 轴是类似的。

钦定一个方案包含两个点集 $S,T$，这个方案仅能在分割线为 $x=0.5+\max_{u\in S}x_u$（即所有能分割 $S$ 和 $T$ 的直线中最靠近 $y$ 轴的直线）时计算。

这一操作的效果相当于钦定横坐标为一个常数的点必须选，其他点随意。不难得到结果：

$$\sum_{i=1}^n2^{i-1}\times(2^{n-i}-1)$$

然后考虑第二个部分。不难发现被算重的有两种情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/2e1uea2v.png)

以下只讨论第一种情况，第二种情况只需要翻转坐标系再做相同的统计即可。

![](https://cdn.luogu.com.cn/upload/image_hosting/yugnrt09.png)

不难发现这样一种方案数在分割线为 $x=s+0.5$ 与 $y=u+0.5$ 时被计算，我们只需要减去 $1$ 的贡献即可。

类似第一部分，我们钦定这种方案计算时必须选择 $x=s$ 与 $y=u$ 的点。设有 $p$ 个点满足 $x<s\land y<u$，$w$ 个点满足 $(x=s\land y\le u)\lor(y=u\land x\le s)$，$q$ 个点满足 $x>s\land y>u$。不难得到 $q=n-s-u+p+w$，当 $w\ge 1$ 时贡献为 $2^p\times (2^q-1)=2^{p+q}-2^p$。

考虑对 $x$ 轴做扫描线，发现问题即为维护序列 $A,B,C$（还有一个序列 $C$ 是因为要查询 $w$ 是否 $\ge 1$），支持 $A,B$ 区间乘和 $C$ 单点加，查询区间 $\sum (A_i+B_i)\times C_i$。这是一个很容易的线段树问题，直接做即可。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
constexpr int N=2e5+5,mod=1e9+7,inv2=(mod+1)>>1;
int n,a[N];
inline ll qpow(ll a,ll b){
	ll res=1;
	for(;b;b>>=1,a=a*a%mod)
		if(b&1)res=res*a%mod;
	return res;
}
struct Mnode{
	ll l,a,b,ac,bc;
	Mnode(){l=a=b=ac=bc=0;}
	Mnode(ll _l,ll _a,ll _b,ll _ac,ll _bc){l=_l,a=_a,b=_b,ac=_ac,bc=_bc;}
	friend Mnode operator +(const Mnode &A,const Mnode &B){ // merge
		return Mnode((A.l+B.l)%mod,(A.a+B.a)%mod,(A.b+B.b)%mod,(A.ac+B.ac)%mod,(A.bc+B.bc)%mod);
	}
};
struct Tnode{
	ll p,q;
	Tnode(){p=q=0;}
	Tnode(ll _p,ll _q){p=_p,q=_q;}
	friend Mnode operator *(const Tnode &A,const Mnode &B){ // apply
		return Mnode(B.l,A.p*B.a%mod,A.q*B.b%mod,A.p*B.ac%mod,A.q*B.bc%mod);
	}
	friend Tnode operator *(const Tnode &A,const Tnode &B){ // compose
		return Tnode(A.p*B.p%mod,A.q*B.q%mod);
	}
};
#define lc (p<<1)
#define rc (p<<1|1)
int L[N<<2],R[N<<2],M[N<<2];
Mnode Msg[N<<2];Tnode Tag[N<<2];
const Tnode eps=Tnode(1,1);
inline void pushup(int p){
	Msg[p]=Msg[lc]+Msg[rc];
}
inline void pushdown(int p){
	Msg[lc]=Tag[p]*Msg[lc];
	Msg[rc]=Tag[p]*Msg[rc];
	Tag[lc]=Tag[p]*Tag[lc];
	Tag[rc]=Tag[p]*Tag[rc];
	Tag[p]=eps;
}
void build(int l,int r,int p=1){
	L[p]=l,R[p]=r,M[p]=(l+r)>>1;
	Tag[p]=eps;
	if(l==r){
		Msg[p]=Mnode(1,qpow(2,n-l),mod-1,0,0);
		return;
	}
	build(L[p],M[p],lc);
	build(M[p]+1,R[p],rc);
	pushup(p);
}
void modify(int l,int r,const Tnode &v,int p=1){
	if(l<=L[p]&&R[p]<=r){
		Msg[p]=v*Msg[p];
		Tag[p]=v*Tag[p];
		return;
	}
	pushdown(p);
	if(l<=M[p])modify(l,r,v,lc);
	if(M[p]<r)modify(l,r,v,rc);
	pushup(p);
}
void update(int x,int p=1){
	if(L[p]==R[p]){
		Msg[p].ac=Msg[p].a;
		Msg[p].bc=Msg[p].b;
		return;
	}
	pushdown(p);
	if(x<=M[p])update(x,lc);
	else update(x,rc);
	pushup(p);
}
ll query(int l,int r,int p=1){
	if(l<=L[p]&&R[p]<=r)
		return Msg[p].ac+Msg[p].bc;
	pushdown(p);ll res=0;
	if(l<=M[p])res=(res+query(l,r,lc))%mod;
	if(M[p]<r)res=(res+query(l,r,rc))%mod;
	return res;
}
ll calc(){
	ll ans=0;
	build(1,n);
	for(int i=1;i<=n;i++){
		modify(1,n,Tnode(inv2,1));
		modify(a[i],n,Tnode(2,1));
		update(a[i]);
		ans=(ans+query(a[i],n))%mod;
		if(a[i]<n)modify(a[i]+1,n,Tnode(2,2));
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		int x,y;
		cin>>x>>y;
		a[x]=y;
	}
	ll ans=0;
	for(int i=1;i<=n;i++)
		ans=(ans+qpow(2,i-1)*(qpow(2,n-i)-1))%mod;
	ans=(ans<<1)%mod;
	ans=(ans-calc()+mod)%mod;
	reverse(a+1,a+n+1);
	ans=(ans-calc()+mod)%mod;
	cout<<(ans<<1)%mod<<'\n';
	return 0;
}
```
