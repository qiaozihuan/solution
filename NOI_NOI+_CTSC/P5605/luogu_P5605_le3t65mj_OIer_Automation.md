题目是幂的形式，但不能直接用 bsgs，并且 $m$ 可以写成 $p^\alpha$ 的形式，于是可以考虑原根。设 $m$ 的原根为 $g$，那么因为 $\gcd(x,m)=\gcd(y,m)=1$，于是有 $x=g^{\text{ind}_gx},y=g^{\text{ind}_gy}$，于是方程可以改写为
$$
\begin{aligned}x^a\equiv y\pmod m&\Rightarrow (g^{\text{ind}_gx})^a\equiv g^{\text{ind}_{g}y}\pmod m\\&\Rightarrow g^{a\text{ind}_gx}\equiv g^{\text{ind}_gy}\pmod m\\&\Rightarrow a\text{ind}_gx\equiv \text{ind}_gy\pmod{\varphi(m)}\\&\Rightarrow a\text{ind}_gx+\lambda\varphi(m)=\text{ind}_gy \end{aligned}
$$
根据裴蜀定理可以得到方程有解当且仅当 $\gcd(\text{ind}_gx,\varphi(m))|\text{ind}_gy$，考虑到只有一边 $\gcd$ 较为难看，因为 $\gcd(\text{ind}_gx,\varphi(m))|\varphi(m)$，所以可以推出 $\gcd(\text{ind}_gx,\varphi(m))|\gcd(\text{ind}_gy,\varphi(m))$。考虑如何化简 $\gcd$，考虑 $g$ 关于 $m$ 的简化剩余系是一个 $\varphi(m)$ 的环，而 $g^{\text{ind}_gx}$ 相当于一次走 $\text{ind}_gx$ 步，那么第一次走会到原点需要走 $\dfrac{\text{lcm}(\text{ind}_gx,\varphi(m))}{\text{ind}_gx}$ 步，考虑这个内容的意义，不难发现这个答案即为 $\text{ord}_mx$，也就是 $x$ 的阶。同时，我们化简 $\text{lcm}$ 得到 $\dfrac{\text{lcm}(\text{ind}_gx,\varphi(m))}{\text{ind}_gx}=\dfrac{\varphi(m)}{\gcd(\text{ind}_gx,\varphi(m))}$，也就是 $\gcd(\text{ind}_gx,\varphi(m))=\dfrac{\varphi(m)}{\text{ord}_mx}$，到这里我们可以把式子进一步写作
$$
\gcd(\text{ind}_gx,\varphi(m))|\gcd(\text{ind}_gy,\varphi(m))\Rightarrow\frac{\varphi(m)}{\text{ord}_mx}|\frac{\varphi(m)}{\text{ord}_my}\Rightarrow \text{ord}_my|\text{ord}_mx
$$
因此只需要求出 $\text{ord}_mx$ 即可快速求解，这个内容可以在快速分解 $\varphi(m)$ 的质因子后用试除法做到 $O(\omega(m)\log m)$。求出 $\varphi(m)$ 需要得知 $m$ 具体由哪一个 $p$ 组成，包括快速分解大数质因子，都可以使用 Pollard-Rho 算法做到 $O(m^{0.25})$，因此总复杂度是 $O(m^{0.25}+T\omega(m)\log m)$。 

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
#define ll long long
#define LL __uint128_t

const int test[]={2,3,5,7,11,13,17,19,23,29,31,37};

int n,tot;
ll m,prm,phi;
ll fac[20];
mt19937_64 Rnd(time(0)+20100511);

il ll Qpow(ll a,ll b,ll p){ll res=1;for(;b;b>>=1,a=(LL)a*a%p)if(b&1)res=(LL)res*a%p;return res;}
il bool Check(int a,ll p){
	ll d=p-1,tmp=Qpow(a,d,p);
	if(tmp!=1)return true;
	for(;!(d&1);){
		if(d>>=1,(tmp=Qpow(a,d,p))==p-1)return false;
		if(tmp!=1)return true;
	}
	return false;
}
il bool MR(ll p){
	if(p>40){
		for(int a:test)if(Check(a,p))return false;
		return true;
	}
	for(int a:test)if(a==p)return true;
	return false;
}
il ll f(ll x,ll c,ll n){return ((LL)x*x+c)%n;}
il ll PR(ll x){
	ll s=0,t=0,c=Rnd()%(x-1)+1,val,d;
	for(int tmp=1;val=1;tmp<<=1,s=t){
		for(int stp=1;stp<=tmp;stp++){
			t=f(t,c,x),val=(LL)val*abs(t-s)%x;
			if(!(stp&127))if((d=__gcd(val,x))>1)return d;
		}
		if((d=__gcd(val,x))>1)return d;
	}
}
il ll Prm(ll x){
	if(MR(x))return x;
	ll d1=x,d2;
	for(;d1==x;d1=PR(x));
	return d1<=(d2=x/d1)?Prm(d1):Prm(d2);
}
il void Divs(ll x){
	if(x==1)return ;
	if(MR(x))return fac[++tot]=x,void();
	ll d1=x,d2=x;
	for(;d1==x;d1=PR(x));for(;!(d2%d1);d2/=d1);
	Divs(d1),Divs(d2);
}
il ll Ord(ll a){ll res=phi;for(int i=1;i<=tot;i++)for(;!(res%fac[i])&&Qpow(a,res/fac[i],m)==1;res/=fac[i]);return res;}

int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>m>>n,prm=Prm(m),phi=m/prm*(prm-1),Divs(phi),sort(fac+1,fac+1+tot),tot=unique(fac+1,fac+1+tot)-fac-1;
	for(ll x,y;n--;)cin>>x>>y,x=Ord(x),y=Ord(y),cout<<(x%y?"No\n":"Yes\n");
}
```
