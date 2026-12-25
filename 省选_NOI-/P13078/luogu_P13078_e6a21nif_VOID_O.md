### 前言

赛时有一道题想出思路了没做出来，后来调了两个多小时。我秉着~~双倍经验~~好奇的态度用 AI 搜洛谷有没有这道题，结果搜到了 [P13078](https://www.luogu.com.cn/problem/P13078)。相当好的一道题，也就是在下的第一道紫题。

### 题目大意

给定一张 $n$ 个点 $m$ 条边的图，要求你给这 $m$ 条边分别赋 $1-n$ 的值，每条边权都不同，使得指定的 $n-1$ 条边为这张图的最小生成树。输出字典序最小的合法方案。

### 题目思路

因为题目要求字典序最小，所以我们需要贪心的从第一条边开始赋值。

容易发现，对于生成树的树边与非树边的处理是不同的。这里需要引入一个最小生成树性质。

#### 最小生成树性质：

我推出了一个性质，对于非树边 ($u,v$)，若将它的权值降低至 **小于等于** 原最小生成树上 $u,v$ 之间唯一链上边权最大的边，则边 ($u,v$) 是新的最小生成树上的边。

感觉写的挺抽象的，但！我！不！会！画！图！的！

这个性质其实是这样的：若边 ($u,v$) 是非树边，则该边权值大于原最小生成树上 $u,v$ 之间唯一链上任意一边的边权。

这个其实画个图推推就能推出来了，所以就不证明了。~~其实是我不会~~。

#### 该性质的应用：

有了这个性质，我们对树边与非树边的分类讨论就明了了很多。

- 对于非树边，**它要比树链上的每一条边都大**，所以我们要把链上的**未赋值的边**的大小预留出来。具体的，设当前已经赋的最大值为 $\max n$，查询两点间未赋值的边的数量 $sum$。则这条非树边应赋值为 $\max n + sum + 1$。同时我们要将预留的树边记录下来，等赋值到这些树边时从 $\max n$ 开始赋值。最后更新 $\max n$ 为 $\max n + sum + 1$。
- 对于树边就要简单很多。如果它已经被记录了，处理方式如上，如果没有被记录，直接赋值为 $\max n + 1$，同时更新 $\max n$。

#### 树链染色优化

这时候题目的主体已经完成了，但是我们会发现一个问题，查询 $sum$ 如果暴力跳链的话会 T 飞，那要怎么优化呢？

其实我们可以先把边权转点权，然后**将每次查询分组看做对树上节点的染色**。对于每次查询 ($u,v$)，可以拆成 ($u,lca$), ($v,lca$) 这两条链。

红色为已染色节点，黑色为未染色节点。

我们显然希望从节点 $u$ 直接跳到下一个未染色的节点。诶？！有没有发现什么，往上跳需要指针，我们要将每个已染色节点指向下一个未染色节点，是不是可以并查集！每次染色都把指针指向下一个未染色的节点，同时加入并查集，这样未染色节点的后代都可以通过并查集快速跳到需要染色的节点。

**注意：** 由于我们是边权转点权，所以 $lca$ 是不能染色的，因为它存的是它连向其父节点的边。

### 具体实现如下

````cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e5+17,INF=0x3f3f3f3f3f3f3f3f;
int n,e,A[N],B[N],R[N];//题目
int T[N];//记录树边 
//链式前向星存边 
struct node{
	int nxt,to;
}q[2*N];
int head[N],cnt;
inline void add(int u,int v){
	q[++cnt].to=v;
	q[cnt].nxt=head[u];
	head[u]=cnt;
} 
//树剖
int dep[N],fa[N],siz[N],son[N],top[N];
void dfs1(int x,int ff){
	siz[x]=1;
	dep[x]=dep[ff]+1;
	fa[x]=ff;
	for(int i=head[x];i;i=q[i].nxt){
		int dd=q[i].to;
		if(dd==ff) continue;
		dfs1(dd,x);
		siz[x]+=siz[dd];
		if(!son[x]||siz[son[x]]<siz[dd]){
			son[x]=dd;
		}
	}
}
void dfs2(int x,int v){
	top[x]=v;
	if(son[x]){
		dfs2(son[x],v);
	}
	for(int i=head[x];i;i=q[i].nxt){
		int dd=q[i].to;
		if(!top[dd]){
			dfs2(dd,dd);
		}
	}
}
inline int lca(int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		u=fa[top[u]];
	}
	if(dep[u]>dep[v])swap(u,v);
	return u;
}
//并查集
int f[N],col[N],tot,minn[N],maxn;
//col记录分组状态
//tot组的总数
//minn记录每组下一条边改赋值为多少 
//maxn总最大值 
int find(int x){
	if(x==f[x]) return x;	
	return f[x]=find(f[x]);
} 
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> n >> e;
	for(int i=1;i<=e;i++){
		cin >> A[i] >> B[i];
		f[i]=i;
	}
	for(int i=1;i<n;i++){
		cin >> R[i];
		T[R[i]]=1;
		add(A[R[i]],B[R[i]]);
		add(B[R[i]],A[R[i]]);
	}
	dfs1(1,0),dfs2(1,1);
	//要注意边权转点权 
	for(int i=1,ans;i<=e;i++){
		int u=A[i],v=B[i];
		if(T[i]){
			if(dep[u]>dep[v]){
				swap(u,v);
			}
			if(col[v]>0&&col[v]!=INF){
				ans=++minn[col[v]];
			}else{
				ans=++maxn;
			}
			col[v]=INF;//标记为已赋值 
		}else{
			tot++;
			int sum=0,LCA=lca(u,v);
			while(u!=v){
				if(dep[u]<dep[v]||u==LCA) swap(u,v);
				if(!col[u]){
					col[u]=tot;
					sum++;
				}
				f[find(u)]=find(fa[u]);
				u=(dep[find(u)]<dep[LCA]?LCA:f[u]);//边权转点权所以不能染lca ，把u向上跳到没染色的点 
			}
			minn[tot]=maxn;
			maxn+=sum+1;
			ans=maxn; 
		}
		cout << ans << " "; 
	}
	return 0;
}
