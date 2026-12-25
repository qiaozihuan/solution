不看题解我一辈子都不会做。

我们考虑删掉一些无用的点：显然如果一个点的入度或出度为 $0$ 那么肯定不会在环上，我们可以直接将它删掉。其次如果一个点的入度和出度都为 $0$，那我们显然可以把连向它的边和它连向的边合并成一条边，边权是两条边的边权之和。

在上述操作之后，图上所有的点的入度加出度必然都大于 $2$，假设在经过上述操作后还剩 $n'$ 个点，$m'$ 条边，那么一条边能贡献 $2$ 个度，图上的度的和为 $2m'$，因为每个点的度都大于等于 $3$，所以显然有 $2m'\ge3n'$。

因为每删掉一个点就必然会删掉一条边，所以题目条件 $m'-n'\le1500$ 恒成立，解方程可以得到 $n'\le3000,m'\le4500$，因此我们可以枚举每一条边，然后以这条边为基础跑 Dijkstra 构环，时间复杂度 $O(mn\log n)$。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define code using
#define by namespace
#define plh std
code by plh;
namespace fastio
{
	inline int read()
	{
		int z=0,f=1;
		char c=getchar();
		if(c==EOF)
		{
			exit(0);
		}
		while(c<'0'||c>'9')
		{
			if(c==EOF)
			{
				exit(0);
			}
			if(c=='-')
			{
				f=-1;
			}
			c=getchar();
		}
		while(c>='0'&&c<='9')
		{
			z=z*10+c-'0';
			c=getchar();
		}
		return z*f;
	}
	inline void write(int x)
	{
		if(x<0)
		{
			putchar('-');
			x=-x;
		}
		static int top=0,stk[106];
		while(x)
		{
			stk[++top]=x%10;
			x/=10;
		}
		if(!top)
		{
			stk[++top]=0;
		}
		while(top)
		{
			putchar(char(stk[top--]+'0'));
		}
	}
	inline void write(string s)
	{
		for(auto i:s)
		{
			putchar(i);
		}
	}
}
using namespace fastio;
struct edge{
	int x,y,s;
}e[600006];
int n,m,ind[300006],oud[300006],dis[30006];
bool b[300006],vis[300006];
vector<pair<int,int>>v[300006],vv[300006];
pair<int,int>fr[300006],ba[300006];
void dijkstra(int st)
{
	priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>>pq;
	for(int i=1;i<=n;i++)
	{
		dis[i]=1e18;
		vis[i]=0;
	}
	dis[st]=0;
	pq.push(make_pair(dis[st],st));
	while(!pq.empty())
	{
		pair<int,int>p=pq.top();
		pq.pop();
		int u=p.second;
		if(vis[u])
		{
			continue;
		}
		vis[u]=1;
		for(auto i:v[u])
		{
			if(dis[i.first]>dis[u]+i.second)
			{
				dis[i.first]=dis[u]+i.second;
				pq.push(make_pair(dis[i.first],i.first));
			}
		}
	}
}
signed main()
{
	n=read(),m=read();
	for(int i=1;i<=m;i++)
	{
		e[i].x=read(),e[i].y=read(),e[i].s=read();
		v[e[i].x].push_back(make_pair(e[i].y,e[i].s));
		vv[e[i].y].push_back(make_pair(e[i].x,e[i].s));
		ind[e[i].y]++;
		oud[e[i].x]++;
	}
	queue<int>q;
	for(int i=1;i<=n;i++)
	{
		if(!ind[i]||!oud[i])
		{
			q.push(i);
		}
	}
	while(!q.empty())
	{
		int u=q.front();
		q.pop();
		b[u]=1;
		if(!ind[u])
		{
			for(auto i:v[u])
			{
				ind[i.first]--;
				if(!ind[i.first])
				{
					q.push(i.first);
				}
			}
		}
		if(!oud[u])
		{
			for(auto i:vv[u])
			{
				oud[i.first]--;
				if(!oud[i.first])
				{
					q.push(i.first);
				}
			}
		}
	}
	for(int i=1;i<=n;i++)
	{
		v[i].clear();
		vv[i].clear();
		ind[i]=oud[i]=0;
	}
	int cnt=0;
	for(int i=1;i<=m;i++)
	{
		if(b[e[i].x]||b[e[i].y])
		{
			continue;
		}
		e[++cnt]=e[i];
		fr[e[i].y]=make_pair(e[i].x,e[i].s);
		ba[e[i].x]=make_pair(e[i].y,e[i].s);
		ind[e[cnt].y]++,oud[e[cnt].x]++;
	}
	m=cnt;
	for(int i=1;i<=n;i++)
	{
		if(b[i])
		{
			continue;
		}
		if(ind[i]==1&&oud[i]==1)
		{
			int x=fr[i].first,y=ba[i].first,s1=fr[i].second,s2=ba[i].second;
			if(y==i)//防止自环
			{
				continue;
			}
			b[i]=1;
			m++;
			e[m].x=x,e[m].y=y,e[m].s=s1+s2;
			fr[y]=make_pair(x,s1+s2);
			ba[x]=make_pair(y,s1+s2);
		}
	}
	cnt=0;
	for(int i=1;i<=n;i++)
	{
		v[i].clear();
	}
	for(int i=1;i<=m;i++)
	{
		if(b[e[i].x]||b[e[i].y])
		{
			continue;
		}
		e[++cnt]=e[i];
		v[e[cnt].x].push_back(make_pair(e[cnt].y,e[cnt].s));
	}
	m=cnt;
	int ans=1e18;
	for(int i=1;i<=m;i++)
	{
		dijkstra(e[i].y);
		ans=min(ans,dis[e[i].x]+e[i].s);
	}
	if(ans>=(int)(1e18))
	{
		write(-1);
	}
	else
	{
		write(ans);
	}
	return 0;
}
```
