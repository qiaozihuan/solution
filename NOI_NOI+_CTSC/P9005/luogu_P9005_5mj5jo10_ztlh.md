## Solution

先考虑 $n=1$ 情况，此时共有 $a_1$ 个结点，两两之间均有边，即 $K_{a_1}$（$a_1$ 阶完全图）。由 Caylay （凯莱）公式知答案为 $a_1^{a_1-2}$。

再看 $n \ge 2$。每个结点可用一个 $n$ 元组表示，两个结点之间有边当且仅当它们的 $n$ 元组恰有一维不同。这表明题面中的图等价于 $K_{a_1} \times K_{a_2} \times ... \times K_{a_n}$，其中 $A \times B$ 表示无向图 $A$ 和 $B$ 的 Cartesian （笛卡尔）积。

> 笛卡尔积的定义：
> 
> 设图 $G_1(V_1,E_1)$，$G_2(V_2,E_2)$，则定义 $G_1$ 和 $G_2$ 的 Cartesian 积为 $G(V,E)$，其中
> 
> $V = \{ (u,v) | u \in V_1,v \in V_2 \}$
>
> $E = \{ ((u_1,v),(u_2,v)) | (u_1,u_2) \in E_1,v \in V_2 \} \cup \{ ((u,v_1),(u,v_2)) | u \in V_1,(v_1,v_2) \in E_2 \}$

由 [1] 中结论（Page 16），对于图 $A$ 和 $B$，其 Cartesian 积的 Laplacian （拉普拉斯）矩阵（即度数矩阵减去邻接矩阵）的特征值为 $A$ 的任一特征值与 $B$ 的任一特征值之和。

设 $K_{a_i}$ 的特征值为 $\lambda_{i,1},\lambda_{i,2},...,\lambda_{i,a_i}$。由矩阵树定理，$n$ 个图 Cartesian 积的生成树个数为

$$\frac{\prod_{p_1,p_2,..,p_n} \sum_{i=1}^{n} \lambda_{i,p_i}}{\prod_{i=1}^{n} a_i}$$

其中 $p_i \in \{1,2,...,a_i\}$ 且 $\lambda_{i,p_i}$ 不全为 $0$。

（所有 $\sum \lambda_{i,p_i}$ 再加上 $0$ 即为 $K_{a_1} \times ... \times K_{a_n}$ 的 Laplacian 矩阵的 $\prod a_i$ 个特征值）

由 Laplacian 矩阵的定义（度数矩阵减去邻接矩阵）不难算出 $K_t$ 的 Laplacian 矩阵的特征值为一个 $0$ 和 $t-1$ 个 $t$。因此代入上式并适当更改形式得到

$$\frac{\prod_{S\in\{1,2,...,n\}}(\sum_{i\in S} a_i)^{\prod_{i\in S} (a_i-1)}}{\prod_{i=1}^{n} a_i}$$

类似背包问题求出 $1 \sim n \times \max_{i=1}^{n} a_i$ 中每个值的幂次再计算即可。

注意幂次对 $998244353-1$ 取模，且有边界条件 $dp_0=1$。

时间复杂度 $\mathcal{O}(n^2\max a_i)$，可以通过。

参考文献：

[[1]](https://rusunoi.github.io/books/National-Team-Thesis/2021.pdf) 潘佳奇，浅谈线性代数与图论的关系，IOI 2021 中国国家集训队论文

[[2]](https://www.cnblogs.com/xiaoziyao/p/17091130.html) xiaoziyao，2023-2-4 #33 昨天被匆匆地裁切 与前日白昼梦拼贴，博客园

## Code

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 105
#define M 998244353
using namespace std;
int n;
ll a[N];
ll maxa=0;
ll dp[N*5000];
ll ans=1;
inline ll qpow(ll d,ll c){
	ll res=1;
	while(c){
		if(c&1) res=res*d%M;
		d=d*d%M;
		c>>=1;
	}
	return res;
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
		maxa=max(maxa,a[i]);
	}
	dp[0]=1;
	for(int i=1;i<=n;i++)
		for(int j=n*maxa;j>=a[i];j--)
			dp[j]=(dp[j]+dp[j-a[i]]*(a[i]-1)%(M-1))%(M-1);
	for(int i=1;i<=n*maxa;i++) ans=ans*qpow(i,dp[i])%M;
	for(int i=1;i<=n;i++) ans=ans*qpow(a[i],M-2)%M;
	printf("%lld\n",ans);
	return 0;
}
```
