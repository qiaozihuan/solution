### 题目描述

给定一个简单无向联通图，每条边有边权。有 $Q$ 个询问，每个询问给出一个区间 $[l_i,r_i]$，现要你选择一些边，使得每个点都与至少一个 $[l_i,r_i]$ 区间内的点联通，求这些边的最小边权和。

### 解题思路

首先容易发现不在最小生成树上的边一定不会被选中。那么我们考虑建一棵 Kruskal 重构树。

重构树一共有 $2n-1$ 个节点，其中 $n$ 个代表点，$n-1$ 的代表边。

然后分别考虑每条边需不需要选。容易发现一条边不需要选当且仅当满足两棵子树内都有一个节点属于区间 $[l_i,r_i]$。

但是这样的条件太难处理了，所以我们考虑转化一下。

我们可以用扫描线，递增枚举每个 $r_i$，计算 $l_i$ 的答案。

> 定义：  
> 点 $u$ 是**激活的**，当且仅当 $u\leq r_i$。  
> $k_u$ 表示节点 $u$ 的子树中最大的激活节点的编号。特别的，当子树中没有激活的点时，$k_u=0$。  
> $ls_u$ 表示 $u$ 的左儿子，$rs_u$ 表示 $u$ 的右儿子。

那么上述条件就转化为，$k_{ls_u}\geq l_i$ 且 $k_{rs_u}\geq l_i$ 的节点不需要选。

但是这样的条件还是太难处理了，再次考虑转化。

发现一个性质：$k_u=\max(k_{ls_u},k_{rs_u})$。

> 定义：
> $f_u$ 表示节点 $u$ 的父亲。特别的，定义根节点的父亲为 $0$。  
> $w_u$ 表示节点 $u$ 对应的边的边权。特别的，定义表示点的节点的 $w_u=0$，$w_0=0$。

那么答案就可以表示为
$$
\sum_{u\in\text{tree}}w_u-\sum_{u\in\text{tree},k_u\geq l_i} w_{f_u}-w_u
$$
因为 $k_u$ 最大不会超过 $r_i$，所以我们考虑用树状数组存下每个 $k_u$ 对应的节点对答案的贡献。

具体来说，定义
$$sum_i=\sum_{u\in\text{tree},k_u\leq i} w_{f_u}-w_u$$
那么答案就是
$$sum_n-sum_{r_i}+sum_{l_i}$$

那么怎么维护树状数组呢？

假设现在要激活的节点为 $x$，那么从 $x$ 到根节点的 $k_u$ 都被更新成了 $x$。只要将路径上的点原有的贡献减去，新的贡献加上就行了。

但是从叶子节点到根节点的路径长度是 $O(n)$ 的，总时间复杂度 $O(n^2)$，无法通过。

考虑优化，我们发现，有许多的 $k_u$ 相同的点，这些点组成了一条条链，链尾是叶子节点，链头是某一个节点。

我们发现，这些链改变链头的总次数为 $O(n\log_2n)$。

:::info[证明]

