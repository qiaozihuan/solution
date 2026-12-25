讲个笑话：[https://www.luogu.com.cn/discuss/1413520](https://www.luogu.com.cn/discuss/1413520)。
***

原题的限制定义比较诡异。

我们设 $Y_i=\begin{cases}V,&\nexists x_j=i\\\min_{x_j=i}y_j,&\text{otherwise}\end{cases}$。

设 $f(k)$ 为原题答案。

那么：$g(k)$ 表示至少有 $k$ 个下降位置的方案数。

> $$f(k)=\sum_{i=k}^{n-1}(-1)^{i-k}\binom ikg(i)$$

现在如何计算 $g(i)$。

设 $dp_{i,j}$ 表示对于 $[1,i]$，钦定了 $j$ 个。

设 $w(l,r)$ 表示 $a[l:r]$ 这部分单调且满足限制的个数。

那么这就是一个普通的**段 DP**：

$$dp_{i,j}=\sum_{k=0}^{i-1}dp_{k,j-i+k+1}\times w(k+1,i)$$

表示让 $[k+1,i]$ 这部分单调。消耗钦定 $i-(k+1)+1-1=i-k-1$。所以转移前的钦定为 $j-i+k+1$。
## 做法 1（by @[Xie_Yu_Fei](https://www.luogu.com.cn/article/lf7oob4c)）
## 做法 2

### 固定左端点 $l$

我们设长度为 $t$，那么 $t\le n-l+1$。

现在要求 $w(l,l+t-1)$。

设 $F_t(v)$ 表示长度为 $t$、满足条件、最后一个为 $v$ 方案数。

设 $S_t(v)=\displaystyle \sum_{u=0}^vF_t(u)$ 表示长度为 $t$、满足条件、最后一个小于等于 $v$ 的方案数。
### $w$ 与 $F$ 的关系

其实这部分在 xyf 的题解里面也有。再说一下。

我们要推导最后一位的上界 $lim_t$。

- $a_l>a_{l+1}>\cdots>a_{l+t-1}$。所以 $i$ 对于最后一个是：$a_{l+t-1}\le a_{i}-(l+t-1)+i\le Y_i-(l+t-1)+i$。

所以 $lim_t=\displaystyle\min_{i=l}^{l+t-1}Y_i-(l+t-1)+i$。

因此，$w(l,l+t-1)=S_t(lim_t)$。
### $F_t$ 为 $t-1$ 次多项式，$S_t$ 为 $t$ 次多项式
:::info[大概]
我太菜了。大概就是根据狮子 $\displaystyle F_t(v)=\sum_{u=v+1}^{lim_{t-1}}F_{t-1}(u)
=S_{t-1}(lim_{t-1})-S_{t-1}(v)
$ 进行数学归纳。
:::
:::warning[**By Deepseek**]
### 2.1 命题

> 在 $v\in[1,lim_t]$ 上，$F_t(v)$ 是 $v$ 的 $t-1$ 次多项式；
>
> 在 $v\in[0,lim_t]$ 上，$S_t(v)$ 是 $v$ 的 $t$ 次多项式。

### 2.2 归纳

**$t=1$**：$F_1(v)=1$（0 次），$S_1(v)=v$（1 次）。

**转移**：末位为 $v$ 的序列，倒数第二位 $u$ 必须满足 $v<u\le lim_{t-1}$，所以

$$
F_t(v)=\sum_{u=v+1}^{lim_{t-1}}F_{t-1}(u)
=S_{t-1}(lim_{t-1})-S_{t-1}(v).
$$

第一项对固定 $t$ 是常数，第二项是 $t-1$ 次，所以 $F_t$ 是 $t-1$ 次。再前缀和，$S_t$ 是 $t$ 次。$∎$。

### 2.3 边界说明

多项式**只在 $v\le lim_t$ 成立**。当 $v>lim_t$ 时 $F_t(v)=0$，$S_t(v)$ 是常数。我们永远不查 $v>lim_t$，所以没有冲突。
:::

### 递推 $S,F$

设 $S(x)$ 的点值为 $(s_1,s_1,\cdots,s_{t-1})$ 且满足 $s=S(i)$。

然后使用 $\displaystyle F_t(v)=\sum_{u=v+1}^{lim_{t-1}}F_{t-1}(u)
=S_{t-1}(lim_{t-1})-S_{t-1}(v)
$ 这个狮子：
- 对于我们上一轮没有计算（没有存在点值里面的）使用拉格朗日插值。以下把查表和插值统称为“计算”。
- 先计算 $C=S_{t-1}(lim_{t-1})$。
- 对于 $j\in[1,lim_t]$ 计算 $F_t(j)=C-S_{t-1}(j)$。
- $S$ 的点值表示就是 $F$ 的点值表示的前缀和。

略卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define fir(i, l, r) for(int i = l; i <= r; i++)
#define fpr(i, r, l) for(int i = r; i >= l; i--)
#define full(v) v.begin(), v.end()
#define endl '\n'
const int mod = 998244353;
const int maxn = 510;
int fac[maxn], ifac[maxn];
int qpow(int a, int b = mod - 2){
	if(b <= 1) return b ? a : 1;
	int h = qpow(a, b >> 1);
	return 1ll * h * h % mod * (b & 1 ? a : 1) % mod;
}
void init(){
	fac[0] = 1;
	fir(i, 1, maxn - 1) fac[i] = 1ll * fac[i - 1] * i % mod;
	ifac[maxn - 1] = qpow(fac[maxn - 1]);
	fpr(i, maxn - 2, 0) ifac[i] = 1ll * ifac[i + 1] * (i + 1) % mod;
}
int binom(int a, int b){
	return 1ll * fac[a] * ifac[b] % mod * ifac[a - b] % mod; 
}
int pref[maxn], suff[maxn];
int calc(const basic_string <int> &f, int k){
	int ans = 0, tmp = 1;
	k %= mod;
	if(k < 0) k += mod;
	if(k < f.size()) return f[k];
	pref[0] = k;
	fir(j, 1, f.size() - 1) pref[j] = 1ll * pref[j - 1] * (k - j) % mod;
	suff[f.size() - 1] = k - f.size() + 1;
	fpr(j, f.size() - 2, 0) suff[j] = 1ll * suff[j + 1] * (k - j) % mod;
	fir(i, 0, f.size() - 1){
		int pre = i ? pref[i - 1] : 1;
		int suf = i != f.size() - 1 ? suff[i + 1] : 1;
		int res = 1ll * pre * suf % mod * ifac[i] % mod * (i - f.size() + 1 & 1 ? mod - 1 : 1) % mod * ifac[f.size() - 1 - i] % mod;
		ans += 1ll * f[i] * res % mod;
		ans %= mod;
	}
	return ans;
}
int w[maxn][maxn], a[maxn], Y[maxn], Fp[maxn], n, m, V;
void initw(){
	memset(w, 0, sizeof(w));
	fir(l, 1, n){
		basic_string <int> pts;
		w[l][l] = Y[l] % mod;
		pts = {0, 1};//S(0) = 0, S(1) = 1;
		int cur = Y[l] + l, len = 1, lam = Y[l];
		bool full = lam <= 1;
		fir(t, 2, n - l + 1){
			int pos = l + t - 1;
			cur = min(cur, Y[pos] + pos);
			int lim = cur - (l + t - 1), L = min(lim, t);//cur lim
			if(lim < 1) break ;
			const int C = w[l][pos - 1];
			Fp[0] = 0;
			fir(j, 1, L){
				int x = j < pts.size() ? pts[j] : calc(pts, j);
				Fp[j] = (1ll * C - x + Fp[j - 1]) % mod;
			}
			pts.resize(L + 1);
			fir(i, 0, L) pts[i] = Fp[i];
			w[l][pos] = lim < pts.size() ? pts[lim] : calc(pts, lim);
			full = (lim <= t);
			lam = lim;
		}
	}
}
int dp[maxn][maxn];
void DP(){
	memset(dp, 0, sizeof(dp));
	dp[0][0] = 1;
	fir(i, 1, n){
		fir(j, 0, n){
			fir(k, 0, i - 1){
				if(j - i + k + 1 >= 0) dp[i][j] += 1ll * dp[k][j - i + k + 1] * w[k + 1][i] % mod, dp[i][j] %= mod;
			}
		}
	}
}
signed main(){
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	init();
	int T;
	cin >> T;
	while(T--){
		cin >> n >> m >> V;
		fill(Y + 1, Y + n + 1, V);
		while(m--){
			int x, y;
			cin >> x >> y;
			Y[x] = min(Y[x], y);
		}
		initw();
		DP();
		fir(k, 0, n - 1){
			int ans = 0;
			fir(i, k, n - 1){
				if(! dp[n][i]) continue;
				int pw = i - k & 1 ? mod - 1 : 1;
				ans += 1ll * pw * binom(i, k) % mod * dp[n][i] % mod;
				ans %= mod;
			}
			cout << (ans + mod) % mod << ' ';
		}
		cout << endl;
	}
	return 0;
}

```
