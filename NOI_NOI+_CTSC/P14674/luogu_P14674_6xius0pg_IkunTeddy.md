# 题目分析

我们先考虑 $n$ 确定的情况下怎么做，我们显然把序列分成三段来考虑，每一段是一个 $1\sim n$ 的排列。

那么显然第一段可以任意放，方案就是 $n!$。我们可以对于第一段重标号，所以我们不妨考虑第一段是 $1,2,3,\cdots ,n$。接下来考虑第二段的方案数，对于每一种数它在第二段的位置和在第一段的位置在模 $3$ 意义下不同余。所以只用避开第一段即可。

设 $a_0,a_1,a_2$ 表示第一段中模 $3$ 等于 $0/1/2$ 的位置个数，$b_0,b_1,b_2$ 表示第二段的，$c_0,c_1,c_2$ 表示第三段的。

那么我们只要枚举第一段的 0 放在第二段的 1 的个数就能确定其他所有的放置情况。

整理式子可得方案数为 $\sum\limits_{i=0}^{a_0} \binom{a_0}{i}\binom{a_1}{b_2-a_0+i}\binom{a_2}{b_0+b_2-a_0-a_1+i}   $，我们令其为 $f$。

那么答案即为 $ans=f\cdot(n!)(b_0!)(b_1!)(b_2!)(c_0!)(c_1!)(c_2!)$。

那么我们就得到了一个 $O(n)$ 单次求解的办法。

考虑优化。

我们打表发现 $a_0,a_1,a_2$ 两两之间的差不会超过 1，$b_2-a_0$ 和 $b_0+b_2-a_0-a_1$ 也只会为 0 或 1。

我们进一步发现，对于在模 $3$ 意义下相同的 $n$，他们可以归为一类。

具体地：

1. 若 $n \equiv 0 \pmod 3$，$a_1=a_2=a_0,b_2-a_0=b_0+b_2-a_0-a_1=0$，那么 $f=\sum\limits_{i=0}^{a_0}\binom{a_0}{i}^3$。
2. 若 $n \equiv 1 \pmod 3$，$a_1=a_0+1,a_2=a_0,b_2-a_0=1,b_0+b_2-a_0-a_1=0$，那么 $f=\sum\limits_{i=0}^{a_0}\binom{a_0}{i}^2\binom{a_0+1}{i+1}$。
3. 若 $n \equiv 2 \pmod 3$，$a_1=a_2=a_0+1,b_2-a_0=b_0+b_2-a_0-a_1=0$，那么 $f=\sum\limits_{i=0}^{a_0}\binom{a_0}{i}\binom{a_0+1}{i}^2$。

对于这三种情况，把他们都拆成卷积的形式用多项式乘法算一下，使用任模即可。

时间复杂度 $O(n\log n)$，常数不是一般的大。

一个需要注意的点是，注意到 $a_0\le \frac n 3$，所以我们乘法时的上界可以改改，这样常数会小一点。

