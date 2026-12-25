提供一篇简明易懂的题解。

为了更好地操作，我们尝试把每个子树成为**均好的子树**的构造拆成多步，也就把方案拆成了若干系数。先定义 $lim_u$ 表示输入中给出的 $u$ 为根的子树的限制。定义 $dp_u$ 表示只考虑子树 $u$ 中**被限制的**点，满足所有限制的方案数。那些没有被限制的点的方案就是 $2$ 的幂次，询问的时候乘上。考虑转移，如果 $u$ 本身没有限制，$dp_u$ 的值就是儿子相乘。如果 $u$ 本身有限制，还要多乘一个组合数。由于子树中的限制会有影响，就记 $c_u$ 表示 $u$ 的子树内被限制的点的个数，$s_u$ 表示 $u$ 的子树内被限制的点的具体限制。那么 $c_u$ 和 $s_u$ 的转移就是把儿子的值简单相加。如果存在 $lim_u$，那么 $c_u=siz_u,s_u=lim_u$。$dp_u$ 乘上的组合数就显然是 $\binom{siz_u-\sum_{v \in son_u}c_u}{lim_u-\sum_{v \in son_u}s_u}$。

对于询问 `Z u x`，加上了一些被染色的点就相当于改变了原先的限制。假如加上了 $k$ 个被染色的点，有多少方案？$\sum_{i=k}^{x}\binom{i}{k}=\binom{x+1}{k+1}$。那这种情况下，$dp_u$ 的系数就要变为 $\binom{siz_u-\sum_{v \in son_u}c_u}{lim_u-\sum_{v \in son_u}s_u-k}\binom{x+1}{k+1}$，把所有的 $k$ 的这个系数加起来，很明显的范德蒙德卷积。于是这个询问就能在常数的复杂度下算完了。

询问 `H u` 更简单。忽略了儿子的限制，有一种简单的处理。你在预处理 $dp,c,s$ 的时候顺便把这些系数都加给爷爷，这样对于爷爷，就是忽略了儿子的所有限制的系数。

做的时候要注意一点，就是这个组合数可能是 0，不能乘以逆元。想要消去它就只能在预处理时把不乘这个系数吃的值存下来。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+8,M=998244353;
int n,p,x,y,q,k,ans,Ans,lim[N],pw[N],Fa[N],fac[N],inv[N],siz[N],c[N],c_[N],s[N],s_[N],dp[N],dpz[N],dpnos[N],cnos[N],snos[N];
vector<int> v[N];
char op;
int C(int n,int m)
{
	if(n<0||m<0||n<m)	return 0;
	return fac[n]*inv[m]%M*inv[n-m]%M;
}
void dfs(int x,int fa)
{
	Fa[x]=fa;
	siz[x]=dp[x]=dpnos[x]=1;
	for(int i:v[x])	if(i!=fa)
	{
		dfs(i,x);
		siz[x]+=siz[i];
		c[x]+=c[i];
		s[x]+=s[i];
		dp[x]=dp[x]*dp[i]%M;
	}
	if(~lim[x])
	{
		dpz[x]=dp[x];
		dp[x]=dp[x]*C(siz[x]-c[x],lim[x]-s[x])%M;
		c_[x]=siz[x]-c[x];s_[x]=lim[x]-s[x];
		c[x]=siz[x];
		s[x]=lim[x];
	}
	dpnos[Fa[Fa[x]]]=dpnos[Fa[Fa[x]]]*dp[x]%M;
	cnos[Fa[Fa[x]]]+=c[x];
	snos[Fa[Fa[x]]]+=s[x];
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>p;
	for(int i=1;i<n;i++)
	{
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	memset(lim,-1,sizeof(lim));
	for(int i=1;i<=p;i++)
	{
		cin>>x>>y;
		lim[x]=y;
	}
	pw[0]=fac[0]=inv[0]=inv[1]=1;
	for(int i=1;i<N;i++)	pw[i]=2*pw[i-1]%M;
	for(int i=1;i<N;i++)	fac[i]=i*fac[i-1]%M;
	for(int i=2;i<N;i++)	inv[i]=(M-M/i)*inv[M%i]%M;
	for(int i=2;i<N;i++)	inv[i]=inv[i]*inv[i-1]%M;
	dfs(1,0);
	cin>>q;
	for(int i=1;i<=q;i++)
	{
		cin>>op>>k;
		if(op=='Z')
		{
			cin>>x;
			if(lim[k]==-1)	ans=dp[k]*pw[siz[k]-c[k]]%M*(pw[x+1]-1)%M*inv[x+1]%M*fac[x]%M;
			else	ans=dpz[k]*(C(c_[k]+x+1,s_[k]+1)-C(c_[k],s_[k]+1)+M)%M*inv[x+1]%M*fac[x]%M;
		}
		else
		{
			if(lim[k]==-1)	ans=dpnos[k]*pw[siz[k]-cnos[k]]%M;
			else	ans=dpnos[k]*C(siz[k]-cnos[k],lim[k]-snos[k])%M;
		}
		Ans^=i*ans;
	}
	cout<<Ans;
	return 0;
}
```
