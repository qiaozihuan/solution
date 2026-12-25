## 分析

考虑 topo 的过程，我们使用小根堆维护当前所有入度是 $0$ 的点，每次取出最小的那一个继续 topo。对于题目给定的允许加入的 $k$ 条边，我们发现就是用来干预这个 topo 取出最小点的过程的。每次我们要取出最小点之前，如果还有边的额度，我们就可以用某一个点给这个点连边以不让它这么早出现在 topo 排列中，称这种最小点为“懒点”，因为目前还不知道谁向它连边。当我们只剩下唯一目前入度为 $0$ 的非懒点，如果让它变成懒点那么这一轮就只能对懒点进行 topo，故需要判断它和最大的懒点谁大，让更大的去进行这一轮 topo。此时如果需要让最大的懒点 topo，我们就可以让它的连边来自上一个被 topo 的点，因为这个懒点底下必定都未处理，不可能连出环。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
int in[100010];
vector<int> G[100010];
priority_queue<int,vector<int>,greater<int>> now;
priority_queue<int> lz;
int main()
{
	int n,m,k;
	cin>>n>>m>>k;
	for(int i=1;i<=m;i++)
	{
		int u,v;
		cin>>u>>v;
		G[u].push_back(v);
		in[v]++;
	}
	for(int i=1;i<=n;i++) if(!in[i]) now.push(i);
	int lst=0;
	vector<pair<int,int>> ans;
	while(lz.size()||now.size())
	{
		while(now.size()&&k)
		{
			int t1=now.top(),t2=(lz.size()?lz.top():-1);
			if(now.size()==1&&t1>t2) break;
			lz.push(t1);now.pop();k--;
		}
		int u;
		if(now.size()) u=now.top(),now.pop();
		else
		{
			u=lz.top();
			if(lst) ans.push_back({lst,u});
			lz.pop();
		}
		cout<<u<<' ';
		for(auto v:G[u])
		{
			if(!--in[v])
			now.push(v); 
		}
		lst=u;
	}
	cout<<'\n'<<ans.size()<<'\n';
	for(auto p:ans) cout<<p.first<<' '<<p.second<<'\n';
}
