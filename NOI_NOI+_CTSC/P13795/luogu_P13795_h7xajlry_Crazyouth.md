## 分析

先建出 $i\rightarrow p_i$ 的边，得到若干个环，计 $c_i$ 表示长度为 $i$ 的环长有多少（不难发现环长相同的是等价的，后面除掉构造环的方案数即可）。我们发现一次交换两个 $p$ 值在这些环上等价于合并两个环或者拆分一个环。然后考虑倒着做，求出从原排列 $q_i=i$ 出发有多少种交换的方案可以得到 $p_i$，不妨考虑记忆化。令 $f_{i,c}$ 表示第 $i$ 步得到了 $c$ 这个数组这种环长状态有多少种方案，那么 $c$ 一共有 $\textsf{p}(n)$ 种（即 $n$ 的划分数种），实测极限数据下为 $5604$。考虑某一步下的 $f$ 如何往下转移，分四种情况：

- 将两个长度分别为 $x,y$（$x\ne y$） 的环合并为一个长度为 $x+y$ 的环，方案数乘上 $c_x\times c_y\times x\times y$，表示共有 $c_x$ 个长度为 $x$ 的环，$c_y$ 个长度为 $y$ 的环，第一个环任选一个点，第二个环任选一个点。

- 将两个长度都是 $x$ 的环合并为一个长度为 $2x$ 的环，方案数乘上 $x^2\times \binom{c_x}{2}$，表示不能选择相同的环。

- 将一个长度为 $x$ 的环拆分为两个长度分别为 $y,x-y$（$x-y\ne x$） 的环，方案数乘上 $c_x\times x$，表示任选一个点改变其 $p$ 值并拆掉该环。

- 将一个长度为 $x$ 的环拆分为两个长度都是 $\frac x 2$ 的环，方案数乘上 $c_x\times \frac x 2$，表示选择某个点和选择环上位于其正对面的点等价（环之间没有区别）。

这样就搞定 dp 的转移了。该 dp 边界条件为 $f_{0,\{n,0,0,\cdots\}}=1$，最终决策为 $f_{k,c}$ 除以 $\frac {n!} {\prod_{i=1}^ni^{c_i}c_i!}$ 表示共有这么多种构造环的方案数，时间复杂度为 $O(kn^2\textsf{p}(n) + Tn)$，乘不乘 $\log$ 取决于用不用 map 维护 dp。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod=1e9+7;
map<vector<int>,int> f[60];
int fa[40],sz[40],fac[40],ifac[40];
int qpow(int b,int p)
{
	int ret=1;
	while(p)
	{
		if(p&1) ret=ret*b%mod;
		b=b*b%mod;
		p>>=1;
	}
	return ret;
}
int find(int x)
{
	if(fa[x]==x) return x;
	fa[x]=find(fa[x]);
	return fa[x];
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	fac[0]=ifac[0]=1;
	for(int i=1;i<=30;i++) fac[i]=fac[i-1]*i%mod;
	ifac[30]=qpow(fac[30],mod-2);
	for(int i=29;i;i--) ifac[i]=ifac[i+1]*(i+1)%mod; 
	int n,K,t;
	cin>>n>>K>>t;
	vector<int> o(n+1,0);
	o[1]=n;
	f[0][o]=1;
	for(int i=0;i<K;i++)
	{
		for(auto [c,now]:f[i])
		{
			for(int j=1;j<=n;j++)
			{
				if(!c[j]) continue;
				if(c[j]>1)
				{
					auto newc=c;
					newc[j]-=2;
					newc[j<<1]++;
					f[i+1][newc]+=now*j%mod*j%mod*c[j]*(c[j]-1)/2%mod;
					f[i+1][newc]%=mod; 
				}
				for(int k=j+1;k<=n;k++)
				{
					if(!c[k]) continue;
					auto newc=c;
					newc[j]--;newc[k]--;
					newc[j+k]++;
					f[i+1][newc]+=now*j%mod*k%mod*c[j]%mod*c[k]%mod;
					f[i+1][newc]%=mod;
				}
				if(j%2==0)
				{
					auto newc=c;
					newc[j]--;
					newc[j>>1]+=2;
					f[i+1][newc]+=now*c[j]%mod*(j>>1)%mod;
					f[i+1][newc]%=mod;
				}
				for(int k=1;(k<<1)<j;k++)
				{
					auto newc=c;
					newc[j]--;
					newc[k]++;newc[j-k]++;
					f[i+1][newc]+=now*c[j]%mod*j%mod;
					f[i+1][newc]%=mod;
				}
			}
		}
	}
	while(t--)
	{
		for(int i=1;i<=n;i++) fa[i]=i,sz[i]=1,o[i]=0;
		for(int i=1;i<=n;i++)
		{
			int x;
			cin>>x;
			int fu=find(i),fv=find(x);
			if(fu==fv) continue;
			sz[fv]+=sz[fu];
			fa[fu]=fv;
		}
		for(int i=1;i<=n;i++)
		{
			if(find(i)==i)
			o[sz[i]]++;
		}
		int ans=f[K][o]*ifac[n]%mod;
		for(int i=1;i<=n;i++)
		{
			ans*=qpow(i,o[i])*fac[o[i]]%mod;
			ans%=mod;
		}
		cout<<ans<<'\n';
	}
}
