[Problem Link](https://www.luogu.com.cn/problem/P10591)

**题目大意**

> 给定 $m$ 张 $n$ 个点的无向图，求有多少个 $1\sim m$ 的子集满足将这些编号的图的边集异或起来，得到的图连通。
>
> 数据范围：$n\le10,m\le 60$。

**思路分析**

考虑容斥，钦定得到的图可以分成 $i$ 个连通块，设这样的方案数为 $g_i$，再设得到的图恰好有 $j$ 个连通块的方案数为 $f_j$。

那么我们能得到：
$$
g_i=\sum_{j\ge i}\begin{Bmatrix}j\\i\end{Bmatrix}f_j
$$
其中 $\begin{Bmatrix}j\\i\end{Bmatrix}$ 为第二类斯特林数，根据斯特林反演得到：
$$
f_j=\sum_{i\ge j}(-1)^{i-j}\begin{bmatrix}j\\i\end{bmatrix}g_i
$$
那么我们的答案就是 $f_1$，带入 $j=1$ 得到答案为 $\sum_{i}(-1)^{i-1}(i-1)!g_i$。

因此我们只要求出 $g_i$，考虑枚举最终的连通块形态，即枚举把 $1\sim n$ 划分成 $i$ 个集合的所有方案，对所有的 $i$，枚举量是贝尔数级别的。

对于每一种方案，就是要钦定集合之间的每条边都在偶数个图里出现过，如果把这些边看成 $01$ 位，我们求实要数异或和为 $0$ 的子集个数，可以线性基解决。

时间复杂度 $\mathcal O(\mathrm{Bell}(n)n^2m)$。

> 一些思考：我们注意到最终 $g_i$ 的容斥系数是 $(-1)^{i-1}(i-1)!$，这个系数在“集合不相等容斥”中似曾相识，他们之间是否有深层的关系？
>
> 事实上是有的，我们在“集合不相等容斥”里的系数实际上是：$i$ 个点的完全图，对于每一种连通边集 $E$，$(-1)^{|E|}$ 的和，我们考虑证明这个值等于 $(-1)^{i-1}(i-1)!$。
>
> 我们对 $E$ 连通边集的限制施加这个容斥，那么 $g_x$ 就是分成 $x$ 个点集后，选出的边集 $E$ 一定在每个点集内部连边，$(-1)^{|E|}$ 的和。
>
> 我们发现只要 $E$ 可选的边 $\ge 1$ 条，其贡献总是会正负抵消，因此 $g_x$ 只在 $x=i$ 时非零，且此时恰有 $g_x=1$，那么我们就得到了这个容斥系数就是 $(-1)^{i-1}(i-1)!$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int n,m,a[10],g[65][10][10];
ll X[65],fac[65],pw[65],ans=0;
struct bas {
	int cnt;
	ll b[65];
	void init() { cnt=0,memset(b,0,sizeof(b)); }
	void ins(ll x) {
		for(int i=45;~i;--i) if(x>>i&1) {
			if(!b[i]) return b[i]=x,++cnt,void();
			x^=b[i];
		}
	}
}	B;
void calc(int k) {
	B.init(),memset(X,0,sizeof(X));
	for(int i=0;i<n;++i) for(int j=i+1;j<n;++j) if(a[i]!=a[j]) {
		for(int o=0;o<m;++o) X[o]=X[o]<<1|g[o][i][j];
	}
	for(int o=0;o<m;++o) B.ins(X[o]);
	ans+=(k&1?1:-1)*fac[k-1]*pw[m-B.cnt];
}
void dfs(int i,int c) {
	if(i==n) return calc(c);
	for(a[i]=1;a[i]<=c+1;++a[i]) dfs(i+1,max(a[i],c));
}
signed main() {
	for(int i=fac[0]=pw[0]=1;i<64;++i) fac[i]=fac[i-1]*i,pw[i]=pw[i-1]*2;
	ios::sync_with_stdio(false);
	cin>>m;
	for(int o=0;o<m;++o) {
		string s; cin>>s;
		while(n*(n-1)/2!=(int)s.size()) ++n;
		for(int i=0,k=0;i<n;++i) for(int j=i+1;j<n;++j) g[o][i][j]=s[k++]-'0';
	}
	dfs(0,0);
	cout<<ans<<"\n";
	return 0;
}
```
