令 $P=2\times k+1$，题目即求 $x^a\equiv b\pmod P$ 在 $[0,P)$ 之内解的个数。

首先，我们并不擅长做普通情况模数，于是将 $P=\prod p_i^{c_i}$ 进行质因数分解。然后对于每个 $i$ 求解 $x^a\equiv b\pmod {p_i^{c_i}}$ 在 $[0,p_i^{c_i})$ 中解的个数，根据 CRT 相关的理论，我们可以将解的个数乘在一起得到最后总的解的个数。

$a$ 在指数也不好处理，由于 $p^k$ 存在原根所以我们可以使用原根 $g$ 转化为对于指数的讨论。

但是当 $a,b$ 与 $p^k$ 不互质的时候，不能直接取原根。需要分类讨论。

- $\gcd(b,p^k)=1$

此时我们可以得到 $\gcd(a,p^k)=1$。 

令 $x=g^c,b=g^d$，可以得到 $g^{ca}\equiv g^{d}\pmod {p^k}$。这个时候指数就在模阶的意义下相等了，同时由于 $g$ 是原根，所以就是在模 $\varphi(p^k)$ 的意义下相等了。

上述同余式可以直接改写为 $ca\equiv d\pmod {\varphi(p^k)}$。根据裴蜀定理，有解的充要条件是 $\gcd(a,\varphi(p^k)) \mid d$。如果有解，那么 $c\in[0,\varphi(p^k))$ 的解的个数为 $\gcd(a,\varphi(p^k))$。

- $p^k\mid b$

这种情况非常简单，可以直接得到 $x^a\equiv 0\pmod {p^k}$。设 $x$ 中 $p$ 的幂次为 $w$，那么有 $w\ge \lceil\dfrac{k}{a}\rceil$。由于 $p^{w_{\min}}\mid x$，所以 $x$ 的取值有 $p^{k-\lceil\frac{k}{a}\rceil}$ 种。

- $v_p(b)<k$

记 $w=v_p(b)$，可以使用同余式的除法。由于同余的性质，有 $\gcd(x^a,p^k)=\gcd(b,p^k)=p^w$，在等式两边都除以 $p^w$ 可以得到 $\dfrac{x^a}{p^w}\equiv \dfrac{b}{p^w} \pmod {p^{k-w}}$。由于 $\gcd(x^a,p^k)=p^w$，所以 $a\mid w$，故上式可以改写为 $(\dfrac{x}{p^{\frac{w}{a}}})^a\equiv \dfrac{b}{p^w}\pmod {p^{k-w}}$，这个时候满足互质性质，可以直接用第一种情况里面的方法求解答案。注意由于我们把值域缩小成了原先的 $\dfrac{1}{p^{w-\frac{w}{a}}}$，所以最后的答案还要乘以 $p^{w-\frac{w}{a}}$。别忘记那个 $-\frac{w}{a}$，因为括号内部的 $x$ 除以了 $p^{\frac{w}{a}}$。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int lim=1e9+2;
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
vector<pair<int,int> > vec,vec2;
int a,b,K,n,g,phi; unordered_map<int,int> S;
int qpow(int x,int k,int p){
	int res=1;
	for(;k;k>>=1){
		if(k&1) res=1ll*res*x%p;
		x=1ll*x*x%p;
	}
	return res;
}
int BSGS(int a,int b,int p){
	int B=ceil(sqrt((double)p)); S.clear();
	for(int i=0,r=b;i<=B;i++,r=1ll*r*a%p) S[r]=i;
	int z=qpow(a,B,p);
	for(int i=1,r=z;i<=B;i++,r=1ll*r*z%p)
		if(S.find(r)!=S.end()) return i*B-S[r];
	return -1;
}
vector<pair<int,int> > get(int m){
	vector<pair<int,int> > v; 
	for(int p=2;1ll*p*p<=m;p++){
		if(m%p) continue;
		int c=0; while(m%p==0) c++,m/=p;
		v.pb(p,c);
	}
	if(m>1) v.pb(m,1); return v;
}
int getphi(int x){
	int res=x;
	for(int i=2;1ll*i*i<=x;i++){
		if(x%i) continue;
		res=res/i*(i-1);
		while(x%i==0) x/=i;
	}
	if(x>1) res=1ll*res/x*(x-1);
	return res;
}
int getg(int x){
	phi=getphi(x); vec2=get(phi);
	for(int i=2;i<=x;i++){
		bool flag=1;
		for(auto v:vec2)
			if(qpow(i,phi/v.fi,x)==1) flag=0;
		if(flag) return i;
	}
	assert(0); return -1;
}
int F(int A,int B,int p,int k){
	int num=qpow(p,k,lim),g=getg(num); phi=getphi(num);
	int d=BSGS(g,B,num);
	//c*a equiv d mod phi(p^k)
	if(d%__gcd(A,phi)) return 0;
	return __gcd(A,phi);
}
int calc(int p,int k){
	if(__gcd(b,p)==1) return F(a,b,p,k);
	int vp=0,B=b; while(B%p==0) vp++,B/=p;
	if(vp>=k) return qpow(p,k-(k+a-1)/a,lim);
	int z1=qpow(p,vp,lim),z2=qpow(p,vp-vp/a,lim);
	return F(a,b/z1,p,k-vp)*z2;
}
void solve(){
	cin>>a>>b>>K; n=2*K+1; 
	vec=get(n); int ans=1;
	for(auto z:vec) ans=ans*calc(z.fi,z.se);
	cout<<ans<<endl; 
}
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	int T; cin>>T;
	while(T--) solve();
	return 0;
}
```
