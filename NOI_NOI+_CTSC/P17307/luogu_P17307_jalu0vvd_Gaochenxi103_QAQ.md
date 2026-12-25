## 做法

链的情况，贪心选择落脚点。向后遍历到第 $i$ 个点，为白点则直接落脚，在不花代价的情况下拓展后面一步达的范围。若已到达上一次落脚点的一步达边界则需前置落点，若为黑色则累加代价到后续移动即可。

转到树上，考虑计算 $dis_u$ 表示 $u$ 与附近最近白点的距离。在无边权树上跑多源点 BFS 容易做到 $O(n)$。对于从 $1$ 到 $i$，答案落脚点可以拆分为两个部分：$1\to i$ 必经路径上的点和不在必经路径上的点。不在必经路径上的落脚点是从必经路上一个点跑出去落脚优化拓展范围的结果。

图中黑色路径是 $1\to i$ 的必经路径，红色是答案落脚点形成的不连续路径，蓝色是本质上非必经路径落脚点的形成。

![](https://cdn.luogu.com.cn/upload/image_hosting/nmx3zo9o.png)

直接便利从 $1\to i$ 的路径，对于每个点考虑是否当前剩余路径支持到达最近的白点。如果支持，考虑一种到白点落脚在回来从而增大一步达范围的情况。所以不需要考虑具体落脚情况，只需要在过程中时刻最大化剩余行走步数。

::::info[核心实例]{open}
```
void dfs(int u,int fa,int lst,int bs)
{
    //bs是当前从 1->u 在落脚黑点最小意义下的最少已行走步数
    //已行走步数达到 k 时必须落脚，lst 是最近一次落脚位置
    if(dis[u]<=k-bs)bs=min(bs,dis[u]);
    //如果 u 是白点 dis[u]=0
    
    for(auto v:G[u])
    {
        if(v==fa)continue;
        if(bs+1==k)//下一步 v 是必须落脚点
        {
            ans[v]=ans[lst]+(s[v]=='0');//从 lst 到 v
            dfs(v,u,v,0);//更新 lst 和 bs
        }
        else 
        {
            ans[v]=ans[lst]+(s[v]=='0');//正常转移
            dfs(v,u,lst,bs+1);
        }
    }
}
```
::::

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
const int N=5e5+10;
const int inf=1e9;
int n,k,dis[N];
vector<int>G[N];
string s;
int ans[N];
void dfs(int u,int fa,int lst,int bs)
{
	if(dis[u]<=n&&dis[u]<=k-bs)bs=min(bs,dis[u]);
	for(auto v:G[u])
	{
		if(v==fa)continue;
		if(bs+1==k)
		{
			ans[v]=ans[lst]+(s[v]=='0');
			dfs(v,u,v,0);
		}
		else 
		{
			ans[v]=ans[lst]+(s[v]=='0');
			dfs(v,u,lst,bs+1);
		}
	}
}
bool vis[N];
void solve()
{
	for(int i=1;i<=n;i++)G[i].clear();
	cin>>n>>k>>s;s="#"+s;
	for(int i=1;i<n;i++)
	{
		int u,v;cin>>u>>v;
		G[u].push_back(v);
		G[v].push_back(u);
	}
	for(int i=1;i<=n;i++)
	{
		dis[i]=ans[i]=inf;
		vis[i]=0;
	}
	queue<int>q;
	for(int i=1;i<=n;i++)
	{
		if(s[i]=='1')
		{
			dis[i]=0;
			q.push(i);
		}
	}
	while(q.size())
	{
		int u=q.front();
		q.pop();
		if(vis[u])continue;
		vis[u]=1;
		for(auto v:G[u])
		{
			if(dis[v]>dis[u]+1)
			{
				dis[v]=dis[u]+1;
				q.push(v);
			}
		}
	}
	
	ans[1]=0;
	dfs(1,0,1,0);
	for(int i=1;i<n;i++)
	{
		cout<<ans[i+1]<<" ";
	}
	cout<<"\n";
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	int T;cin>>T;
	while(T--)solve();
    return 0;
}
```
::::
