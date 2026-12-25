## 思路
下文中记 $k$ 为同一个颜色的钥匙数量。

考虑从换根的角度来做这道题。

首先，考虑一个暴力的做法，扫一遍询问的路径，对于每个颜色单独考虑，将钥匙视为 `(`，宝藏视为 `)`，那么所有颜色括号匹配的总和就是答案。

我们钦定宝藏总是和栈顶的钥匙匹配，这样方便后边的思考。

考虑我们如果能快速地求出所有点到根的路径的答案，那么大概率我们也可以据此来换根求出任意两点间的答案。

那么考虑向上做合并：此时我们知道了 $u$ 的真子树内所有点到 $u$ 的某个直系儿子 $v$ 答案，考虑拓展到到 $u$ 的路径的答案。

如果 $u$ 是钥匙节点，直接不用管。否则考虑枚举每一个同颜色的钥匙，看看其是否在 $u$ 子树内且能匹配上。由于题目中限制 $k\le 5$，所以这么做就是对的了。

判定匹配可以先判定两点间路径上该颜色的钥匙数量和宝藏数量是否相等，若相等再判定括号匹配是否合法，这样保证了每次 check 一对节点的复杂度是 $O(k)$ 的。这些信息在合并以及后边的换根时都是可以简单地维护的。

发现上述过程直接搬到换根上是非常可行的，无非就是多一点分讨，本质上还是在讨论加入一个点对一个子树的影响。

具体实现的一些细节可以看代码注释。

