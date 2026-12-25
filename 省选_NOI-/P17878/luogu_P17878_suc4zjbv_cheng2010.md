没打，赛后看了，严格小于 T1。

显然先二分，设 $f_{x,siz,0/1}=\{\min,\max\}$ 表示在 $x$ 处，目前的联通快大小是 $siz$，选的连通块个数的奇偶性以及这个连通块可能的最大最小值，转移是简单的，直接背包，最后判断一下 $f_{x,\ge 2,1}$ 是否存在或者判断 $f_{1,0,1}$ 或者 $f_{1,1,1}$ 的 $\max$ 是否大于当前二分的东西，做到了 $O(n^2 \log V)$。

发现我们的状态太冗余了，判断答案要用 $f_{1,\ge 0,1}$ 考虑缩减状态。

观察一下发现 $\min$ 似乎没有用处，和更大显然更优，然后发现 $siz$ 和 DP 都是只会增大的，而我们的判断只要求 $siz>1$ 或者 $0\le siz \le 1$ 时 $\max \ge mid$，于是只用保留 $(siz,\max)$ 最大的二元组，于是就做到了单老哥。

这种支配对的思想还是很好用的。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+7;
int n,w[N];
vector<int>edge[N];
struct Node
{
	int i,s;
	bool ok;
}f[N][2];
inline void upd(Node &a,int i,int s)
{
	if(!a.ok||i>a.i||(i==a.i&&s>a.s))
		a={i,s,1};
}
int lim;
inline void dfs(int x,int fa)
{
	f[x][0]=f[x][1]={0,0,0};
	f[x][1]={0,w[x],1};
	for(int v:edge[x])
	{
		if(v==fa)continue;
		dfs(v,x);
		Node g[2];
		g[0]=g[1]={0,0,0};
		for(int cl=0;cl<2;cl++)
		{
			if(!f[x][cl].ok)continue;
			for(int cr=0;cr<2;cr++)
			{
				if(!f[v][cr].ok)continue;
				int i=f[x][cl].i;
				int s=f[x][cl].s;
				int j=f[v][cr].i;
				int t=f[v][cr].s;
				upd(g[cl^cr],i+j+(t>=lim?1:-1),s);
				upd(g[cl^cr^1],i+j,s+t);
			}
		}
		f[x][0]=g[0];
		f[x][1]=g[1];
	}
}
inline bool check(int x)
{
	lim=x;
	dfs(1,0);
	return f[1][1].ok&&(f[1][1].i>=2||(f[1][1].i==0&&f[1][1].s>=lim));
}
inline void solve()
{
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>w[i];
		edge[i].clear();
	}
	for(int i=1,x,y;i<n;i++)
	{
		cin>>x>>y;
		edge[x].push_back(y);
		edge[y].push_back(x);
	}
	int l=-1e18,r=1e18,ans=0;
	while(l<=r)
	{
		int mid=(l+r)>>1;
		if(check(mid))
		{
			ans=mid;
			l=mid+1;
		}
		else r=mid-1;
	}
	cout<<ans<<'\n';
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int Tid,T;
	cin>>Tid>>T;
	while(T--)solve();
}
```
:::
