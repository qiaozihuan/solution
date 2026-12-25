# P2046 [NOI2010] 海拔 题解

[题目传送门](https://www.luogu.com.cn/problem/P2046)。

加快读快输 $57$ 行，算短的了吧。

## 题意

有一个 $n\times n$ 的方格，给每一条道路选择海拔，给出人流，求所有人爬升的高度和最小值。

具体见题目描述。

## 思路

边权赋值为人流。

贪心考虑怎么选择海拔。

由于起点为 $0$ 终点为 $1$，显然不可能选择大于 $1$ 的海拔，因为显然不优。

考虑先升再降，这种情况不优，因为降完后必须升才能到终点，还不如刚开始升后面不降了。

所以我们得到最优的情况：

起点和终点由一条线分割，线左上方海拔都为 $0$，右下方海拔都为 $1$。线的形状可能不规则。

考虑怎么选这一条线。

显然的最小割问题。

由于方格是典型的平面图，而平面图最小割又等于对偶图最短路，所以建对偶图跑最短路即可。

不懂的可以看这个（不是我写的）：

- [关于平面图到对偶图的转化](https://blog.csdn.net/MaxMercer/article/details/77976666)。
- [对偶图对于平面图最小割的求解(网络流问题)](https://blog.csdn.net/MaxMercer/article/details/77977447)。

复杂度 $O(n^2\log n)$。

## AC 代码

我的对偶图是左下为起点，右上为终点的图。

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
int in()
{
	int k=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
void out(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
const int N=505*505,inf=1e9;
vector<pair<int,int> >e[N];
int n,s,t;
void add(int u,int v,int l){e[u].push_back({v,l});}
priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > >q;
int f[N];bool b[N];
void dijkstra(int s)
{
	for(int i=0;i<N;i++)f[i]=inf,b[i]=false;
	f[s]=0,q.push({0,s});
	while(!q.empty())
	{
		int u=q.top().second;q.pop();
		if(b[u])continue;
		b[u]=true;
		for(auto [v,l]:e[u])
			if(f[v]>f[u]+l)f[v]=f[u]+l,q.push({f[v],v});
	}
}
int main()
{
	n=in(),s=0,t=n*n+1;
	auto get=[&](int x,int y)
	{
		if(x==0||y>n)return t;
		if(x>n||y==0)return s;
		return (x-1)*n+y;
	};
	for(int i=1;i<=n+1;i++)
		for(int j=1;j<=n;j++)add(get(i,j),get(i-1,j),in());
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n+1;j++)add(get(i,j-1),get(i,j),in());
	for(int i=1;i<=n+1;i++)
		for(int j=1;j<=n;j++)add(get(i-1,j),get(i,j),in());
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n+1;j++)add(get(i,j),get(i,j-1),in());
	dijkstra(s),out(f[t]);
	return 0;
}
```
