很重要的一点是注意到 $n\le 5000$。~~（我能说因为没看见所以卡了好几个小时吗？）~~

考虑操作可以分割成很多 `→→→p←←←` 的形式，简单说明一下就是每个位置最多操作一次，且必然有一个变成了 $0$，因此能影响到 $p$ 的操作必然是一个连续段，且段中其他位置为 $0$。

所以考虑枚举最后一个段来 DP。对于第一问，预处理奇加偶减的前缀和，显然固定左端点，只有一个前缀合法，固定右端点同理，所以 $p$ 在一个区间里。怎么找一个最优的 $p$ 呢？注意到，$p$ 的限制是操作完之后 $\ge 0$，这只和 $[l,r]$ 有关，而与 $p$ 无关（因为 $p$ 的最终值为整个区间奇加偶减的值），所以预处理区间奇/偶数下标的最值即可。

考虑一下去重的问题，也就是我们希望枚举的最后一段没有更短的分割方法了。其实只需要保证你枚举的段不存在前缀或后缀和为 $0$。

如果想明白去重，你就发现两个询问没啥本质区别了。

# 代码


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
const int N=5010,mod=1e9+7,inf=1e9;
int n,m,a[N],c[N],pl[N],pr[N],mn1[N][N],mn0[N][N],s0[N],s1[N],g[N],ic[N];
ll f[N],b[N],s[N];
inline int mo(int x){return x<mod?x:x-mod;}
inline void ad(int &x,int y){(x+=y)>=mod&&(x-=mod);}
inline int ksm(int a,int b){
	int d=1;
	while(b){
		if(b&1) d=1ll*d*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return d;
}
inline void solve(){
	scanf("%d",&n);
	for(int i=1;i<=n;++i) scanf("%d",&a[i]),s[i]=s[i-1]+(i&1?a[i]:-a[i]);
	for(int i=1;i<=n;++i){
		scanf("%lld",&b[i]);
		if(i&1) mn1[i][i]=b[i],mn0[i][i]=inf;
		else mn0[i][i]=b[i],mn1[i][i]=inf;
		b[i]+=b[i-1];
	}
	c[0]=ic[0]=1;
	for(int i=1;i<=n;++i){
		scanf("%d",&c[i]);
		ic[i]=ksm(c[i],mod-2);
		s0[i]=s0[i-1],s1[i]=s1[i-1];
		ad((i&1?s1:s0)[i],ic[i]);
		c[i]=1ll*c[i]*c[i-1]%mod;
		ic[i]=1ll*ic[i-1]*ic[i]%mod;
	}
	for(int i=1;i<=n;++i){
		ll sum=a[i+1]-a[i];
		pl[i]=pr[i]=i;
		for(int j=i+1;j<=n&&sum>0;sum=a[++j]-sum) pl[i]=j;
		sum=a[i-1]-a[i];
		for(int j=i-1;j&&sum>0;sum=a[--j]-sum) pr[i]=j;
		for(int j=i+1;j<=n;++j) mn0[i][j]=min(mn0[i][j-1],mn0[j][j]),mn1[i][j]=min(mn1[i][j-1],mn1[j][j]);
	}
	g[0]=1;
	for(int i=1;i<=n;++i){
		f[i]=f[i-1],g[i]=g[i-1];
		for(int j=1;j<i;++j){
			if(s[i]-s[j-1]==0&&pr[i]==j+1) f[i]=max(f[i],f[j-1]+b[i]-b[j-1]),g[i]=(g[i]+1ll*g[j-1]*c[i]%mod*ic[j-1])%mod;
			if(pr[i]<=pl[j]){
				int L=max(j,pr[i]),R=min(i,pl[j]),c1=(R-L+1)/2+(L&R&1),c0=(R-L+1)/2+(L&R&1^1);
				if(s[i]-s[j-1]>0&&c1) f[i]=max(f[i],f[j-1]+b[i]-b[j-1]-mn1[L][R]),g[i]=(g[i]+1ll*g[j-1]*c[i]%mod*ic[j-1]%mod*(s1[R]+mod-s1[L-1]))%mod;
				else if(s[i]-s[j-1]<0&&c0) f[i]=max(f[i],f[j-1]+b[i]-b[j-1]-mn0[L][R]),g[i]=(g[i]+1ll*g[j-1]*c[i]%mod*ic[j-1]%mod*(s0[R]+mod-s0[L-1]))%mod;
			}
		}
	}
	printf("%lld %d\n",f[n],g[n]);
}
int main(){
	int T;
	scanf("%*d%d",&T);
	while(T--) solve();
	return 0;
}
```
