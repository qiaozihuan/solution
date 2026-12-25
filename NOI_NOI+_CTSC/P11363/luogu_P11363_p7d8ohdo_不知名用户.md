场上最后 40min 才意识到这是好做的。但是最后写一半细节不会放弃了。

### 题意

$n$ 个节点的树，选一个边开始每次选有共同的点的且未访问的边遍历，每条边对应一个点，每次把连续访问的边对应的点连接，得到 $n-1$ 个节点 $n-2$ 条边的新树。如果从给定的 $k$ 条边开始，可以得到多少个不同的新树。

### 做法

#### 64 分（48 分+特殊性质）

发现每个节点连的边在新树上对应的点之间的连边是一条链，按访问顺序从左往右连边。

$k=1$ 时，访问每个节点第一条边是固定的，其余边顺序自选，而且不难发现点之间是独立的。所以答案是 $\prod\limits_{i=1}^n(deg_i-1)!$。$deg_i$ 表示点 $i$ 的度数。

进一步看部分分，发现 $k$ 很小，于是想到容斥：给定一些边（必须有边），求有多少个新树满足可以有指定的边生成。

不难发现如果一个节点某条连边的部分（以该点为根，除去其余边对应的子树后剩下的树）有指定的边，那么这条边对应的节点在该点对应的链上是一个端点。所以答案为：$\prod\limits_{i=1}^nf(deg_i,c_i)$。$f(i,j)$ 表示 $(i-j)![j\le2]$。$c_i$ 表示 $i$ 这个点有多少个连边的部分有边。原因很显然：一条链只有两个端点。所以 $c_i>2$ 显然无解。剩下除了端点给定其余可以自由排列（显然 $c_i>0$，因为指定了一条边）。$c$ 可以一次 DFS 得出。

复杂度 $\Theta(2^kn)$ 48pts。A 性质输出 1，B 性质最多枚举两条边（方案数还要成个组合数）就 64pts 了。

#### 100 分

注意到容斥可以转成 DP，每加一条边状态值要乘 -1。考虑树形 DP：$f_x$ 表示 $x$ 子树内有边，要求 $x$ 子树外有边，此时所有情况对应的 $x$ 子树内的点的 $\prod\limits_{i\in subtree(x)} f(i,c_i)$ 乘上 -1 的边数次幂（因为要容斥）。怎么计算答案下文会说。

记录两个数组：$cf_x=\sum\limits_{i\in subtree(x)}(deg_i-1)!,cv_x=\sum\limits_{i\in subtree(x)}\frac{1}{(deg_x-1)!}$。

考虑 DP 到点 $x$，那么记入 $f_x$ 只能选一个子树有边（只选 $x$ 和那棵子树的根节点之间的边也算）。即 $f_x=\sum\limits_{i\in subtree(x)}f_icf_xcv_i\frac{(deg_x-2)!}{(deg_x-1)!}$，注意 $f_i$ 以外还要记录子树内其它点的贡献。但是如果 $(x,i)$ 是指定的 $k$ 条边，那么有三种情况：

- $i$ 子树选边 $(x,i)$ 不选
- $i$ 子树选边 $(x,i)$ 选
- $i$ 子树不选边 $(x,i)$ 选

容易发现前两个抵消了（因为有 -1 容斥系数），所以此时 $f_i$ 只有第三种情况，为 $-cf_i$。

怎么计算答案？$f_x$ 要求了子树外有边，那么要计算的就是子树外没边的。于是考虑选了一个/两个子树。

只选一个子树的贡献是 $\sum\limits_{i\in subtree(x)}f_icv_icf_1$，要记录 $i$ 子树以外的贡献。如果 $(x,i)$ 有边则 $f_i$ 视作 $-f_i-cf_i$ 注意 $f_x$ 的定义要求子树外有边，所以第一种情况不能算所以原来的 $f_i$ 不会抵消。

