## 思路
考虑不存在 $a_i=2$ 的情况。这时是非常简单的，设序列中不包含 $1$ 的子区间数为 $cnt$，则答案为 $cnt^m$。

那 $a_i=2$ 的情况呢？考虑容斥。把一个 $2$ 改成 $1$ 会贡献 $-1$ 的容斥系数，于是可以 $O(n2^n)$ 暴力计算。

考虑优化。发现 $cnt$ 的范围只有 $O(n^2)$，于是设 $dp_{i,j}$ 表示：在所有容斥状态中，最后一个改成 $1$ 的 $2$ 下标为 $i$，$cnt=j$ 的状态的容斥系数之和。容易得出转移式：

$$dp_{i,j}=-\sum_{a_k=2}dp_{k,j-c(k+1,i-1)}$$

其中，$c(x,y)$ 表示将 $[x,y]$ 中的所有 $2$ 改成 $0$ 后，该区间中不包含 $1$ 的子区间数。

初始 $dp_{0,0}=1$，不妨令 $a_0=2$。

最后只需统计：

$$\sum_{a_i=2}\sum_{j=1}^{\frac{i(i+1)}{2}}dp_{i,j}\times (j+c(i+1,n))^m$$

复杂度 $O(n^4)$，常数不大就能过。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 105, p = 1e9 + 7;

int a[maxn], suf[maxn];
ll dp[maxn][maxn * maxn], pn[maxn * maxn];

ll qpow(ll a, ll x){
	ll res = 1;
	while(x){
		if(x & 1) res = res * a % p;
		a = a * a % p;
		x >>= 1;
	}
	return res;
}

int main(){
	int T;
	scanf("%d", &T);
	while(T --){
		int n, m;
		scanf("%d %d", &n, &m);
		dp[0][0] = 1, a[0] = 2;
		for(int i = 1; i <= n; i ++){
			scanf("%d", &a[i]);
			if(a[i] == 2){
				int pre = 0, res = 0;
				for(int k = i - 1; k >= 0; k --){
					if(a[k] == 0) pre ++, res += pre;
					else if(a[k] == 1) pre = 0;
					else{
						for(int j = res; j <= i * (i + 1) / 2; j ++) dp[i][j] = (dp[i][j] + p - dp[k][j - res]) % p;
						pre ++, res += pre;
					}
				}
			}
		}
		suf[n + 1] = 0;
		int pre = 0;
		for(int i = n; i >= 1; i --){
			if(a[i] == 1) pre = 0;
			else pre ++;
			suf[i] = suf[i + 1] + pre;
		}
		for(int i = 0; i <= n * (n + 1) / 2; i ++) pn[i] = qpow(i, m);
		ll ans = 0;
		for(int i = 0; i <= n; i ++) if(a[i] == 2) for(int j = 0; j <= i * (i + 1) / 2; j ++) ans = (ans + dp[i][j] * pn[j + suf[i + 1]] % p) % p, dp[i][j] = 0;
		printf("%lld\n", ans);
	}
	return 0;
}
```
