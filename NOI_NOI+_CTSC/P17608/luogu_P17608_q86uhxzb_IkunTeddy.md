场切了，写一篇题解纪念一下。

# 题目分析

如果 $a_v>a_u$，显然不可能把 $v$ 加进去，因为每次我们只能把比 $u$ 小点加进集合里。

那么如果 $v$ 不在 $u$ 子树内，那么我们花一次操作就可以了；如果在 $u$ 子树外存在一个点 $w$，满足 $a_v<a_w<a_u$，那么我们先把 $w$ 加进去，就可以把 $v$ 加进去了，花两次操作；否则无解。

这两部分考虑分开计数，对于第一部分我们考虑容斥一下，用总方案减掉 $v$ 在 $u$ 子树内的方案，总方案显然是 $n^{n-1}$。后面的方案我们先考虑枚举 $u$ 的子树大小，再在剩下的点中选择一个 $u$ 的父亲即可，就是 $\sum\limits_{i=2}^{n}\binom{n-2}{i-2}\times i^{i-2}\times (n-i)^{n-i-1}\times (n-i)$。注意当 $u$ 为整棵树的根时这个式子会有问题，需要单独计算。

对于第二部分，我们设 $a_i\in(a_v,a_u)$ 的个数为 $k$，那么继续考虑容斥，用总方案减去这 $k$ 个点全在 $u$ 子树内的方案，总方案就是 $v$ 在 $u$ 子树内的方案。我们设 $f_k$ 表示除了 $v$ 在 $u$ 子树以外，还有额外 $k$ 个点，在 $u$ 子树内的方案，式子和上面差不多，$f_k=\sum\limits_{i=2+k}^{n}\binom{n-2-k}{i-2-k}\times i^{i-2}\times (n-i)^{n-i}$。

那么我们就得到了一个 $O(n^2)$ 做法，瓶颈既在预处理 $f_k$ 上，也在枚举点对 $(u,v)$ 上。

先考虑优化 $f_k$ 的处理，$f_k=(n-2-k)!\sum\limits_{i=2+k}^{n}\frac{1}{(i-2-k)!}\times \frac{i^{i-2}(n-i)^{n-i}}{(n-i)!}$，这就是一个卷积的形式，直接 NTT 即可。

接下来是 $(u,v)$ 的枚举，我们不妨先将 $a$ 排序，把相同的缩到一起，设 $a_i$ 的个数为 $sz_i$，$sum_i$ 表示 $sz_i$ 的前缀和。我们相当于就要知道对于每个 $k$，有多少个点对 $(i,j)$ 满足 $sum_{j-1}-sum_{i}=k$，这就是一个典型的差卷积，也直接用个 NTT 就做完了。

时间复杂度 $O(n\log n)$。

后话：考场上纯粹脑子摊了，最后一个部分还写了个分治+NTT 来统计点对，在通过后才发现了自己的愚蠢。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
//
const int maxn=524288+10;
const int mod=998244353;
inline int add(const int x,const int y){return x+y>=mod?x+y-mod:x+y;}
inline int sub(const int x,const int y){return x-y<0?x-y+mod:x-y;}
inline int Pow(int x,int y){
	int s=1;
	for(;y;x=1ll*x*x%mod,y>>=1)if(y&1)s=1ll*s*x%mod;
	return s;
}
int n,m,ans;
int a[maxn],sz[maxn],sum[maxn];
int rev[maxn];
inline void NTT(int *a,int n,int type){
	for(int i=0;i<n;i++)if(i<rev[i])swap(a[i],a[rev[i]]);
	for(int len=1;len<n;len<<=1){
		int Wn=Pow(3,(mod-1)/(len<<1));
		for(int l=0;l<n;l+=len<<1){
			int w=1;
			for(int i=l,r=l+len-1;i<=r;i++,w=1ll*w*Wn%mod){
				int a1=a[i],a2=1ll*a[i+len]*w%mod;
				a[i]=add(a1,a2),a[i+len]=sub(a1,a2);
			}
		}
	}
	if(type==-1){
		reverse(a+1,a+n);
		for(int i=0,inv=Pow(n,mod-2);i<n;i++)a[i]=1ll*a[i]*inv%mod;
	}
}
inline void Mul(int *f,int *g,int len1,int len2){
	static int F[maxn],G[maxn];
	int n=1,k=0;
	while(n<len1+len2-1)n<<=1,k++;
	for(int i=0;i<n;i++)F[i]=G[i]=0;
	for(int i=0;i<len1;i++)F[i]=f[i];
	for(int i=0;i<len2;i++)G[i]=g[i];
	for(int i=0;i<n;i++)rev[i]=(rev[i>>1]>>1)+((i&1)<<k-1);
	NTT(F,n,1),NTT(G,n,1);
	for(int i=0;i<n;i++)F[i]=1ll*F[i]*G[i]%mod;
	NTT(F,n,-1);
	for(int i=0;i<len1+len2-1;i++)f[i]=F[i];
}
int fac[maxn],ifac[maxn];
int p[maxn],f[maxn],g[maxn];
void init(int n){
	fac[0]=ifac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=1ll*fac[i-1]*i%mod;
	ifac[n]=Pow(fac[n],mod-2);
	for(int i=n-1;i>=1;i--)ifac[i]=1ll*ifac[i+1]*(i+1)%mod;
}
inline int C(int n,int m){return 1ll*fac[n]*ifac[m]%mod*ifac[n-m]%mod;}
inline int calc(int k){
	int ans=0;
	for(int i=2+k;i<=n-1;i++)ans=add(ans,1ll*C(n-2-k,i-2-k)*p[i]%mod*p[n-i]%mod*(n-i)%mod*(n-i)%mod);
	ans=add(ans,p[n]);
	return ans;
}
int main(){
	cin>>n;
	init(n);
	for(int i=1;i<=n;i++)cin>>a[i];
	
	p[1]=1;
	for(int i=2;i<=n;i++)p[i]=Pow(i,i-2);
	for(int i=0;i<=n;i++){
		f[i]=1ll*ifac[i]*p[n-i]%mod*p[i]%mod*i%mod*i%mod;
		g[i]=ifac[i];
	}
	Mul(f,g,n+1,n+1);
	reverse(f,f+n+1);
	for(int i=0;i<=n-2;i++)f[i]=f[i+2];
	for(int i=0;i<=n-2;i++)f[i]=add(1ll*f[i]*fac[n-2-i]%mod,p[n]);

	sort(a+1,a+n+1);
	for(int i=1;i<=n;i++){
		if(a[i]!=a[m])a[++m]=a[i];
		sz[m]++;
	}
	int cnt=0;
	for(int i=1;i<=m;i++){
		sum[i]=sum[i-1]+sz[i];
		cnt=add(cnt,1ll*sum[i-1]*sz[i]%mod);
	}
	ans=add(ans,1ll*cnt*sub(1ll*n*p[n]%mod,f[0])%mod);

	static int F[maxn],G[maxn];
	for(int i=1;i<=m;i++){
		F[sum[i-1]]+=sz[i];
		G[n-sum[i]]+=sz[i];
	}
	Mul(F,G,n+1,n+1);
	for(int i=n;i<=2*n;i++)ans=add(ans,2ll*F[i]*sub(f[0],f[i-n])%mod);

	cout<<ans<<'\n';
	
	return 0;
}
```
