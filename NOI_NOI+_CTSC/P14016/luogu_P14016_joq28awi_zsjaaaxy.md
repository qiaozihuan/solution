# solution
首先有一个关于树上拓扑序的经典结论：一棵树的拓扑序个数等于 $\frac{n!}{\prod_{i}siz_{i}}$。证明一般使用数学归纳法，不过有一个个人推荐的证法是从概率角度出发去考虑限制。

比较重要的一点是我们的 DP 状态。我们从根节点开始自上而下的考虑，使用一个类似边走边向 $p$ 中加数的方式 DP。具体的，设 $f_{x,i}$ 表示考虑 $i$ 的所有子孙外的点后 $i$ 排在第 $x$ 位的方案数。

感觉状态想清楚后转移是容易的吧。$f_{x,i}$ 显然可以从 $f_{fa,j}$ 转移来，系数是 $\frac{(siz_{fa}-siz_{x})!}{\prod_{i\in\complement_{subtree_{fa}}subtree_{x}}siz_{i}}$，表示 $x$ 除去 $i$ 的子树如何排列；还有 $\binom{n-siz_{x}-j}{siz_{fa}-siz_{x}-1}$，表示将 $siz_{fa}-siz_{x}+1$ 个新产生的数加入 $n-siz_{fa}+1-j$ 个数中的方案数。深刻理解一下这个 DP 的本质就是一路从上向下钦定位置下来，每次钦定的位置后面是任意的。

我们现在有式子 $f_{x,i}=\sum_{j=1}^{i-1} f_{fa,j}\times \binom{n-siz_{x}-j}{siz_{fa}-siz_{x}-1}\times \frac{(siz_{fa}-siz_{x})!}{\prod_{i\in\complement_{subtree_{fa}}subtree_{x}}siz_{i}}$。直接算时间复杂度 $O(n^3)$。注意到 $i$ 与转移内容几乎无关，考虑 $f_{x,i}=f_{x,i-1}+\Delta$，这个 $\Delta$ 表示 $j=i-1$ 产生的贡献。

算完 $f$ 后考虑题目的答案。答案就是 $f_{i,i}$ 再乘上 $i$ 的子树的贡献。类比 DP 的转移可得最终答案就是 $f_{i,i}\times \binom{siz_{i}-1}{n-i}\times \frac{siz_{i}!}{\prod_{j\in subtree_{i}}siz_{j}}$。

时间复杂度与空间复杂度均为 $O(n^2)$，空间貌似可以轻松优化不过没有必要。

# code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353,N=10000;
int n,fa[N],f[N][N],siz[N],sum[N],inv[N],invp[N],w[N];
vector<int> v[N];
int qpow(int x,int y)
{
	if(y==0)
	{
		return 1;
	}
	if(y==1)
	{
		return x;
	}
	int res=qpow(x,y>>1);
	return res*res%mod*qpow(x,y&1)%mod;
}
void init()
{
	sum[0]=inv[0]=1;
	for(int i=1;i<=n;i++)
	{
		sum[i]=sum[i-1]*i%mod;
		inv[i]=qpow(sum[i],mod-2);
		invp[i]=qpow(i,mod-2);
	}
	return;
}
int C(int x,int y)
{
	return sum[y]*inv[y-x]%mod*inv[x]%mod;
}
void calc(int x)
{
	int g=sum[siz[fa[x]]-siz[x]]*qpow(w[fa[x]]*qpow(w[x],mod-2)%mod*invp[siz[fa[x]]]%mod*(siz[fa[x]]-siz[x])%mod,mod-2)%mod;
	for(int i=1;i<=n;i++)
	{
		f[x][i]=(f[x][i-1]+f[fa[x]][i-1]*C(siz[fa[x]]-siz[x]-1,n-siz[x]-(i-1))%mod*g)%mod;
	}
	return;
}
void dfs(int x)
{
	for(auto i:v[x])
	{
		calc(i);
		dfs(i);
	}
	return;
}
void getsiz(int x)
{
	siz[x]=1;
	for(auto i:v[x])
	{
		getsiz(i);
		siz[x]+=siz[i];
	}
	w[x]=siz[x];
	for(auto i:v[x])
	{
		w[x]=w[x]*w[i]%mod;
	}
	return;
}
signed main()
{
	cin>>n;
	init();
	for(int i=2;i<=n;i++)
	{
		cin>>fa[i];
		v[fa[i]].push_back(i);
	}
	f[1][1]=1;
	getsiz(1);
	dfs(1);
	for(int i=1;i<=n;i++)
	{
		int g=sum[siz[i]]*qpow(w[i],mod-2)%mod;
		cout<<f[i][i]*C(siz[i]-1,n-i)%mod*g%mod<<" ";
	}
	return 0;
}
```
