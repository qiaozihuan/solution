切了紫，虽然比蓝色的 recollector 简单 /kk。

首先你发现这些水豚不能乱动，如果一个水豚到过三个不同的地方，且不能让其它的帮忙，那么说明只需要把橘子扔到一个到它距离为 $2$ 的点，它就输了。那么我们怎么办呢？显然全部放水豚是合理的，但是不够优。那么我们考虑如何优化这个东西呢？显然可以让一个水豚走两个位置，此时无论怎么扔橘子水豚都能反应过来。水豚同时能在这两个位置上面的任意一个，那么问题转化为：

:::align{center}
给你一棵树，求划分成 $k$ 个 $\le 2$ 大小的连通块，每个连通块内选**恰好**一个黑点的方案数。
:::

这个东西就可以树形背包来做了。但是稍微有点复杂。我们设 $f_{p,k}$ 为 $p$ 为根的子树设 $k$ 个黑点的方案数。然后我们考虑如何转移，分类为以下三类：

1. 单独构成一个黑点，并给自己染黑。
2. 连接父亲（要求父亲**一定是黑点**），并不给自己染色。
3. 让儿子连接到它本身，自己的颜色不固定。

然后我们考虑如何转移：

1. 对于 $v$ 之前的子树，如果在这之前 $p$ 都是独立开来的，且 $p$ 为黑色，那么：
   - 新子树 $v$ 就可以使用 $2$ 类型连接，代表利用 $col_p=1$ 来合成。具体的转移形式为：$pre_{i,1}f_{v,j,2}\to f_{p,i+j,3}$。
   - 新子树 $v$ 也可以不管 $p$，让其的儿子连接到其本身，独立开来。具体的转移形式为：$pre_{i,1}f_{v,j,3}\to f_{p,i+j,1}$。
   - 或者说儿子也单独构成一个黑点。那么转移式也很简单：$pre_{i,1}f_{v,j,1}\to f_{p,i+j,1}$。
2. 如果 $p$ 在 $v$ 新子树之前选择了父亲，且自身颜色是白色，那么：
   - 可以选择把 $p$ 直接断开，由于其之前是白色的所以不影响答案，断开后父亲也是合法的，所以让新儿子 $v$ 付出这个黑色，有转移：$pre_{i,2}f_{v,j,1}\to f_{p,i+j,3}$。
   - 也可以选择继续维持 $p$ 连接父亲的情况，那么有转移：$pre_{i,2}f_{v,j,3}\to f_{p,i+j,2}$，也就是让 $v$ 自己去合法。由于儿子必须属于一个连通块，所以可以考虑 $v$ 与 $v$ 的儿子连接。
   - 有一个问题是为什么不能让 $p$ 连接父亲时 $v$ 自己建立一个黑点。也就是为什么不存在 $pre_{i,2}f_{v,j,1}\to f_{p,i+j,2}$ 的转移。因为 $v$ 自己建立一个黑点这种情况早在节点预处理的时候就已经计算过了。
3. 如果 $p$ 寻找一个儿子连接，之后又来了一个儿子，那么：
   - 之前的儿子可以自己建立点，有转移 $pre_{i,3}f_{v,j,1}\to f_{p,i+j,3}$。
   - 或者说之前的儿子可以连上儿子的儿子，转移：$pre_{i,3}f_{v,j,3}\to f_{p,i+j,3}$。

节点预处理：$f_{p,0,2}=1$ 代表自己不染色给父亲处理的情况。$f_{p,1,1}=1$ 代表单独构成一个黑点并开启一个连通块的情况，这条解决了为什么不存在 $pre_{i,2}f_{v,j,1}\to f_{p,i+j,2}$ 的情况，因为这个会直接被默认转移出去。

代码是容易的，按照转移式写即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define fi first
#define se second
#define ll long long
const ll P=998244353;
const int N=6e3+10;
int n;
vector<int>e[N];
namespace Exfish_Main{
	// 问题转化：把树划分为多个大小 <=2 的连通块，每个块内选一个黑点的方案数
	// 设 f[p][k] 为划分了 k 个连通块（且各有一个黑点），子树根为 p 的方案数
	
	ll pre[N][3], f[N][N][3];
	inline int z(int x){ return x-1; }
	inline void DO_dp(int p,int v,int presz,int sonsz){
		// 1. 1，抛弃 son 单独成点（大小为 1）
		(f[p][presz+sonsz][z(3)]+=pre[presz][z(1)]*1ll*f[v][sonsz][z(2)]%P)%=P; // v->p | pre(1)v(2)（儿子连父亲）-> 3
		(f[p][presz+sonsz][z(1)]+=pre[presz][z(1)]*1ll*f[v][sonsz][z(3)]%P)%=P; // v  p | pre(1)v(3)（仍然不连）-> 1 
		(f[p][presz+sonsz][z(1)]+=pre[presz][z(1)]*1ll*f[v][sonsz][z(1)]%P)%=P; // v  p | pre(1)v(1)（儿子自力更生）-> 1
		// 2. 0，抛弃 son 连接 fat（大小为 2）
		(f[p][presz+sonsz][z(3)]+=pre[presz][z(2)]*1ll*f[v][sonsz][z(1)]%P)%=P; // v->p | pre(2)v(1)（自己 0，儿子 1）-> 3
		(f[p][presz+sonsz][z(2)]+=pre[presz][z(2)]*1ll*f[v][sonsz][z(3)]%P)%=P; // v  p | pre(2)v(3)（儿子必须属于一个连通块）-> 2
		// 3. ?，v 连接 p（大小为 2） 
		(f[p][presz+sonsz][z(3)]+=pre[presz][z(3)]*1ll*f[v][sonsz][z(3)]%P)%=P; // v  p | 之前的儿子连父亲：pre(3)v(3)（儿子连儿子）-> 3
		(f[p][presz+sonsz][z(3)]+=pre[presz][z(3)]*1ll*f[v][sonsz][z(1)]%P)%=P; // v  p | 之前的儿子连父亲：pre(3)v(1)（儿子自力更生）-> 3
	}
	int sz[N];
	void dfs(int p,int fa){
		sz[p]=1;
		f[p][0][z(2)]=1;
		f[p][1][z(1)]=1;
		for(auto v:e[p]) if(v^fa){
			dfs(v,p);
			for(int i=0;i<=sz[p];++i) for(int t=1;t<=3;++t) pre[i][z(t)]=f[p][i][z(t)], f[p][i][z(t)]=0;
			for(int i=0;i<=sz[p];++i) for(int j=0;j<=sz[v];++j) DO_dp(p,v,i,j);
			sz[p]+=sz[v];
		}
		return;
	}
	vector<int> ExFish(){
		dfs(1,0); vector<int>ans;
		for(int i=0;i<=n;++i)
			ans.push_back((f[1][i][z(1)]+f[1][i][z(3)])%P); // 注意根不能依靠父亲
		return ans;
	}
}
using namespace Exfish_Main;
vector<int> solve(int N,vector<int> U,vector<int> V){
	n=N;
	for(int i=1;i<n;i++){
		int u,v; u=U[i-1]+1, v=V[i-1]+1;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	return ExFish();
}
```