![](https://cdn.luogu.com.cn/upload/image_hosting/wyjbo6sc.png?x-oss-process=image/resize,m_lfit,h_10000,w_10000)

假设现在考虑的节点是 $u$，左右儿子分别为 $ls$ 和 $rs$，左子树的叶子节点的个数为 $s_1$，右子树的叶子节点的个数为 $s_2$，那么只有两种可能：
* 从 $ls$ 的子树的某个叶子节点到根节点多出一条链，把从 $rs$ 的子树的某个叶子节点到根节点的链截断了，$rs$ 成为链头。
* 从 $rs$ 的子树的某个叶子节点到根节点多出一条链，把从 $ls$ 的子树的某个叶子节点到根节点的链截断了，$ls$ 成为链头。

最坏情况是左子树和右子树交替截断对方的链，所以最多贡献 $2\min(s_1,s_2)$ 的次数。

那么最坏的情况就是 $s_1=s_2$，这时是一棵平衡二叉树，一共有 $O(log_2n)$ 层，每层贡献 $O(n)$ 的次数，所以最多改变 $O(n\log_2n)$ 次链头。

证毕。
:::

那么我们可以维护每条链的链头。在激活新节点 $x$ 时，从 $x$ 到根节点新加一条链，把原来在路径上的旧链截断了，将截断部分对答案的贡献减去，最后将新链的贡献加上，再处理询问。

具体来说，可以定义一个数组 $k$，当 $k_u$ 为 $0$ 时表示 $u$ 不是链头，否则表示从 $k_u$ 到 $u$ 有一条链，$u$ 是链头，初始时 $k_u=0$。

当激活节点 $x$ 时，从根节点开始，设当前节点为 $u$，查询 $u$ 属于的链，称这条链为旧链，如果 $k_u=0$ 那么从 $u$ 到 $x$ 都不在链上，直接 break。否则用 LCA 找到旧链上深度最低的和新链重合的点，设这个点为 $v$，那么 $v=\operatorname{lca}(k_u,x)$，判断它的两个儿子哪个是旧链被截断后的链头。假设旧链的新链头为 $new$，那么让 $k_{new}\gets k_u,k_u\gets0$，然后减去这段旧链被截断的部分对答案的贡献，容易发现贡献相互抵消后就是 $w_{f_u}-w_v$，然后让 $u$ 变为 $v$ 的另一个儿子，重复上述操作。最后将新链对答案的贡献加上，贡献其实就是 $-w_x$。然后处理查询。

Kruskal 重构树建树 $O(m)$，LCA 预处理 $O(n\log_2n)$，维护链头 $O(n\log_2n)$，维护树状数组 $O(n\log_2^2n)$，处理询问 $O(q)$，总时间复杂度 $O(n\log_2^n+m+q)$。常数较小，稍微卡卡常就能拿到最优解，用时 $1.07\text{s}$。

**[AC record](https://www.luogu.com.cn/record/244413046)**

### 代码实现
```cpp
#include<cstdio>
#include<vector>
#include<algorithm>
using namespace std;
const int N=100010,LOG=18;
struct edge
{
	int u,v,c;
	bool operator<(const edge&x)const
	{
		return c<x.c;
	}
}e[N];
struct node{int fa,l,r,val;}t[N<<1];
vector<pair<int,int> > Q[N];
int st[LOG][N<<1];
int dfn[N<<1],id[N<<1],d[N<<1],ff[N<<1],k[N<<1];
int f[N<<1],log_2[N<<1];
long long ans[N<<1];
long long tr[N];
int n,m,q,tot,cnt;
inline void dfs(int u,int fa)
{
	dfn[++cnt]=u,id[u]=cnt,d[u]=d[fa]+1,ff[u]=fa;
	if(t[u].l) dfs(t[u].l,u);
	if(t[u].r) dfs(t[u].r,u);
} 
inline void log2_init()
{
	log_2[0]=-1;
	for(int i=1;i<=cnt;i++)
		log_2[i]=log_2[i>>1]+1; 
}
inline int Min(int x,int y)
{
	return (d[x]<d[y]?x:y);
}
inline void st_init()
{
	for(int i=0;i<=log_2[cnt];i++)
		for(int j=1;j<=cnt-(1<<i)+1;j++)
			if(!i) st[i][j]=dfn[j];
			else st[i][j]=Min(st[i-1][j],st[i-1][j+(1<<(i-1))]);
}
inline int ask(int l,int r)
{
	int lg=log_2[r-l+1];
	return Min(st[lg][l],st[lg][r-(1<<lg)+1]);
}
inline int LCA(int x,int y)
{
	if(x==y) return x;
	if(id[x]>id[y]) swap(x,y);
	return ff[ask(id[x]+1,id[y])];
}
inline int find(int x)
{
	if(f[x]==x) return x;
	return f[x]=find(f[x]);
}
inline void add(int x,long long y)
{
	while(x<=n) tr[x]+=y,x+=x&(-x);
}
inline long long ask(int x)
{
	long long ans=0;
	while(x) ans+=tr[x],x-=x&(-x);
	return ans;
}
inline int read()
{
	int k=0;
	char c=getchar_unlocked();
	while(48>c||c>57) c=getchar_unlocked();
	while(48<=c&&c<=57)
	{
		k=(k*10)+(c^48);
		c=getchar_unlocked();
	}
	return k;
}
inline void write(long long x)
{
	if(x>9) write(x/10),x%=10;
	putchar(x^48);
}
int main()
{
	n=read(),m=read(),q=read();
	for(int i=1;i<=m;i++)
		e[i]={read()+1,read()+1,read()};
	sort(e+1,e+1+m);
	for(int i=1;i<=q;i++)
	{
		int l=read()+1,r=read()+1;
		Q[r].push_back({l,i});
	}
	tot=n; long long sum=0;
	for(int i=1;i<(n<<1);i++) f[i]=i;
	for(int i=1;i<=m;i++)
		if(find(e[i].u)!=find(e[i].v))
		{
			long long fu=find(e[i].u),fv=find(e[i].v);
			t[++tot]={0,fu,fv,e[i].c};
			t[fu].fa=t[fv].fa=tot;
			f[fu]=tot,f[fv]=tot,sum+=e[i].c;
			if(tot==(n<<1)-1) break;
		}
	dfs(tot,tot),log2_init(),st_init();
	for(int i=1;i<=n;i++)
	{
		int u=tot;
		while(u!=i)
		{
			if(k[u]==0) break;
			int fj=LCA(k[u],i);
			add(k[u],t[fj].val-t[t[u].fa].val);
			if(LCA(k[u],t[fj].l)==t[fj].l) 
				k[t[fj].l]=k[u],k[u]=0,u=t[fj].r;
			else k[t[fj].r]=k[u],k[u]=0,u=t[fj].l;
		}
		k[tot]=i,add(i,-t[i].val);
		for(int j=0;j<Q[i].size();j++)
			ans[Q[i][j].second]=sum-ask(i)+ask(Q[i][j].first-1);
	}
	for(int i=1;i<=q;i++) write(ans[i]),putchar('\n');
	return 0;
}
```
