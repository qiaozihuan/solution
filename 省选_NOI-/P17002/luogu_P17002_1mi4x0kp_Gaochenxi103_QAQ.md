赛时做法复杂了，只会 $O(n^3)$ 结果还写挂了。
## 做法
考虑一条路径的代价为 $\frac{\sum l_i}{v}+c\times len$。用一个二元组 $(len,\sum l_i)$ 来刻画路径的代价。考虑同样 $len$（经过边数）的情况下 $\sum l_i$ 越小越好，定义 $f_{x,y}$ 表示从 $1$ 出发经过 $x$ 条边到点 $y$ 的最小 $\sum l_i$。$f_{x,u}\to f_{x+1,v}+l_{u,v}$，每次转移第一维单增没有后效性，直接做 DP 复杂度 $O(nm)$。

$1$ 到 $n$ 的最小代价为 $\min_{len=1}^{n}\frac{f_{len,n}}{v}+c\times len$，整理一下 $\frac{1}{v}\min_{len=1}^{n}f_{len,n}+vc\times len$。将 $f_{len,n}$ 看作截距 $len$ 看作斜率，那么 $f_{len,n}+vc\times len$ 就是一个一次函数。令 $k_{len}=len,b_{len}=f_{len,n}$，最小代价改写作 $\frac{1}{v}\min_{i=1}^{n}k_i\cdot vc+b_i$。其中 $vc\in[0,+\inf)$。

这道题不要求求出最小代价，而是要求那些点可能在最小代价路径上。考虑首先计算出这 $n$ 条一次函数 $k_i\cdot vc+b_i$  中哪些直线可能会作为最小值取值。若直线 $k_i\cdot vc+b_i$ 可能作为最小值，表示边数为 $i$ 的路径在特定 $vc$ 情况下能够作为最小代价路径。所有可以转移到 $f_{i,n}$ 的点 $u$ 都可以被最优路径经过。

确定直线 $i$ 可能在某个 $vc$ 处作为最小值后，直接 dfs 回推哪些 $f_{x,y}$ 状态可以转移到 $f_{i,n}$。当然可能有多个直线在不同的 $vc$ 处作为最小取值，定义 $vis_{x,y}$ 表示 $f_{x,y}$ 是否可以贡献给某个可能作为最小取值直线的 $f_{i,n}$。若点 $u$ 存在 $vis_{x,u}=1$，说明点 $u$ 不是无用的。

考虑如何确定一个直线能否在某个 $vc$ 处作为最小值。

将直线 $k_i\cdot vc+b_i$ 表示为平面上一点 $(k_i,b_i)$，$n$ 条直线就变成了 $n$ 个点。$\min_{i=1}^{n}k_i\cdot vc+b_i$ 就是 $n$ 条斜率为 $-vc$ 的直线分别穿过 $(k_i,b_i)$，其中最小的截距就是 $\min_{i=1}^{n}k_i\cdot vc+b_i$。最小截距直线经过的点只可能是在点集的下凸壳上。下凸壳斜率是单增的，但这道题目可以作为最小情况的都保留，所以这里维护的下凸壳斜率应该单调不降即可。

然后静态维护凸包直接单调栈即可做到线性。

因为下凸壳上斜率从左到右单调递增，而 $-vc$ 非正。因此，当下凸壳上斜率从负数变成正数时，后面的点就不再可能成为最小截距的最优点。因为只有在斜率为正时这些点才可能成为最优点。

那么只有前缀若干个点代表的直线可能作为最小值选取点，直接 dfs 回推计算 $vis_{x,y}$ 即可。

复杂度瓶颈在于 $f_{x,y}$ 和 $vis_{x,y}$ 的计算，总体是 $O(nm)$ 的。

## 代码
::::success[Accepted code【带注释】]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2010;
const int inf=1e18;
int f[N][N],n,m;
vector<pair<int,int>>G[N];
bool vis[N][N];
bool Ans[N];
bool check(pair<int,int> a,pair<int,int> b,pair<int,int> c)
{
	return (b.second-a.second)*(c.first-b.first)>(c.second-b.second)*(b.first-a.first);
}
void dfs(int x,int y)
{
	if(vis[x][y])return;
	vis[x][y]=1;
	Ans[y]=1;
	if(x==0)return;
	for(auto t:G[y])
	{
		int v=t.first,w=t.second;
		if(f[x-1][v]+w==f[x][y])
		{
			dfs(x-1,v);
		}
	}
}
signed main() 
{
	// freopen("switch.in","r",stdin);
	// freopen("switch.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int u,v,w;cin>>u>>v>>w;
		G[u].push_back({v,w});
		G[v].push_back({u,w});
	}
	memset(f,0x3f,sizeof f);
	f[0][1]=0;
	for(int i=0;i<n;i++)
	{
		for(int u=1;u<=n;u++)
		{
			if(f[i][u]>inf)continue;
			for(auto t:G[u])
			{
				int v=t.first,w=t.second;
				f[i+1][v]=min(f[i+1][v],f[i][u]+w);
			}
		}
	}
	vector<pair<int,int>>g; 
	for(int i=1;i<=n;i++)//维护下凸包（斜率单增）
	{
		if(f[i][n]>=inf)continue;
		pair<int,int> p={i,f[i][n]};
		while(g.size()>=2&&check(g[g.size()-2],g.back(),p))g.pop_back();
		g.push_back(p); 
	}
	int mi=g.back().second;
	for(auto v:g)mi=min(mi,v.second);
	vector<pair<int,int>>cnt;
	for(auto v:g)
	{
		if(cnt.size()&&cnt.back().second==mi&&v.second>mi)break;//若当前凸包斜率转正，后续点都不可能取到了
        
		cnt.push_back(v);
	}
	for(auto v:cnt)dfs(v.first,n);//可取点对应直线作为可能最优直线回推维护 vis_{x,y}
	
	vector<int>res;
	for(int i=1;i<=n;i++)
	{
		if(Ans[i])continue;
		res.push_back(i);
	}
	cout<<res.size()<<"\n";
	for(auto v:res) cout<<v<<" ";
    return 0; 
}
```
::::
