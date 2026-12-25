> 加边！加边！加边！然后并查集查询！

圣地巡游（喜）。

图上的路径统计没啥头绪，我们从长度为 $2$ 的路径开始想。


合法的条件应该是 $A\to x$ 和 $B\to x$ 的边权一样，那么 $A\to B$ 就是合法的。

拓展一下，包含这个路径的路径怎么合法？

- 和上面一样的，套一层 $A'\to A\to x\to B \to B'$。
- 并列关系，多一个$A\to x\to B\to y\to C$。

我们发现其实可以把 $A\to x\to  B$ 合并成一个点来做，具体地，可以合并 $A,B$。

考虑启发式合并+并查集就行了。

最后统计答案考虑缩成一个点的那些点都能够两两匹配。

一道题有一车子我不会的 Trick：

- 括号可以考虑从其一层层嵌套的形式来思考。
- 合并点的时候可以按照边的数量启发式合并。
- 合并点的时候如果合并边之后又有新的点要合并，可以考虑用一个队列来维护所有的请求依次处理，递归是不对的。


```cpp
#include<bits/stdc++.h>
#define LL long long
#define Fi first
#define Se second
#define pII pair<int,int>
using namespace std;
const int N=3e5+5;
int n,m,k,Fa[N],Cnt[N];
unordered_map<int,int>G[N];
queue<pII>Q;
inline int Fd(int x)
{
	if(Fa[x]==x)return x;
	return Fa[x]=Fd(Fa[x]);
}
inline void Mrg(int x,int y)
{
	x=Fd(x),y=Fd(y);
	if(x==y)return;
	if(G[x].size()<G[y].size())swap(x,y);
	for(auto i:G[y])
	{
		if(G[x].count(i.Fi))Q.push({G[x][i.Fi],i.Se});
		else G[x][i.Fi]=i.Se;
	}
	Fa[y]=x,G[y].clear();
}
int main()
{
	scanf("%d%d%d",&n,&m,&k);
	for(int i=1;i<=n;i++)Fa[i]=i;
	for(int i=1,x,y,w;i<=m;i++)
	{
		scanf("%d%d%d",&x,&y,&w);
		swap(x,y);
		if(G[x][w])Q.push({G[x][w],y});
		else G[x][w]=y;
	}
	while(!Q.empty())
	{
		pII x=Q.front();Q.pop();
		Mrg(x.Fi,x.Se);
	}
	for(int i=1;i<=n;i++)Cnt[Fd(i)]++;
	LL Ans=0;
	for(int i=1;i<=n;i++)
	{
		Ans+=1ll*Cnt[i]*(Cnt[i]-1)/2;
	}
	printf("%lld\n",Ans);
}
```
