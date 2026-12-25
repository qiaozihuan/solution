好题。

题目大意是给一张无向连通图，找一条路径，使得删去路径上的点后可以将剩余点划分成两个大小相同的点集，且两个点集间没有边相连。

随意从一个点开始 `dfs`，同时手动维护一个栈，栈中的点即为所选路径，发现被访问过且不在栈内的点与没被访问过的点一定不可以通过一条边相连。

因为无向连通图的 `dfs` 树上的非树边只有返祖边，所以我们将任意一个点钦定为 `dfs` 树的根后，找一条任意点到根的路径删除，剩余由树边连接的连通块一定不会通过非树边相连。

那为什么在有解时不论从那个点开始 `dfs` 都能找到合法解？

我们记任意时刻没被访问的点集为 $A$，被访问过且不在栈内的点集为 $B$，$\Delta=|A|-|B|$，总点数为 $n$。

初始 $|A|=n,|B|=0,\Delta=n$，`dfs` 时每进入一个点 $|A|$ 减 $1$，退出一个点 $|B|$ 加 $1$，所以每次 $\Delta$ 只会减少 $1$。

当我们结束搜索时，$\Delta=-n$。

因为 $\Delta$ 每次变化只会减 $1$，$\Delta$ 又会从 $n$ 变为 $-n$，所以一定存在某个时刻 $\Delta=0$，即 $|A|=|B|$。

所以其实只要图联通就一定有解。

时间复杂度 $O(t+c)$，空间复杂度 $O(t+c)$。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
struct Graph
{
	int next,to;
}g[N*2];
int head[N],cnt,c,t,vis_cnt,vis[N];
stack<int>s;
bool f;
void add(int u,int v)
{
	g[++cnt]={head[u],v};
	head[u]=cnt;
}
void print()
{
	cout<<s.size()<<" "<<c-vis_cnt<<"\n";
	while(s.size())
	{
		cout<<s.top()<<" ";
		vis[s.top()]=2;
		s.pop();
	}
	cout<<"\n";
	for(int i=1;i<=c;i++)
	{
		if(vis[i]==0)cout<<i<<" ";
	}
	cout<<"\n";
	for(int i=1;i<=c;i++)
	{
		if(vis[i]==1)cout<<i<<" ";
	}
	exit(0);
}
void dfs(int id)
{
	if(vis[id])return;
	vis[id]=1;
	vis_cnt++;
	s.push(id);
	if(c-vis_cnt==vis_cnt-s.size())print();
	for(int i=head[id];i;i=g[i].next)
	{
		dfs(g[i].to);
	}
	s.pop();
	if(c-vis_cnt==vis_cnt-s.size())print();
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>c>>t;
	for(int i=1,u,v;i<=t;i++)
	{
		cin>>u>>v;
		add(u,v);
		add(v,u);
	}
	dfs(1);
	return 0;
}
```
::::
