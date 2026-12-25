一道很有意思的图论 or dp 题。

### 题目大意：
在每个点上，我们有两种选择：向所有方向走，或花费 $1$ 代价朝一个方向走。最少花费多少代价能在所有的路径上到达终点。  
注意，如果存在环，理论上可以在环上一直绕圈。但这道题只考虑经过有限步到达点 $t$ 的情况即可。

### 思路分析：
1. 先从终点 $t$ 倒着 dfs，求出哪些点可以到达点 $t$。如果 $s$ 无法到达这时就可以输出 $-1$ 了。

2. 设点 $v$ 是点 $u$ 连接到的所有点，则到点 $u$ 到点 $t$ 所花费的最小代价（下文直接称为最小代价） $cost_u$ 为 $\min(\max(cost_v),\min(cost_v)+1)$。但是这个图是可能存在环的，所以直接递推一定求不出来某些点的最小代价。

3. 考虑缩点，对于已经求出来最小代价和无法到达点 $t$ 的点就**不再缩**了。如果一个**缩点后的点** $u$ 所连接到的所有点的最小代价 $cost_{min}$ 已经求出，且这些代价全部相等，则点 $u$ 所对应的所有缩点前的点的最小代价也一定是 $cost_{min}$。

4. 如果不存在这样一个点 $u$，那么就从**缩点前的图**上找到一个未求出最小代价的点 $u'$，点 $u'$ 满足其连接到的且已经求出最小代价的点 $v$ 中的代价最小值 $\min(cost_v)$ 是所有点中最小的。则点 $u'$ 的最小代价一定为 $\min(cost_v)+1$。  
证明：如果点 $u'$ 的代价可能更小，因为所有未求出最小代价的点所连接的点的最小代价必然大于等于 $\min(cost_v)$，所以它更小的代价只可能是 $\min(cost_v)$。  
这样，考虑点 $u'$ 所在的**缩点后的点**连接到的所有未求出最小代价的缩点前的点，只有这些点的最小代价为 $\min(cost_v)$ 时点 $u'$ 的最小代价才可能是 $\min(cost_v)$。  
同理，如果这些点所在的缩点后的点所连接到的所有点的最小代价都已求出且全部相等，为 $\min(cost_v)$，那么这个图上就存在一个符合上述条件的点 $u$，矛盾。否则继续递推。  
也就是说，除非存在一个符合上述条件的点 $u$，否则点 $u'$ 的最小代价不可能为 $\min(cost_v)$。而这与前提矛盾，所以 $u'$ 的最小代价一定为 $\min(cost_v)+1$。

5. 也就是说，每求出一个点的最小代价就重新缩点，继续求最小代价直到求出 $s$ 的最小代价即可通过本题。

### 复杂度：
缩点用到 tarjan 求强联通分量，缩点后只需遍历每个点和每条边即可。最多重复 $n$ 次，复杂度 $O(nm)$。

### 代码：
```cpp
#include<cstdio>
#include<vector>
#include<cstring>
#include<algorithm>
constexpr int N=3e3,INF=0x3f3f3f3f;
std::vector<int>e[N+5],re[N+5],node[N+5];
int dfn[N+5],low[N+5],ans[N+5],stack[N+5],id[N+5],head,cnt,pt,s,t;
bool in[N+5],ar[N+5],used[N+5];
void tarjan(int from)
{
	dfn[from]=(++cnt);
	low[from]=cnt;
	stack[++head]=from;
	in[from]=1;
	for(int to:e[from])
	{
		if(ar[to]==0||used[to])
			continue;
		if(dfn[to])
		{
			if(in[to])
				low[from]=std::min(low[from],low[to]);
		}
		else
		{
			tarjan(to);
			low[from]=std::min(low[from],low[to]);
		}
	}
	if(low[from]==dfn[from])
	{
		pt++;
		while(stack[head]!=from)
		{
			in[stack[head]]=0;
			id[stack[head]]=pt;
			node[pt].push_back(stack[head]);
			head--;
		}
		in[stack[head]]=0;
		id[stack[head]]=pt;
		node[pt].push_back(stack[head]);
		head--;
	}
	return;
}
void dfs(int from)
{
	ar[from]=1;
	for(int to:re[from])
	{
		if(ar[to]==0)
			dfs(to);
	}
}
int main()
{
	int n,m;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++)
	{
		int u,v;
		scanf("%d%d",&u,&v);
		e[u].push_back(v);
		re[v].push_back(u);
	}
	scanf("%d%d",&s,&t);
	if(t==s)
	{
		printf("0");
		return 0;
	}
	dfs(t);
	if(ar[s]==0)
	{
		printf("-1");
		return 0;
	}
	used[t]=1;
	for(;;)
	{
		tarjan(s);
		bool f=1;
		for(int i=1;i<=pt;i++)
		{
			int min=INF;
			for(int from:node[i])
			{
				for(int to:e[from])
				{
					if(id[from]==id[to])
						continue;
					else if(used[to])
					{
						if(min==INF)
							min=ans[to];
						else if(min!=ans[to])
							goto out;
						continue;
					}
					else
						goto out;
				}
			}
			for(int from:node[i])
			{
				used[from]=1;
				ans[from]=min;
			}
			f=0;
			break;
			out:;
		}
		if(f)
		{
			int amin=INF,aminn=0;
			for(int i=1;i<=pt;i++)
			{
				int min=INF,minn=0;
				for(int from:node[i])
				{
					for(int to:e[from])
					{
						if(id[from]==id[to])
							continue;
						if(used[to])
						{
							if(min>ans[to]+1)
							{
								min=ans[to]+1;
								minn=from;
							}
						}
					}
				}
				if(amin>min)
				{
					amin=min;
					aminn=minn;
				}
			}
			ans[aminn]=amin;
			used[aminn]=1;
		}
		if(used[s])
		{
			printf("%d",ans[s]);
			return 0;
		}
		for(int i=1;i<=pt;i++)
		{
			node[i].clear();
		}
		cnt=pt=0;
		memset(dfn+1,0,n<<2);
		memset(low+1,0,n<<2);
		memset(id+1,0,n<<2);
	}
}
``````
