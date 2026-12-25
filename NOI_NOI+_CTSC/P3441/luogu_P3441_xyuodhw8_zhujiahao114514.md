## 题意
这一题就是求给定的链数 $L$ 覆盖一棵树最多能覆盖多少个点。其中每条链可以相交。

## 分析
我们首先能发现一个性质，每一次的选择都是叶子到叶子最好。

我们选择了 $L$ 条链，那么就会有 $2L$ 个叶子节点被覆盖，因为每一条链都是叶子到叶子，所以 $L$ 条链就会有 $2L$ 个叶子节点被覆盖。往上面走，在当前层的上面一层也会有 $2L$ 个节点被覆盖，以此类推，我们将这个图进行拓扑排序，变成一棵树，那么在每一层上都会有至多 $2L$ 个节点被覆盖。

但是有的层不一定有 $2L$ 个点，所以我们要对当前层的节点数去一个最小值，然后把每一层的答案加起来就好了。

## 做法
我们先对图进行一个拓扑排序，然后求出来每一层的节点数 $cnt_{i}$，然后求一下下面的式子就好了。
$$
\sum \min \left ( 2L,cnt_{i} \right )
$$

:::info[正确性证明]{open}

前置：我们画出来可以发现，每一次选择的链一定会构成一个连通块。

- 我们考虑 $2L \le cnt_{i}$ 的情况。

  对于每一层选择的点，他们都成了多条链，每一条链都不会有重合的部分，所以都是满贡献的状态，自然是正确的。
- 我们考虑 $2L \ge cnt_{i}$ 的情况，我们设有一个点未被覆盖。

  - 如果在这一部分内有一条链，那么这条链就不与外部的链联通，那么这就是错的。
  - 否则的情况，外面的部分一定有一条链，由于未被覆盖的点和这一层的其他点是一样的，所以我们把外面的链拉过来显然不会改变答案，所以他对之前的答案也不会有影响。
 
:::
所以做法就是这样了。

## code
```
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int n,l,d[N],dep[N],cnt[N];
vector<int> g[N];
bool vis[N];
int main()
{
	cin>>n>>l;
	for(int i=1;i<n;i++)
	{
		int u,v;
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
		d[u]++,d[v]++;
	}
	queue<int> q;
	for(int i=1;i<=n;i++) 
		if(d[i]==1) q.push(i),vis[i]=1,dep[i]=1;
	while(!q.empty())
	{
		int u=q.front();
		q.pop();
		for(int i=0;i<g[u].size();i++)
		{
			int v=g[u][i];
			if(!vis[v])	
			{
				d[v]--;
				if(d[v]==1)
				{
					q.push(v);
					dep[v]=dep[u]+1;
				}
			}
		}
	}
	for(int i=1;i<=n;i++) cnt[dep[i]]++; 
	int ans=0;
	for(int i=1;i<=n;i++) ans+=min(l*2,cnt[i]);
	cout<<ans;
	return 0;
}
```
