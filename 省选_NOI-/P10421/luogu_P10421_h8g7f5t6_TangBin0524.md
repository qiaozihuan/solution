---
几乎是点分治的模板题，该题解中算法的时间复杂度是 $O(n\log n)$ 的。  
点分治的过程建议去做模板题。  
本题中，点分治中的```calc()```是算法时间复杂度的瓶颈。本篇题解采用用容斥原理来去除重复的答案。  
与别的题解不同，将时间复杂度从 $O(n\log^2 n)$ 优化至 $O(n\log n)$ 的方法是：
- 1. 用桶排序将排序降至 $O(n)$
- 2. 用双指针求排好序以后的数组中路径长度和在 $[L,R]$ 之间的路径。

具体的做法如下：
在```calc```函数中先桶排序出```tmp```数组，即到当前子树到重心的距离数组。然后进行两轮双指针求答案。预处理出```tmp```数组的前缀和```suf```。第一轮统计```tmp[i]+tmp[j]<=R```的路径和：对于每个```l```，通过双指针求出```tmp[l]+tmp[r]<=R```的最大的```r```，那么此时从```l+1```至```R```均可与```l```配对。即
$$
\sum_{k=l+1}^{r}(tmp[l]+tmp[k])=(r-l)tmp[l]+suf[r]-suf[l]
$$
将这些加到贡献中。  
同理，第二轮统计```tmp[i]+tmp[j]<=L-1```的路径和，这一轮统计的贡献是负的。通过两轮统计就求出了路径长度和在 $[L,R]$ 之间的路径和。详情见代码：
```cpp
#include<bits/stdc++.h>
#include <cstdlib>
using namespace std;
typedef long long ll;
inline int read()
{
	int x=0;char ch;
	while((ch=getchar())<'0'||ch>'9');
	for(;ch>='0'&&ch<='9';ch=getchar())
		x=(x<<1)+(x<<3)+(ch^48);
	return x;
}
void write(int x)
{
	if(x>9)write(x/10);
	putchar(x%10+'0');
}
const int N=1e6+5;
struct edge
{
	int v,nxt;
}e[N<<1];
int E,head[N];
inline void add(int u,int v)
{
	e[++E]={v,head[u]};
	head[u]=E;
}
int n,L,R,maxs[N],siz[N],k,rt,tot,dis[N],tmp[N],vis[N],buc[N],maxn;
ll ans,ansl,suf[N];
inline void getroot(int u,int f)
{
	siz[u]=1;maxs[u]=0;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==f||vis[v])continue;
		getroot(v,u);
		siz[u]+=siz[v];
		maxs[u]=max(maxs[u],siz[v]);
	}
	maxs[u]=max(tot-siz[u],maxs[u]);
	if(maxs[u]<maxs[rt])rt=u;
}
inline void getdis(int u,int f)
{
	buc[dis[u]]++;
	if(dis[u]>maxn)maxn=dis[u];
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(vis[v]||v==f)continue;
		dis[v]=dis[u]+1;
		getdis(v,u);
	}
}
inline ll calc(int u,int w)
{
	tmp[0]=0,maxn=0;dis[u]=w;getdis(u,0);
	for(int i=w;i<=maxn;i++)
		if(buc[i])
		{
			while(buc[i]--)
				tmp[++tmp[0]]=i;
			buc[i]=0;
		}
//	for(int i=1;i<=maxn;i++)cout<<buc[i]<<' ';
//	cout<<endl;
	for(int i=1;i<=tmp[0];i++)
		suf[i]=suf[i-1]+tmp[i];
	int l=1,r=tmp[0];
	ll ans=0;
	while(l<=r)//第一轮统计<=R的
	{
		while(l<=r&&tmp[l]+tmp[r]>R)--r;
		if(l>r)break;
		ans+=suf[r]-suf[l]+1ll*tmp[l]*(r-l);
		l++;
	}
	l=1,r=tmp[0];
	while(l<=r)//第二轮统计<=L-1的
	{
		while(l<=r&&tmp[l]+tmp[r]>L-1)--r;
		if(l>r)break;
		ans-=suf[r]-suf[l]+1ll*tmp[l]*(r-l);
		l++;
	}
	return ans;
}
void solve(int u)
{
	vis[u]=1;ans+=calc(u,0);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(vis[v])continue;
		ans-=calc(v,1);
		maxs[rt=0]=n;tot=siz[v];
		getroot(v,u);
		solve(rt);
	}
}
int main()
{
	n=read();L=read();R=read();
	for(int i=2;i<=n;i++)
	{
		int x=read();
		add(i,x);add(x,i);
	}
	tot=maxs[rt=0]=n;
	getroot(1,0);
	solve(rt);
	cout<<ans<<endl;
	return 0;
}
```
最后要注意开```long long```。我的代码加上快读之后，目前耗时 17.93s 是次优解，占用的内存是最优解的一半，最优解似乎写的是一个树剖+树状数组的，常数应该比我的小多了。
