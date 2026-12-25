[Problem Link](https://www.luogu.com.cn/problem/P10367)

**题目大意**

> 给定 $n$ 个点 $m$ 条边的无向图，节点初始有黑白两种颜色，对于一条两端点同色的边，可以同时翻转两端点颜色，求一共能得到多少种不同的节点颜色组合。
>
> 数据范围：$n\le 2\times 10^5,m\le 4\times 10^5$。

**思路分析**

从链的情况入手，我们发现如果 $a_{i-1}\ne a_{i+1}$，不妨设 $a_i=a_{i-1}$，那么操作 $(i-1,i),(i,i+1)$ 就能交换 $a_{i-1},a_{i+1}$。

因此我们能任意排列奇数位置的点和偶数位置的点，并且可以同时增加或减少两种位置上黑点的个数。

因此只要保证两种位置上黑点个数差相等，每种颜色序列都是可以的得到的。

不难将这个结论推广到连通二分图上。

对于一个奇环，我们发现根据上面的过程，可以任意排列整个环的颜色，因此对于一个有奇环的连通块，我们只要求黑点个数的奇偶性不变。

答案就是每个连通块答案的乘积。

时间复杂度 $\mathcal O(n+m)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=2e5+5,MOD=1e9+7;
ll ksm(ll a,ll b=MOD-2) { ll s=1; for(;b;a=a*a%MOD,b>>=1) if(b&1) s=s*a%MOD; return s; }
ll fac[MAXN],ifac[MAXN];
ll C(int x,int y) {
	if(x<0||y<0||y>x) return 0;
	return fac[x]*ifac[y]%MOD*ifac[x-y]%MOD;
}
int n,m,f[2],g[2],w[MAXN];
bool vis[MAXN],col[MAXN],flg;
vector <int> G[MAXN];
void dfs(int u,int c) {
	if(vis[u]) return flg&=(col[u]==c),void();
	vis[u]=true,col[u]=c,++f[c],g[c]+=w[u];
	for(int v:G[u]) dfs(v,c^1);
}
signed main() {
	scanf("%d%d",&n,&m);
	for(int i=ifac[0]=fac[0]=1;i<=n;++i) ifac[i]=ksm(fac[i]=fac[i-1]*i%MOD);
	for(int i=1;i<=n;++i) scanf("%d",&w[i]);
	for(int i=1,u,v;i<=m;++i) scanf("%d%d",&u,&v),G[u].push_back(v),G[v].push_back(u);
	ll ans=1;
	for(int u=1;u<=n;++u) if(!vis[u]) {
		f[0]=f[1]=g[0]=g[1]=0,flg=1,dfs(u,0);
		ll sum=0;
		if(flg) {
			for(int i=0;i<=f[1];++i) {
				sum=(sum+C(f[0],i+g[0]-g[1])*C(f[1],i))%MOD;
			}
		} else {
			int s=f[0]+f[1];
			for(int i=g[1]%2;i<=s;i+=2) {
				sum=(sum+C(s,i))%MOD;
			}
		}
		ans=ans*sum%MOD;
	}
	printf("%lld\n",ans);
	return 0;
}
```
