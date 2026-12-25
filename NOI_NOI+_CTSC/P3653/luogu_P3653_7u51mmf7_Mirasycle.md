典题，怎么还有题解贡献空间。

从 [P5285 [十二省联考 2019] 骗分过样例 ](https://www.luogu.com.cn/problem/P5285)的 2u 部分双倍经验过来的。

我们考虑用线性筛求出 $10^6$ 以内的所有函数值，以及所有质数。

对于超过 $10^6$ 部分的数，我们可以考虑把他们所有小于等于 $10^6$ 的质因子都除掉，同时动态维护莫比乌斯函数值。做法就是类似于 [UVA10140 Prime Distance](https://www.luogu.com.cn/problem/UVA10140) 类似于埃氏筛用每个质数在大区间范围内标记。

那么这些大数要么剩下一个大质数，要么是一个完全平方数，要么由两个质数相乘得到。

  对于第一种情况用 Miller-Rabin 判断之后直接 $\times (-1)$ 即可，对于第二种情况赋 $0$，对于第三种情况就是 $\times (-1)^2$ 也就是不变。


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef __int128 Int;
const int B=1e6;
const int maxn=1e6+10;
int vis[maxn],mu[maxn],p[maxn];
int b[maxn],cnt=0,ans=0; ll a[maxn];
int A[4]={2,3,61};
ll qpow(ll x,ll k,ull mod){
	ll res=1;
	for(;k;k>>=1){
		if(k&1) res=(Int)res*x%mod;
		x=(Int)x*x%mod;
	}
	return res;
}
bool Miller(ll n){
	if(n<=2||n%2==0) return (n==2);
	if(n==3||n==61) return 1;
	ll r=n-1,d=0; int T=3;
	while((r&1)^1) r>>=1,d++;
	while(T--){
		ll a=A[T],v=qpow(a,r,n);
		if(v==1) continue;
		for(int i=0;i<=d;i++){
			if(i==d) return 0;
			if(v==n-1) break;
			v=(Int)v*v%n;
		}
	}
	return 1;
}
void init(){
	mu[1]=1; memset(vis,0,sizeof(vis));
	for(int i=2;i<=B;i++){
		if(!vis[i]){ p[++cnt]=i; mu[i]=-1; }
		for(int j=1;j<=cnt&&i<=B/p[j];j++){
			vis[i*p[j]]=1;
			if(i%p[j]==0) break;
			mu[i*p[j]]=-mu[i];
		}
	}
}
bool chk(ll x){ ll z=sqrt(x); return (z*z==x); }
int main(){
	ll l,r,deta; cin>>l>>r; init();
	for(ll j=l;j<=min(r,(ll)B);j++) ans+=mu[j];
	if(r<=B){ cout<<ans; return 0; }
	l=max(l,(ll)B+1); deta=l-1;
	for(ll i=l;i<=r;i++) a[i-deta]=i,b[i-deta]=1;
	for(int i=1;i<=cnt;i++){
		int z=p[i];
		for(ll v=1ll*((l-1)/z+1)*z;v<=r;v+=z){
			a[v-deta]/=z;
			if(a[v-deta]%z==0) b[v-deta]=0; 
			b[v-deta]*=-1;
		}
	}
	for(ll i=l;i<=r;i++){
		if(a[i-deta]==1){ ans+=(b[i-deta]); continue; }
		if(Miller(a[i-deta])) ans-=b[i-deta];
		else if(!chk(a[i-deta]))  ans+=b[i-deta];
	}
	cout<<ans;
	return 0;
}
```
