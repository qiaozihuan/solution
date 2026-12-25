不妨将所有点的点权设为其到根路径边权和，故而所有合法点权局面与原问题形成双射，我们转而对点权局面计数。

考虑原问题合法性限制，事实上就是要求所有点权不超过 $X$，同时点权在任意根为链首的链上单调不降，即儿子的点权不小于父亲。大可翻转变为父亲的点权不小于儿子，这是一个经典问题，设计 DP $f(x,i)$ 表示 $val_x=i$ 的子树内方案数，则 $f(x)$ 为一个不超过 $sz_x-1$ 阶的多项式。

> 证明：考虑数学归纳。首先叶子节点是零阶多项式，对于非叶子节点有转移 $f(x,k)=\prod_{y\in \mathrm{Son}(x)}s(y,k)$，$s$ 为 $f$ 的前缀和，有结论前缀和阶数为原多项式阶数加一，于是可得 $f(x,k)$ 的阶数不超过 $\sum_{y\in\mathrm{Son}(x)}sz_y=sz_x-1$。

于是我们可以拉插得到总合法方案数，值域连续容易做到单次 $O(n)$ 拉插。接下来我们考虑存在符合条件的走法的方案数。单步容斥，我们考虑不存在深度为 $k$ 且点权不超过 $S$ 的点的方案数。

类似地，我们定义 $g(x,i)$ 表示走到了 $x$ 点，$x$ 点权为 $i$ 且 $x$ 子树内不存在上述点的方案数。

对于深度不小于 $k$ 的点，有 $g(x,i)=0$。否则，我们钦定根节点点权为 $X$，有转移：
$$
g(x,i)=\begin{cases}
f(x,i)&,i<X-S\\
\prod_{y\in \mathrm{Son}(x)}\sum_{j\le i}g(y,j)&,i\ge X-S
\end{cases}
$$
看起来是一个分段函数，并不是简单多项式。然而，我们大可不关心 $i<X-S$ 的部分，而直接用 $f(x)$ 表示他们，只用 $g(x)$ 维护 $i\ge X-S$ 段。进行替代之后可得：
$$
\prod_{y\in \mathrm{Son}(x)}\sum_{j\le i}g(y,j)=\prod_{y\in \mathrm{Son}(x)}\left(\sum_{i=0}^{X-S-1}f(y,i)+\sum_{i=X-S}^jg(y,i)\right)
$$
我们注意到，在处理完子节点信息后，$\sum_{i=0}^{X-S-1}f(y,i)$ 可视作一个常数，其值容易在子节点处插值得到，那么我们可以类似地证明 $g(x)$ 同样是一个阶数不超过 $sz_x$ 的多项式，于是类似地拉插维护即可。

实现上由于 $X-S$ 很大，我们需要对 $g$ 函数进行水平平移，再处理一些平凡的 Corner Case 即可通过本题。

```cpp
const int N=3005;

int n,k,Dp;
mint s,X;
int fa[N];vec<int> G[N];
int dp[N],sz[N];

mint f[N][N],g[N][N],v[N];

void dfs0(int x){
	sz[x]=1;
	chmax(Dp,dp[x]);
	for(auto y:G[x])dp[y]=dp[x]+1,dfs0(y),sz[x]+=sz[y];
}

mint pre[N],suf[N],fc[N],iv[N];
mint lag(mint* y,int n,mint x){
	mint res;
	pre[0]=suf[n+1]=1;
	rep(i,1,n)pre[i]=pre[i-1]*(x-i);
	per(i,n,1)suf[i]=suf[i+1]*(x-i);
	rep(i,1,n)res+=y[i]*pre[i-1]*suf[i+1]*iv[i-1]*iv[n-i]*(n-i&1?-1:1);
	return res;
}

void dfs(int x){
	rep(i,1,n+1)f[x][i]=1;
	for(auto y:G[x]){
		dfs(y);
		rep(i,1,n+1)f[x][i]*=f[y][i];
	}
	if(x!=1)rep(i,1,n+1)f[x][i]+=f[x][i-1];
	v[x]=lag(f[x],n+1,X-s);
	if(dp[x]>=k){rep(i,1,n+1)g[x][i]=0;return;}
	rep(i,1,n+1)g[x][i]=1;
	for(auto y:G[x])rep(i,1,n+1)g[x][i]*=v[y]+g[y][i];
	if(x!=1)rep(i,1,n+1)g[x][i]+=g[x][i-1];
}

void Main(){
	ll s_,X_;
	cin>>n>>k>>s_>>X_;Dp=0;s=++s_,X=++X_;
	rep(i,1,n)G[i].clear(),G[i].shrink_to_fit();
	rep(i,2,n)cin>>fa[i],G[fa[i]].pub(i);
	dfs0(1);
	if(Dp<k)return put(0),void();
	if(s_>=X_)return put(1),void();
	dfs(1);
	put(1-lag(g[1],n+1,s)/lag(f[1],n+1,X));
}
```
