[**或许更好的阅读体验。**](https://www.cnblogs.com/rgw2010/p/18746782)

### 思路：

DAG 计数这个知识点以前学过一点，但是没认真，忘干净了，然后省选就炸完了，于是现在回来补。

注意到，若能进行 $x$ 次操作使得原图是一个 DAG，则这个图的反图（即将所有边反向后的图）肯定也是一个 DAG，需要翻转 $m - x$ 次。

故我们只需要求将边定向后使得原图是一个 DAG 的方案数乘上一个 $\frac{m}{2}$。

注意到范围很小，考虑状压，定义 $f_{S}$ 表示若使得 $S$ 这个点集的导出子图成为 DAG 的方案数。

我们注意到，考虑 topo 排序的过程，那么可以把一个 DAG 拆成一些入度为 $0$ 的独立集（如果不是独立集那么不可能入度为 $0$）和一个更小的 DAG。

故转移的时候我们可以枚举点集 $S$ 的子集 $T$，使得 $T$ 是一个独立集，然后用 $dp_{S - T}$ 去转移；看起来很对，然后这样可能会算重。

因为若一个 DAG 有 $cnt$ 个入度为 $0$ 的点，那么会算重 $2^{cnt} - 1$ 次，于是考虑容斥，容斥系数为 $(-1)^{|T| + 1}$，因为此时 $\sum\limits_{i = 1}^{cnt} \binom{cnt}{i}(-1)^{i + 1} = 1$。

定义 $f_T$ 表示 $T$ 是否是独立集，故有转移：

$$dp_S = \sum_{T \subset S} (-1)^{|T| + 1} f_T dp_{S - T}$$

时间复杂度为 $O(3^n + 2^nm)$。

[**link**](https://www.luogu.com.cn/record/205654431)

注意到可以 FWT 子集卷积优化至 $O(n^22^n)$。

[**link**](https://www.luogu.com.cn/record/205656481)

但是怎么比 $3^n$ 要慢很多。。。

### 枚举子集：

```cpp
int n, m, inv2 = (mod + 1) >> 1;
int u[M], v[M], cnt[M], dp[M];
bool f[M];
int main(){
	n = read(), m = read();
	for(int i = 1; i <= m; ++i)
	  u[i] = read() - 1, v[i] = read() - 1;
	for(int i = 0; i < (1 << n); ++i){
		f[i] = 1;
		for(int j = 0; j < n; ++j)
		  cnt[i] += (i >> j) & 1; 
		for(int j = 1; j <= m; ++j){
		    if(((i >> u[j]) & 1) && ((i >> v[j]) & 1)){
		        f[i] = 0;
		        break;		    	
			}			
		}
	}
	dp[0] = 1;
	for(int S = 1; S < (1 << n); ++S){
		for(int T = S; T; T = (T - 1) & S){
			if(!f[T])
			  continue;
			if(cnt[T] & 1)
			  dp[S] = (dp[S] + dp[S ^ T]) % mod;
			else
			  dp[S] = (dp[S] - dp[S ^ T] + mod) % mod;
		}
	}
	write(1ll * m * dp[(1 << n) - 1] % mod * inv2 % mod);
	return 0;
}
```

### 子集卷积：

```cpp
int n, m, inv2 = (mod + 1) >> 1;
int u[M], v[M], f[N][M], g[N][M];
namespace FWT{
	inline void FWT_or(int *A, int n){
		for(int i = 1; i < n; i <<= 1)
		  for(int j = 0; j < n; j += (i << 1))
		    for(int k = 0; k < i; ++k)
		      A[i + j + k] = (A[i + j + k] + A[j + k]) % mod;
	}
	inline void IFWT_or(int *A, int n){
		for(int i = 1; i < n; i <<= 1)
		  for(int j = 0; j < n; j += (i << 1))
		    for(int k = 0; k < i; ++k)
		      A[i + j + k] = (A[i + j + k] + mod - A[j + k]) % mod;
	}
};
int main(){
	n = read(), m = read();
	for(int i = 1; i <= m; ++i)
	  u[i] = read() - 1, v[i] = read() - 1;
	for(int i = 0; i < (1 << n); ++i){
		int cnt = 0;
		bool F = 1;
		for(int j = 0; j < n; ++j)
		  cnt += (i >> j) & 1; 
		for(int j = 1; j <= m; ++j){
		    if(((i >> u[j]) & 1) && ((i >> v[j]) & 1)){
		        F = 0;
		        break;		    	
			}			
		}
		if(!F)
		  continue;
		if(cnt & 1)
		  g[cnt][i] = 1;
		else
		  g[cnt][i] = (mod - 1) % mod;
	}
	for(int i = 0; i <= n; ++i)
	  FWT::FWT_or(g[i], 1 << n);
	f[0][0] = 1;
	FWT::FWT_or(f[0], 1 << n);
	for(int i = 1; i <= n; ++i){
	    for(int j = 0; j < i; ++j)
		  for(int k = 0; k < (1 << n); ++k)
		    f[i][k] = (f[i][k] + 1ll * f[j][k] * g[i - j][k] % mod) % mod;
		FWT::IFWT_or(f[i], 1 << n);
		for(int j = 0; j < (1 << n); ++j)
		  f[i][j] = (popcnt(j) == i ? f[i][j]: 0);
		if(i != n)
		  FWT::FWT_or(f[i], 1 << n);
	}
	write(1ll * m * f[n][(1 << n) - 1] % mod * inv2 % mod);
	return 0;
}
```
