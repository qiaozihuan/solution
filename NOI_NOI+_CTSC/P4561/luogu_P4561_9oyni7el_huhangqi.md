样例解释说的很清楚了，假设一个序列一次成功排序的概率为 $\frac 1 x $ 的话，那么期望次数即为 $x$。

我们考虑如何才能使期望次数最大，也就是让概率最小。

考虑 $n$ 个不同的数字，有 $n!$ 种结果，而排序结果也是固定的，所以也是 $n!$ 种。

但是如果其中有几个相同的，那么这几个的顺序不影响结果，那么摆出的结果就不是 $n!$ 种了，而是需要出去这些顺序的影响。

假设一个值出现次数为 $y$ 的话，那么就相当于在原基础上除以 $y!$ 了。

为了使期望次数大，我们希望不同的结果较多。

显然，增加一个数字，假设原先有 $k$ 个这个数字，那么这个结果会在乘上这个数字带来的固定影响除以 $k+1$ 的相同数字顺序影响。

那么就能想到一个显然的贪心，优先给出现次数少的数字补充。

我们统计出原先在可加范围内的数量，二分或者直接枚举出我们会将所有数字补充到哪个值。

通过预处理阶乘及其逆元并使用快速幂即可求出结果。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int read(){
	char c=getchar();int x=0;bool f=0;
	while(c>'9'||c<'0'){
		if(c=='-')f=1;
		c=getchar();
	}
	while(c>='0'&&c<='9')x=(x<<3)+(x<<1)+(c^48),c=getchar();
	if(f)return -x;
	return x;
}
const int mod=998244353,MAXN=10200000;
int T,n,m,l,r,fac[10200005],inv[102000005],a[200005],b[200005],c[200005];
int ksm(int a,int b){
	int s=1,x=a;
	while(b){
		if(b&1)s=s*x%mod;
		x=x*x%mod;
		b>>=1;
	}
	return s;
}
signed main(){
	T=read();
	fac[0]=1;
	for(int i=1;i<=MAXN;i++)fac[i]=fac[i-1]*i%mod;
	inv[MAXN]=ksm(fac[MAXN],mod-2);
	for(int i=MAXN;i>=1;i--)inv[i-1]=inv[i]*i%mod;
	while(T--){
		n=read(),m=read(),l=read(),r=read();
		for(int i=1;i<=n;i++)a[i]=read();
		sort(a+1,a+n+1);
		int cntb=0;
		int s=r-l+1,sum=m,ans=fac[n+m];
		for(int i=1;i<=n;i++){
			if(i==1||a[i]!=a[i-1])b[++cntb]=1,c[cntb]=a[i];
			else b[cntb]++;
		}
		for(int i=1;i<=cntb;i++){
			if(c[i]<l||c[i]>r)ans=ans*inv[b[i]]%mod,b[i]=0;
			else s--;
		}
		sort(b+1,b+cntb+1);
		for(int i=1;i<=cntb;i++)ans=ans*inv[b[i]]%mod;
		for(int i=1;i<=cntb+1;i++){
			if(i==cntb+1){
				ans=ans*ksm(inv[sum/s],s-sum%s)%mod;
				ans=ans*ksm(inv[sum/s+1],sum%s)%mod;
				break;
			}
			if(!b[i])continue;
			if(b[i]*s>sum){
				ans=ans*ksm(inv[sum/s],s-sum%s)%mod;
				ans=ans*ksm(inv[sum/s+1],sum%s)%mod;
				break;
			}
			ans=ans*fac[b[i]]%mod;
			s++,sum+=b[i];
		}
		printf("%lld\n",ans);
	}
	return 0;
}

``````
