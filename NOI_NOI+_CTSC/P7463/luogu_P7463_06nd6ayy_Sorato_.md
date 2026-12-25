# P7463 The Lord of the Kings 题解

## 题目大意

给定一个 $n\times m$ 的网格图，和 $k$ 个特殊点 $(x_k,y_k)$。给定起点 $(a,b)$。选出一些点并规定只能经过这些点，使得起点可以通过特定的移动方式（题目给定为国际象棋中车、后、象、王的移动方式之一），到达所有特殊点，代价为选出点的个数。求最小代价。起点不计入代价。

## Solve

前置芝士：[斯坦纳树](https://www.cnblogs.com/sorato/p/18334710)。在此不再赘述。

了解之后，我们按照给定移动方式建出边，跑最小斯坦纳树就可以了。难点在于建边，$O(n^3)$ 小模拟，细节不少。

## Code

```c++
#include<bits/stdc++.h>
using namespace std;
inline int read()
{
	short f=1;
	int x=0;
	char c=getchar();
	while(c<'0'||c>'9')	{if(c=='-')	f=-1;c=getchar();}
	while(c>='0'&&c<='9')	x=(x<<1)+(x<<3)+(c^48),c=getchar();
	return x*f;
}
const int N=20,K=10,inf=1e9;
int n,k,m,f[1<<K][N*N],S;
typedef pair<int,int> PII;
vector<int>e[N*N];
priority_queue<PII,vector<PII>,greater<PII>>q;
inline void dij(int s)
{
	while(!q.empty())
	{
		int u=q.top().second,d=q.top().first;q.pop();
		if(d>f[s][u])	continue;
		for(int i:e[u])
			if(f[s][i]>d+1)	q.push({f[s][i]=d+1,i});
	}
}
char c;
inline int Get(int x,int y){return (x-1)*m+y;}//二维转一维
inline void add()
{
	for(int i=1;i<=n;i=-~i)
		for(int j=1;j<=m;j=-~j)
		{
			int p=Get(i,j);
			if(c=='N')//马
			{
				if(i>1&&j>2)	e[p].push_back(Get(i-1,j-2));
				if(i>1&&j+1<m)	e[p].push_back(Get(i-1,j+2));
				if(i<n&&j>2)	e[p].push_back(Get(i+1,j-2));
				if(i<n&&j+1<m)	e[p].push_back(Get(i+1,j+2));
				if(j>1&&i>2)	e[p].push_back(Get(i-2,j-1));
				if(j>1&&i+1<n)	e[p].push_back(Get(i+2,j-1));
				if(j<m&&i>2)	e[p].push_back(Get(i-2,j+1));
				if(j<m&&i+1<n)	e[p].push_back(Get(i+2,j+1));
			}
			if(c=='K')//王，相邻的八个点
			{
				if(i>1)	e[p].push_back(Get(i-1,j));
				if(j>1)	e[p].push_back(Get(i,j-1));
				if(i<n)	e[p].push_back(Get(i+1,j));
				if(j<m)	e[p].push_back(Get(i,j+1));
				if(i>1&&j>1)	e[p].push_back(Get(i-1,j-1));
				if(i>1&&j<m)	e[p].push_back(Get(i-1,j+1));
				if(i<n&&j>1)	e[p].push_back(Get(i+1,j-1));
				if(i<n&&j<m)	e[p].push_back(Get(i+1,j+1));
			}
			if(c=='R'||c=='Q')//横/竖着走
			{
				for(int x=i-1;x;x--)	e[p].push_back(Get(x,j));
				for(int x=i+1;x<=n;x=-~x)	e[p].push_back(Get(x,j));
				for(int y=j-1;y;y--)	e[p].push_back(Get(i,y));
				for(int y=j+1;y<=m;y=-~y)	e[p].push_back(Get(i,y));
			}
			if(c=='B'||c=='Q')//斜着走
			{
				for(int x=i-1,y=j-1;x&&y;x--,y--)	e[p].push_back(Get(x,y));
				for(int x=i-1,y=j+1;x&&y<=m;x--,y=-~y)	e[p].push_back(Get(x,y));
				for(int x=i+1,y=j-1;x<=n&&y;x=-~x,y--)	e[p].push_back(Get(x,y));
				for(int x=i+1,y=j+1;x<=n&&y<=m;x=-~x,y=-~y)	e[p].push_back(Get(x,y));
			}
		}
}
int x,y;
signed main()
{
	n=read();m=read();
	x=read();y=read();S=Get(x,y);
	scanf("%c",&c);add();
	k=read();
	for(int s=0;s<(1<<k);s=-~s)
		for(int i=1;i<=n*m;i=-~i)	f[s][i]=inf;
	for(int i=0;i<k;i=-~i)
		x=read(),y=read(),f[1<<i][Get(x,y)]=0;//初始状态，与自己连通代价为0
	for(int s=0;s<(1<<k);s=-~s)//斯坦纳树板子
	{
		for(int t=s;t;t=(t-1)&s)
			for(int i=1;i<=n*m;i=-~i)
				f[s][i]=min(f[s][i],f[t][i]+f[s^t][i]);
		for(int i=1;i<=n*m;i=-~i)
			if(f[s][i]!=inf)	q.push({f[s][i],i});
		dij(s);
	}
	return printf("%d",f[(1<<k)-1][S]<inf?f[(1<<k)-1][S]:-1),0;//若以 S 为根无法使全部连通，输出-1
}
```