选两个子树 $i,j$ 的贡献是 $f_if_jcf_1cv_icv_j\frac{(deg_x-2)!}{(deg_x-1)!}$。注意到 $f_icv_i$ 可以看作整体！所以 $x$ 的贡献是 $cf_1\frac{(deg_x-2)!}{(deg_x-1)!}\prod\limits_{i,j\in subtree(x)}(f_icv_i)(f_jcv_j)$，DP 的时候动态记录 $f_icv_i$ 的前缀和不难维护！一样的，$(x,i)$ 有边时 $f_i$ 视作 $-cv_i$（一个子树内的边可以看作另一个子树外的边）。

做完！单次 $\Theta(n)$！

没看懂可以参考下面的代码，赛后花 90min 写+调的。调了很长时间是因为一直在动态调参。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e5 + 10, mod = 1e9 + 7;
vector<int>g[N];
int fac[N], inv[N], u[N], v[N], d[N], dep[N], is[N], f[N], ans, cf[N], cv[N];

int power(int a, int b)
{
	int c = 1;
	while(b)
	{
		if(b&1) c = c * a % mod;
		b >>= 1, a = a * a % mod;
	}
	return c;
}

void dfs(int x, int f)
{
	dep[x] = dep[f] + 1, cf[x] = fac[(int)g[x].size()-1], cv[x] = inv[(int)g[x].size()-1];
	for(auto j:g[x]) if(j!=f) dfs(j,x), cf[x] = cf[x] * cf[j] % mod, cv[x] = cv[x] * cv[j] % mod;
}

void dp(int x, int fa)
{
	f[x] = 0;
	int s = 0, t = 0;
	if((int)g[x].size()>1) s = fac[(int)g[x].size()-2] * cf[1] % mod * inv[(int)g[x].size()-1] % mod;
	for(auto j:g[x]) if(j!=fa) dp(j,x);
	for(auto j:g[x]) if(j!=fa)
	{
		int a = f[j];
		if(is[j]) f[j] = (-cf[j] - a) % mod;
		if(is[j]) ans = (ans + f[j] * cv[j] % mod * cf[1] % mod) % mod;
		if(is[j]) f[j] = -cf[j];
		int m = f[j] * cv[j] % mod;
		ans = (ans + s * t % mod * m % mod) % mod;
		t = (t + m) % mod;
		if(is[j]) f[j] = (-cf[j]) % mod;
		f[x] = (f[x] + f[j] * cf[x] % mod * cv[j] % mod * inv[(int)g[x].size()-1] % mod) % mod;
	}
	if((int)g[x].size()>1) f[x] = f[x] * fac[(int)g[x].size()-2] % mod;
	else f[x] = 0;
}

int Main()
{
	int n, k, i, a;
	scanf("%lld%lld", &n, &k);
	for(i=1;i<n;i++)
		scanf("%lld%lld", &u[i], &v[i]), g[u[i]].emplace_back(v[i]), g[v[i]].emplace_back(u[i]);
	dfs(1,0);
	for(i=1;i<n;i++) if(dep[u[i]]<dep[v[i]]) d[i] = v[i];else d[i] = u[i];
	for(i=1;i<=n;i++) is[i] = 0;
	for(i=1;i<=k;i++) scanf("%lld", &a), is[d[a]] = 1;
	ans = 0, dp(1,0);
	printf("%lld\n", (-ans+mod)%mod);
	for(i=1;i<=n;i++) g[i].clear();
	return 0;
}

signed main()
{
	int c, t, i;
	fac[0] = 1;for(i=1;i<=N-10;i++) fac[i] = fac[i-1] * i % mod;
	inv[N-10] = power(fac[N-10],mod-2);for(i=N-11;i>=0;i--) inv[i] = inv[i+1] * (i + 1) % mod;
	scanf("%lld%lld", &c, &t);
	while(t--) Main();
	return 0;
}
```
