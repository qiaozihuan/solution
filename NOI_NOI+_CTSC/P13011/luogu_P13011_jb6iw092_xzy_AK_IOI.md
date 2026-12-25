#### 思路分析


考虑判定，显然 $y$ 连向 $x$，那么 $y$ 肯定是连到 $[lst_y,y-1]$ 里最大的那一个，然后那一个连到 $[lst_y,p-1]$ 里最大的，以此类推你发现相当于 $a_{[x,y]}\le a_y$ 且 $a_{[lst_y+1,x]}\le a_x$ 为充要条件，其中 $lst_y$ 为上一个比 $a_y$ 大的数在哪，没有记为 $0$。


特判 $x=y$，然后我们枚举 $[lst_y+1,x-1]$ 的长度，记为 $i$，再枚举 $[x+1,y-1]$ 中 $\le a_x$ 的有几个，记为 $a$，特判 $lst_y=0$ 的情况，则答案为：


$$\sum_{i=0}^{x-2}\binom{n}{i+y-x+2}(n-(i+y-x+2))! \sum_{a=0}^{y-x-1}\binom{i+a}{a}i!(y-x-1)!$$


第二部分是 $[lst_y,y]$ 内部的贡献，然后第一部分是把它们扔到原序列里的贡献，我们有 $\sum_{a=0}^{x}\binom{i+a}{a}=\binom{i+x+1}{i+1}$，插板法易证，则有答案可以化为：


$$\sum_{i=0}^{x-2}\binom{n}{i+y-x+2}(n-(i+y-x+2))! i!(y-x-1)!\binom{i+y-x}{i+1}$$


继续化简：

$$\sum_{i=1}^{x-1}\frac{n!}{i(y-x+i)(y-x+i+1)}$$


令 $y-x=a$，则有 $\frac{1}{(i+a)(a+1+i)}=\frac{1}{a+i+1}-\frac{1}{a+i}$，然后再加入 $\frac{1}{i}$ 继续化简可以得到一个前缀和的形式，直接计算即可，复杂度 $\mathcal{O}(n+T)$。


#### 完整代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=(k);i<=(n);i++)
#define R(i,k,n) for (int i=(k);i>=(n);i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define G(i,j) ((i)*(n+1)+(j))
#define mes(a,b) memset(a,b,sizeof a)
const int N=1e7+10;
const int M=600;
const int inf=2e18;
int t,mod;
int n,x,y;
int a[N];
int fact[N],inv[N];
int in[N],Sin[N];
int q_pow(int a,int b){
	int ans=1;
	while (b){
		if (b&1) ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
int C(int n,int m){
	if (n<0 || m<0 || n<m) return 0;
	return fact[n]*inv[m]%mod*inv[n-m]%mod;
}
signed main(){	
//	freopen("ball3.in","r",stdin);
//	freopen("fff.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>t>>mod;
	fact[0]=inv[0]=1;
	F(i,1,N-1) fact[i]=fact[i-1]*i%mod;//,inv[i]=q_pow(fact[i],mod-2);
	inv[N-1]=q_pow(fact[N-1],mod-2);
	R(i,N-2,1) inv[i]=inv[i+1]*(i+1)%mod;
	F(i,0,N-2){
		in[i+1]=inv[i+1]*fact[i]%mod;
	}
	F(i,1,N-2) Sin[i]=(Sin[i-1]+in[i])%mod;
	while (t--){
		cin>>n>>x>>y;
		if (x>y) swap(x,y);
		if (x==y){
			cout<<fact[n]<<'\n';
			continue;
		}
		int ans=0;
		int a=y-x;
		ans+=(Sin[x-1]-(Sin[x-1+a]-Sin[a]))*in[a]%mod;
		ans-=(Sin[x-1]-(Sin[x+a]-Sin[a+1]))*in[a+1]%mod;
		ans=(ans*fact[n])%mod;
//		F(i,1,x-1){
//			ans+=fact[n]%mod*q_pow(i,mod-2)%mod*
//			q_pow(y-x+i,mod-2)%mod*q_pow(i+y-x+1,mod-2)%mod;
//		}
		ans+=fact[y-x-1]*C(y-1,x)%mod*fact[x-1]%mod*C(n,y)%mod*fact[n-y]%mod;
		cout<<(ans%mod+mod)%mod<<'\n';
	}
	return 0;
}

```
