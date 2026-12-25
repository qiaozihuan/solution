考场打挂我是区。
## 做法
认为强化牌是 $b_i$，攻击牌是 $a_i$。显然题目是要求所有情况伤害之和。

显然，操作顺序是先使用强化牌再使用攻击牌。

考虑手上有 $x$ 个攻击牌，$y$ 个强化牌。此时 $x+y=m$，考虑在 $k$ 的限制下这么选择。因为 $b_i\ge 2$，所以在还存在剩下攻击牌的情况下；保留强化牌一定不劣于保留攻击牌。

因此；如果 $y\le k-1$，那么就选 $y$ 个强化牌和 $k-y$ 个攻击牌。强化牌选最大的 $y$ 个，攻击牌也选最大的 $k-y$ 个。

如果 $y>k-1$，因为要至少保留一个攻击牌吃加成；所以强化牌选 $k-1$ 个，攻击牌选最大的那一个。

---

从大到小排序 $a_i,b_i$。若明确最小操作强化牌是 $b_i$，且共选择了 $y'$ 个强化牌，剩余 $y-y'$ 个不操作的一定是在 $[i+1,n]$ 中选了。方案数是 $\binom{n-i}{y-y'}$，$a_i$ 同理。

因此定义 $f_{i,j},g_{i,j}$ 表示。

>$f_{i,j}$，前 $i$ 大的攻击牌中选择了 $j$ 个且 $a_i$ 必选；的所有选择方案总攻击力和之和。\
>$g_{i,j}$，前 $i$ 大的强化牌中选择了 $j$ 个且 $b_i$ 必选；的所有选择方案总强化乘积之和。

$$
f_{i,j}= a_i\times\binom{i-1}{j-1}+\sum_{k=1}^{i-1}f_{k,j-1}
$$

$$
g_{i,j}= b_i\times\sum_{k=1}^{i-1}g_{k,j-1}
$$

显然可以用前缀和优化到 $O(n^2)$。

考虑枚举强化牌数量和攻击牌数量。分两类讨论，一类是 $y<k-1$，一类是 $y\ge k-1$。第一类说明所有的强化牌都选了，第二类表示有一些没选。

考虑 $y<k-1$ 的情况，直接枚举 $y,x=k-y$。表示实际上选择的数量。然后 $x+y=k$，$m-k$ 的剩余部分都是攻击牌的。枚举攻击牌最后一个使用的是 $a_i$。然后 $[i+1,n]$ 都是多余没选的牌，共 $\binom{n-i}{m-k}$ 种方案。然后 $y$ 的选择没有要求，即 $\sum_{j=1}^n g_{j,y}$，$x$ 的选择就按照枚举的 $i$ 来，$f_{i,x}$。

$\sum_{j=1}^n g_{j,y}$ 显然可以用前缀和优化。

$$
\sum_{y=0}^{k-2}\sum_{i=1}^{n}  \binom{n-i}{m-k}\times f_{i,k-y}\times\sum_{j=1}^n g_{j,y}
$$

考虑 $y\ge k-1$ 的情况，此时 $x=1,y=k-1$。枚举两者最后一个选择的 $a_i,b_j$。注意特判 $k=1,y=0$ 的情况，此时不需要枚举 $j$。剩余的 $m-k$ 个可以在 $[i+1,n][j+1,n]$ 中随便选，$\binom{n-i+n-j}{m-k}$，选择值之和直接按照当前的 $i,j,x,y$ 来即可。

对于 $k=1$。
$$
\sum_{i=1}^{n}\binom{2n-i}{m-k}\times f_{i,1}
$$

其他情况。

$$
\sum_{i=1}^{n}\sum_{j=1}^{n}\binom{2n-i-j}{m-k}\times f_{i,1}\times g_{j,k-1}
$$

实现即可。
## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
const int N=3010;
int n,m,k,a[N],b[N],jc[N],ans;
int f[N][N];//后i个中选j个的所有情况和 a 且一定选了 i 
int g[N][N];//后i个中选j个的所有情况积 b 且一定选了 i 
int sf[N],sg[N],yh[N][N];
int mypow(int a,int k)
{
	a%=mod;
	if(k==0)return 1;
	int res=a;k--;
	while(k)
	{
		if(k&1)res=(res*a)%mod;
		a=(a*a)%mod;
		k>>=1;
	}
	return res;
}
inline int C(int n,int m)
{
	if(n>=N||m>=N||n<0||m<0)return 0;
	return yh[n][m];
//	if(n<m)return 0;
//	return (jc[n]*mypow((jc[m]*jc[n-m])%mod,mod-2))%mod;
}
bool cmp(int x,int y)
{
	return x>y;
}
void solve()
{
	for(int i=0;i<=n;i++)
	{
		for(int j=0;j<=n;j++)
		{
			f[i][j]=g[i][j]=0;
		}
	}
	for(int i=1;i<=n;i++)sg[i]=sf[i]=0;
	cin>>n>>m>>k;
	ans=0;
	for(int i=1;i<=n;i++)cin>>b[i];
	for(int i=1;i<=n;i++)cin>>a[i];
	sort(a+1,a+n+1,cmp);
	sort(b+1,b+n+1,cmp);
	
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
		{
			if(j==1)
			{
				f[i][j]=a[i];
			}
			else
			{
				f[i][j]=(sf[j-1]+a[i]*C(i-1,j-1))%mod;
			}
		}
		for(int j=1;j<=n;j++)
		{
			sf[j]=(sf[j]+f[i][j])%mod;
		}
	}
	sg[0]=1;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
		{
			if(j==1)
			{
				g[i][j]=b[i];
			}
			else
			{
				g[i][j]=(g[i][j]+sg[j-1]*b[i])%mod;
			}
		}
		for(int j=1;j<=n;j++)
		{
			sg[j]=(sg[j]+g[i][j])%mod;
		}
	}
	for(int y=0;y<=min(n,k-2);y++)
	{
		for(int i=1;i<=n;i++)
		{
			int x=k-y;
			if(x>n)continue;
			int P=C(n-i,m-k);
			int val=(sg[y]*f[i][x])%mod;
			val=(val*P)%mod;
			ans=(ans+val)%mod;
		}
	}
	if(k-1<=n)
	{
		for(int i=1;i<=n;i++)
		{
			int x=1,y=k-1;
			if(y)
			{
				for(int j=1;j<=n;j++)
				{
					int P=C(2*n-i-j,m-k);//[i+1,n]的所有攻击拍和剩下[j+1,n]张加强牌 
					int val=(g[j][y]*f[i][x])%mod; 
					val=(val*P)%mod;
					ans=(ans+val)%mod;
				}
			}
			else//只有一张牌可选 
			{
				int P=C(2*n-i,m-k);//尽管手上有加强牌，但不能选 
				int val=f[i][x]; 
				val=(val*P)%mod;
				ans=(ans+val)%mod;
			}
		}
	}
	cout<<ans<<"\n";
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	jc[0]=1;for(int i=1;i<N;i++)jc[i]=(jc[i-1]*i)%mod;
	yh[0][0]=1;
	for(int i=1;i<N;i++)
	{
		yh[i][0]=1;
		for(int j=1;j<=i;j++)
		{
			yh[i][j]=(yh[i-1][j]+yh[i-1][j-1])%mod;
		}
	}
	int T;cin>>T;
	while(T--)solve();
	return 0;
}
```
::::
