## 分析

从 $1$ 到 $n$ 加点，那么每次加的一定是叶子。

任意时刻对于每个点 $u$，有 $3$ 中状态：

1. $u$ 是叶子。
2. $u$ 不是叶子，且 $u$ 的重儿子被加入过了。
3. $u$ 不是叶子，且 $u$ 的重儿子没被加入过。

发现状态 $1,2$ 本质是等价的，则分成 $2$ 种状态：

1. 后续的叶子不作为 $u$ 的儿子。
2. 后续的叶子有至少一个作为 $u$ 的儿子。

$\prod\limits_{i=1}^{k}(|s_i|+\sum\limits_{x\in s_i}^{}val_x)$ 等价于令 $v_x =val_x+1$ 后，从每条链中选一个点后求 $v_x$ 的乘积之和。

那么定义状态函数 $f_{i,j,k}$ 为加入点 $1\sim i$ 后，有 $j$ 个状态为 $2$ 的点，$i-j$ 个状态为 $1$ 的点，$k$ 条重链还没选点的贡献和。

加入点 $i$，分类讨论：

1. $i$ 的父亲的重儿子是 $i$。此时父亲状态由 $2$ 变成 $1$。$i$ 的状态可以是 $1$ 或 $2$。
   $$
   f_{i,j-1,k}\gets f_{i-1,j,k}\times (j-k)\\
   f_{i,j-1,k-1}\gets f_{i-1,j,k}\times k\times v_i\\
   f_{i,j-1+1,k}\gets f_{i-1,j,k}\times (j-k)\\
   f_{i,j-1+1,k-1}\gets f_{i-1,j,k}\times k\times v_i\\
   f_{i,j-1+1,k}\gets f_{i-1,j,k}\times k
   $$

2. $i$ 的父亲的重儿子不是 $i$。此时父亲状态仍然是 $2$。$i$ 的状态可以是 $1$ 或 $2$。
   $$
   f_{i,j,k}\gets f_{i-1,j,k}\times j\times v_i\\
   f_{i,j+1,k}\gets f_{i-1,j,k}\times j\times v_i\\
   f_{i,j+1,k+1}\gets f_{i-1,j,k}\times j
   $$

初始化 $f_{1,1,0}=v_1,f_{1,1,1}=1$。答案为 $f_{n,0,0}$。

## 代码

```cpp
const int N = 505, mod = 998244353;
int n, val[N];
int f[2][N][N];

il void add(int &x, int y){ x = (x + y) % mod; }

il void solve(){ 
	n = rd;
	U(i, 1, n) val[i] = (rd + 1) % mod;
	int I = 0;
	f[I][1][0] = val[1], f[I][1][1] = 1;
	U(i, 2, n){
		I ^= 1;
		U(j, 0, n) U(k, 0, n) f[I][j][k] = 0;
		U(j, 0, n) U(k, 0, n) if(f[I ^ 1][j][k]){
			int f0 = f[I ^ 1][j][k];
			if(j) add(f[I][j - 1][k], f0 * (j - k) % mod);
			if(j && k) add(f[I][j - 1][k - 1], f0 * k % mod * val[i] % mod);
			add(f[I][j][k], f0 * (j + j * val[i] % mod) % mod);
			if(k) add(f[I][j][k - 1], f0 * k % mod * val[i] % mod);
			add(f[I][j + 1][k], f0 * j % mod * val[i] % mod);
			add(f[I][j + 1][k + 1], f0 * j % mod);
		}
	}
	cout << f[I][0][0];
	return ;
}
```
