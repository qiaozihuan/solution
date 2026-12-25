# 全局平衡二叉树优化动态 DP

感觉到现在我都不会动态 DP。来补习一下。

如果没有点权修改，这道题就是绿色的《没有上司的舞会》。设 $f_{u,0}$ 为 $u$ 节点不选择时 $u$ 子树内的最大独立集大小，$f_{u,1}$ 为 $u$ 节点选择时 $u$ 子树内的最大独立集大小。那么有：

$$
\begin{aligned}
f_{u,0} &= \sum_{v \in son_u} \max\{f_{v,0},f_{v,1}\} \\
f_{u,1} &= w_u+\sum_{v \in son_u} f_{v,0}
\end{aligned}
$$

和大多的动态 DP 一样，使用 $(+,\max)$ 的矩阵乘法（也许我的记号不准确，记得纠正我），记

$$
M_{u}=\left[
\begin{matrix}
f_{u,0} \\
f_{u,1}
\end{matrix}
\right]
$$

但是树形 DP 和普通的序列 DP 不一样，涉及了多个矩阵的合并。如果能像序列 DP 一样每次只在一个状态上修改就好了！那么每个节点要继承某个儿子的信息。很自然的，我们选择继承其重儿子的信息。

那么上面两个递推式中，我们把轻儿子都给装进另外一个数组，得到：（$lson$ 表示轻儿子，$hson$ 表示重儿子）

$$
\begin{aligned}
g_{u,0} &= \sum_{v \in lson_u} \max\{f_{v,0},f_{v,1}\} \\
g_{u,1} &= w_u + \sum_{v \in lson_u} f_{v,0}
\end{aligned}
$$

于是有：

$$
\begin{aligned}
f_{u,0} &= g_{u,0} + \max\{f_{hson,0},f_{hson,1}\} \\
f_{u,1} &= g_{u,1}+f_{hson,0}
\end{aligned}
$$

得到矩阵的形式：

$$
M_u = \left[ 
\begin{matrix}
g_{u,0} & g_{u,0} \\
g_{u,1} & -\infty
\end{matrix}
\right]
M_{hson}
$$

首先考虑在静态形式用这种方法求出 $M_{root}$，并且得到答案。

大家都会 DSU-ON-TREE 的技巧。我们使用类似的方法：对于每个点，先递归求出它的所有轻儿子的 $M$，并且通过合并得到上面那个 $2 \times 2$ 的矩阵。然后求出其重儿子的 $M_{hson}$，乘上去就得到 $M_u$。

我们很容易使用树链剖分的手段做到两个 $\log$ 的解法。预处理之后对于每个重链求出自顶向下的 $\left[ 
\begin{matrix}
g_{u,0} & g_{u,0} \\
g_{u,1} & -\infty
\end{matrix}
\right]$ 的乘积。（链底节点的 $M$ 是确定的，所以没必要记录。注意每条链必定伸到一个叶子节点）。单点修改的时候，相当于对于修改了中间的某个矩阵。这一部分可以用线段树维护。

不过他会修改到链顶节点的 $M_{top_{u}}$，同时会修改 $fa_{top_u}$ 的 $g$。那么相当于新的单点修改操作。如此反复得到了 $O(\log^2 n)$ 的单点修改。

而全局平衡二叉树可以做到 $O(\log n)$ 的单点修改。

考虑我们复杂度的瓶颈在哪里。使用线段树的时候，无论从哪个点对整条链进行修改，都得花 $O(\log n)$ 更新线段树信息。这个是很不公平的！

权值线段树就很好的处理了这种问题。它的形态有点类似 LCT（这句话也可能不那么正确啊，我从来就没会过 LCT，这是根据我对它非常浅显的了解做出的判断）

对于每个重链，记每个点的权值为它的子树的大小减去它的重儿子的子树的大小。然后建立一个 BST，每次都在当前区间找到其加权中位数然后分成两半（为了保证复杂度，我们不选用线段树这种 Leafy Tree 的结构，而是类似 Treap 或者 Splay 的结构）。并且，为了让你更容易写，我们给这棵 BST 的根节点的**父亲通过一条虚边指向原本这条链链顶的父节点**。每次在修改的时候，暴力往上跳。如果是实边就 push_up，如果是虚边就更新矩阵之后再 push_up。

考虑复杂度。很容易发现，往上跳一个父亲，如果是实边目前区间（就是当前节点的所有儿子）的权值总数翻一倍；如果是虚边，权值总数至少不减。所以你最多跳 $O(\log n)$ 次实边。而根据轻重边的性质，你也最多跳 $O(\log n)$ 次虚边。所以复杂度为 $O(\log n)$。

