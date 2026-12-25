>
> 给定 $n$ 个结点的带权树，你初始有参数 $X$。
>
> 你可以从 $u$ 移动到 $v$ 当且仅当 $u$ 是 $v$ 的祖先或者 $v$ 是 $u$ 的祖先，且 $u$ 到 $v$ 路径上边权异或和 $\le X$。
>
> 有 $Q$ 次询问，每次问若能从 $U$ 通过若干次移动到 $V$，$X$ 最小的可能值。
>
> $2\le n\le 5\times 10^4,1\le Q\le 10^5,1\le W_i\le 2^{20}$。

第一眼很像 Xor-MST，但是这道题只能向祖先连，所以是一个带限制的 Xor-MST。

首先是显然的转化，令 $a_u=\bigoplus_{e\in path(0,u)}w_e$，于是对于有祖先关系的 $u,v$，有 $xor(u,v)=a_u\oplus a_v$。

显然我们仍旧需要找满足祖先关系的 $xor(u,v)$ 最小生成树。

考虑只允许使用边权 $<2^k$ 的边，则所有连边的 $u,v$ 都要满足 $a_u,a_v$ 在第 $k$ 位以及更高位完全相同，

令 $pre_k(u)=\lfloor\frac{a_u}{2^k}\rfloor$，于是把 $a_i$ 按 $pre_k(i)$ 排序。

考虑在第 $k$ 层形成的连通块的形态，设 $u$ 最高满足 $pre_k(r)$ 和 $pre_k(u)$ 相等的祖先为 $ps_{k,u}=r$，那么 $u$ 所在的连通块为集合 $\{v\in subtree(r)|pre_k(v)=pre_k(u)\}$（显然 $u$ 可以通过 $u\to r\to v$ 到达每个 $v$）。

然后考虑 $u$ 所在第 $k$ 层和第 $k+1$ 层连通块的关系，发现若两个 $a_i$ 最高不同位为第 $k$ 位，那么它们会最早在第 $k+1$ 层被合并到同一个连通块（异或和 $<2^{k+1}$），于是我们维护 $val_{k,u}$ 表示 $u$ 连向 $a_u,a_r$ 在第 $k$ 位第一次不同的祖先 $r$ 的最小边权（若不存在则为 $+\infty$），这个可以用 01Trie 维护，在第 $k$ 位第一次选择走相反分支，接下来尽量选择和 $a_u$ 相同的分支以最小化 $val$。

然后因为 01Trie 需要实时维护 $u$ 的祖先，所以记录每个 Trie 节点最早由哪个节点 $u$ 新建，然后在回溯离开 $u$ 的子树时撤销，此时 $ps$ 也可以用 01Trie 维护，也就是找最早新建 $a_u$ 第 $k$ 位对应的 Trie 树节点的节点即可。

此时我们得到了单点合并的最小边权，考虑拓展到 $u$ 所在的连通块，设连通块最高的点 $x$，令 $mx_{k,x}$ 表示第 $k-1$ 层的连通块最高点为 $x$，连接到其所在的第 $k$ 层连通块的最小代价。

有：
$$
mx_{k,x}=\min_{y\in subtree(x)\land pre_{k}(y)=pre_{k}(x)}\{val_{k-1,y}\}
$$

