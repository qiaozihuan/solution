**[P11352 [NOISG 2024 Finals] Coin](https://www.luogu.com.cn/problem/P11352)**

题意：选择能够确定 $i$ 的拓扑序最少的前 $j$ 条边。

首先，我们可以先根据度数确定一种拓扑序，而判断该点的拓扑序是否合法，即要看它是否能到达拓扑序大于它的点，且小于它的点能否都到达它。而对于不合法的点，如果它的拓扑序能够有多种可能，显然这些可能也一定都是不合法的。

接下来考虑一下实现，我们要进行动态加边。

我们先考虑拓扑序小的到达大的，将每个点的能够到达下一个点所需要的边最小的记为 $g_i$，如果这个点无法到达下一个点，则将它赋值为 $m+1$，我们将每一个 $g_i$ 压进优先队列中，最大的 $g_i$ 即为答案。

我们按照拓扑序进行模拟，假设当前模拟到的点为 $i$，我们枚举与 $i$ 通过反边相连的 $j$，更新 $g_j$ 并重新入队。求完 $i$ 的答案并且除去不合法的点后，我们就将 $g_i$ 赋值为 $m+1$ 并入队。

接下来证明正确性。对于此类情况，只要有一个点无法到下一个点，那么他一定是断路并且会持续影响后面的点，相反，如果没有一个点是断路，因为原图是一个 DAG，并没有环，所以每一个点一定可以到达此点。

另外一种情况也类似处理。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=2e5+5;
int n,m,d[N],a[N];
struct EDGE{int to,w;};
vector<EDGE> e1[N],e2[N];
queue<int> q;
struct Data{
	int x,w;
	bool friend operator < (Data px,Data py){
		return px.w<py.w;
	}
};
priority_queue<Data> q1;
int ans[N],g[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int x,y;
		cin>>x>>y;
		e1[x].push_back(EDGE{y,i});
		e2[y].push_back(EDGE{x,i});
		d[y]++;
	}
	for(int i=1;i<=n;i++)
		if(!d[i]) q.push(i);
	for(int i=1;i<=n;i++)
	{
		int pos=q.front();
		a[i]=pos;
		q.pop();
		for(auto now:e1[pos])
		{
			d[now.to]--;
			if(!d[now.to]) q.push(now.to);
		}
	}
	for(int i=1;i<=n;i++)
		ans[i]=g[i]=m+1;
	ans[a[1]]=ans[a[n]]=0;
	for(int i=n;i>=1;i--)
	{
		int pos=a[i];
		for(auto now:e1[pos])
		{
			int v=now.to,w=now.w;
			if(g[v]>w) g[v]=w,q1.push(Data{v,g[v]});
		}
		while(!q1.empty())
		{
			auto now=q1.top();
			if(g[now.x]!=now.w) q1.pop();//
			else{
				ans[pos]=now.w;
				break;
			}
		}
		g[pos]=m+1;
		q1.push(Data{pos,m+1});
	}
	while(!q1.empty()) q1.pop();
	for(int i=1;i<=n;i++) g[i]=m+1;
	for(int i=1;i<=n;i++)
	{
		int pos=a[i];
		for(auto now:e2[pos])
		{
			int v=now.to,w=now.w;
			if(g[v]>w) g[v]=w,q1.push(Data{v,g[v]});
		}
		while(!q1.empty())
		{
			auto now=q1.top();
			if(g[now.x]!=now.w) q1.pop();//
			else{
				ans[pos]=max(ans[pos],now.w);
				break;
			}
		}
		g[pos]=m+1;
		q1.push(Data{pos,m+1});
	}
	for(int i=1;i<=n;i++)
	{
		if(ans[i]==m+1) cout<<"-1 ";
		else cout<<ans[i]<<" ";
	}
	return 0;
} 
```
