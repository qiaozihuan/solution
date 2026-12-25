题目相当于每一秒在删谷。我们发现最大值永远都不会被删除，于是我们可以枚举最大值的位置。于是我们可以递归到区间的两侧，最后乘上一个组合数。

显然，如果递归到了某个区间 $[l,r]$，满足 $l=1$ 或者 $r=n$，那么区间内的最大值就不可能被删掉。于是继续递归。

否则，这种区间到最后一定会被删完，并且最大值一定是最后一个被删的。假设这个最大值的位置 $p$，那么 $[l,p-1]$ 和 $[p+1,r]$ 被删完的时间的 $\max$，的下一秒一定会把 $p$ 删了（有点绕口啊，但还是比较好懂吧）。

那就可以对于这种区间 DP 了，设计状态 $f_{l,r,t}$ 表示 $t$ 轮后 $[l,r]$ 被删的方案数。枚举最大值的位置：

$$
f_{l,r,t}=\sum_{p=l}^r\binom{r-l}{p-l}\sum_{\max(x,y)=t-1}f_{l,p-1,x}\times f_{p+1,r,y}
$$

对于那个 $\max(x,y)=t-1$ 容斥一下就好了。时间复杂度 $O(\sum n^4)$，不过跑不满。

:::success[AC code]
```cpp
const int N = 100 + 8;
const int p = 1e9 + 7;
int n;
int a[N];
ll C[N][N];
ll f[N][N][N];
ll g[N][N];
ll h[N][N];
ll pre[N], suf[N];
void solve() {
	read(n);
	rep(i, 1, n) read(a[i]);
	rep(len, 1, n) rep(l, 1, n - len + 1) {
		int r = l + len - 1;
		if(l == 1 || r == n) {
			h[l][r] = 0;
			rep(i, l, r) {
				if(a[i] != -1 && a[i] != 0) continue;
				ll ls = 0, rs = 0;
				if(i == l) ls = 1;
				else if(l == 1) ls = h[l][i - 1];
				else ls = g[l][i - 1];
				if(i == r) rs = 1;
				else if(r == n) rs = h[i + 1][r];
				else rs = g[i + 1][r];
				h[l][r] = (h[l][r] + C[r - l][i - l] * ls % p * rs % p) % p;
			}
		}
		else {
			rep(t, 1, n) f[l][r][t] = 0;
			g[l][r] = 0;
			rep(i, l, r) {
				pre[0] = (i == l? 1: 0);
				rep(t, 1, n) pre[t] = (pre[t - 1] + (i > l? f[l][i - 1][t]: 0)) % p;
				suf[0] = (i == r? 1: 0);
				rep(t, 1, n) suf[t] = (suf[t - 1] + (i < r? f[i + 1][r][t]: 0)) % p;
				if(a[i] == -1) rep(t, 1, n) f[l][r][t] = (f[l][r][t] + C[r - l][i - l] * 
					(pre[t - 1] * suf[t - 1] % p - (t > 1? pre[t - 2] * suf[t - 2] % p: 0) + p) % p) % p;
				else {
					int t = a[i];
					if(a[i] >= 1 && a[i] <= n) f[l][r][t] = (f[l][r][t] + C[r - l][i - l] * 
						(pre[t - 1] * suf[t - 1] % p - (t > 1? pre[t - 2] * suf[t - 2] % p: 0) + p) % p) % p;
				} 
			}
			rep(t, 1, n) g[l][r] = (g[l][r] + f[l][r][t]) % p; 
		}
	}
	print(h[1][n]);
	print('\n');
}
int main()
{
	rep(i, 0, 100) {
		C[i][0] = 1;
		rep(j, 1, i) 
			C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % p;
	}
	int T; read(T);
	while(T--) solve();
	return 0;
}

```
:::
