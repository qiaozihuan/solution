模拟赛题，场切了，来记录一下。

### 思路：

点的空间太大，不好考虑，考虑设 $dp_i$ 表示从第 $i$ 个地点目标点的期望步数；特别的，我们令起点 $(0, 0, \cdots, 0)$ 为第 $0$ 个地点。

那么从第 $i$ 个地点出发的过程中，有两种可能：

- 直接走到目标点。

- 中途运气不好，传送到了其它点。

第一种情况是好算的，设第 $i$ 个地点为 $(a_{i, 1}, \cdots, a_{i, n})$，若存在 $j$ 使得 $a_{i, j} > d_j$ 则不可能走到目标点；否则走的总步数显然是 $all_i = \sum\limits_{j = 1}^n d_j - a_{i, j}$。

那么相当于将 $all$ 个点的排列，划分为 $n$ 组（组内本质相同），第 $j$ 组大小为 $d_j - a_{i, j}$ 方案数，显然是：

$$\frac{all_i!}{\prod\limits_{j = 1}^n (d_j - a_{i, j})!}$$

注意要乘上概率 $n^{-all_i}$，同时由于中途都没有进行传送，若 $p = \sum\limits_{i = 1}^k p_i$，则发生的概率为 $(1 - p)^{all_i}$。

故第一种情况的概率：

$$q_i = (1 - p)^{all_i} \frac{all_i!}{n^{all_i} \prod\limits_{j = 1}^n (d_j - a_{i, j})!}$$

对于第二种情况，容易发现传送到哪里和 $i$ 所处的位置是**完全无关**的。

故我们可以设一个辅助变量 $start$，表示若当前开始传送，到达目标点的期望步数（注意传送不算步数），那么有：

$$start = \sum_{i = 1}^k \frac{p_i}{p} dp_i$$

知道了 $start$，想要推 $dp_i$ 的表达式还是有些困难，因为是求期望步数，而我们根本不知道走多少步后会进行传送：

$$dp_i = all_i q_i + \sum_{point} (start + g_{point}) f_{point}$$

其中 $f_{point}, g_{point}$ 分别表示走到 $point$ 这个点还未发生传送的概率与到这个点的步数（注意 $point$ 不能是终点）。

显然 $\sum\limits_{point} f_{point} = 1 - q_i$，故原式可以化为：

$$dp_i = all_i q_i + (1 - q_i)start + \sum_{point} g_{point} f_{point}$$

后面这串考虑容斥一下，我们需要求在到目标点过程中传送的期望步数，相当于用**从这个点到处乱走而发生传送的期望**减去**从这个点走到终点后再到处乱走而发生传送的期望**。

显然第一种情况的期望步数是：

$$\sum_{i = 1}^{+\inf} i (1 - p)^{i - 1} p = \frac{1}{p}$$

第二种情况，首先先走到终点的期望步数是 $all_i q_i$，之后就是第一种情况 $\frac{q_i}{p}$。

故在走到终点过程中进行传送的期望步数是 $\frac{1}{p} - all_i q_i - \frac{q_i}{p} = \frac{1 - q_i}{p} - all_i q_i$。

故有 $dp_i$ 的转移方程：

$$dp_i = all_iq_i + (1 - q_i) start + \frac{1 - q_i}{p} - all_i q_i$$

化简一下得到：

$$dp_i = (1 - q_i)(start + \frac{1}{p})$$

这是方程组的形式，但是这些方程形式基本相同，可以更容易的求出解。

将 $dp_i$ 代入 $start$：

$$\begin{aligned} start &= \sum_{i = 1}^k \frac{p_i}{p} dp_i \\ &= \sum_{i = 1}^k \frac{p_i}{p} (1 - q_i)(start + \frac{1}{p}) \\ &= start \sum_{i = 1}^k \frac{p_i}{p}(1 - q_i) + \sum_{i = 1}^k \frac{p_i}{p^2}(1 - q_i)\end{aligned}$$

那么我们有：

$$\left(1 - \sum_{i = 1}^k \frac{p_i}{p}(1 - q_i)\right) start = \sum_{i = 1}^k \frac{p_i}{p^2}(1 - q_i)$$

故解得：

$$start = \frac{\sum\limits_{i = 1}^k \frac{p_i}{p^2}(1 - q_i)}{1 - \sum\limits_{i = 1}^k \frac{p_i}{p}(1 - q_i)}$$

然后通过 $start$ 去计算 $dp_0$ 即可。

时间复杂度未 $O(nk)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 1e4 + 10, M = 105, W = 1e7 + 10, mod = 998244353;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
int T, n, k, inv_start, start, P;
int d[M], p[N], q[N], all[N], inv[W], fac[W];
int a[N][M];
inline int qpow(int a, int b){
	int ans = 1;
	while(b){
		if(b & 1)
		  ans = 1ll * ans * a % mod;
		a = 1ll * a * a % mod;
		b >>= 1;
	}
	return ans;
}
inline void init(){
	inv_start = qpow(1e8, mod - 2);
	fac[0] = fac[1] = 1;
	for(int i = 2; i < W; ++i)
	  fac[i] = 1ll * i * fac[i - 1] % mod;
	inv[W - 1] = qpow(fac[W - 1], mod - 2);
	for(int i = W - 2; i >= 0; --i)
	  inv[i] = 1ll * (i + 1) * inv[i + 1] % mod;
}
inline void solve(){
	P = 0;
	n = read(), k = read();
	for(int i = 1; i <= n; ++i)
	  d[i] = read();
	for(int i = 0; i <= k; ++i){
		all[i] = 0;
	    for(int j = 1; j <= n; ++j){
	    	if(i)
			  a[i][j] = read();
	    	if(a[i][j] > d[j])
	    	  q[i] = -1;
	    	all[i] += d[j] - a[i][j];
		}
		if(i)
	      p[i] = 1ll * read() * inv_start % mod;
		P = (P + p[i]) % mod;
	}
	int invn = qpow(n, mod - 2), rP = (1 - P + mod) % mod;
	for(int i = 0; i <= k; ++i){
		if(q[i] == -1){
			q[i] = 0;
			continue;
		}
		q[i] = 1ll * qpow(1ll * invn * rP % mod, all[i]) * fac[all[i]] % mod;
		for(int j = 1; j <= n; ++j)
		  q[i] = 1ll * q[i] * inv[d[j] - a[i][j]] % mod;
	}
	// (1 - sum) x = sum / p
	int invP = qpow(P, mod - 2), sum = 0;
	for(int i = 0; i <= k; ++i)
	  sum = (sum + 1ll * (1 - q[i] + mod) % mod * invP % mod * p[i] % mod) % mod;
	start = 1ll * sum * invP % mod * qpow((1 - sum + mod) % mod, mod - 2) % mod;
	write(1ll * (1 - q[0] + mod) % mod * (start + invP) % mod);
	putchar('\n');
}
bool End;
int main(){
//	open("rwec.in", "rwec.out");
	init();
	T = 1; 
	while(T--)
	  solve();
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
