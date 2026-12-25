前置知识：[线段树](/problem/P3372)。

# Part I

我们先看加入只有 $3,4$ 操作的情况要咋搞。

我们注意到，我们可以对这个树变成其 **dfs 序**，顾名思义，**dfs 序** 就是对这棵树进行一次 dfs 后，每个点被 dfs 到的顺序。

就拿样例中的树为例：

![](https://cdn.luogu.com.cn/upload/pic/2319.png)

这棵树的 dfs 序为 $[2,1,3,4,5]$。

我们注意到，根据 dfs 的性质，一棵子树的点的编号在 dfs 序上是**连续的**。

那么，树上子树加就转换为了在 dfs 上的区间加，这一点用线段树可以完成。  
具体的，我们设 $in_i$ 为 $i$ 被遍历到的顺序，$out_i$ 为 $i$ 子树遍历完后的顺序，那么 $i$ 子树加就等价于 $[in_i,out_i]$ 加。

# Part II

接下来考虑加入 $1,2$ 操作。

先引入一些概念：

- **重儿子**：对于一个点，我们定义其子树大小最大的儿子为**重儿子**。
- **轻儿子**：对于一个点，它子节点中非重儿子的儿子为**轻儿子**。
- **重链**：一条**顶部为轻儿子**，其余全部以重儿子为节点的路径。

拿一棵树举例：
![](https://cdn.luogu.com.cn/upload/image_hosting/urticqgs.png)

图中标红的点为重儿子，黄色的为轻儿子。  
那么这棵树剖出来的链为 $[1,4,5,6],[2,3],[7],[8]$。

~~好的那么你已经会树剖了。~~

那么我们要如何搞出两点之间加，求和呢？

我们来回想一下我们是咋求 LCA 的。

很显然，是一直用深度大的节点往上跳。  
那么我们这里也可以模仿一下，设 $top_i$ 为 $i$ 所在链的链顶，$fa_i$ 为 $i$ 的父亲，那么设 $y$ 为 $top$ 深度较大的点，我们就一直令 $y\leftarrow fa_{top_y}$。

举个例子，就拿上图中 $6,7$ 号点之间的求和为例。  
因为 $7$ 号点的 $top$ 深度更大，我们先令 $7\leftarrow 4$，即变为 $fa_{top_7}$，那么两点就在同一条链了。

那么我们缺的就是在一条链上的区间加。

我们可以在上述 dfs 时先往重儿子 dfs，那么这样一条链就在 dfs 序上是一个区间了。

# Part 3

所以树链剖分的复杂度是什么呢？

我们注意到，线段树区间加的复杂度为 $O(\log n)$。

有一个性质：两点之间这样跳链总共会经过不超过 $O(\log n)$ 条链。

证明：我们发现，若我们要从一个点走向一个轻儿子，那么子树大小至少都会折半。  
假如我们要从两点之间的 LCA 走向两边，那么分别最多走 $O(\log n)$ 次，因此得证。

那么树链剖分的复杂度就是 $O(n\log^2 n)$ 了。

# Part 4

代码，请自行理解：


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int N=1e6+5;
int n,m,r,p;
int a[N],b[N];
int siz[N],son[N],dep[N];
int dfn[N],top[N],out[N],rnk[N],fa[N];
int cnt;
vector<int> e[N];

struct segtree{
#define lrt rt<<1
#define rrt rt<<1|1
	struct seg_tree{
		int sum,l,r,lazy;
	};
	seg_tree tr[N<<2];
	void push_up(int rt){
		tr[rt].sum=(tr[lrt].sum+tr[rrt].sum)%p;
	}
	void push_down(int rt){
		if(tr[rt].lazy){
			(tr[lrt].sum+=tr[rt].lazy*(tr[lrt].r-tr[lrt].l+1)%p)%=p;
			(tr[lrt].lazy+=tr[rt].lazy)%=p;
			(tr[lrt|1].sum+=tr[rt].lazy*(tr[rrt].r-tr[rrt].l+1)%p)%=p;
			(tr[rrt].lazy+=tr[rt].lazy)%=p;
			tr[rt].lazy=0;
		}
	}
	void build(int rt,int l,int r,int a[]){
		tr[rt].l=l,tr[rt].r=r;
		if(l==r){
			tr[rt].sum=a[l]%p;
			return;
		}
		int mrt=(l+r)>>1;
		build(lrt,l,mrt,a),build(rrt,mrt+1,r,a);
		push_up(rt);
	}
	void add(int rt,int l,int r,int x){
		push_down(rt);
		if(tr[rt].l==l&&tr[rt].r==r){
			(tr[rt].lazy+=x)%=p;
			(tr[rt].sum+=tr[rt].lazy*(r-l+1))%=p;
			return;
		}
		int mrt=(tr[rt].l+tr[rt].r)/2;
		if(mrt<l) add(rrt,l,r,x);
		else if(mrt>=r) add(lrt,l,r,x);
		else add(lrt,l,mrt,x),add(rrt,mrt+1,r,x);
		push_up(rt);
	}
	int ask(int rt,int l,int r){
		push_down(rt);
		if(tr[rt].l==l&&tr[rt].r==r){
			return tr[rt].sum%p;
		}
		int mrt=(tr[rt].l+tr[rt].r)/2;
		if(mrt<l) return ask(rrt,l,r);
		else if(mrt>=r) return ask(lrt,l,r);
		else return (ask(lrt,l,mrt)+ask(rrt,mrt+1,r))%p;
	}
};
segtree tr;

void dfs1(int x){
	siz[x]=1,son[x]=-1;
	for(int i:e[x]){
		if(i==fa[x]) continue;
		fa[i]=x,dep[i]=dep[x]+1;
		dfs1(i);
		siz[x]+=siz[i];
		if(son[x]==-1||siz[i]>siz[son[x]]){
			son[x]=i;
		}
	}
}

void dfs2(int x){
	dfn[x]=++cnt,b[cnt]=a[x];
	if(son[x]!=-1){
		top[son[x]]=top[x];
		dfs2(son[x]);
	}
	for(int i:e[x]){
		if(i==fa[x]||i==son[x]) continue;
		top[i]=i;
		dfs2(i);
	}
	out[x]=cnt;
}

void add1(int x,int y,int z){
	z%=p;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		tr.add(1,dfn[top[x]],dfn[x],z);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	tr.add(1,dfn[x],dfn[y],z);
}

int ask1(int x,int y){
	int ans=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		(ans+=tr.ask(1,dfn[top[x]],dfn[x]))%=p;
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	(ans+=tr.ask(1,dfn[x],dfn[y]))%=p;
	return ans;
}

void add2(int x,int z){
	z%=p;
	tr.add(1,dfn[x],out[x],z);
}

int ask2(int x){
	return tr.ask(1,dfn[x],out[x]);
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(nullptr);
	cin>>n>>m>>r>>p;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v),e[v].push_back(u);
	}
	fa[r]=r;
	dfs1(r);
	top[r]=r;
	dfs2(r);
	tr.build(1,1,n,b);
	while(m--){
		int op;
		cin>>op;
		if(op==1){
			int x,y,z;
			cin>>x>>y>>z;
			add1(x,y,z);
		}
		if(op==2){
			int x,y;
			cin>>x>>y;
			cout<<ask1(x,y)<<endl;
		}
		if(op==3){
			int x,z;
			cin>>x>>z;
			add2(x,z);
		}
		if(op==4){
			int x;
			cin>>x;
			cout<<ask2(x)<<endl;
		}
	}
	return 0;
}
```
