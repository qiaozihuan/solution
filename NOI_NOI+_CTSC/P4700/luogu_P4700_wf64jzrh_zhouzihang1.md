# [P4700](https://www.luogu.com.cn/problem/P4700) [CEOI2011] Traffic 题解

## 思路

我们称 $x = 0$ 的点为“左点”，$x = A$ 的点为“右点”。

显然，题目没有保证图联通，所以有些右点无法到达，我们可以先使用 bfs 筛掉不可以到达的右点，时间复杂度 $O(n)$。

然后我们发现题目中的一句话：**保证边在交点以外的任何地方不相交**。

由此可以证明，对于任意一个左点，他向右可以到达的右点一定是连续的一段（除去无法到达的）。

假设不连续：

两段连续的右点之间一定存在一个可以从其他左点到达的路径。

换句话说，出现了两条路径相交的情况。

这显然与题意不符，所以假设不成立。

所以原结论成立。

于是，我们可以建反图，把右点的 $y$ 坐标从大到小排序，然后依次 bfs，就可以求出图中点可以到达的最上边的右点的编号（这个编号是右点从小到大排序后的编号）。

同理，可以求出图中可以到达的最下边的右点的编号。

然后就可以求出每一个左点可以到达的右点的数量。

## Code

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N=3e5+10,M=9e5+10;
struct point{int x,y;}a[N];
vector<int> W,E,vc[N],inv[N];
//W,E 分别存储左点和右点
//vc 是正图，inv 是反图（邻接表）
int n,m,A,B,ansr[N],ansl[N];
//ansr 即为上文中提到的最上边的右点的编号。
//ansl 即为上文中提到的最下边的右点的编号。
bool cmp1(int p,int q){return a[p].y>a[q].y;}
bool cmp2(int p,int q){return a[p].y<a[q].y;}
//cmp1 按照 y 坐标从大到小排序。
//cmp2 按照 y 坐标从小到大排序。
bool vis[N];
void bfs(int st)
{
	queue<int> q;q.push(st);vis[st]=1;
	while(q.size())
	{
		int u=q.front();q.pop();
		for(int v:vc[u]) if(!vis[v]) vis[v]=1,q.push(v);
	}
}
//bfs 标记处所有从左点出发可达的点。
void solve(int st,bool cas,int num)
{
  //cas = 0 时是从小到大，cas = 1 时与之相反。
	queue<int> q;q.push(st);
	if(cas==1) ansr[st]=num;
	else ansl[st]=num;
	while(q.size())
	{
		int u=q.front();q.pop();
		for(int v:inv[u])
		{
			if(cas==1){if(!ansr[v]) ansr[v]=num,q.push(v);}
			else{if(!ansl[v]) ansl[v]=num,q.push(v);}
		}
	}
}
int main()
{
//	freopen("traffic.in","r",stdin);
//	freopen("traffic.out","w",stdout);
	scanf("%d%d%d%d",&n,&m,&A,&B);
	for(int i=1;i<=n;i++)
	{
		scanf("%d%d",&a[i].x,&a[i].y);
		if(a[i].x==0) W.push_back(i);
		if(a[i].x==A) E.push_back(i);
	}
	sort(W.begin(),W.end(),cmp1);
	for(int i=1,u,v,k;i<=m;i++)
	{
		scanf("%d%d%d",&u,&v,&k);
		vc[u].push_back(v);inv[v].push_back(u);
		if(k&1^1) vc[v].push_back(u),inv[u].push_back(v);
	}
	for(int i:W) bfs(i);
	int cnt=0;
	sort(E.begin(),E.end(),cmp2);
	for(int i:E)
	{
		if(!vis[i]) continue;
		solve(i,0,++cnt);
	}
	sort(E.begin(),E.end(),cmp1);
	for(int i:E)
	{
		if(!vis[i]) continue;
		solve(i,1,cnt--);
	}
	for(int i:W)
	{
		if(!ansl[i]) puts("0");
		else printf("%d\n",ansr[i]-ansl[i]+1);
	}
	return 0;
}
```
