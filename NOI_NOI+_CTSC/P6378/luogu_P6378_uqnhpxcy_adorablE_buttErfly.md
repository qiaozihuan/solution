思路很巧妙的一道题。

每条边至少有一个端点是关键点就是经典的 2-SAT 问题，不会 2-SAT 出门左转[这里](https://www.luogu.com.cn/problem/P4782)。

那我们考虑一下每个部分恰有一个关键点怎么做。

解法一如下。

这是一个 w-SAT 问题（$w$ 的含义见输入格式）。

一个很经典的 NPC 问题，即只能使用暴力解决的问题（当然 $w\le2$ 是能做的）。

复杂度不被允许。

解法2如下：

将 w-SAT 转化成 2-SAT。

一个选了就说明其他的不能选，那么对于每一个点的选点和所有和他同处一个集合（不包含自己）的不选点连边即可。

先不考虑时间复杂度，空间复杂度就是 $O(n^2)$。

解法3如下。

我们建 $4$ 层点而不是像经典问题一样建 $2$ 层。

为了方便我们只考虑一个集合的问题。

前两层和经典问题一样分别表示第 $i$ 个选和第 $i$ 个不选。

后两层分别表示前 $i$ 个选和前 $i$ 个不选。

那么就可以得到如下建图：

1. 第 $i$ 个选就说明前 $i$ 个选。
2. 前 $i$ 个不选就说明第 $i$ 个不选。
3. 前 $i$ 个点选就说明第 $i+1$ 个点不选。
4. 第 $i$ 个点选就说明前 $i-1$ 个点不选。
5. 前 $i$ 个点选就说明前 $i+1$ 个点选。
6. 前 $i$ 个点不选就说明前 $i-1$ 个点不选。

AC Code:

```
/*
Author:FeS2_qwq
Start Coding:2023.8.15 16:02
Finish Debugging:2023.8.15 18:18
*/
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int sccno[N*4],low[N*4],dfn[N*4],head[N*4],idx,cnt,sccnum,si[N*4];
stack<int> s;
struct edge
{
	int to,next;
}e[N*10];
void add(int u,int v)
{
	e[++cnt]={v,head[u]};
	head[u]=cnt;
}
void tarjan(int u)
{
	dfn[u]=low[u]=++idx;
	s.push(u);
	si[u]=1;
	for(int i=head[u];i;i=e[i].next)
	{
		int v=e[i].to;
		if(!dfn[v])
		{
			tarjan(v);
			low[u]=min(low[u],low[v]);
		}
		else if(si[v])low[u]=min(low[u],dfn[v]);
	}
	if(dfn[u]==low[u])
	{
		sccnum++;
		int v=-1;
		while(v!=u)
		{
			v=s.top();
			s.pop();
			si[v]=0;
			sccno[v]=sccnum;
		}
	}
}
int main()
{
	int n,m,k;
	cin>>n>>m>>k;
	while(m--)
	{
		int a,b;
		cin>>a>>b;
		add(a+n,b);
		add(b+n,a);
	}
	while(k--)
	{
		int w,lst=-1;
		cin>>w;
		while(w--)
		{
			int u;
			cin>>u;
			add(u,u+2*n);
			add(u+3*n,u+n);
			if(lst!=-1)
			{ 
				add(lst+2*n,u+2*n);
				add(u+3*n,lst+3*n);
				add(lst+2*n,u+n);
				add(u,lst+3*n);
			} 
			lst=u;
		}
	}
	for(int i=1;i<=(n<<2);i++)if(!dfn[i])tarjan(i);
	for(int i=1;i<=n;i++)
	{
		if(sccno[i]==sccno[i+n]||sccno[i+2*n]==sccno[i+3*n])
		{
			cout<<"NIE";
			return 0;
		}
	}
	cout<<"TAK";
	return 0;
}
```