# Code
```cpp
#include<bits/stdc++.h>
#define double long double
using namespace std;
//
const int maxn=2e6+10;
const __int128 M=(__int128)998244353*1004535809*469762049;
const double pi=acos(-1);
int n,mod;
inline int add(int x,int y){return x+y>=mod?x+y-mod:x+y;}
inline int sub(int x,int y){return x-y<0?x-y+mod:x-y;}
inline int Pow(int x,int y){
	int s=1;
	for(;y;x=1ll*x*x%mod,y>>=1)if(y&1)s=1ll*s*x%mod;
	return s;
}
int fac[maxn],inv[maxn];
void init(int n){
	fac[0]=inv[0]=1;
	for(int i=1;i<=n;i++)fac[i]=1ll*fac[i-1]*i%mod;
	inv[n]=Pow(fac[n],mod-2);
	for(int i=n-1;i>=1;i--)inv[i]=1ll*inv[i+1]*(i+1)%mod;
}
inline int calc(int n,int type){
	if(type==0)return n/3;
	else if(type==1)return (n+2)/3;
	else return (n+1)/3;
}
int f[3][maxn],g[3][maxn],rev[maxn];
struct FNTT{
	int mod,Inv;
	inline int add(int x,int y){return x+y>=mod?x+y-mod:x+y;}
	inline int sub(int x,int y){return x-y<0?x-y+mod:x-y;}
	inline int Pow(int x,int y){
		int s=1;
		for(;y;x=1ll*x*x%mod,y>>=1)if(y&1)s=1ll*s*x%mod;
		return s;
	}
	inline void init(){Inv=Pow((M/mod)%mod,mod-2);}
	int a[maxn],b[maxn];
	inline void NTT(int *a,int n,int type){
		for(int i=0;i<n;i++)if(i<rev[i])swap(a[i],a[rev[i]]);
		for(int k=2;k<=n;k<<=1){
			int Wn=Pow(3,(mod-1)/k);
			for(int l=0;l<n;l+=k){
				int mid=l+(k/2)-1;
				for(int i=l,w=1;i<=mid;i++,w=1ll*w*Wn%mod){
					int a1=a[i],a2=1ll*w*a[i+(k/2)]%mod;
					a[i]=add(a1,a2),a[i+(k/2)]=sub(a1,a2);
				}
			}
		}
		if(type==-1){
			reverse(a+1,a+n);
			for(int i=0,inv=Pow(n,mod-2);i<n;i++)a[i]=1ll*a[i]*inv%mod;
		}
	}
	inline void Fmul(int n){
		NTT(a,n,1),NTT(b,n,1);
		for(int i=0;i<n;i++)a[i]=1ll*a[i]*b[i]%mod;
		NTT(a,n,-1);
	}
}ntt1,ntt2,ntt3;
inline void Fmul(int *f,int *g,int len1,int len2){
	int n=1,k=0;
	while(n<=len1+len2)n<<=1,k++;
	for(int i=0;i<n;i++)rev[i]=(rev[i>>1]>>1)+((i&1)<<k-1);
	for(int i=0;i<n;i++)ntt1.a[i]=ntt2.a[i]=ntt3.a[i]=f[i],ntt1.b[i]=ntt2.b[i]=ntt3.b[i]=g[i];
	ntt1.Fmul(n),ntt2.Fmul(n),ntt3.Fmul(n);
	for(int i=0;i<n;i++){
		__int128 sum=0;
		sum+=(M/ntt1.mod)*ntt1.a[i]*ntt1.Inv;
		sum+=(M/ntt2.mod)*ntt2.a[i]*ntt2.Inv;
		sum+=(M/ntt3.mod)*ntt3.a[i]*ntt3.Inv;
		f[i]=(sum%M)%mod;
	}	
}	
int main(){
	cin>>n>>mod;
	ntt1.mod=998244353,ntt2.mod=1004535809,ntt3.mod=469762049;
	ntt1.init(),ntt2.init(),ntt3.init();
	init(n+1);
	int lim=(n+2)/3;
	for(int i=0;i<=lim;i++)f[0][i]=g[0][i]=1ll*inv[i]*inv[i]%mod*inv[i]%mod;
	Fmul(f[0],g[0],lim,lim);
	for(int i=0;i<=lim;i++)f[0][i]=1ll*f[0][i]*fac[i]%mod*fac[i]%mod*fac[i]%mod;

	for(int i=0;i<=lim;i++)f[1][i]=1ll*inv[i]*inv[i]%mod*inv[i+1]%mod,g[1][i]=1ll*inv[i]*inv[i]%mod*inv[i]%mod;
	Fmul(f[1],g[1],lim,lim);
	for(int i=0;i<=lim;i++)f[1][i]=1ll*f[1][i]*fac[i]%mod*fac[i]%mod*fac[i+1]%mod;

	for(int i=0;i<=lim;i++)f[2][i]=1ll*inv[i]*inv[i]%mod*inv[i]%mod,g[2][i]=1ll*inv[i]*inv[i+1]%mod*inv[i+1]%mod;
	Fmul(f[2],g[2],lim,lim);
	for(int i=0;i<=lim;i++)f[2][i]=1ll*f[2][i]*fac[i]%mod*fac[i+1]%mod*fac[i+1]%mod;
	
	for(int i=1;i<=n;i++){
		int a0=calc(i,0),a1=calc(i,1),a2=calc(i,2);
		int b0=calc(2*i,0)-a0,b1=calc(2*i,1)-a1,b2=calc(2*i,2)-a2;
		int c0=calc(3*i,0)-b0-a0,c1=calc(3*i,1)-b1-a1,c2=calc(3*i,2)-b2-a2;
		int ans=0;
		ans=1ll*f[i%3][a0]*fac[i]%mod*fac[b0]%mod*fac[b1]%mod*fac[b2]%mod*fac[c0]%mod*fac[c1]%mod*fac[c2]%mod;
		cout<<ans<<'\n';
	}
	
	return 0;
}

```
