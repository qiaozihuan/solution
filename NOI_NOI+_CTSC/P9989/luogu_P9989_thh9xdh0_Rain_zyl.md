## 题目大意

给定序列 $a_n$，要求支持区间对 $k$ 取 $\gcd$，以及查询区间和。

## 题目分析

这种取 $\gcd$ 的题很容易想到每个数的变化次数不超过 $\log V$ 次。不妨对序列建立二叉索引树，如果一个区间内的数的 $\operatorname{lcm}$ 与 $k$ 的 $\gcd$ 都等于 $\operatorname{lcm}$，则不用处理，否则肯定有需要处理的数，暴力递归。

每个数只会修改 $O(\log V)$ 次，并影响 $O(\log n)$ 个区间 ，加上求 $\operatorname{lcm}$ 的 $O(\log V)$ 的复杂度，总复杂度 $O(n\log n\log^2V)$，常数很小，可以通过。

当然，从二叉索引树的角度看，节点数是 $O(n)$ 的，每个节点的 $\operatorname{lcm}$ 最多被修改 $O(\log V)$ 次，所以加个特判就可以做到 $O(n\log^2 V+n\log n)$，不过实质上效率并没有快多少？

``` cpp

#include<bits/stdc++.h>
#define ll long long
#define L x<<1
#define R L|1
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define OK Ll<=l&&r<=Rr
#define Root 1,1,n
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define ull unsigned ll
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline ll read(){ll s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =2e5+5,M=1e6+5,inf=(1LL<<31)-1,mod=998244353;
const ll llf=1LL<<32,lf=1e18;
const ui base=13331;
using namespace std;
int n=read(),m=read();
ll a[N];
inline ll gcd(ll a,ll b){
	return b?gcd(b,a%b):a;
}
inline ll lcm(ll a,ll b){
	if(a==-1||b==-1)return -1;
	__int128 ans=(__int128)a*b/gcd(a,b);
	if(ans>lf)return -1;
	return ans;
}
struct seg{
	ll w,l;
}xd[N<<2];
inline void getup(int x){
	xd[x].w=(xd[L].w+xd[R].w)%llf,xd[x].l=lcm(xd[L].l,xd[R].l);
}
inline void build(int x,int l,int r){
	if(l==r)return xd[x]={a[l]%llf,a[l]},void();
	build(lc),build(rc),getup(x);
}
inline bool modify(int x,int l,int r,int Ll,int Rr,ll k){
	ll pr=xd[x].l;
	if(l==r){
		xd[x].l=gcd(xd[x].l,k),xd[x].w=xd[x].l%llf;
		if(xd[x].l==pr)return 0;
		return 1;
	}
	bool fl=0;
	if(Ll<=mid&&Rr>=l){
		if(xd[L].l==-1)fl|=modify(lc,Ll,Rr,k);
		else if(gcd(k,xd[L].l)!=xd[L].l)fl|=modify(lc,Ll,Rr,k);
	}
	if(Ll<=r&&Rr>mid){
		if(xd[R].l==-1)fl|=modify(rc,Ll,Rr,k);
		else if(gcd(k,xd[R].l)!=xd[R].l)fl|=modify(rc,Ll,Rr,k);
	}
	if(fl)getup(x);
	else xd[x].w=(xd[L].w+xd[R].w)%llf;
	fl=xd[x].l!=pr;
	return fl;
}
inline ll query(int x,int l,int r,int Ll,int Rr){
	if(OK)return xd[x].w;
	if(Rr<=mid)return query(lc,Ll,Rr);
	if(Ll>mid)return query(rc,Ll,Rr);
	return (query(lc,Ll,Rr)+query(rc,Ll,Rr))%llf;
}
int main(){
	repn(i)a[i]=read();
	build(Root);
	repm(i){
		int op=read(),l=read(),r=read();
		if(op==1){
			ll k=read();
			modify(Root,l,r,k);
		}
		else pf(query(Root,l,r)),putchar('\n');
	}
	return 0;
}
```
