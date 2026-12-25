## 题意

这个题的意思就是有一个仙人掌，我们可以从任意一个点出发，经过任意多条边之后来到一号点，要求我们求出走过的边的数量的最大值，其中一个点可以被访问多次，但是一条边只能被访问一次。

## 思路

看见仙人掌，一个想法是建出他的圆方树并进行处理，但是我不会这种方法。

我们可以考虑仙人掌 $dp$，我们可以设 $f_{i}$ 表示从 $i$ 号点出发，经过若干条边之后回到当前点所经过的边的数量的最大值，设 $g_{i}$ 表示从 $i$ 号点出发，经过若干条边之后不回到当前点所经过的边的数量的最大值。因为我们发现 $f_{i}$ 很好求但是 $g_{i}$ 不好求，所以我们可以想一个办法将 $f_{i}$ 和 $g_{i}$ 联系起来。

我们设 $w$ 表示 $g_{i}-f_{i}$，他的实际含义就是不会到当前点比回到当前点多余的边的数量。这样，我们只需要求出 $f_{i}$ 和 $w$ 就行了。

我们可以考虑每一条边。对于一条非环边 $(i,j)$，我们可以发现这一条边对 $f_{i}$ 肯定没有贡献，因为我们要会到 $i$ 点，走一条非环边没有用，而我们的 $g_{i}$ 会在此时发生变化，我们可以先把与 $i$ 相邻的所有环走完，接着顺着 $(i,j)$ 走到 $j$，再往下走。所以 $w$ 要加上 $g_{j}+1$。

剩下的情况，我们不单独考虑一条环边，我们考虑一整个环。我们考虑一个与 $i$ 相邻的环。此时的 $f_{i}$ 的转移十分简单，就是当前环上的所有点的 $f$ 再加上环的大小。设这个值是 $sum$。这很好理解，因为环上的任意一个节点 $j$，我们从 $j$ 出发，顺着 $f_{j}$ 所记录的路线往下走，最后会回到 $j$ 号点。

另一个数值 $w$ 的变化也不是很难理解，我们设 $mx$ 表示从 $i$ 一直走到一个环上的 $j$ 节点，再顺着 $g_{j}$ 走下去所能求出的最大边权和。这样一来，我们这样走完的话，$j$ 不会回到自己这里，因为这是一个仙人掌，所以它也回不到 $i$ 那里。$mx$ 的求法也很简单，如下。

$\large {mx=g_{j}+\sum_{k} (f_{k}+1)}$。

其中 $k$ 为环上 $i$ 到 $j$ 上路径中的点。

这样一来，$w=max(w,mx-sum)$。

再找完所有和 $i$ 相邻的环的时候，我们可以求出 $f_{i}$ 和最大的 $w$，之后用 $f_{i}+w$ 就可以求出 $g_{i}$ 了。

最后输出答案就是 $g_{1}$。

## code
```
#include<bits/stdc++.h>
using namespace std;
const int N=1e4+5;
int n,m,cnt,low[N],dfn[N];
vector<int> g[N];
int f[N],gg[N],pre[N];
void dfs(int u)
{
	int w=0;
	low[u]=dfn[u]=++cnt;
	for(int i=0;i<g[u].size();i++)
	{
		int v=g[u][i];
		if(v==pre[u]) continue;
		if(!dfn[v])
		{
			pre[v]=u;
			dfs(v);
			low[u]=min(low[u],low[v]);
			if(low[v]>dfn[u]) w=max(w,gg[v]+1);
		}
		else low[u]=min(low[u],dfn[v]); 
	}
	for(int i=0;i<g[u].size();i++)
	{
		int v=g[u][i];
		if(pre[v]!=u&&dfn[v]>dfn[u])
		{
			vector<int> r;
			for(int j=v;j!=u;j=pre[j]) r.push_back(j);
			int sum=1,mx=0;
			for(int j=0;j<r.size();j++)
			{
				mx=max(mx,sum+gg[r[j]]);
				sum+=f[r[j]]+1;
			}
			f[u]+=sum;
			sum=1;
			for(int j=r.size()-1;j>=0;j--)
			{
				mx=max(mx,sum+gg[r[j]]);
				sum+=f[r[j]]+1; 
			}
			w=max(w,mx-sum);
		}
	}
	gg[u]=f[u]+w;
}
int main()
{
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int u,v;
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	dfs(1);
	cout<<gg[1]<<endl;
	return 0;
}

```
