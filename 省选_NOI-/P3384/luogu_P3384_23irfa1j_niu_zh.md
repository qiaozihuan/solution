### 前置芝士
 - [树](https://oi-wiki.org/graph/tree-basic/)
 - [线段树](https://oi-wiki.org/ds/seg/)
## 思路

我们先引入两个概念：

- **重子节点**：对于一个点，其子树大小最大的子节点是**重子节点**。
- **重边**：连接一个节点与它**重子节点**的边为**重边**。
- **轻子节点**：不是**重子节点**就是**轻子节点**。
- **轻边**：连接一个节点与它**轻子节点**的边为**轻边**。
- **重链**：若干条首尾衔接的重边为**重链**。

树肯定会被重链**完全剖分**。

举个栗子。~~将就看吧。~~
![](https://cdn.luogu.com.cn/upload/image_hosting/uin1xvmn.png)

标蓝的是重子节点，一个红框是一条重链。

这有什么用呢？

考虑对树进行 dfs 时优先去重子节点。此时一条重链里一段连续区间点的 dfs 序是**连续的**。

所以我们可以开一个线段树去维护每一个重链里点权的和了。

观察一下，~~显然~~它也可以求 LCA（最近公共祖先），对于两个点，我们可以反复让两点中**所在重链顶部深的点**跳到**所在重链顶部的父亲**，直到两点处于**同一重链**，此时深的点一定是浅的点的**后代**，直接暴力跳即可。

> 为什么不让自身深的点跳呢？
> ![](https://cdn.luogu.com.cn/upload/image_hosting/5obk9efk.png)
> 
> 找 $4$ 和 $5$ 的最近公共祖先，显然就会出问题。

时间复杂度呢？

可以发现，每经过一个**轻边**时，就到了另一条重链，同时所在子树大小也**至少除以二**。

因此，对于树上的每一条路径，把它拆成从 LCA 到两端点，分别至多跳 $$O(\log n)$$ 次。所以，树上的每条路径都可以被拆分成不超过 $$O(\log n)$$ 条重链。

## 代码实现

#### 定义变量

```cpp
const int N=1e5+10;
vector<int> tree[N];
int n,m,r,cnt,a[N],mod;
int fa[N],dep[N],sze[N],son[N],top[N],dfn[N];
```
数组含义：
 - $tree$ 是树。
 - $a$ 是初始点权。
 - $fa$ 是节点父亲。
 - $dep$ 是节点深度。
 - $sze$ 是以节点为根子树的大小。
 - $son$ 是节点**重子节点**。
 - $top$ 是节点所在**重链**的顶部节点。
 - $dfn$ 是节点 **dfs 序**，也是线段树中的编号。

#### 线段树

```cpp
struct node
{
	int tree[N<<2],lzy[N<<2];
	void pushup(int p)
	{
		tree[p]=tree[p<<1]+tree[p<<1|1];
		tree[p]%=mod;
	}
	void makelzy(int p,int l,int r,int x)
	{
		tree[p]+=(x*(r-l+1))%mod;
		lzy[p]+=x;
		lzy[p]%=mod;
	}
	void pushdown(int p,int l,int r)
	{
		int mid=(l+r)>>1;
		makelzy(p<<1,l,mid,lzy[p]);
		makelzy(p<<1|1,mid+1,r,lzy[p]);
		lzy[p]=0;
	}
	void update(int p,int l,int r,int x,int y,int add)
	{
		if (x<=l&&r<=y)
		{
			makelzy(p,l,r,add);
			return;
		}
		pushdown(p,l,r);
		int mid=(l+r)>>1;
		if (mid>=x) update(p<<1,l,mid,x,y,add);
		if (mid<y) update(p<<1|1,mid+1,r,x,y,add);
		pushup(p);
	}
	int query(int p,int l,int r,int x,int y)
	{
		if (x<=l&&r<=y)
		{
			return tree[p];
		}
		pushdown(p,l,r);
		int mid=(l+r)>>1,ans=0;
		if (mid>=x) ans+=query(p<<1,l,mid,x,y)%mod;
		if (mid<y) ans+=query(p<<1|1,mid+1,r,x,y)%mod,ans%=mod;
		return ans%mod;
	}
} tr;
```
没啥可说的，注意取模。

### 树剖部分

#### 预处理
```cpp
void dfs1(int x)
{
	son[x]=-1;//设为-1方便找重子节点。
	sze[x]=1;
	for (auto v:tree[x])
	{
		if (dep[v]) continue;//代表已经访问过了，是父亲。
		dep[v]=dep[x]+1;
		fa[v]=x;
		dfs1(v);
		sze[x]+=sze[v];
		if (son[x]==-1||sze[v]>sze[son[x]])
		{
			son[x]=v;
		}
	}
}
```
处理出 $fa$，$son$，$sze$ 和 $dep$ 的值。按照定义求即可。

#### 处理重链（重点）

```cpp
void dfs2(int x, int t)//这里的t是当前节点所在重链顶部的编号。（不是dfs序编号）
{
	top[x]=t;//赋值。
	cnt++;
	dfn[x]=cnt;//dfs序。
	if(a[x])
	{
		tr.update(1,1,n,dfn[x],dfn[x],a[x]);//赋初值。
	}
	if (son[x]==-1)//没有子节点，是叶子节点。
	{
		return;
	}
	dfs2(son[x],t);//优先跳重子节点。
	for (auto v:tree[x])
	{
		if (v!=son[x]&&v!=fa[x])//再跳轻子节点。
		{
			dfs2(v,v);//到一条新的重链，注意此重链顶部就是这个轻子节点。
		}
	}
}
```
这里是求每个点的 dfs 序与所在重链顶点。考虑在搜索时记录当前所在重链顶点，如果往下搜自己的重子节点，就不变，否则将其设为往下搜的轻子节点。

#### 处理操作 $1$ 和 $2$。（求 LCA，重点）

都是求 LCA，放到一块说。

```cpp
void add(int u,int v,int k)
{
	while (top[u]!=top[v])//不在同一重链。
	{
		if (dep[top[u]]<dep[top[v]])
		{
			swap(u,v);//所在重链顶部深的点是u。（两点顺序无影响）
		}
		tr.update(1,1,n,dfn[top[u]],dfn[u],k);//重链里连续区间点的 dfs 序是连续的，直接线段树加。
		u=fa[top[u]];//跳~~~
	}
	if (dep[u]>dep[v])
	{
		swap(u,v);//深的点是v。
	}
	tr.update(1,1,n,dfn[u],dfn[v],k);//同上。
}
int query(int u,int v)//同理。
{
	int ans=0;
	while (top[u]!=top[v])
	{
		if (dep[top[u]]<dep[top[v]])
		{
			swap(u,v);
		}
		ans+=tr.query(1,1,n,dfn[top[u]],dfn[u]);
		ans%=mod;
		u=fa[top[u]];
	}
	if (dep[u]>dep[v])
	{
		swap(u,v);
	}
	ans+=tr.query(1,1,n,dfn[u],dfn[v]);
	ans%=mod;
	return ans;
}
```
一直跳直到两点处于同一重链，具体思路上边讲了。注意一定要取模。

#### 处理操作 $3$ 和 $4$。

```cpp
int queryone(int u)
{
	return tr.query(1,1,n,dfn[u],dfn[u]+sze[u]-1);
}
void addone(int u,int k)
{
	tr.update(1,1,n,dfn[u],dfn[u]+sze[u]-1,k);
}
```

一个子树中的 dfs 序无论如何都是连续的，直接加或求和。

#### 主程序

```cpp
signed main()
{
	cin>>n>>m>>r>>mod;
	for (int i=1; i<=n; i++)
	{
		cin>>a[i];
		a[i]%=mod;
	}
	for (int i=1; i<n; i++)
	{
		int u,v;
		cin>>u>>v;
		tree[u].push_back(v);
		tree[v].push_back(u);
	}
	dep[r]=1;//注意根节点是r。
	dfs1(r);
	dfs2(r,r);
	while (m--)
	{
		int op;
		cin>>op;
		if (op==1)//操作1。
		{
			int x,y,z;
			cin>>x>>y>>z;
			add(x,y,z);
		}
		else if (op==2)//操作2。
		{
			int x,y;
			cin>>x>>y;
			cout<<query(x,y);
			cout<<'\n';
		}
		else if (op==3)//操作3。
		{
			int x,z;
			cin>>x>>z;
			addone(x,z);
		}
		else//操作4。
		{
			int x;
			cin>>x;
			cout<<queryone(x);
			cout<<'\n';
		}
	}
	return 0;
}
```
### 总代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+10;
vector<int> tree[N];
int n,m,r,cnt,a[N],mod;
struct node
{
	int tree[N<<2],lzy[N<<2];
	void pushup(int p)
	{
		tree[p]=tree[p<<1]+tree[p<<1|1];
		tree[p]%=mod;
	}
	void makelzy(int p,int l,int r,int x)
	{
		tree[p]+=(x*(r-l+1))%mod;
		lzy[p]+=x;
		lzy[p]%=mod;
	}
	void pushdown(int p,int l,int r)
	{
		int mid=(l+r)>>1;
		makelzy(p<<1,l,mid,lzy[p]);
		makelzy(p<<1|1,mid+1,r,lzy[p]);
		lzy[p]=0;
	}
	void update(int p,int l,int r,int x,int y,int add)
	{
		if (x<=l&&r<=y)
		{
			makelzy(p,l,r,add);
			return;
		}
		pushdown(p,l,r);
		int mid=(l+r)>>1;
		if (mid>=x) update(p<<1,l,mid,x,y,add);
		if (mid<y) update(p<<1|1,mid+1,r,x,y,add);
		pushup(p);
	}
	int query(int p,int l,int r,int x,int y)
	{
		if (x<=l&&r<=y)
		{
			return tree[p];
		}
		pushdown(p,l,r);
		int mid=(l+r)>>1,ans=0;
		if (mid>=x) ans+=query(p<<1,l,mid,x,y)%mod;
		if (mid<y) ans+=query(p<<1|1,mid+1,r,x,y)%mod,ans%=mod;
		return ans%mod;
	}
} tr;
int fa[N],dep[N],sze[N],son[N],top[N],dfn[N];
void dfs1(int x)
{
	son[x]=-1;
	sze[x]=1;
	for (auto v:tree[x])
	{
		if (dep[v]) continue;
		dep[v]=dep[x]+1;
		fa[v]=x;
		dfs1(v);
		sze[x]+=sze[v];
		if (son[x]==-1||sze[v]>sze[son[x]])
		{
			son[x]=v;
		}
	}
}
void dfs2(int x, int t)
{
	top[x]=t;
	cnt++;
	dfn[x]=cnt;
	if(a[x])
	{
		tr.update(1,1,n,dfn[x],dfn[x],a[x]);
	}
	if (son[x]==-1)
	{
		return;
	}
	dfs2(son[x],t);
	for (auto v:tree[x])
	{
		if (v!=son[x]&&v!=fa[x])
		{
			dfs2(v,v);
		}
	}
}
void add(int u,int v,int k)
{
	while (top[u]!=top[v])
	{
		if (dep[top[u]]<dep[top[v]])
		{
			swap(u,v);
		}
		tr.update(1,1,n,dfn[top[u]],dfn[u],k);
		u=fa[top[u]];
	}
	if (dep[u]>dep[v])
	{
		swap(u,v);
	}
	tr.update(1,1,n,dfn[u],dfn[v],k);
}
int query(int u,int v)
{
	int ans=0;
	while (top[u]!=top[v])
	{
		if (dep[top[u]]<dep[top[v]])
		{
			swap(u,v);
		}
		ans+=tr.query(1,1,n,dfn[top[u]],dfn[u]);
		ans%=mod;
		u=fa[top[u]];
	}
	if (dep[u]>dep[v])
	{
		swap(u,v);
	}
	ans+=tr.query(1,1,n,dfn[u],dfn[v]);
	ans%=mod;
	return ans;
}
int queryone(int u)
{
	return tr.query(1,1,n,dfn[u],dfn[u]+sze[u]-1);
}
void addone(int u,int k)
{
	tr.update(1,1,n,dfn[u],dfn[u]+sze[u]-1,k);
}
signed main()
{
	cin>>n>>m>>r>>mod;
	for (int i=1; i<=n; i++)
	{
		cin>>a[i];
		a[i]%=mod;
	}
	for (int i=1; i<n; i++)
	{
		int u,v;
		cin>>u>>v;
		tree[u].push_back(v);
		tree[v].push_back(u);
	}
	dep[r]=1;
	dfs1(r);
	dfs2(r,r);
	while (m--)
	{
		int op;
		cin>>op;
		if (op==1)
		{
			int x,y,z;
			cin>>x>>y>>z;
			add(x,y,z);
		}
		else if (op==2)
		{
			int x,y;
			cin>>x>>y;
			cout<<query(x,y);
			cout<<'\n';
		}
		else if (op==3)
		{
			int x,z;
			cin>>x>>z;
			addone(x,z);
		}
		else
		{
			int x;
			cin>>x;
			cout<<queryone(x);
			cout<<'\n';
		}
	}
	return 0;
}
```
