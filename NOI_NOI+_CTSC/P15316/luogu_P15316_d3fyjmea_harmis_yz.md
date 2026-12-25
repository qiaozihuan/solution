## 分析

记 $W(l,r) = \sum\limits_{l \le L \le R \le r}^{} w_{L,R}$。

从小到大枚举 $v$，记 $b_i = [a_i \ge v]$。设 $b$ 中 $1$ 构成的连续段为 $[l_1,r_1],[l_2,r_2],\dots,[l_k,r_k]$。贡献 $g(v) = \sum\limits_{i=1}^{k}W(l_i,r_i)$。

那么 $f(a) = \sum\limits_{v=1}^{+\infin}g(v)$。

把某个 $v$ 贡献的一个由 $1$ 构成的连续段 $[l,r]$ 看成消耗 $r - l + 1$ 的代价获得 $W(l,r)$ 的贡献。

贡献可以直接写成 $\sum\limits_{1\le l\le r \le n}^{}W(l,r)\cdot c(l,r)$，其中 $\sum\limits_{1\le l \le r\le n}^{}c(l,r) = x$。因为 $w_{l,r}\ge 1$，所以对于 $a < b < c < d$，有 $W(b,c)+W(a,d)  > W(a,c) + W(b,d)$，最优解一定不会出现相交的情况。

记 $v_i = \max\limits_{r-l+1=i}^{}W(l,r)$。问题变成给定 $v_{1\sim n}$，对于所有满足 $\sum\limits_{i=1}^{n}c_i = x$ 的非负整数数组 $c$，求 $\sum\limits_{i=1}^{n}c_i\cdot v_i$ 的最大值。

这个是简单的，先选性价比最大的那个，在背包剩余体积不超过 $n^2$ 时再跑完全背包就行了。

时间复杂度 $O(tn^3)$。

## 代码

```cpp
const int N = 55;
int n, x;
int w[N][N], W[N][N], v[N];
int f[N * N];

il void solve(){ 
	n = rd, x = rd;
	U(i, 1, n) v[i] = 0;
	U(i, 1, n) U(j, i, n) w[i][j] = rd;
	D(l, n, 1) U(r, l, n){
		W[l][r] = W[l + 1][r] + W[l][r - 1] - W[l + 1][r - 1] + w[l][r];
		v[r - l + 1] = max(v[r - l + 1], W[l][r]);
	}
	int mx = 1;
	U(i, 2, n) if(i * v[mx] < mx * v[i]) mx = i;
	int delta = 0;
	int k = max(0ll, (x - n * n) / mx);
	delta = k * v[mx];
	x -= k * mx;
	while(x > n * n) delta += v[mx], x -= mx;
	U(i, 0, n * n) f[i] = 0;
	U(i, 1, n) U(j, i, n * n) f[j] = max(f[j], f[j - i] + v[i]);
	cout << delta + f[x] << "\n";
	return ;
}
```
