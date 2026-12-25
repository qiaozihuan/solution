首先转成 $01$ 序列，发现答案为一当且仅当没有一行或一列全部是 $0$；这个直接容斥就可以。

所以考虑把 $a$ 数组排序，对每个位置求出答案 $\ge$ 它的方案数。考虑枚举 $1$ 的个数，最后推出来式子是

$$\sum_{k=1}^{nm}(a_{nm-k+1}-a_{nm-k})k!(nm-k)!\sum_{i=0}^n(-1)^{n-i}\binom{n}{i}\sum_{j=0}^m(-1)^{m-i}\binom{m}{i}\binom{ij}{k}$$

然后注意到后面一大坨都和 $k$ 无关，前面一大坨只和 $n,m,k$ 有关，可以化简成

$$\sum_{k=1}^{nm}x_k\sum_{i=k}^{nm}\frac{y_i}{k!(i-k)!}=\sum_{i=1}^{nm}y_i\sum_{k=1}^i(\frac{x_k}{k!})(\frac{1}{(i-k)!})$$

用 NTT 优化卷积即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=2000007,MOD=998244353,g[2]={3,332748118},inv2=499122177;
ll fac[N],ifac[N],inv[N],rev[N];
ll qpow(ll x,ll k){
	ll sum=1;
	while(k){
		if (k&1) sum=sum*x%MOD;
		x=x*x%MOD;k>>=1;
	}
	return sum;
}
ll C(ll n,ll m){
	if (n<m||m<0) return 0;
	return fac[n]*ifac[m]%MOD*ifac[n-m]%MOD;
}
struct poly{
	vector<ll> a;
	ll size()const{return a.size();}
	void resize(ll n){a.resize(n);}
	ll operator [](ll n)const{
		return (a.size()<=n)?0:a[n];
	}
	ll& operator [](ll n){
		if (a.size()<=n) a.resize(n+1);
		return a[n];
	}
};
void initFac(ll n=N-1){
	for (ll i=fac[0]=1;i<=n;++i) fac[i]=fac[i-1]*i%MOD;
	ifac[n]=qpow(fac[n],MOD-2);
	for (ll i=n;i;--i) ifac[i-1]=ifac[i]*i%MOD;
	for (ll i=1;i<=n;++i) inv[i]=ifac[i]*fac[i-1]%MOD;
}
ll init(ll n){
	ll len=0,w=1;
	while(w<=n){
		w<<=1;++len;
	}
	for (ll i=1;i<w;++i) rev[i]=(rev[i>>1]>>1)|((i&1)<<len-1);
	return w;
}
void NTT(poly& a,const ll& n,const ll& sgn){
	assert(sgn==0||sgn==1);
	for (ll i=0;i<n;++i) if (i<rev[i]) swap(a[i],a[rev[i]]);
	for (ll len=2;len<=n;len<<=1){
		ll omega=qpow(g[sgn],(MOD-1)/len),i=len>>1;
		for (ll j=0;j<n;j+=len){
			ll mul=1;
			for (ll k=0;k<i;++k){
				ll x=a[j|k],y=a[i|j|k]*mul%MOD;
				a[j|k]=(x+y)%MOD;
				a[i|j|k]=(x-y+MOD)%MOD;
				mul=mul*omega%MOD;
			}
		}
	}
	if (sgn){
		ll inv=qpow(n,MOD-2);
		for (ll i=0;i<n;++i) a[i]=a[i]*inv%MOD;
	}
}
poly operator +(const poly& a,const poly& b){
	poly c;c.resize(max(a.size(),b.size()));
	ll mx=c.size();
	for (ll i=0;i<mx;++i) c[i]=(a[i]+b[i])%MOD;
	return c;
}
poly operator *(const poly& a,const ll& b){
	poly c;c.resize(a.size());
	for (ll i=0;i<a.size();++i) c[i]=a[i]*b%MOD;
	return c;
}
poly operator *(const poly& a,const poly& b){
	if (a.size()<=100&&b.size()<=100){
		poly c;c.resize(a.size()+b.size()-1);
		for (int i=0;i<a.size();++i){
			for (int j=0;j<b.size();++j){
				(c[i+j]+=a[i]*b[j])%=MOD;
			}
		}
		return c;
	}
	ll len=init(a.size()+b.size());
	poly t1=a,t2=b;
	t1.resize(len);t2.resize(len);
	NTT(t1,len,0);NTT(t2,len,0);
	for (ll i=0;i<len;++i) t1[i]=t1[i]*t2[i]%MOD;
	NTT(t1,len,1);
	t1.resize(a.size()+b.size()-1);
	return t1;
}
ll T,n,m,ans,a[N],k[N];
poly F,G;
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	initFac();
	cin>>T;
	while(T--){
		cin>>n>>m;ans=0;
		for (int i=1;i<=n*m;++i){
			cin>>a[i];
		}
		sort(a+1,a+1+n*m);
		F.resize(n*m+1);G.resize(n*m+1);
		for (int i=0;i<=n*m;++i){
			k[i]=F[i]=G[i]=0;
		}
		for (int i=0;i<=n;++i){
			for (int j=0;j<=m;++j){
				(k[i*j]+=((n-i+m-j&1)?MOD-C(n,i):C(n,i))*C(m,j))%=MOD;
			}
		}
		for (int i=0;i<=n*m;++i){
			(k[i]*=fac[i])%=MOD;
			F[i]=fac[n*m-i]*(a[n*m-i+1]-a[n*m-i])%MOD;
			G[i]=ifac[i];
		}
		F[0]=0;
		F=F*G;
		for (int i=1;i<=n*m;++i){
			(ans+=k[i]*F[i])%=MOD;
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```
