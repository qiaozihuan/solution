### 题目传送门

[P3647](https://www.luogu.com.cn/problem/P3647)

### 题意

对于一颗树，每条边有一个权值，选出满足两种类型的边集使其边权和最大。

### 分析

可以发现，所有的边均满足两种类型。

![](https://cdn.luogu.com.cn/upload/image_hosting/hp0b7m94.png)

对于 root-2-3 和 root-2-4 我们称其为“祖孙型”。

对于 2-3-4 我们称其为“兄弟型”。

同时维护“祖孙型”和“兄弟型”很难受，于是就要转化。

可以发现，在以 2 或 4 为根时，本来是“兄弟型”的 2-3-4 就转化成了祖孙型。

所以我们只需要在不同的根维护“祖孙型”即可。

定义状态 $dp_{i,0/1}$ 表示以 $i$ 为根的最大合法边权和，其中 1 表示 $i$ 是“祖孙型”的中心节点，0 表示 $i$ 不是“祖孙型”的中心节点。

有状态转移方程：

$dp_{i,0} \leftarrow \sum_{j \in \operatorname{son}(i)}{\max(dp_{j,0},dp_{j,1} + \operatorname{w}(i,j))}$

$dp_{i,1} \leftarrow \max_{k\in \operatorname{son}(i)}\{\sum_{j \in \operatorname{son}(i)(j \neq k)}({\max(dp_{j,0},dp_{j,1} + \operatorname{w}(i,j))}) + dp_{k,0} + \operatorname{w}(i,k) \}$

但这样会被菊花图给卡爆，于是我们用 $dp_{i,0}$ 表示 $dp_{i,1}$，有：

$dp_{i,1} \leftarrow dp_{i,0} + \max_{j \in \operatorname{son}(i)}\{dp_{j,0} + \operatorname{w}(i,j) - \max(dp_{j,0},dp_{j,1} + \operatorname{w}(i,j))\}$

最后的答案就是 $\max\{dp_{i,0}\}$。


这样，对每个根做一次 DP 是 $O(n)$ 的，总复杂度 $O(n^2)$。

### 优化

可以发现，在多次 DP 的过程中信息有极大地浪费，于是考虑换根 DP。

考虑把根从 $i$ 换到 $j$。

两步走：

1. 把 $i$ 的 DP 值撤销 $j$ 的贡献

1. $i$ 转移到 $j$

为了撤销贡献，我们需要对于每个 $i$ 维护 $\max(dp_{j,0},dp_{j,1} + \operatorname{w}(i,j))$ 的最大值和次大值。

注意，我们在换根的过程中也要实时更新这个最大值和次大值，为了方便，我把它包装成了一个结构体。

```cpp
struct node
{
	ll F,S;
	node() {F = S = -4e18;}
	inline void insert(ll x)
	{
		if(x > F) S = F,F = x;
		else if(x > S) S = x;
	}
};
```

这是换根的部分：

```cpp
ll tp0 = f[u][0] - max(dp[v][1] + w,dp[v][0]),tp1;
if(dp[v][0] + w - max(dp[v][1] + w,dp[v][0]) == mx[u].F) tp1 = tp0 + mx[u].S;
else tp1 = tp0 + mx[u].F;
f[v][0] = dp[v][0] + max(tp1 + w,tp0);
mx[v].insert(tp0 + w - max(tp1 + w,tp0));
f[v][1] = f[v][0] + mx[v].F;
solve(v,u);
```
其中 $tp0$ 和 $tp1$ 是 $i$ 的 DP 值撤销 $j$ 的贡献后的结果，$f$ 是换根后的 DP 值。

### AC 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
template<typename T>inline void read(register T &x)
{
	register T p = 1;
	x = 0;
	char c = getchar();
	while(c < '0'||c > '9')
	{
		if(c == '-') p = -p;
		c = getchar();
	}
	while('0' <= c&&c <= '9')
	{
		x = (x<<3)+(x<<1)+(c^48);
		c = getchar();
	}
	x *= p;
}
template<typename T>inline void write(register T x)
{
	if(x < 0) putchar('-'),x = -x;
	if(x > 9) write(x/10);
	putchar(x%10+48);
}
#define D(i,a,b) for(register int i=a;i>=b;--i)
#define F(i,a,b) for(register int i=a;i<=b;++i)
#define ll long long
#define pii pair<int,int>
#define N 200010
int head[N],nxt[N<<1],to[N<<1],val[N<<1],cnt = 0;
inline void add(int u,int v,int w)
{
	nxt[++cnt] = head[u];
	head[u] = cnt;
	to[cnt] = v;
	val[cnt] = w;
}
ll f[N][2],dp[N][2],ans = 0;  
int n;
struct node
{
	ll F,S;
	node() {F = S = -4e18;}
	inline void insert(ll x)
	{
		if(x > F) S = F,F = x;
		else if(x > S) S = x;
	}
}mx[N];
void dfs(int u,int fa)
{
	dp[u][0] = 0;
	for(register int i = head[u];i;i = nxt[i])
	{
		int v = to[i],w = val[i];
		if(v == fa) continue;
		dfs(v,u);
		dp[u][0] += max(dp[v][1] + w,dp[v][0]); 
		mx[u].insert(dp[v][0] + w - max(dp[v][1] + w,dp[v][0]));
	}
	dp[u][1] = dp[u][0] + mx[u].F;
}
void solve(int u,int fa)
{
	for(register int i = head[u];i;i = nxt[i])
	{
		int v = to[i],w = val[i];
		if(v == fa) continue;
		ll tp0 = f[u][0] - max(dp[v][1] + w,dp[v][0]),tp1;
		if(dp[v][0] + w - max(dp[v][1] + w,dp[v][0]) == mx[u].F) tp1 = tp0 + mx[u].S;
		else tp1 = tp0 + mx[u].F;
		f[v][0] = dp[v][0] + max(tp1 + w,tp0);
		mx[v].insert(tp0 + w - max(tp1 + w,tp0));
		f[v][1] = f[v][0] + mx[v].F;
		solve(v,u);
	}
}
int main()
{
	read(n);
	F(i,1,n-1)
	{
		int u,v,w;
		read(u),read(v),read(w);
		add(u,v,w);
		add(v,u,w);
	} 
	dfs(1,0);
	f[1][0] = dp[1][0];
	f[1][1] = dp[1][1];
	solve(1,0);
	F(i,1,n) ans = max(ans,f[i][0]);
	write(ans);
	return 0;
}
```

### 总结

这题主要考点是对树模型的转化和换根 DP 的套路。
