很好的题目。需要一定的 $\mathrm{Burnside}$ 引理的基础。

说句别的，我在写这个题解前我都不知道 $\mapsto$ 是 `mapsto` 来着。

## 题意概括

原题面足够简洁。

## 思路总结

考虑所有位置的变换。

$$T_{x,y}(i)=xi+y \pmod {n}$$

其中 $1 \le x < n,0 \le y < n$ 观察到 $n$ 是质数，于是所有的 $x \neq 0$ 的，因此这些变换都是置换。

对于所有的 $(x,y)$ 都有 $a \le f(a,x,y)$ 换句话说就是 $a$ 是所有能通过这些变换得到的序列中字典序最小的那个。

因此答案就是这些序列的轨道数。

所以直接 $\mathrm{Burnside}$ 引理了。

$$Ans=\frac{1}{n(n-1)}\sum_{x=1}^{n-1}\sum_{y=0}^{n-1}\mid \operatorname{Fix}(x,y) \mid$$

其中若置换 $i \mapsto xi+y$ 有 $c$ 那么 $\mid Fix(x,y) \mid = m^{c}$ 了。

下面直接分类讨论。

### $x=1,y=0$

显然贡献是 $m^{n}$ 的。

### $x=1,y \neq 0$

由于 $n$ 是质数，于是 $i \mapsto i+y$ 会形成一个 $n$ 的大的环，因此每一个 $y$ 的贡献就是 $m$ 一共 $n-1$ 个，于是 $(n-1)m$ 就是贡献了。

### $x \neq 1$

最神秘的一部分。

观察到变化中的加 $y$ 非常烦，先处理掉。

方程 $t \equiv xt+y \pmod{n}$ 有唯一解。

直接平移坐标 $i = t+j$ 则 $xi+y=t+xj$ 于是置换 $j \mapsto xj$ 具有相同的结构。

对于 $j \neq 0$ 来说，回到原位置需要 $x^{k}j \equiv j \pmod{n}$ 简化掉就是 $x^{k} \equiv 1 \pmod{n}$ 了。

所有非零位置的环长均为 $d$ 的话，环数就是 $1+\frac{n-1}{d}$ 了。

模质数 $n$ 的非零剩余类构成了一个大小为 $n-1$ 的循环的群。

于是对于每一个 $d \mid n-1$ 恰好有 $\varphi(d)$ 个 $x$ 的阶为 $d$。

所以答案就是！

$$\boxed{\frac{m^{n}+(n-1)m+n\sum_{d\mid n-1,d>1}\varphi(d)m^{1+\frac{n-1}{d}}}{n(n-1)}}$$

## 代码呈现

:::success[AC code]
```cpp
//Author:kevinZ99
#include <bits/stdc++.h>
#define up(a,b,c) for(int (a)=(b);(a)<=(c);(a)=-~(a))
#define dn(a,b,c) for(int (a)=(b);(a)>=(c);(a)=~-(a))
#define fst first
#define sed second
#define pref static inline
#define gc() p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<12,stdin),p1==p2)?EOF:*p1++
using namespace std; using hint = __int128;using pii = pair< int , int > ;
using us = unsigned short ;using ldb  = long double ;using ll = long long;
using ull= unsigned long long;using ui=unsigned int;using pll=pair<ll,ll>;
using pil= pair<int,ll> ;using vpil   = vector<pil>;using vl = vector<ll>;
using pli= pair<ll,int>;using vpli    = vector<pli>;using vi =vector<int>;
using vpi= vector< pii > ;using vpl   = vector<pll> ; using db =  double ;
namespace mystl{
	char buf[1<<20], *p1=buf, *p2=buf, sr[1<<23], z[23], nc;int C=-1 ,Z=0;
	template <typename T>pref void read ( T & x )    { bool flag = false ;
		while( nc = gc() ,(nc<48||nc>57) && nc!=-1)flag|=(nc==45);x=nc-48;
		while(nc=gc(),47<nc&&nc<58)x=(x<<3)+(x<<1)+(nc^48); if(flag)x=-x;}
	template <  typename T , typename ... Args_Arrays_Typename_KevinZ99  >
	void read(T&x,Args_Arrays_Typename_KevinZ99&...a){read(x);read(a...);}
	pref void ot(  )    {  fwrite( sr , 1 , C + 1, stdout ) ;  C = - 1 ; }
	pref void flush( )   { if ( C > 1<<22 ) ot() ; } template <typename T>
	pref void write(T x,char t)   { int y = 0 ; if ( x < 0 ) y = 1, x = -x;
		while( z [ ++ Z ] = x % 10 + 48 , x /= 10) ; if( y ) z[ ++Z ]='-';
		while( sr[ ++ C ] = z[ Z ] , -- Z ) ; sr [ ++C ] = t ; flush() ; }
	pref void write(char x)   {sr[C=-~C]=x;}pref void write(string s){for(
	char t:s)write(t);}pref ll qpow(ll a , ll b,ll p)   {if(a==0)return 0;
	ll c=1ll; while(b) { if(b & 1) c=a*c%p; a=a*a%p; b>>=1; } return c ; }
	pref ll lcm ( ll x , ll y )   {return x / std :: __gcd( x , y ) * y ;}
};
using namespace mystl;
namespace my{
	ll P;
	pref ll mul(ll a,ll b){
		return (hint)a*b%P;
	}
	pref ll qpow(ll a,ll b){
		ll c=1;for(a%=P;b;b>>=1,a=mul(a,a))
			if(b&1)c=mul(c,a);return c;
	}
	pli fac[20];int cnt;ll n,m,sum;
	void dfs(int pos,ll d,ll phi){
		if(pos==cnt){
			if(d>1){
				ll pw=qpow(m,1+(n-1)/d);
				sum=(sum+mul(phi%P,pw))%P;
			}return ;
		}
		ll p=fac[pos].fst;int e=fac[pos].sed;
		ll pw=1,ph=1;up(i,0,e){
			dfs(pos+1,d*pw,phi*ph);
			if(i==e)break;
			pw*=p;if(i==0)ph=p-1;
			else ph*=p;
		}
	}
	pref void SOLVE(){
		int _=1;read(_,P);while(_--){
			read(n,m);ll x=n-1;cnt=0;
			for(ll p=2;p*p<=x;p++){
				if(x%p)continue;
				int e=0;while(!(x%p))x/=p,e++;
				fac[cnt++]={p,e};
			}if(x>1)fac[cnt++]={x,1};
			sum=0,dfs(0,1,1);
			ll ans=qpow(m,n);
			ans=(ans+mul((n-1)%P,m%P))%P;
			ans=(ans+mul(n%P,sum))%P;
			ll den=mul(n%P,(n-1)%P);
			ans=mul(ans,qpow(den,P-2));
			write(ans,'\n');
		}ot();
	}
}
int main(){my::SOLVE();return 0;}
```
:::
