## 分析

钦定一个子序列匹配策略，使得它和所有本质不同子序列双射。

对于已知子序列 $p_{1\sim k}$，记 $pos_i$ 为 $p_i$ 在 $a$ 中匹配的位置，那么 $pos_{i+1}$ 选择 $[pos_i+1,n]$ 中第一个 $a_j = p_{i+1}$ 的 $j$ 即可。

记 $pre_i$ 为 $i$ 前面第一个满足 $a_j = a_i$ 的 $j$，没有则为 $0$。

对于原问题，每个 $i$ 有 $3$ 种状态：

1. $i$ 不是下标子序列中的元素。
2. $i$ 是下标子序列中的元素，且不是下标子序列的子序列中的元素。
3. $i$ 是下标子序列的子序列中的元素。

对相邻两个状态为 $3$ 的点 $l,r$，考虑所有 $[l+1,r-1]$ 中状态为 $2$ 的点什么情况下合法。不妨设这些点为 $x_{1\sim k}$。则：

1. $pre_{x_1}\le l$。
2. 对 $i\in [2,k]$，$pre_{x_i}\le x_{i-1}$。
3. 不存在 $i\in [1,k]$，使得 $a_{r} = a_{x_i}$。
4. $pre_{r}\le x_k$。

定义状态函数 $f_{i}$ 为考虑完 $[0,i]$ 中的数，且 $i$ 是一个状态为 $3$ 的点的方案数。

再维护辅助数组 $g_{i,j}$ 为某个状态为 $3$ 的点后面跟若干个状态为 $2$ 的点，且最后一个状态为 $2$ 的点为 $i$，同时钦定这些状态为 $2$ 的点 $x$ 都满足 $a_x\ne j$ 的合法方案数。即 $g_{i,j}=\sum\limits_{x=0}^{i-1}f_{x}\times h(x +1,i,j)$。其中 $h(l,r,v)$ 表示在 $[l,r]$ 中选择一些状态为 $2$ 的点，$r$ 的状态为 $2$，且不选择 $a_x = v$ 的点，同时满足限制的方案数。

对于 $g$，有：$g_{i,j}=(\sum\limits_{pre_i \le k<i}^{}g_{k,j}+\sum\limits_{pre_i \le k<i}^{}f_k)[a_i\ne j]$。

对于 $f$，有：$f_{i} = \sum\limits_{pre_i\le k<i}^{}f_k + \sum\limits_{pre_i \le k<i}^{}g_{k,a_i}$。

初始化 $f_0=1$。令 $a_{n+1}= n+1$ 且对于 $f_{n+1}$ 不通过 $f_0,g_0$ 转移，答案就是 $f_{n+1}$。

但是这样多算了子序列的子序列为空的情况，减去即可。

前缀和优化做到 $O(n|\sum|)$，这里 $O(|\sum|) = O(n)$。

## 代码

```cpp
const int N = 8005, mod = 1e9 + 7;
int n, a[N];
int f[N], g[N][N], h[N];
int pre[N];

il void add(int &x, ll y){ x = (1ll * x + y) % mod; }
il void del(int &x, ll y){ x = (1ll * x - y + mod) % mod; }

il void solve(){ 
	n = rd;
	U(i, 1, n) a[i] = rd; 
	a[n + 1] = n + 1; pre[n + 1] = 1;
	f[0] = 1, h[0] = 1;
	U(i, 1, n + 1){
		U(j, 1, n + 1) if(a[i] != j){
			add(g[i][j], f[i - 1]);
			add(g[i][j], g[i - 1][j]);
			if(pre[a[i]]){
				del(g[i][j], f[pre[a[i]] - 1]);
				del(g[i][j], g[pre[a[i]] - 1][j]);
			}
		}
		add(f[i], f[i - 1]);
		add(h[i], h[i - 1]);
		add(f[i], g[i - 1][a[i]]);
		if(pre[a[i]]){
			del(f[i], f[pre[a[i]] - 1]);
			del(h[i], h[pre[a[i]] - 1]);
			del(f[i], g[pre[a[i]] - 1][a[i]]);
		}
		if(i == n + 1) break;
		add(f[i], f[i - 1]);
		add(h[i], h[i - 1]);
		U(j, 1, n + 1) add(g[i][j], g[i - 1][j]);
		pre[a[i]] = i;
	}
	cout << (1ll * f[n + 1] - h[n] + 1 + mod) % mod << "\n";
	return ;
}
```