复杂度 $O((n+m)\log n)$，常数会比较大，不过加上快读也可以在 1s 内跑出来的。
## code
```cpp
#include<bits/stdc++.h>
#define ll long long
#define rep(i,a,b) for(register int i=(a);i<=(b);++i)
#define per(i,a,b) for(register int i=(a);i>=(b);--i)
#define edge(i,u) for(int i=head[u];i;i=e[i].next)
#define lc(u) tre[u].ls
#define rc(u) tre[u].rs
#define pii pair<int,int>
#define mp make_pair
#define pb push_back
#define fst first
#define sed second
#define Max(a,b) (a=max(a,b))
#define Min(a,b) (a=min(a,b))
using namespace std;
const int N=5e5+10,M=1e6+10,inf=1e9,mod=1e9+7;
bool MS;int used;
namespace Fast_IO{
	const int iosize=(1<<20);
	char ibuf[iosize+1],*p1=ibuf,*p2=ibuf;
	#define getchar() ((p1==p2)&&(p2=(p1=ibuf)+fread(ibuf+1,1,iosize,stdin),p1==p2)?EOF:*++p1)
	template<typename T>
	inline T read(T&x)
	{
		x=0;int f=1;
		char c=getchar();
		while(!isdigit(c)){if(c=='-')f=-1;c=getchar();}
		while(isdigit(c)){x=x*10+c-48;c=getchar();}
		x*=f;
		return x;
	}
}using Fast_IO::read;
int n;
namespace BIT
{
	int tre[N];
	inline int lowbit(int x){return x&(-x);}
	void update(int u,int k)
	{
		while(u<=n)
		{
			tre[u]+=k;
			u+=lowbit(u);
		}
	}
	void add(int l,int r,int k)
	{
		update(l,k);
		update(r+1,-k);
	}
	int query(int u)
	{
		int res=0;
		while(u)
		{
			res+=tre[u];
			u-=lowbit(u);
		}
		return res;
	}
}using namespace BIT;
int ans[M];
vector<int>pos[N];
vector<int>edge[N];
vector<pii>que[N];
int m;
int sign[N],c[N];
int res,dfn[N],rev[N],sz[N];
int wson[N],st[N],f[N];
int dis[N];//当前状态下，到关键点的路径上（和关键点颜色一致）的宝藏-钥匙个数
vector<bool>Dis[N];//当前状态下，到关键点的路径上（和关键点颜色一致）的 宝藏/钥匙 组成的序列。
void dfs(int u,int fa)
{
	f[u]=fa;
	dfn[u]=++res;
	rev[res]=u;
	sz[u]=1;
	for(auto v:edge[u])
	if(v!=fa)
	{
		dfs(v,u);
		sz[u]+=sz[v];
		if(sz[v]>sz[wson[u]])
		wson[u]=v;
	}
}
void df5(int u,int fa,int st)
{
	::st[u]=st;
	if(wson[u])
	df5(wson[u],u,st);
	for(auto v:edge[u])
	if(v!=fa&&v!=wson[u])
	df5(v,u,v);
}
int getson(int u,int v)
{
	while(1)
	{
		if(st[u]==st[v])
		return wson[v];
		u=st[u];
		if(f[u]==v)return u;
		u=f[u];
	}
}
bool chkson(int u,int v){return dfn[v]<=dfn[u]&&dfn[u]<dfn[v]+sz[v];}//u是v的儿子？ 
inline bool check(int x)
{
	int res=0;
	rep(i,1,Dis[x].size()-2)//因为我们希望x和now匹配，所有要求不含这两点的中间的点构成合法括号串
	{
		if(Dis[x][i]==0)res--;
		else res++;
		if(res>0)return 0;
	}
	return res==0;
}//检查x到当前节点路径上是否是合法括号串
void dfs1(int u,int fa)
{
	for(auto v:edge[u])
	if(v!=fa)dfs1(v,u);
	
	for(auto v:pos[c[u]])
	if(chkson(v,u))
	{
		if(sign[u]==1)dis[v]--,Dis[v].pb(0);
		if(sign[u]==2)dis[v]++,Dis[v].pb(1);
	}//更新dis信息
	
	if(sign[u]==2)
	for(auto v:pos[c[u]])
	if(chkson(v,u)&&dis[v]==0&&check(v)) 
	add(dfn[v],dfn[v]+sz[v]-1,1);
}
void dfs2(int u,int fa)
{
	for(auto s:que[u])
	ans[s.sed]=query(dfn[s.fst]);
	for(auto v:edge[u])
	if(v!=fa)
	{
		if(sign[u]==2)
		for(auto to:pos[c[u]])
		if(chkson(to,v)&&dis[to]==0&&check(to)) 
		add(dfn[to],dfn[to]+sz[to]-1,-1);//删去节点的贡献
		for(auto to:pos[c[u]])
		if(chkson(to,v))//在要去的子树内 
		{
			if(sign[u]==1)dis[to]++;
			if(sign[u]==2)dis[to]--;//考虑删除这个节点的贡献 
			Dis[to].pop_back();
		}
		for(auto to:pos[c[v]])
		if(!chkson(to,v))//不在要去的子树内 
		{
			if(sign[v]==1)dis[to]--,Dis[to].pb(0);
			if(sign[v]==2)dis[to]++,Dis[to].pb(1);//考虑加上这个节点的贡献 
		}
		if(sign[v]==2)
		for(auto to:pos[c[v]])
		if(!chkson(to,v)&&dis[to]==0&&check(to))
		{
			if(!chkson(v,to))
			add(dfn[to],dfn[to]+sz[to]-1,1);
			else
			{
				int k=getson(v,to);//v是to的哪个儿子？ 
				add(1,n,1);
				add(dfn[k],dfn[k]+sz[k]-1,-1);
			}
		}//新增节点的贡献
		
		dfs2(v,u);
		
		
		if(sign[v]==2)
		for(auto to:pos[c[v]])
		if(!chkson(to,v)&&dis[to]==0&&check(to))
		{
			if(!chkson(v,to))
			add(dfn[to],dfn[to]+sz[to]-1,-1);
			else
			{
				int k=getson(v,to);
				add(1,n,-1);
				add(dfn[k],dfn[k]+sz[k]-1,1);
			}
		}
		
		
		for(auto to:pos[c[u]])
		if(chkson(to,v))
		{
			if(sign[u]==1)dis[to]--,Dis[to].pb(0);
			if(sign[u]==2)dis[to]++,Dis[to].pb(1); 
		}
		for(auto to:pos[c[v]])
		if(!chkson(to,v))
		{
			if(sign[v]==1)dis[to]++;
			if(sign[v]==2)dis[to]--;
			Dis[to].pop_back();
		}
		if(sign[u]==2)
		for(auto to:pos[c[u]])
		if(chkson(to,v)&&dis[to]==0&&check(to))
		add(dfn[to],dfn[to]+sz[to]-1,1);//回退操作
	}
}
bool MT;
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	read(n);read(m); 
	rep(i,1,n)
	{
		read(sign[i]);
		read(c[i]);
		if(sign[i]==1)
		pos[c[i]].pb(i);
	}
	rep(i,2,n)
	{
		int u,v;
		read(u);
		read(v);
		edge[u].pb(v);
		edge[v].pb(u);
	}
	rep(i,1,m)
	{
		int u,v;
		read(u);
		read(v);
		que[v].pb(mp(u,i));
	}
	dfs(1,0);
	df5(1,0,1);
	dfs1(1,0);
	dfs2(1,0);
	rep(i,1,m)
	cout<<ans[i]<<"\n";
	cerr<<"Memory:"<<(&MS-&MT)/1048576.0<<"MB Time:"<<clock()/1000.0<<"s\n";
}
```
