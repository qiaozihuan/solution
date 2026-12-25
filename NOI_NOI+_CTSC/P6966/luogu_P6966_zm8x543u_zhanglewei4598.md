#### 前言 ~~一些废话~~
发现我的代码似乎拿到了最优解？而且代码长度也很短，来~~水一发题解~~写一下题解记录一下。
#### 题解
神秘构造题。  
感觉把第二个样例手模一下就大概能知道做法了。至于为什么是第二个样例而不是第一个样例，原因也很简单。第一个样例里只有一个环，感觉这种完全可以随便构造，出题人也没必要把构造方法泄露在这么小的样例里。第二个样例就不一样了，一共有 4 个环，其中 3 个还是连在一起的，感觉这种复杂的样例在这种构造可能性不算多的题（只有 4 种颜色）里很难不泄露出一点解法。  
首先这题要构造一个边仙人掌，考虑找点双建圆方树。经过手模和一些基于贪心的想法（尽量节约颜色），可以发现我们应该按照 DFS 找点双回溯时的顺序把各个点双内的问题处理好，然后希望视作“近似删去”已处理好的点双继续处理剩下的点双。  
考虑怎么做到“近似删去”。由于当前处理的点双和外界唯一可能的接触就是最浅的割点，我们可以考虑将别的点的颜色全部置为一个“废弃的颜色”（这里钦定为 4），即后面的改色操作、连边操作都与此颜色无关的颜色，这样子就可以做到“近似删去”了。  
考虑当前回溯时发现了一个点双应该怎么把点双内部的边建好并“近似删去”这个点双。  
我们当前在枚举的边为 $(x,y)$ 并产生了一个点双。则我们先考虑把除了 $x$ 的部分连好成一条链状物，再把 $x$ 和链两端接起来。发现只需要链两端的颜色不是废弃的，是活跃的颜色，所以链中间处理完了的点的颜色可以直接置为 4。这在最坏情况下正好需要 4 种颜色。  
操作如图：
![](https://cdn.luogu.com.cn/upload/image_hosting/wn2o3xez.webp)
至此，我们把所有处理过的还没接上父亲的点双都变成了一个接口点（颜色不为 4）和它底下的若干个颜色为 4 的无用点。按回溯顺序逐个处理点双就做完了。而且并不需要显式建出圆方树，找点双的回溯顺序本身就和在圆方树上 DFS 的回溯顺序一致。
#### 代码
自以为实现的很简练清晰，大概是因为在比较合适的地方使用了函数。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int M=50010,N=1000010;
int n,m,k,x,y,q,c[M],dfn[M],low[M],cnt,stk[M],p[M],sz;
bool istk[M];
struct ans{char ch;int x,a,b;}o[N];vector<int> v[M];
void reclr(int x,int z)
{
	if(c[x]==z)return;
	o[++q]=(ans){'r',x,c[x],z};
	c[x]=z;
}
void merge(int x,int y,bool op,bool fl)
{
	if(fl)o[++q]=(ans){'j',0,x,y};
	o[++q]=(ans){'c',y,c[x],c[y]};
	if(op)reclr(x,4);
}
void dfs(int x,int l)
{
	dfn[x]=low[x]=++cnt,stk[++k]=x,istk[x]=1;
	for(auto y:v[x])
		if(y==l)continue;
		else if(!dfn[y])
		{
			dfs(y,x),low[x]=min(low[x],low[y]);
			if(low[y]>=dfn[x])
			{
				sz=0;
				while(stk[k]!=y)
					p[++sz]=stk[k],istk[stk[k]]=0,--k;
				p[++sz]=stk[k],istk[stk[k]]=0,--k;
				reclr(p[1],1);
				if(sz==1)
				{
					reclr(x,2);
					merge(y,x,1,1);
					continue;
				}
				for(int i=2;i<=sz;++i)
				{
					if(c[p[i-1]]!=2)reclr(p[i],2);
					else reclr(p[i],3);
					merge(p[i-1],p[i],(i!=2),1);
				}
				reclr(x,(c[p[sz]]!=2?2:3));
				merge(p[1],x,1,1),merge(p[sz],x,1,0);
			}
		}
		else if(istk[y])low[x]=min(low[x],dfn[y]);
}
int main()
{
	std::ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;++i)
	{
		cin>>k,x=y=0;
		for(int j=1;j<=k;++j)
		{
			cin>>y;
			if(j>1)v[x].push_back(y),v[y].push_back(x);
			x=y;
		}
	}
	for(int i=1;i<=n;++i)c[i]=1;
	k=0;
	dfs(1,0);
	cout<<q<<'\n';
	for(int i=1;i<=q;++i)
		if(o[i].ch=='j')cout<<"j "<<o[i].a<<' '<<o[i].b<<'\n';
		else cout<<o[i].ch<<' '<<o[i].x<<' '<<o[i].a<<' '<<o[i].b<<'\n';
	return 0;
}
```
