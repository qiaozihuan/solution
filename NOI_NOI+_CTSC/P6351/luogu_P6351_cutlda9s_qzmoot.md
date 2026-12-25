# 题解：P6351 [PA2011] Hard Choice
## 题目大意
给了你一个无向图，每次要么删除一条边，要么询问你两个点是否在同一个边双内。
## 分析
上来我们就很容易想到一个 $O(NQ)$ 暴力。每次在图上删边，然后跑 tarjan。但是这个复杂度明显不对，于是考虑其他做法。

若两个点在一个边双中，有一个很重要的 trick。我们对这个图生成一个树，然后再把没有加入树的边在这个生成树上进行覆盖，若两个点间的最小覆盖次数大于等于 $2$ 的话。说明这就是一个边双。

这样我们就做到了 $O(N\log^2N)$ 的复杂度，但是我们还可以更优。

我们只在乎一条链上是否有覆盖次数最少的点的次数大于等于 $2$。所以我们的树剖明显有很多次操作都是没有必要的。又因为删除操作我们不是很好处理，每次删除都会导致一些边变成割边，于是我们反向思考，从最后一个操作往前面来考虑，删除就会变成加边操作。每次加的边如果是树边我们就啥都不干，如果不是树边，我们就做类似树剖的方法，将两点之间的链全部都覆盖，然后计入并查集，这样只用查看两点是否在同一连通块就行。

你可能会问覆盖这些链的复杂度不正确吧？不是这样的。我们覆盖一次之后，如果还会路过这，由于我们已经计入并查集的缘故，我们是可以直接跳的顶端来合并的，所以复杂度就是 $O(M)$ 的。

你可能还会问，建树操作需要排序，那复杂度不也会退化吗？其实我们求的不是最小生成树，排序是没有必要的，我们只直接按照一个优先级来建树，如果有边没有删除，那么我们肯定优先连，否则就是按照删除的从后往前的顺序来。这样的话复杂度就是 $O(M)$ 的。

但是这题的操作给出的是两个点，而不是边的编号，导致我们要使用一些奇怪的方法来记录两个点之间的边。

我懒的写哈希之类的方法，于是干脆就用 map，反正 $O(N\log N)$ 能过。
## Code
```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define pii pair<int,int>
#define mp make_pair
#define fi first
#define se second
using namespace std;
const int N=8e5+5,M=1e6+5;
int rd()
{
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0' || ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0' && ch<='9')x=x*10+ch-48,ch=getchar();
	return x*f; 
}
void wr(int x)
{
	if(x<0)
		putchar('-'),x=-x;
	if(x<=9)
		putchar(x+48);
	else
		wr(x/10),putchar(x%10+48);
}
void pt(int x,char en)
{
	wr(x),putchar(en);
}
int n,m,q;
struct node{
	int u,v;
	bool fl,used;
}e[M];
map<pii,int>ma;
struct ask{
	int op,x,y;
	bool ans;
}s[M];
int fa[N];
vector<int>a[N];
void init()
{
	for(int i=1;i<=n;i++)
		fa[i]=i;
}
int find(int x)
{
	return fa[x]==x?x:fa[x]=find(fa[x]); 
}
void merge(int x,int y)
{
	x=find(x),y=find(y);
	if(x!=y)
		fa[x]=y;
}
int f[N],dep[N];
void dfs(int u,int faa)
{
	f[u]=faa,dep[u]=dep[faa]+1;
	for(auto v:a[u])
	{
		if(v==faa)
			continue;
		dfs(v,u);
	}
}
void upd(int u,int v)
{
	u=find(u),v=find(v);
	while(u!=v)
	{
		if(dep[u]<dep[v])
			swap(u,v);
		merge(u,f[u]);
		u=find(u);
	}
}
int main()
{	
	n=rd(),m=rd(),q=rd();
	for(int i=1;i<=m;i++)
		e[i]=(node){rd(),rd(),0},ma[mp(e[i].u,e[i].v)]=ma[mp(e[i].v,e[i].u)]=i;
	for(int i=1;i<=q;i++)
	{
		char op=getchar();
		while(op==' ' || op=='\n' || op=='\r')
			op=getchar();
		s[i].op=op=='Z'?1:2;
		if(s[i].op==1)
		{
			int u=rd(),v=rd();
			s[i].x=ma[mp(u,v)];
			e[s[i].x].fl=1;
		}
		else
			s[i].x=rd(),s[i].y=rd();
	}
	init();
	int cnt=0;
	for(int i=1;i<=m;i++)
	{
		int fx=find(e[i].u),fy=find(e[i].v);
		if(!e[i].fl && fx!=fy)
			cnt++,fa[fy]=fx,a[e[i].u].pb(e[i].v),a[e[i].v].pb(e[i].u),e[i].used=1;
		if(cnt==n-1)
			break;
	}
	for(int i=q;i>=1;i--)
	{
		if(s[i].op==1)
		{
			int fx=find(e[s[i].x].u),fy=find(e[s[i].x].v);
			if(fx!=fy)
				cnt++,fa[fy]=fx,a[e[s[i].x].u].pb(e[s[i].x].v),a[e[s[i].x].v].pb(e[s[i].x].u),e[s[i].x].used=1;
		}
		if(cnt==n-1)
			break;
	}
	init();
	for(int i=1;i<=n;i++)
		if(!dep[i])
			dfs(i,0);
	for(int i=1;i<=m;i++)
		if(!e[i].used && !e[i].fl)
			upd(e[i].u,e[i].v);
	for(int i=q;i>=1;i--)
	{
		if(s[i].op==2)
			s[i].ans=(find(s[i].x)==find(s[i].y));
		else if(!e[s[i].x].used)
			upd(e[s[i].x].u,e[s[i].x].v);
	}
	for(int i=1;i<=q;i++)
		if(s[i].op==2)
			puts(s[i].ans?"TAK":"NIE");
	return 0;
}
```