代码真的很好写 ![](https://pic3.zhimg.com/v2-4ab7bced1665776a957c81cc46fc6ffe_b.webp)

```cpp
#include<bits/stdc++.h> 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10,INF=-1000000000;
int n,m,lstans,sze[MAXN],w[MAXN],son[MAXN],dfn[MAXN],dp[MAXN][2],g[MAXN][2],FA[MAXN];
int top[MAXN],rev[MAXN],pre[MAXN],lson[MAXN],rson[MAXN],fa[MAXN],tot,mxdfn[MAXN];
struct Matrix {int v[2][2];}M[MAXN],mul[MAXN];
Matrix operator*(Matrix A,Matrix B) {
	Matrix res;
	res.v[0][0]=max(A.v[0][0]+B.v[0][0],A.v[0][1]+B.v[1][0]);
	res.v[0][1]=max(A.v[0][0]+B.v[0][1],A.v[0][1]+B.v[1][1]);
	res.v[1][0]=max(A.v[1][0]+B.v[0][0],A.v[1][1]+B.v[1][0]);
	res.v[1][1]=max(A.v[1][0]+B.v[0][1],A.v[1][1]+B.v[1][1]);
	return res;	
}
vector<int> G[MAXN];
void dfs1(int u,int f) {
	sze[u]=1,dp[u][1]=w[u];
	for(auto v:G[u]) if(v!=f) {
		FA[v]=u,dfs1(v,u),sze[u]+=sze[v]; if(sze[v]>sze[son[u]]) son[u]=v;
		dp[u][0]+=max(dp[v][0],dp[v][1]),dp[u][1]+=dp[v][0];
	}
	return ;
}
void dfs2(int u,int f) {
	dfn[u]=++tot,pre[tot]=sze[u]-sze[son[u]],rev[tot]=u;	
	dp[u][0]-=max(dp[son[u]][0],dp[son[u]][1]),dp[u][1]-=dp[son[u]][0];
	M[u].v[0][0]=dp[u][0],M[u].v[0][1]=dp[u][0],M[u].v[1][0]=dp[u][1],M[u].v[1][1]=INF;
	dp[u][0]+=max(dp[son[u]][0],dp[son[u]][1]),dp[u][1]+=dp[son[u]][0];
	if(son[u]) top[son[u]]=top[u],dfs2(son[u],u);
	for(auto v:G[u]) if(v!=f&&v!=son[u]) top[v]=v,dfs2(v,u);
	return ;
}
void push_up(int u) {return mul[u]=mul[lson[u]]*M[u]*mul[rson[u]],void();}
int build(int l,int r) {
	if(l>r) return 0;
	if(l==r) return mul[rev[l]]=M[rev[l]],rev[l];
	int u=lower_bound(pre+l,pre+r+1,(pre[l-1]+pre[r])/2+(pre[l-1]+pre[r])%2)-pre;
	lson[rev[u]]=build(l,u-1),rson[rev[u]]=build(u+1,r);
	fa[lson[rev[u]]]=rev[u],fa[rson[rev[u]]]=rev[u];
	return push_up(rev[u]),rev[u];
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m; ffor(i,1,n) cin>>w[i];
	mul[0].v[0][0]=mul[0].v[1][1]=0,mul[0].v[0][1]=mul[0].v[1][0]=INF;
	ffor(i,1,n-1) {int u,v; cin>>u>>v,G[u].push_back(v),G[v].push_back(u);}
	dfs1(1,0),top[1]=1,dfs2(1,0);
	ffor(i,1,n) pre[i]+=pre[i-1];
	ffor(i,1,n) mxdfn[top[i]]=max(mxdfn[top[i]],dfn[i]);
	ffor(i,1,n) if(top[i]==i) {
		int rt=build(dfn[i],mxdfn[i]);
		fa[rt]=FA[i];
	}	
	ffor(i,1,m) {
		int x,y; cin>>x>>y,x^=lstans; //cout<<x<<' '<<y<<'&';
		M[x].v[1][0]=M[x].v[1][0]-w[x]+y,w[x]=y,push_up(x);
		while(fa[x]!=0) {
			if(x==lson[fa[x]]||x==rson[fa[x]]) x=fa[x],push_up(x);	
			else {
				int _0=M[fa[x]].v[0][0]-max(dp[top[x]][0],dp[top[x]][1]),_1=M[fa[x]].v[1][0]-dp[top[x]][0];
				dp[top[x]][0]=max(mul[x].v[0][0],mul[x].v[0][1]),dp[top[x]][1]=max(mul[x].v[1][0],mul[x].v[1][1]);
				_0+=max(dp[top[x]][0],dp[top[x]][1]),_1+=dp[top[x]][0];
				M[fa[x]].v[0][0]=M[fa[x]].v[0][1]=_0,M[fa[x]].v[1][0]=_1;
				x=fa[x],push_up(x);
			}
		}
		cout<<(lstans=max({mul[x].v[0][0],mul[x].v[0][1],mul[x].v[1][0],mul[x].v[1][1]}))<<'\n';
	}
	return 0;
}
```
