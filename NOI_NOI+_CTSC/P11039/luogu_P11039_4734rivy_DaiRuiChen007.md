[Problem Link](https://www.luogu.com.cn/problem/P11039)

**题目大意**

> 给定 $n$ 个点的有根树，和一个点集 $S$，求有多少有根树满足 $S$ 中任意两点的 $\mathrm{LCA}$ 标号都相同（两棵树根可以不同）。
>
> 数据范围：$n\le 10^6$。

**思路分析**

容易发现题目中的限制等价于 $S$ 的虚树在两棵树中形态不变。

先假定树根等于虚树的根。

求出虚树大小 $m$，那么枚举 $i$ 个点插入在虚树的边中，剩余的 $n-m-i$ 个点可以看成一些散点，要和一个大小为 $m+i$ 的块连成树，可以用 Prufer 序列直接算答案，因此答案为：
$$
\sum_{i=0}^{n-m} \binom{n-m}i(m-1)^{\overline i}(m+i)n^{n-m-i-1}
$$
注意到答案只和 $n,m$ 有关，和树的形态无关，可以简单求出 $m$。

如果树根不是虚树的根，那么相当于将新的根变成虚树根的父亲，即 $m\gets m+1$ 后重算答案即可。

时间复杂度 $\mathcal O(n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=1e6+5,MOD=998244353;
ll ksm(ll a,ll b=MOD-2) {
	ll ret=1;
	for(;b;a=a*a%MOD,b>>=1) if(b&1) ret=ret*a%MOD;
	return ret;
}
ll fac[MAXN],ifac[MAXN],pw[MAXN];
ll C(int x,int y) {
	if(x<0||y<0||y>x) return 0;
	return fac[x]*ifac[y]%MOD*ifac[x-y]%MOD;
}
ll calc(int n,int m) {
	ll ans=0;
	for(int i=0;i<=n-m;++i) {
		ans=(ans+fac[m+i-2]*ifac[m-2]%MOD*C(n-m,i)%MOD*(i<n-m?((m+i)*pw[n-m-i-1]%MOD):1))%MOD;
	}
	return ans;
}
vector <int> G[MAXN];
int n,m,cnt;
bool f[MAXN];
void dfs(int u) {
	bool ok=f[u];
	for(int v:G[u]) dfs(v),ok|=(f[u]&&f[v]),f[u]|=f[v];
	cnt+=ok;
}
signed main() {
	scanf("%d%d",&n,&m);
	for(int i=fac[0]=pw[0]=1;i<=n;++i) fac[i]=fac[i-1]*i%MOD,pw[i]=pw[i-1]*n%MOD;
	ifac[n]=ksm(fac[n]);
	for(int i=n;i;--i) ifac[i-1]=ifac[i]*i%MOD;
	for(int i=2,u;i<=n;++i) scanf("%d",&u),G[u].push_back(i);
	for(int i=1,x;i<=m;++i) scanf("%d",&x),f[x]=true;
	dfs(1);
	ll ans=calc(n,cnt);
	if(cnt<n) ans=(ans+(n-cnt)*calc(n,cnt+1))%MOD;
	printf("%lld\n",ans);
	return 0;
}
```
