你先别管询问，显然你是易于计算每个子树内有多少种合法方案的。具体的记 $free_x$ 表示子树内任选 0/1 怎么选都合法的点的个数，其实也就是往下 dfs 不碰到有限制的点、经过的点的个数。然后 $f_x$ 就是忽略自由点的方案数，$minc_x$ 表示子树内至少要选多少个点。显然如果 $x$ 处有限制就是 $Lim_x$，否则是 $\sum_{v\in son(x)}minc_v$。这个是蠢的。

然后考虑询问怎么搞。对于 H 询问显然你记忆化一下之后直接从二级后代往上重新 dp 一下复杂度是对的。不构成难点。

对于 Z 询问先假设你确实挂上且仅挂上了 $k$ 个额外儿子。你考虑分讨：

* $x$ 处没有限制，那么方案数显然是 $f_x2^{free_x+k}$。
* $x$ 处有限制就是 $f_x\binom{free_x+k}{need}$。这里的 $f_x,free_x$ 是假装 $x$ 处没限制的时候 dp 出来的。而 $need$ 的意义是你为了满足 $x$ 处的限制需要拿几个自由点染色。

然后你直接对每个 $k$ 求和。没限制的情况是一个简单等比数列求和。而有限制的情况是一个上指标求和。这是简单的。

[Link.](https://www.luogu.com.cn/record/294209870)

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int mod=998244353,inf=0x3f3f3f3f3f3f3f3f;
const int N=6e5+10,M=2e5+10;
mt19937 rnd(time(0));
namespace ANAXA{
	int n,q;
	int jc[N],invj[N];
	int fp(int x,int p)
	{
		int ans=1;
		while(p)
		{
			if(p&1)ans=ans*x%mod;
			x=x*x%mod;p>>=1;
		}return ans;
	}
	void init()
	{
		int n=6e5;jc[0]=1;
		for ( int i = 1 ; i <= n ; i++ )jc[i]=jc[i-1]*i%mod;
		invj[n]=fp(jc[n],mod-2);
		for ( int i = n ; i ; i-- )invj[i-1]=invj[i]*i%mod;
	}
	int C(int n,int m)
	{
		if(n<0||m<0||n<m)return 0;
		return jc[n]*invj[m]%mod*invj[n-m]%mod;
	}
	vector<int>e[N];
	int limit[N],minc[N],f[N],free[N],fa[N];
	int exminc[N],exf[N],exfree[N];
	void dfs(int x)
	{
		f[x]=1,free[x]=1;
		for ( auto v:e[x] )
		{
			if(v==fa[x])continue;
			fa[v]=x;dfs(v);
			minc[x]+=minc[v];
			f[x]=f[x]*f[v]%mod;
			free[x]+=free[v];
		}
		if(limit[x]!=-1)
		{
			exminc[x]=minc[x],exf[x]=f[x],exfree[x]=free[x];
			
			f[x]=f[x]*C(free[x],limit[x]-minc[x])%mod;
			minc[x]=limit[x],free[x]=0;
		}
	}
	int ansH[N];
	
	int queryZ(int x,int k)
	{
		if(limit[x]!=-1)
		{
			int ans=C(exfree[x]+k+1,minc[x]-exminc[x]+1)-C(exfree[x],minc[x]-exminc[x]+1)+mod;
//			for ( int i = 0 ; i <= k ; i++ )
//				ans+=C(exfree[x]+i,minc[x]-exminc[x])%mod;
			return ans%mod*exf[x]%mod*fp(k+1,mod-2)%mod;
		}else{
			int ans=f[x]*(fp(2,free[x]+k+1)-fp(2,free[x])+mod)%mod;
			return ans*fp(k+1,mod-2)%mod;
		}
	}
	int queryH(int x)
	{
		if(ansH[x]!=-1)return ansH[x];
		int fx=1,freex=1,mincx=0;
		for ( auto v:e[x] )
		{
			if(v==fa[x])continue;
			int fv=1,freev=1,mincv=0;
			for ( auto vv:e[v] )
			{
				if(vv==x)continue;
				mincv+=minc[vv];
				fv=fv*f[vv]%mod;
				freev+=free[vv];
			}
			mincx+=mincv;
			fx=fx*fv%mod;
			freex+=freev;
		}
		if(limit[x]!=-1)
		{
			fx=fx*C(freex,limit[x]-mincx)%mod;
			mincx=limit[x],freex=0;
		}
		return ansH[x]=fx*fp(2,freex)%mod;
	}
	
	void solve()
	{
		cin >> n >> q;init();
		for ( int i = 1 ; i < n ; i++ )
		{
			int u,v;cin >> u >> v;
			e[u].push_back(v);
			e[v].push_back(u); 
		}
		for ( int i = 1 ; i <= n ; i++ )ansH[i]=limit[i]=-1;
		while(q--)
		{
			int x,y;cin >> x >> y;
			limit[x]=y;
		}
		dfs(1);
		int output=0;cin >>q;
		for ( int _ = 1 ; _ <= q ; _++ )
		{
			char op;int x,y;cin >> op;
			if(op=='Z')
			{
				cin >> x >> y;
//				cerr << queryZ(x,y) << endl;
				output^=_*queryZ(x,y);
			}else{
				cin >> x;
//				cerr << queryH(x) << endl;
				output^=_*queryH(x);
			}
		}
		cout << output << endl;
	}
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	ANAXA::solve();
	return 0;
}

```
