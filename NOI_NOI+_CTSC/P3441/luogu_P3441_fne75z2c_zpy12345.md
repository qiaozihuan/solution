# [P3441 [POI 2006] MET-Subway](https://www.luogu.com.cn/problem/P3441)
安利一下[我的博客](https://blog.csdn.net/weixin_46785057/article/details/153833828?spm=1001.2014.3001.5502)。
## 题意
给定一棵 $n$ 个点的树，要求选择 $l$ 条路径（$2 \le n \le 1\,000\,000$，$0 \le l \le n$），不同路径可以经过相同的点或边，使得经过的点的数量最大，多次经过同一个点只计算一次，输出点的数量。
## 思路
以下所有的 叶子结点 均值度为 $1$ 的节点。

容易发现，所有的路径都是从叶子结点到叶子结点。于是我们按照以下步骤进行操作：
1. 记叶子节点的数量为 $k$，将 $\min (k,l\times 2)$ 记入答案。
2. 删除所有的叶子节点及其连边。
3. 如果树被删空，则退出，否则重新从操作一开始执行。

下面我们证明其正确性。首先我们证明第 $i$ 轮所产生的叶子结点最多会有 $l\times 2$ 个被经过。
::::info[证明]
这里实际上是证明每条路径最多经过 $2$ 个第 $i$ 轮产生的叶子节点。

我们记第 $i$ 个点在第 $c_{i}$ 轮时是叶子节点，则从 $i$ 走到 $j$ 时，$c_{i}$ 要么加 $1$ 要么减 $1$，并且一条路径从头走到尾时 $c_{i}$ 的值一定是先上升后下降或先下降后上升，最多会有两个一样的值。
::::

那么 $\min (k,l\times 2)$ 一定可以取到吗？可以的。首先第一轮时可以取到的，而与第 $i$ 轮（$i\ge 2 $）的叶子结点 $j$ 相连的点中，一定有第 $i-1$ 轮或第 $i+1$ 轮的点，那么从那里走过来即可（题目允许不同路径经过同一个点）。

证毕。
## 代码
用 BFS 即可，时间复杂度 $O(n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int n,l,d[N];
vector<int> a[N];
queue<int> q;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>l;
	for(int i=1;i<n;i++)
	{
		int u,v;
		cin>>u>>v;
		a[u].push_back(v);
		a[v].push_back(u);
		d[u]++,d[v]++;
	}
	int ans=0;
	for(int i=1;i<=n;i++)
		if(d[i]==1) q.push(i);
	while(!q.empty())
	{
		int k=q.size();
		ans+=min(k,l*2);
		for(int i=1;i<=k;i++)
		{
			int t=q.front();
			q.pop();
			for(int j=0;j<a[t].size();j++)
			{
				d[a[t][j]]--;
				if(d[a[t][j]]==1) q.push(a[t][j]);
			}
		}
	}
	cout<<ans;
	return 0;
}
```