>  在第 $k-1$ 层的以 $x$ 为最高点的连通块，也就是 $C=\{y\in subtree(x)\land pre_{k-1}(y)=pre_{k-1}(x)\}$。
>
> 那么 $x$ 所在第 $k$ 层连通块的最高点为 $p=ps_{k,x}$，连通块为 $D=\{y\in subtree(p)\land pre_{k}(y)=pre_{k}(p)\}$。
>
> 我们需要找连接 $C,D/C$ 的最小边权，因为 $val$ 是后代连向祖先，所以只枚举 $C$ 中的点是不够的。
>
> 考虑放宽到 $E=D\cap subtree(x)$，此时若 $z\in E$ 连向其祖先 $z'$，边权为 $val_{k-1,z}$，如果 $pre_{k-1}(z)\not=pre_{k-1}(x)$ 那么 $pre_{k-1}(z')=pre_{k-1}(x)$，因为 $x$ 是最高点所以 $z'\in subtree(x)$，否则 $z\in C$ 且 $z'$ 和它在第 $k-1$ 位第一次不同。
>
> 于是 $(z,z',val_{k-1,z})$ 一定是一条连接 $C,D/C$ 的边。
>
> 显然任意一条连接 $C,D/C$ 的边，其深度更深的端点一定 $\in E$，于是得证。

显然 $mx$ 可以在按 $pre_{k-1}(a_i)$ 排序后将连续相等的 $a_i$ 按 dfn 序插入线段树，然后查子树区间算出。

然后询问的时候，我们找到最小的 $k$ 满足 $ps_{k,U}=ps_{k,V}$，即使得 $U,V$ 在同一个连通块的最小 $k$。

于是它们连接到共同的第 $k$ 层连通块的最大边权为 $\max\{mx_{k,ps_{k-1,U}},mx_{k,ps_{k-1,V}}\}$（显然用于连接的边权按层数递增）。

时间复杂度 $\mathcal{O}(n\log n\log V+Q\log V)$。

```c++
#include"teleport.h"
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 5e4 + 10;
const int inf = 0x3f3f3f3f;

int n;
int fa[MAXN],a[MAXN],id[MAXN];
int ps[21][MAXN],val[21][MAXN],mx[21][MAXN];
int L[MAXN],R[MAXN],idx=0;
int Tr[MAXN*20][2],cid[MAXN*20],prv[MAXN*20],col[MAXN*20],tot=0;
vector<int>G[MAXN];

struct Segment_Tree{
	#define ls (x<<1)
	#define rs (x<<1|1)
	struct node{
		int l,r;
		int mn;
	}t[MAXN<<2];
	void pushup(int x){
		t[x].mn=min(t[ls].mn,t[rs].mn);
	}
	void build(int x,int l,int r){
		t[x].l=l,t[x].r=r,t[x].mn=inf;
		if(l==r) return ;
		int mid=(t[x].l+t[x].r)>>1;
		build(ls,l,mid);
		build(rs,mid+1,r);
	}
	void insert(int x,int p,int k){
		if(t[x].l==t[x].r){
			t[x].mn=k;
			return ;
		}
		int mid=(t[x].l+t[x].r)>>1;
		if(p<=mid) insert(ls,p,k);
		else insert(rs,p,k);
		pushup(x);
	}
	int query(int x,int l,int r){
		if(l<=t[x].l&&t[x].r<=r) return t[x].mn;
		int mid=(t[x].l+t[x].r)>>1;
		if(r<=mid) return query(ls,l,r);
		else if(l>mid) return query(rs,l,r);
		else return min(query(ls,l,r),query(rs,l,r));
	}
}T;

void dfs(int u){
	L[u]=++idx;
	int p=0;
	FR(i,19,0){
		int c=(a[u]>>i)&1;
		if(!Tr[p][!c]) val[i][u]=inf;
		else{
			int q=Tr[p][!c],sum=(1<<i);
			FR(j,i-1,0){
				int t=(a[u]>>j)&1;
				if(!Tr[q][t]) q=Tr[q][!t],sum+=(1<<j);
				else q=Tr[q][t];
			}
			val[i][u]=sum;
		}
		if(!Tr[p][c]) Tr[p][c]=++tot,cid[tot]=u,prv[tot]=p,col[tot]=c;
		p=Tr[p][c],ps[i][u]=cid[p];
	}
	for(int v:G[u]) dfs(v);
	while(cid[p]==u) Tr[prv[p]][col[p]]=0,p=prv[p];
	R[u]=idx;
}

void init(int N,vector<int> P,vector<int> W){
	n=N;
	FL(i,2,n) fa[i]=P[i-1]+1,a[i]=a[fa[i]]^W[i-1],G[fa[i]].push_back(i);
	dfs(1);
	FL(i,1,n) id[i]=i;
	T.build(1,1,n);
	FL(k,1,20){
		sort(id+1,id+n+1,[&](int p,int q){return (a[p]>>k)<(a[q]>>k);});
		FL(l,1,n){
			int r=l;
			while(r+1<=n&&(a[id[l]]>>k)==(a[id[r+1]]>>k)) r++;
			FL(i,l,r) T.insert(1,L[id[i]],val[k-1][id[i]]);
			FL(i,l,r) mx[k][id[i]]=T.query(1,L[id[i]],R[id[i]]);
			FL(i,l,r) T.insert(1,L[id[i]],inf);
			l=r;
		}
	}
}

int minimum_energy(int U,int V){
	int u=U+1,v=V+1,k=0;
	while(ps[k][u]!=ps[k][v]) k++;
	if(!k) return 0;
	return max(mx[k][ps[k-1][u]],mx[k][ps[k-1][v]]);
}
```
