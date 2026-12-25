首先由显然的 $\mathcal O(n^3)$ 树背包，枚举首都为根，设 $f_{u,i}$ 为 $u$ 子树中选出 $i$ 个次级城市的方案数。枚举儿子 $v$，倒着枚举 $i$，转移 $f_{u,i}\larr f_{u,i}+f_{u,i-j}f_{v,j}$，最后 $f_{u,1}\larr f_{u,1}+1$ 表示选 $u$。

考虑换根，枚举儿子 $v$，顺序枚举 $i$ 减去 $v$ 对 $u$ 的贡献，再把 $u$ 贡献给 $v$，最后撤销即可。

:::warning[一个具体实现的问题]
换根中，在将 $u$ 贡献给 $v$ 时，如果你这么写：
```cpp
f[u][1]++;
siz[v]+=siz[u];
for(int i=siz[v];~i;i--)
    for(int j=1;j<=siz[u]&&j<=i;j++)
        add(f[v][i],f[v][i-j]*f[u][j]);
```
会 TLE，要改成：
```cpp
f[u][1]++;
for(int i=siz[v];~i;i--)
    for(int j=1;j<=siz[u];j++)
        add(f[v][i+j],f[v][i]*f[u][j]);
siz[v]+=siz[u];
```
因为在第一份代码中 `siz[v]` 实质上是 $n$，`siz[u]` 实质上是 $n-siz_v$，`add` 执行了 $\sum_{i=1}^n\min(n-siz_v,i)$ 次。第二份代码中 `add` 执行了 $(n-siz_v)siz_v$ 次。

当 $siz_v$ 较小时，第一份代码是 $\mathcal O(n^2)$ 的，总时间复杂度 $\mathcal O(n^3)$。

而第二份：
$$
\begin{aligned}
{}&\sum(n-siz_v)siz_v\\
=&\sum n\cdot siz_v-\sum siz_v^2\\
<&\sum n\cdot siz_v\\
=&n\sum siz_v\\
=&n\sum dep_v\\
\le& n\cdot 36n\\
=& 36n^2
\end{aligned}
$$
其中 $36$ 是最大深度 $D$，时间复杂度 $\mathcal O(n^2D)$。
:::
:::success[Code]
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define pb push_back
#define eb emplace_back
#define mp make_pair
#define em emplace
#define ppb pop_back
#define fswap(a,b) ((a)^=(b)^=(a)^=(b))
using namespace std;
using ll= long long;
using ull= unsigned long long;
#ifndef ONLINE_JUDGE
template <typename tp>
void _debug(const tp& t) {cerr<<t<<'\n';}
template <typename tp,typename... args>
void _debug(const tp& t, const args&... rest) {cerr<<t<<' ';_debug(rest...);}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
bool M1;
constexpr int N=3005,H=N<<2,inf=1000000000,mod=1000000007;
constexpr ull mu=(__uint128_t(1)<<60)/mod;
inline int bar(ull x) {
    ull r=x-ull(((__uint128_t)x*mu)>>60)*mod;
    return r>=mod?r-mod:r;
}
inline void add(int& x,int y) {
	(x+=y)>=mod&&(x-=mod);
}
inline void sub(int& x,int y) {
	(x+=mod-y)>=mod&&(x-=mod);
}
vector<int> g[N];
int n,siz[N],f[N][N];
inline void dfs(int u,int p) {
	siz[u]=1;
	f[u][0]=1;
	for(int& v: g[u]) if(v^p) {
		dfs(v,u);
		f[v][1]++;
		siz[u]+=siz[v];
		for(int i=siz[u];~i;i--)
			for(int j=1;j<=siz[v]&&j<=i;j++)
				f[u][i]=bar(f[u][i]+1ll*f[u][i-j]*f[v][j]);
	}
}
int ans[N];
inline void dfs2(int u,int p) {
	for(int i=1;i<=n;i++)
		add(ans[i],f[u][i-1]);
	for(int& v: g[u]) if(v^p) {
		siz[u]-=siz[v];
		for(int i=0;i<=siz[u];i++)
			for(int j=min(siz[v],i);j>=1;j--)
				sub(f[u][i],bar(1ull*f[u][i-j]*f[v][j]));
		f[v][1]--;
		
		f[u][1]++;
		for(int i=siz[v];~i;i--)
			for(int j=1;j<=siz[u];j++)
				add(f[v][i+j],bar(1ull*f[v][i]*f[u][j]));
		siz[v]+=siz[u];
		
		dfs2(v,u);
		
		siz[v]-=siz[u];
		for(int i=0;i<=siz[v];i++)
			for(int j=siz[u];j>=1;j--)
				sub(f[v][i+j],bar(1ull*f[v][i]*f[u][j]));
		f[u][1]--;
		
		f[v][1]++;
		for(int i=siz[u];~i;i--)
			for(int j=1;j<=siz[v]&&j<=i;j++)
				add(f[u][i],bar(1ull*f[u][i-j]*f[v][j]));
		siz[u]+=siz[v];
	}
}
inline void meow() {
	cin>>n;
	for(int u,v,i=1;i<n;i++) cin>>u>>v,g[u].pb(v),g[v].pb(u);
	dfs(1,0);
	dfs2(1,0);
	for(int i=1;i<=n;i++)
		cout<<ans[i]<<' ';
}
bool M2;
int main() {
	cin.tie(nullptr)->sync_with_stdio(false),cout.tie(nullptr);
	int TwT=1;
//	cin>>TwT;
	while(TwT--) meow();
	cerr<<"\nTime = "<<(signed)(1000*clock()/CLOCKS_PER_SEC)
		<<"ms\nMemory = "<<(signed)((&M1-&M2)/1024/1024)<<"MB";
	return 0;
}
```
:::
