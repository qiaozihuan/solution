# [P10879 「KDOI-07」对树链剖分的爱](https://www.luogu.com.cn/problem/P10879)

难得一见的小清新 OU 题。~~OU 这么喜欢树剖？~~

首先因为树的结构是不确定的，所以那些树上算法基本上全都废了。只能考虑另辟蹊径。

现在几乎唯一能处理的操作就是跳父亲；所以考虑挖掘祖孙的关系。

考虑一个操作 $(x,y,z)$ 什么时候会对一条边 $(i,f_i)$ 的权值产生贡献。简单画图可以得出，产生贡献当且仅当 $i$ 至少是 $x,y$ 之一的祖先，但不能是 $\operatorname{lca}(x,y)$ 的祖先。

这样就舒服多了。此时，这个贡献可以容斥成，$i$ 是 $x$ 的祖先时的贡献加上 $i$ 是 $y$ 的祖先时的贡献，在减去两倍的 $i$ 是 $\operatorname{lca}(x,y)$ 的祖先的贡献。

首先考虑如何求 $i$ 是 $x$ 的祖先时的贡献。此时我们可以 dp，令 $dp_{c}$ 表示结点 $c$ 是 $x$ 的祖先的概率。那么显然有以下转移：

$$dp_{x}=1$$

$$dp_{p}\gets\frac{dp_{c}}{r_c-l_c+1}\;(l_c\le p\le r_c)$$

$y$ 的祖先的情况是类似的，设它的 dp 数组为 $fp$。

然后就是 $i$ 是 $\operatorname{lca}(x,y)$ 的祖先的情况了。有的人可能会说：我知道！这样就等价于 $i$ 既是 $x$ 的祖先，又是 $y$ 的祖先，那么概率就是 $dp_i\cdot fp_i$！

很可惜，这样其实是错误的。因为「$i$ 是 $x$ 的祖先」和「$i$ 是 $y$ 的祖先」这两件事情不是独立的。比如 $x=y$ 的情况就是反例之一。

所以就必须 $x$ 和 $y$ 一起考虑。

考虑模拟找 $\operatorname{lca}$ 的过程（当然也只能是最暴力的跳父亲）。令 $gp_{c,d}$ 表示寻找 $\operatorname{lca}(x,y)$ 的过程中，两点分别已经跳到 $c,d$ 的概率。

此时需要指定一种（唯一的）跳父亲的方式。因为 $f_i<i$，所以每次跳编号大的那个就能保证结果正确。转移和上面差不多。

那么当 $c=d$ 时就表示 $\operatorname{lca}(x,y)=c$ 的概率是 $gp_{c,d}$。再设 $lp_e$ 为 $e$ 是 $\operatorname{lca}(x,y)$ 的祖先的概率，那么除了初值为 $lp_e=gp_{e,e}$ 外，转移也没有任何区别。于是我们就求出了所需的概率。

此时对于每次操作，都有一个状态数为 $\Theta(n^2)$ 的 dp，转移时运用前缀和优化可以做到 $\Theta(1)$，总复杂度为 $\Theta(n^2m)$，可以得到 $80$ 分。

考虑优化。现在对于每次操作都要 dp 一次，这很不优美。可以发现每次 dp 的转移都是一模一样且独立的，完全可以一起 dp。由于每次操作贡献都要乘一个 $z$，直接把 $z$ 乘到初值里就行了。

（甚至你的 $dp,fp,lp$ 都是一样的，也可以扔一个数组里。）

现在只需要 dp 一次了，时间复杂度为 $\Theta(n^2+m)$。所以为啥 $m$ 只开到 $5000$？

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define endl '\n'
#define PB emplace_back
#define PPB pop_back
#define MP make_pair
#define ALL(Name) Name.begin(),Name.end()
#define PII pair<int,int>
#define VI vector<int>
#define GI greater<int>
#define fi first
#define se second

const int N=5005,MOD=998244353;
int n,m,l[N],r[N],ans[N],inv[N];
int dp[N],gp[N][N];
void add(int &x,int y){if((x+=y)>=MOD)x-=MOD;}

int main()
{
	ios::sync_with_stdio(false),cin.tie(nullptr);
//	int _;cin>>_;while(_--)

	cin>>n;
	for(int i=2;i<=n;i++)cin>>l[i]>>r[i];
	inv[1]=1;
	for(int i=2;i<=n;i++)inv[i]=1ll*(MOD-MOD/i)*inv[MOD%i]%MOD;
	cin>>m;
	while(m--)
	{
		int x,y,z;
		cin>>x>>y>>z;
		add(dp[x],z%MOD),add(dp[y],z%MOD),add(dp[x-1],(2*MOD-z)%MOD),add(dp[y-1],(2*MOD-z)%MOD);
		add(gp[x][y],z%MOD),add(gp[x][y-1],(2*MOD-z)%MOD);
	}
	for(int i=n,d=0,g;i>1;i--)
	{
		g=0;
		for(int j=n;j>1;j--)
		{
			add(g,gp[i][j]);
			if(i!=j)
			{
				int s=i,t=j;if(s>t)swap(s,t);
				int p=1ll*inv[r[t]-l[t]+1]*g%MOD;
				add(gp[s][r[t]],p);
				add(gp[s][l[t]-1],MOD-p);
			}
			else add(dp[i],MOD-g),add(dp[i],MOD-g),add(dp[i-1],g),add(dp[i-1],g);
		}
		add(d,dp[i]);
		ans[i]=d;
		dp[r[i]]=(dp[r[i]]+1ll*inv[r[i]-l[i]+1]*d)%MOD,
		add(dp[l[i]-1]=(dp[l[i]-1]-1ll*inv[r[i]-l[i]+1]*d)%MOD,MOD);
	}
	for(int i=2;i<=n;i++)cout<<ans[i]<<" ";

	return 0;
}

```
