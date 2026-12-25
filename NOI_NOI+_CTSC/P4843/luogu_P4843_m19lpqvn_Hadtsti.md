### 题意简述

给出一张 $n(1\le n\le 100)$ 个结点的 DAG，求最少能覆盖掉所有边的路径数量（路径之间**可重复点、边**）。

### 题目分析

**注：该做法仅能获得 $90$ 分，AC 做法请查看其它题解~~或者您是卡常大师把这种方法卡到 AC~~**。

如果把覆盖掉所有边换成覆盖掉所有点，则类似于经典的[最小路径覆盖问题](https://www.luogu.com.cn/problem/P2764)。因此可以通过简单的边转点将问题等效为一张新 DAG 中的可重复点最小路径覆盖问题。

点、边可重复也就代表着在拆点二分图中每个点可以与多个其它点形成“匹配”，但是需要额外控制的条件较多，仅通过改变最大流模型中边的容量可能较难实现。

考虑将原本经过重复点的路径转化为无重复点的等效路径。具体地，我们使用传递闭包，然后将可以到达的点对之间都连边，再跑最小路径覆盖问题板子就可以拿到 70pts 了。

我们发现上述算法的瓶颈在于传递闭包。由于维护连通性的数组为一 bool 数组，我们可以采用 bitset 优化~~和亿些卡常~~。这样就能够拿到 90pts。

### 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,S,T,x,cnt,d[50010];
int tot=1,hd[50010],nt[2000010],v[2000010],now[50010];
int tmp,ans,w[2000010];
bitset<100010>mp[100010],b[50010];
vector<int>in[50010];
pair<int,int>val[50010];
inline void add(int x,int y,int z)
{
	v[++tot]=y;
	w[tot]=z;
	nt[tot]=hd[x];
	hd[x]=tot;
	v[++tot]=x;
	nt[tot]=hd[y];
	hd[y]=tot;
} 
inline bool bfs()
{
	register queue<int>q;
	q.push(S);
	memset(d,0,sizeof d);
	d[S]=1;
	now[S]=hd[S];
	while(!q.empty())
	{
		register int x=q.front();
		q.pop();
		for(register int i=hd[x];i;i=nt[i])
		{
			register int y=v[i];
			if(!d[y]&&w[i])
			{
				d[y]=d[x]+1;
				now[y]=hd[y];
				if(y==T)
					return 1;
				q.push(y);
			}
		}
	}
	return 0;
}
inline int dinic(int x,int fl)
{
	if(x==T)
		return fl;
	register int rs=fl;
	for(register int i=now[x];i&&rs;i=nt[i])
	{		now[x]=i;
		register int y=v[i];
		if(w[i]&&d[y]==d[x]+1)
		{
			int k=dinic(y,min(rs,w[i]));
			if(!k)
				d[y]=0;
			w[i]-=k;
			w[i^1]+=k;
			rs-=k;
		}
	}
	return fl-rs;
}
int main()
{
	scanf("%d",&n); 
	for(register int i=1;i<=n;i++)
	{
		scanf("%d",&m);
		for(register int j=1;j<=m;j++)
		{
			scanf("%d",&x);
			cnt++;
			val[cnt]={i,x};
			in[x].push_back(cnt);
			b[i][cnt]=1;
		}
	}
	S=2*cnt+1,T=2*cnt+2;
	for(register int i=1;i<=cnt;i++)
		add(S,i,1),add(i+cnt,T,1);
	for(register int i=1;i<=n;i++)
		for(register int j:in[i])//边转点 
			mp[j]|=b[i];
	for(register int k=1;k<=cnt;k++)
		for(register int i=1;i<=cnt;i++)
			if(mp[i][k])
				mp[i]|=mp[k];//传递闭包 
	for(register int i=1;i<=cnt;i++)
		for(register int j=1;j<=cnt;j++)
			if(mp[i][j])
				add(i,j+cnt,1);//建边 
	while(bfs())
		while(tmp=dinic(S,0x3f3f3f3f))
			ans+=tmp; 
	printf("%d\n",cnt-ans);//最小路径覆盖=点数-最大匹配 
	return 0;
}
```
