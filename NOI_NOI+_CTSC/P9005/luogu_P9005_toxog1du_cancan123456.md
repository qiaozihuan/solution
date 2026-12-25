关于第一篇题解：

![](https://cdn.luogu.com.cn/upload/image_hosting/slgtm97e.png)

定义矩阵 $M$ 的特征多项式为 $\det(xI-M)$，其中 $I$ 为单位矩阵，定义 $M$ 的特征值为其特征多项式所有的根（包含重根）。若 $x$ 满足 $\det(xI-M)=0$，则证明 $xI-M$ 的零空间中存在非零向量 $\bf v$，满足 $(xI-M)\mathbf v=0$，此时 $M\mathbf v=x\bf v$，称 $\mathbf v$ 为 $M$ 的特征向量，与特征值 $x$ 对应。一个特征值可能对应多个特征向量。

我们熟悉的 Matrix-Tree 定理的无向图形式有另一种写法。设 $G$ 为简单无向图，$D(G)$ 为其度数矩阵，$A(G)$ 为其邻接矩阵，$L(G)=D(G)-A(G)$ 为其拉普拉斯矩阵，令 $\lambda_1\ge\lambda_2\ge\cdots\ge\lambda_n$ 为 $L(G)$ 的特征值，则有：

1. $\lambda_n=0$
2. $\dfrac1n\prod_{k=1}^{n-1}\lambda_k$ 为 $G$ 的生成树数量。

证明。记 $L=L(G)$。由于矩阵 $L$ 是实对称矩阵，其所有特征值均为实数。由于矩阵 $L$ 的行列式为 $0$，其必有特征值为 $0$，且该特征值对应特征向量 $(1,1,\dots,1)^T$。

设向量 $\mathbf x=(x_1,x_2,\dots,x_n)$，容易验证二次型

$$\begin{aligned}\mathbf xL\mathbf x^T&=\sum_{i,j}a_{ij}x_ix_j\\&=\sum_{i\ne j}a_{ij}x_ix_j+\sum_ia_{ii}x_i^2\\&=\sum_{i\ne j}a_{ij}x_ix_j-\sum_{i\ne j}a_{ij}x_i^2\\&=\sum_{i\ne j}a_{ij}(x_ix_j-x_i^2)\\&=\sum_{i<j}a_{ij}(2x_ix_j-x_i^2-x_j^2)\\&=-\sum_{i<j}a_{ij}(x_i-x_j)^2\\&\ge0\end{aligned}$$

最后一行是因为 $a_{ij}<0(i\ne j)$，故矩阵 $L$ 半正定，其特征值均为非负数。

考虑矩阵 $L$ 的特征值分解：

$$L=U\Lambda U^T$$

其中 $U$ 每列都是一个特征向量，$\Lambda$ 为对角矩阵 $\operatorname{diag}(\lambda_1,\lambda_2,\dots,\lambda_n)$，由于 $L$ 是实对称矩阵，不妨设 $U$ 正交，即 $UU^T=I$，则 $U$ 的最后一列为向量 $\dfrac1{\sqrt n}(1,1,\dots,1)^T$。

设 $L,U,\Lambda$ 删去最后一行与最后一列后变为 $\tilde L,\tilde U,\tilde\Lambda$，由于 $\lambda_n=0$，有

$$\tilde L=\tilde U\tilde\Lambda\tilde U^T$$

故图 $G$ 的生成树个数

$$\begin{aligned}\det(\tilde L)&=\det(\tilde U)\det(\tilde\Lambda)\det(\tilde U^T)\\&=\det(\tilde U)\det(\tilde U^T)\prod_{k=1}^{n-1}\lambda_k\\&=\det(\tilde U)^2\prod_{k=1}^{n-1}\lambda_k\end{aligned}$$

注意到 $\det(\tilde U)$ 是元素 $U_{nn}$ 的代数余子式，由于正交矩阵的每一个元素等于它的代数余子式，我们得到

$$\det(\tilde U)^2=U_{nn}^2=\frac1n$$

故图 $G$ 的生成树数量

$$\det(\tilde L)=\frac1n\prod_{k=1}^{n-1}\lambda_k$$

证毕。

接下来分析题目中图的结构，定义图 $G_1=(V_1,E_1),G_2=(V_2,E_2)$ 的笛卡尔积 $G_1\square G_2=(V,E)$ 为：

1. $V=V_1\times V_2$
2. $u=(u_1,v_1),v=(u_2,v_2)$ 相邻当且仅当 $u_1=u_2\land(v_1,v_2)\in E_2$ 或 $v_1=v_2\land(u_1,u_2)\in E_1$

容易验证该运算结合。则题目中的图同构于 $K_{a_1}\square K_{a_2}\square\cdots\square K_{a_n}$，其中 $K_n$ 为大小为 $n$ 的完全图。

$K_n$ 的拉普拉斯矩阵为

$$L=\begin{bmatrix}n-1&-1&-1&\cdots&-1\\-1&n-1&-1&\cdots&-1\\-1&-1&n-1&\cdots&-1\\\vdots&\vdots&\vdots&\ddots&\vdots\\-1&-1&-1&\cdots&n-1\end{bmatrix}$$

由于 $K_n$ 连通，其只有一个零特征值。考察所有与 $(1,1,\dots,1)^T$ 正交的向量 $\bf v$，即 $\sum_{i=1}^n\mathbf v_i=0$，有

$$(L\mathbf v)_i=\sum_{j=1}^nL_{ij}\mathbf v_j=n\mathbf v_i-\sum_{j=1}^n\mathbf v_j=n\mathbf v_j$$

故 $\mathbf v$ 是 $L$ 的一个特征向量，容易看出这些特征向量都具有特征值 $n$，故 $L$ 共有两类特征值：$0$ 与 $n$，其特征多项式为 $x(x-n)^{n-1}$。

为了研究 $G_1\square G_2$ 的拉普拉斯矩阵，我们需要如下定义，设有 $n\times m$ 矩阵 $M$ 与 $p\times q$ 矩阵 $N$，则 $M\otimes N$ 定义为

$$\begin{bmatrix}M_{11}N&M_{12}N&\cdots&M_{1m}N\\M_{21}N&M_{22}N&\cdots&M_{2m}N\\\vdots&\vdots&\ddots&\vdots\\M_{n1}N&M_{n2}N&\cdots&M_{nm}N\end{bmatrix}$$

设 $G_1,G_2$ 的拉普拉斯矩阵的特征多项式分别为 $\{\lambda_i\},\{\mu_j\}$，则 $\forall i,j:\lambda_i+\mu_j$ 是 $G_1\square G_2$ 的拉普拉斯矩阵的特征值。

证明。设 $L_1=L(G_1),L_2=L(G_2),L=L(G_1\square G_2),n_1=|G_1|,n_2=|G_2|$，容易验证

$$L=L_1\otimes I_{n_2}+I_{n_1}\otimes L_2$$

设 $\bf v,w$ 满足 $L_1\mathbf v=\lambda\mathbf v,L_2\mathbf w=\mu\bf w$，则

$$\begin{aligned}L(\mathbf{v\otimes w})&=(L_1\otimes I_{n_2})(\mathbf{v\otimes w})+(I_{n_1}\otimes L_2)(\mathbf{v\otimes w})\\&=(L_1\mathbf v)\otimes\mathbf w+\mathbf v\otimes(L_2\mathbf w)\\&=\lambda\mathbf{v\otimes w}+\mu\mathbf{v\otimes w}\\&=(\lambda+\mu)(\mathbf{v\otimes w})\end{aligned}$$

故 $\bf v\otimes w$ 为 $L$ 的特征向量，$\lambda+\mu$ 为 $L$ 的特征值。由于 $\lambda+\mu$ 一共有 $n_1n_2$ 个，则所有 $\lambda+\mu$ 构成了 $L$ 的所有特征值。

回到原题，我们已经刻画了 $K_{a_1}\square K_{a_2}\square\cdots\square K_{a_n}$ 的特征值，即多项式

$$\prod_{i=1}^n\Big[1+(a_i-1)x^{a_i}\Big]$$

的系数。令上式等于 $\sum_kf_kx^k$，则存在 $f_k$ 个特征值 $k$，则答案为

$$\frac1{\prod_ka_k}\prod_{k>0}k^{f_k}$$

只需计算 $f_k\mod 998244352$ 即可。以下代码使用 $O(n\sum a_i)$ 的暴力 DP 进行计算。可以使用分治 NTT 进行优化但并无必要。

```cpp
#include <cstdio>
using namespace std;
typedef long long ll;
const int N = 105, V = 5005;
const ll mod = 998244353;
int a[N];
ll qpow(ll a, ll b) {
	ll ans = 1;
	while (b > 0) {
		if (b % 2 == 1) {
			(ans *= a) %= mod;
		}
		(a *= a) %= mod;
		b /= 2;
	}
	return ans;
}
ll f[N * V];
int main() {
	int n;
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) {
		scanf("%d", &a[i]);
	}
	int c = 0;
	f[0] = 1;
	for (int i = 1; i <= n; i++) {
		for (int j = c; j >= 0; j--) {
			(f[j + a[i]] += f[j] * (a[i] - 1)) %= (mod - 1);
		}
		c += a[i];
	}
	ll ans = 1;
	for (int i = 1; i <= c; i++) {
		(ans *= qpow(i, f[i])) %= mod;
	}
	for (int i = 1; i <= n; i++) {
		(ans *= qpow(a[i], mod - 2)) %= mod;
	}
	printf("%lld\n", ans);
	return 0;
}
```
