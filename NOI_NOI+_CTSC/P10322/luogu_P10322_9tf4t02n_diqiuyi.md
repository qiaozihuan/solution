[题目传送门](https://www.luogu.com.cn/problem/P10322)。

提供一个很捞的做法。

显然 $v(i)$ 只和 $\gcd(i,d)$ 有关。不妨枚举 $d$ 的因数，考虑它的倍数对答案的贡献。

所以答案为 $\begin{aligned}\sum_{i\mid d}\sum_{j=1}^{n/i} (ij)^{v(i)}[\gcd(j,d/i)=1]\end{aligned}$。

整理一下可得答案为：

$\begin{aligned}\sum_{i\mid d}i^{v(i)+1}\sum_{j=1}^{n/i}j^{v(i)+1}[\gcd(j,d/i)=1] &=\sum_{i \mid d}i^{v(i)+1}\sum_{j=1}^{n/i}j^{v(i)+1}\sum_{p \mid i,j}\mu(p) \\&=\sum_{i \mid d}i^{v(i)+1}\sum_{p \mid \frac{d}{i}}\mu(p)\sum_{j=1}^{n/i/p} j^{v(i)+1}\end{aligned}$

显然 $v(i)$ 为 $d$ 的所有质因子在 $d$ 中出现次数与在 $i$ 中出现次数的商的最大值，这个可以在枚举 $i$ 时顺便计算。后面的那个 $\sum_{i=1}^n i^k$ 可以用[这题](https://www.luogu.com.cn/problem/CF622F)的方法求。然后直接暴力做就可以，复杂度应该是 $O(T(\sqrt{d}+\log^3 d))$，总之是可以过的。

**CODE**
```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define uint unsigned int
#define pii pair<int,int>
using namespace std;
inline ll read(){
	ll x=0;bool f=1;char c=getchar();
	while(c>'9'||c<'0'){if(c=='-')f=0;c=getchar();}
	while(c>='0'&&c<='9'){x=(x<<3)+(x<<1)+(c^48);c=getchar();}
	return f?x:-x;
}
const int mod=998244353;
int d,t,p[50],aph[50],cnt,p1,k[50],ans,res2,fac[50],fac2[50],caf[50],kkk[50]/*,mu[maxn+5],prime[9000000]*/;
ll n;
//bitset<maxn+5> vis;
int Pow(int x,int y){
	int res=1;
	for(;y;y>>=1,x=1ll*x*x%mod)
		if(y&1)
			res=1ll*res*x%mod;
	return res; 
}
int getpow(ll n,int k){
	n%=mod;
	int y=0,fm=0,res=0;
	fac2[k+3]=1;
	for(int i=k+2;i;i--) fac2[i]=1ll*fac2[i+1]*(n-i)%mod;
	caf[0]=1;
	for(int i=1;i<=k+2;i++) caf[i]=1ll*caf[i-1]*(n-i)%mod;
	for(int i=1;i<=k+2;i++){
		y+=Pow(i,k),fm=1ll*fac[i-1]*fac[k-i+2]%mod;
		if(y>=mod) y-=mod;
		if(k-i&1) fm=-fm;
		res=(res+1ll*y*fac2[i+1]%mod*caf[i-1]%mod*Pow(fm,mod-2)%mod)%mod;
	}
	return (res+mod)%mod;
}//这里直接把我 cf622f 的代码搬过来了，所以很丑
inline void solve(int x){
	memset(aph,0,sizeof(aph));
	for(int i=2;i*i<=x;i++)
		if(!(x%i)){
			p[++cnt]=i;
			while(!(x%i)) x/=i,aph[cnt]++;
		}
	if(x>1) p[++cnt]=x,aph[cnt]=1;
}
void dfs2(int x,int lmt){
	if(x>cnt){
		int p2=1,mu=1;
		for(int i=1;i<=cnt;i++){
			if(kkk[i]>1) mu=0;
			else if(kkk[i]==1) mu=-mu;
			for(int j=1;j<=kkk[i];j++)
				p2*=p[i];
		}//mu 不能线性筛，只能直接算
		if(!mu) return ;
		res2=(res2+1ll*mu*Pow(p2,lmt)*getpow(n/p1/p2,lmt)%mod)%mod;
		return ;
	}
	for(int i=0;i<=aph[x]-k[x];i++)
		kkk[x]=i,dfs2(x+1,lmt);
}
void solv(int d,int p1,int lmt){
	if(d==1) lmt=1;
	lmt++;
	int res=Pow(p1,lmt);
	res2=0;
	dfs2(1,lmt);
	ans=(ans+1ll*res*res2%mod)%mod;
} 
void dfs(int x){
	if(x>cnt){
		p1=1;
		int nd=0;
		bool flg=1;
		for(int i=1;i<=cnt;i++){
			flg&=(k[i]>0);
			for(int j=1;j<=k[i];j++)
				p1*=p[i];
			if(k[i]) nd=max(nd,(aph[i]+k[i]-1)/k[i]); 
		}
		solv(d,p1,flg?nd:0);
		return ;
	}
	for(int i=0;i<=aph[x];i++)
		k[x]=i,dfs(x+1);
}//实际上是上文的 i
void print(int x){
	if(x>9) print(x/10);
	putchar(x%10|48);
}
signed main(){
    fac[0]=1;
	for(int i=1;i<=30;i++) fac[i]=1ll*fac[i-1]*i%mod;
	t=read();
	while(t--){
		n=read(),d=read(),cnt=ans=0;
		solve(d);
		dfs(1);
		print((ans%mod+mod)%mod),putchar(10);
	}
    return 0;
}
```
