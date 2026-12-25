题目大意：给定一棵 $n$ 个节点的树。定义 $p$ 为树的合法拓扑序，对每个 $1\le i\le n$ 求有多少拓扑序满足 $p_i=i$。

一棵树的拓扑序个数为 $\frac{n!}{\prod_{u}{siz_{u}}}$，记 $f_{u,i}$ 表示 $p_u=i$ 时 $u$ 子树外其他点的拓扑序方案数。加入 $u$ 子树拓扑序后的方案数为：

$$
f_{u,i}\times\binom{n-i}{siz_u-1}\times\frac{siz_u!}{\prod_{v\in sub(u)}{siz_v}}
$$

即 $n-siz_u$ 个点已经排好，$u$ 插在第 $i$ 个，要在之后 $n-siz_u+1-i$ 个点中间插入 $siz_u-1$ 个点，再乘上子树的拓扑序个数。（也就是说，在计算 $f_u$ 时，$u$ 并没有放好，记录第二维的目的是保证 $u$ 的祖先在 $u$ 之前，理解这个可能对理解后文有帮助）

转移沿树边从上到下：

$$
f_{v,i}=f_{v,i-1}+f_{u,i-1}\times\binom{n-siz_v-(i-1)}{siz_u-siz_v-1}\times\frac{(siz_u-siz_v)!}{\prod_{w\in sub(u)-sub(v)}{siz_w}}
$$

具体实现时要维护 $g_u=\prod_{v\in sub(u)}{siz_v}$，时间复杂度 $O(n^2)$。

这里的 DP 转移我看了很多题解都没说明白，我的理解是这样的：将 $v$ 放在第 $i$ 个的方案数，包含：

1. $u$ 放在第 $i-1$ 个之前的方案数，每种方案 $v$ 都可以放在第 $i$ 个。
2. 新增 $u$ 放在第 $i-1$ 个的方案数，类似地，这一部分的方案数为将 $siz_u-siz_v-1$ 个点插入 $u$ 之后的 $n-siz_u+1-(i-1)$ 个点。

$Code$

```cpp
#include<bits/stdc++.h>
#define N 5005
using namespace std;
#define int long long
const int M=998244353;
inline int fast_power(int a,int p){
	int res=1;
	while(p){
		if(p&1) res=res*a%M;
		p>>=1;
		a=a*a%M;
	}
	return res;
}
int siz[N],fac[N],inv[N],g[N],f[N][N],s[N][N];
int C(int n,int k){
	if(n<0||k<0||n<k) return 0;
	return fac[n]*inv[k]%M*inv[n-k]%M;
}
int n;
vector<int> G[N];
void dfs1(int u){
	siz[u]=1;
	g[u]=1;
	for(int v:G[u]){
		dfs1(v);
		g[u]=g[u]*g[v]%M;
		siz[u]+=siz[v];
	}
	g[u]=g[u]*siz[u]%M;
}
void dfs2(int u){
	int I=fast_power(g[u],M-2);
	for(int v:G[u]){
		int i=fast_power(siz[u]-siz[v],M-2);
		for(int j=1;j<=n-siz[v]+1;++j){
			f[v][j]=f[u][j-1]*C(n-siz[v]-(j-1),siz[u]-siz[v]-1)%M;
			f[v][j]=f[v][j]*fac[siz[u]-siz[v]]%M*I%M*g[v]%M*siz[u]%M*i%M;
			f[v][j]=(f[v][j]+f[v][j-1])%M;
		}
		dfs2(v);
	}
}
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	fac[0]=1;
	for(int i=1;i<=n;++i) fac[i]=fac[i-1]*i%M;
	inv[n]=fast_power(fac[n],M-2);
	for(int i=n;i;--i) inv[i-1]=inv[i]*i%M;
	for(int p,i=2;i<=n;++i){
		cin>>p;
		G[p].push_back(i);
	}
	dfs1(1);
	f[1][1]=1;
	dfs2(1);
	for(int i=1;i<=n;++i){
		int I=fast_power(g[i],M-2);
		int ans=f[i][i]*C(n-i,siz[i]-1)%M*fac[siz[i]]%M*I%M;
		cout<<ans<<" ";
	}
	return 0;
}
```

感谢你看完这篇题解，告诉你 [双倍经验](https://www.luogu.com.cn/problem/P10013)。
