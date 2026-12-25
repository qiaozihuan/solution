## [P14411](https://www.luogu.com.cn/problem/P14411) 题解
### 前言
提供一种不用 `pushdown` 的做法。
### 思路
由于题目的操作会形成一个森林，所以考虑**树链剖分**。

先把所有操作离线下来，然后用并查集维护两城市是否连通。对于每个已实施的计划，若两城市还未连通，则在他们之间建立一条道路，并合并连通块。这样建出来的一定是一个**森林**（或一棵树），这时就可以使用树链剖分啦。

接下来，对于每个已实施的计划，若是新建道路，则合并连通块；否则，将两座城市之间的路径设为已铺设。  
对于每个未实施的计划，先判断是否连通，不连通直接输出 `-1`；连通则查询量座城市之间未铺设的道路数量。

以上操作明显可以使用并查集和树链剖分进行维护。但这里有一个巧妙（~~并非~~）的做法可以避开 `pushdown` 操作。

注意到道路在铺设之后不会再被拆除，所以考虑标记永久化。定义 $cov_k$ 表示线段树上第 $k$ 个节点对应的区间是否已全部被铺设。

`update` 操作将一段连续区间全部铺设；  
`query` 操作查询一段区间内还未铺设的道路数量。

- 对于 `update` 操作：  
  若是一个区间已经全部被铺设，则将 $cov_k$ 标记为真，返回。
- 对于 `query` 操作：  
  若是目前区间已被全部被铺设，即 $cov_k$ 为真，那么就没有必要继续往子区间查询了，直接返回 $0$ 条需铺设道路即可。

发现若是一段区间被标记 $cov$，它的所有子区间都不会被访问。这样就省去了 `pushdown` 操作以及部分没有必要的递归。

另外此题还有许多细节点需要注意，详见代码注释。
::::success[[AC](https://www.luogu.com.cn/record/253633277) Code]{open}
```cpp line-numbers
#include <cstdio>
#define re register
/**************读入输出**************/
#define getchar getchar_unlocked
#define putchar putchar_unlocked
inline void opt(bool &x)
{
	re char c;
	while((c=getchar())<'1');
	x=c=='1';
}
inline void read(int &x)
{
	re char c; x=0;
	while((c=getchar())<'0');
	do x=(x<<1)+(x<<3)+(c^48);
	while((c=getchar())>'-');
}
inline void write(int x)
{
	if(x>9) write(x/10);
	putchar(x%10|48);
}
const int N=1e5+5;
struct Qus {bool T,done; int a,b;}Q[300005];
//此处的 done 表示这个操作是否是一次已实施的新建了一条道路的计划
int n,f[N],h[N],e[N<<1],ne[N<<1],idx;
int dep[N],fa[N],sz[N],sn[N],top[N],id[N],cnt;
int tree[N<<2];  //是哪个人只开了两倍呢？（光速逃）
bool cov[N<<2];
/**************并查集**************/
inline int find(int x)
{
	int son=x;
	while(x!=f[x]) x=f[x];
	while(son!=x)
	{
		int tmp=f[son];
		f[son]=x,son=tmp;
	}
	return x;
}
/**************链式前向星**************/
inline void add(int a,int b)
{
	e[++idx]=b,ne[idx]=h[a],h[a]=idx;
}
/**************树链剖分**************/
inline void dfs1(int u,int f)
{
	sz[u]=1;
	for(re int i=h[u],v;i;i=ne[i])
		if((v=e[i])!=f)
		{
			dep[v]=dep[u]+1,fa[v]=u;
			dfs1(v,u),sz[u]+=sz[v];
			if(sz[v]>sz[sn[u]]) sn[u]=v;
		}
}
inline void dfs2(int u,int t)
{
	top[u]=t,id[u]=++cnt;
	if(!sn[u]) return;
	dfs2(sn[u],t);
	for(re int i=h[u],v;i;i=ne[i])
		if((v=e[i])!=fa[u] && v!=sn[u])
			dfs2(v,v);
}
#define lson k<<1
#define rson k<<1|1
#define M int mid=l+r>>1
inline void update(int k,int l,int r,int x,int y)
{
	if(cov[k]) return; //如果已全部覆盖则无需再操作
	if(x<=l && y>=r)
	{
		cov[k]=true,tree[k]=r-l+1;
		return;
	}
	M;
	if(x<=mid) update(lson,l,mid,x,y);
	if(y>mid) update(rson,mid+1,r,x,y);
	tree[k]=tree[lson]+tree[rson];
	if(tree[k]==r-l+1) cov[k]=true;  //检查是否全部覆盖
}
inline int query(int k,int l,int r,int x,int y)
{
	if(cov[k]) return 0;  //没有未被覆盖的点
	if(x<=l && y>=r) return r-l+1-tree[k];  //区间长度 - 已被覆盖 = 未被覆盖
	M,res=0;
	if(x<=mid) res=query(lson,l,mid,x,y);
	if(y>mid) res+=query(rson,mid+1,r,x,y);
	return res;
}
#define swap(x,y) x^=y^=x^=y
inline void update_chain(int x,int y)
{
	int fx=top[x],fy=top[y];
	while(fx!=fy)
	{
		if(dep[fx]<dep[fy])
			swap(x,y),swap(fx,fy);
		update(1,1,n,id[fx],id[x]);
		fx=top[x=fa[fx]];
	}
	if(x!=y)  //注意转边为点时要判断
	{
		if(dep[x]>dep[y]) swap(x,y);
		update(1,1,n,id[x]+1,id[y]);  //转边为点
	}
}
inline int query_chain(int x,int y)
{
	int fx=top[x],fy=top[y],ans=0;
	while(fx!=fy)
	{
		if(dep[fx]<dep[fy])
			swap(x,y),swap(fx,fy);
		ans+=query(1,1,n,id[fx],id[x]);
		fx=top[x=fa[fx]];
	}
	if(x==y) return ans;  //同上
	if(dep[x]>dep[y]) swap(x,y);
	return ans+query(1,1,n,id[x]+1,id[y]);
}
int main()
{
	int q; scanf("%d%d",&n,&q);
	for(re int i=1;i<=n;++i) f[i]=i;  //初始化
	for(re int i=0;i<q;++i)
	{
		int A,B;
		opt(Q[i].T),read(A),read(B);
		Q[i].a=A,Q[i].b=B;
		if(Q[i].T)
		{
			int fx=find(A),fy=find(B);
			if(fx!=fy)
				f[fx]=fy,add(A,B),add(B,A),
				Q[i].done=true;
		}
	}
	for(re int i=1;i<=n;++i)
		if(f[i]==i) dfs1(i,0),dfs2(i,i);  //注意建出来的森林可能不连通
		else f[i]=i;
	for(re int i=0;i<q;++i)
		if(Q[i].T)
			if(!Q[i].done)
				update_chain(Q[i].a,Q[i].b);
			else f[find(Q[i].a)]=find(Q[i].b);
		else
			if(find(Q[i].a)!=find(Q[i].b))
				puts("-1");
			else
				write(query_chain(Q[i].a,Q[i].b)),
				putchar(10);
	return 0;
}
```
~~忽略奇丑马蜂~~
::::
### 后记
树链剖分在处理树上问题时还是挺常用的。

最后，感谢阅读。
