定义 $n$ 的拆分数为满足 $x_1\le x_2\le \dots\le x_k$ 且 $\sum\limits_{i=1}^kx_i=n$ 的正整数序列个数。显然这个定义又等价于求满足 $\sum\limits_{i=1}^na_ii=n$ 的非负整数序列个数，因为显然 $x_k\le n$，所以 $x$ 与序列 $a$ 构成双射（$a$ 是 $x$ 的桶）。

P6189 告诉我们，$1-n$ 的拆分数可以在 $O(n\sqrt n)$ 的复杂度内求出。

具体来说，考虑如下两种 dp 方式：

- 令 $f_{i,j}$ 代表目前填的所有 $x_k\le i$，和为 $j$ 的方案数，转移为 $f_{i,j}=f_{i-1,j}+f_{i,j-i}$。不难发现这个转移和第二定义直接对应，就是 $1-n$ 的完全背包。
- 用全局加一、插入 $1$ 两种操作刻画序列 $x$ 的生成。令 $g_{i,j}$ 代表填了 $i$ 个数，和为 $j$ 的方案数，转移为 $g_{i,j}=g_{i-1,j-1}+g_{i,j-i}$。代表着两种生成操作。

考虑设阈值 $B$。对于序列 $x_i< B$ 的部分，用第一种 dp；对于序列 $x_i\ge B$ 的部分，用第二种 dp。不妨将序列 $x_i\ge B$ 的生成操作改为全局加一、插入 $B$，这样 $g_{i,j}$ 的转移变为 $g_{i,j}=g_{i-1,j-B}+g_{i,j-i}$，代表着填了 $i$ 个数和为 $j$ 且都满足 $\ge B$ 的方案数。

注意到此时第一种 dp 的复杂度为 $O(nB)$（因为填的数 $<B$ ），第二种 dp 的复杂度为 $O(\frac{n^2}{B})$（因为 $\frac{n}{B}$ 个 $\ge B$ 的数就可以填满）。取 $B=O(\sqrt n)$ 即可平衡复杂度至 $O(n\sqrt n)$。

最终计算 $n$ 的拆分数时，只需枚举序列 $<B$ 部分的和 $i$，贡献为 $f_{B-1,i}\sum g_{*,n-i}$。

貌似求 $1-n$ 的拆分数需要计算 $f$ 与 $\sum g_{*,j}$ 的卷积，需要 NTT？

实则不需要。可以先计算出 $g_{i,j}$ 的值后直接赋值 $f_{0,j}=\sum g_{*,i}$，并带着这个赋值跑一遍第一种 dp，此时 $f$ 数组对应的就是 $1-n$ 的拆分数。此时 $f_{i,j}$ 代表已经考虑完了 $\ge B$ 的数，现在回过头来填的 $<B$ 的数都 $\le i$，这部分数和为 $j$。可以感性的理解成通过带进去 $\sum g_{*,j}$ 的值跑一遍完全背包实现了隐性的卷积。

现在来考虑本题。

直接正着做的话显然需要同时记录 $i,a_i,\sum\limits_{j=1}^ia_j$，没有前途。不妨横过来考虑，将 $a_i$ 的条形图横过来切片，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/3kpfi9x4.png)

对着 $c_i$ 序列做就可以解决掉单调不降的限制。$c_i$ 增加 $1$ 相当于切片变宽一格，总和增加 $n-i+1$，权值增加 $b$ 的一段后缀和。

因此问题转换成有 $n$ 种物品，每种物品的重量为 $n-i+1$，价值为 $\sum\limits_{j=i}^nb_j$，无限取，求满足总重量为 $m$ 的所有方案下价值和的和。这是一个裸的完全背包，直接做是 $O(nm)$ 的。

考虑拆贡献。钦定第 $n-x+1$ 种物品恰选了 $i$ 个，方案数为该种物品至少选了 $i$ 个减去至少选 $i+1$ 个的方案。不难发现至少选 $i$ 个该种物品的方案就是求满足 $\sum\limits_{j=1}^n c_jj=m-ix$ 的 $c$ 序列个数。当 $m-ix\le n$ 时我们知道答案就是 $m-ix$ 的拆分数，然而 $m-ix$ 会大于 $n$，此时分拆数的方案中就会包含那些选了 $>n$ 的数的方案。怎么办？注意到 $m-n$ 很小，直接枚举 $[n+1,m]$，对每种数做退背包撤回方案即可。复杂度 $O((m-n)^2+m\log n+m\sqrt m)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=110005;
const int B=340;
const int mod=1e9+7;
int n,m,ans;
int f[N],g[B+5][N];
int b[N],val[N];
void init(){
	f[0]=g[0][0]=1;
	for(int i=1;i<=B;i++){
		for(int j=0;j<=m;j++){
			if(j>=B) g[i][j]=(g[i][j]+g[i-1][j-B])%mod;
			if(j>=i) g[i][j]=(g[i][j]+g[i][j-i])%mod;
			f[j]=(f[j]+g[i][j])%mod;
		}
	}
	for(int i=1;i<B;i++) for(int j=i;j<=m;j++) f[j]=(f[j]+f[j-i])%mod;
	for(int i=m;i>=n+1;i--) for(int j=m;j>=i;j--) f[j]=(f[j]-f[j-i]+mod)%mod;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>m;
	init();
	for(int i=1;i<=n;i++) cin>>b[i];
	for(int i=n;i>=1;i--) val[i]=(val[i+1]+b[i])%mod;
	for(int i=1;i<=n;i++) for(int j=1;j<=m/i;j++) ans=(ans+1ll*val[n-i+1]*f[m-i*j]%mod)%mod;
	cout<<ans;
	return 0;
}
```
