### 题目大意

删边、查询两点是否有多条路径到达。

### 分析

显然使用**时间回溯**，把删边转换成加边，这样更容易操作。类似的经典题目有[AHOI2005航线规划](https://www.luogu.com.cn/problem/P2542)。

我们以时间为关键字使用 Kruskal 算法建出最小生成树，然后把两个操作转换成树上操作。

- Z 加边 $(x,y)$：树上两点 $x,y$ 的简单路径上的边权 $+1$。
- P 查询 $(x,y)$：求树上两点 $x,y$ 的简单路径上的最小边权，如果大于 $1$ 则输出 TAK，否则输出NLE。

转换后，显然可以使用树链剖分与线段树解决。

### 注意事项

1. 所有需要执行 Z 操作的边按照时间回溯的顺序放最后，其它边按读入顺序排列。
2. 最小生成树一直构造完，可以使用上述需要执行 Z 操作的边，否则会因为加边合并两棵树而引起树剖错乱。
3. 树剖需要边权转点权，有类似题目 [Grass Planting G](https://www.luogu.com.cn/problem/P3038)。

### 一点技巧

在时间回溯后以将边赋予时间权值时（构造生成树之前），可以使用 `map<pair<int,int>,int>` 类型来迅速对边打标记或执行其它操作，在代码中有体现。 

### code：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,m,q,ok[N],ans_cnt;
struct edge{
	int x,y,id,tim;
}e[N],ques[N];
char opt[N];
struct b_c_j{
	int id,rk;
}bcj[N];//其实无需按秩合并
vector<int> g[N];//存生成树
typedef pair<int,int> mpi;
map< mpi,int > ret;//记录编号
bool cmp(edge a,edge b){ return a.tim<b.tim;}
int find(int x)
{
	if(bcj[x].id==x) return x;
	else return bcj[x].id=find(bcj[x].id);
}
void merge(int rx,int ry)//按秩合并
{
	if(bcj[rx].rk<=bcj[ry].rk) bcj[rx].rk+=bcj[ry].rk,bcj[ry]=bcj[rx];
	else bcj[ry].rk+=bcj[rx].rk,bcj[rx]=bcj[ry];
}
void kruskal() 
{
	sort(e+1,e+1+m,cmp);//以时间排序
	for(int i=0;i<=n;i++) bcj[i]={i,1};
	for(int i=1;i<=m;i++)
	{
		int rx=find(e[i].x),ry=find(e[i].y);
		if(rx==ry) continue; 
		merge(rx,ry);
		g[e[i].x].push_back(e[i].y); g[e[i].y].push_back(e[i].x); //add_edge
	}
}
int vis[N],dfn[N],siz[N],hson[N],dep[N],fa[N],top[N],tim;//树剖
void dfs1(int u,int las)
{
	fa[u]=las;
	siz[u]=1; dep[u]=dep[las]+1;
	for(int i=0;i<g[u].size();i++)
	{
		int v=g[u][i];
		if(v==las) continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>siz[hson[u]]) hson[u]=v;
	}
}
void dfs2(int u,int topf)
{
	dfn[u]=++tim;
	top[u]=topf;
	if(hson[u]) dfs2(hson[u],topf);
	for(int i=0;i<g[u].size();i++)
	{
		int v=g[u][i];
		if(v==fa[u]||v==hson[u]) continue;
		dfs2(v,v);
	}
}
int tr[N<<2],lazy[N<<2];//线段树
void push_down(int k)
{
	lazy[k<<1]+=lazy[k];
	lazy[k<<1|1]+=lazy[k];
	tr[k<<1]+=lazy[k];
	tr[k<<1|1]+=lazy[k];
	lazy[k]=0;
} 
void update(int l,int r,int k,int x,int y)
{
	if(r<x||l>y) return ; 
	if(x<=l&&r<=y)
	{
		lazy[k]++;
		tr[k]++;
		return ;
	}
	push_down(k);
	int mid=(l+r)>>1;
	update(l,mid,k<<1,x,y); update(mid+1,r,k<<1|1,x,y);
	tr[k]=min(tr[k<<1],tr[k<<1|1]);
}
void update_path(int x,int y)
{
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		update(1,n,1,dfn[top[x]],dfn[x]);
		x=fa[top[x]];
	}
	if(x==y) return ;
	if(dfn[x]>dfn[y]) swap(x,y);
	update(1,n,1,dfn[x]+1,dfn[y]);//边权转点权不涉及LCA
}
int query(int l,int r,int k,int x,int y)
{
	if(r<x||l>y) return 1e9;
	if(x<=l&&r<=y) return tr[k];
	push_down(k);
	int mid=(l+r)>>1;
	return min( query(l,mid,k<<1,x,y),query(mid+1,r,k<<1|1,x,y) );
}
int query_path(int x,int y)
{
	int ans=1e9;
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		ans=min(ans,query(1,n,1,dfn[top[x]],dfn[x]));
		x=fa[top[x]];
	} 
	if(x==y) return ans;
	if(dfn[x]>dfn[y]) swap(x,y);
	ans=min(ans,query(1,n,1,dfn[x]+1,dfn[y]));
	return ans;
}
int main()
{
	scanf("%d%d%d",&n,&m,&q);
	for(int i=1;i<=m;i++)
	{
		scanf("%d%d",&e[i].x,&e[i].y);
		if(e[i].x>e[i].y) swap(e[i].x,e[i].y);
		ret[mpi(e[i].x,e[i].y)]=i;//记录编号
		e[i].tim=0;//初始时间记为0
	}
	for(int i=1;i<=q;i++)
	{
		cin>>opt[i]; scanf("%d%d",&ques[i].x,&ques[i].y);
		if(ques[i].x>ques[i].y) swap(ques[i].x,ques[i].y);
		if(opt[i]=='Z')ques[i].id=0;
		else ques[i].id=1;
	}
	for(int i=q,cnt=1;i>=1;i--)
	{
		if(ques[i].id) cnt++;
		else e[ret[mpi(ques[i].x,ques[i].y)]].tim=cnt;//时间回溯赋值
	}
	kruskal();//生成树
	for(int i=1;i<=n;i++) 
		if(!dep[i]) dfs1(i,0),dfs2(i,i);//树剖准备
	for(int i=1;i<=m;i++)//将不执行Z操作的边先更新
	{
		if(e[i].tim) continue;
		int rx=find(e[i].x),ry=find(e[i].y);
		if(rx!=ry) merge(rx,ry);
		update_path(e[i].x,e[i].y);
	}
	for(int i=q;i>=1;i--)//时间回溯 
	{
		if(ques[i].id==1) 
		{
			int ans=query_path(ques[i].x,ques[i].y);
			if(ans>1) ok[++ans_cnt]=1;
			else ok[++ans_cnt]=-1;
		}
		else 
		{
			int rx=find(ques[i].x),ry=find(ques[i].y);
			if(rx!=ry) merge(rx,ry);
			update_path(ques[i].x,ques[i].y);
		}
	}
	for(int i=ans_cnt;i>=1;i--)
	{
		if(ok[i]>0) puts("TAK");
		else puts("NIE");
	}
}
```
