我们发现不合法情况两种：
- 类型一：$0\ 0$。
- 类型二：$0 \ X$ 或 $X \ 0$。

考虑 DP 进行**钦定**。设 $dp_{i,j,k}$ 表示前 $i$ 个，选择了 $j$ 个类型一，$k$ 个类型二。


设出现 $0$ 次的组有 $t_0$ 个，出现 $1$ 的组有 $t_1$ 个。
那么怎么转移呢？

- $dp_{i+1,j,k}\gets dp_{i,j,k}$。这是普通的转移。
- 如果 $a_{i+1},a_{i+2}$ 都是 $0$，$dp_{i+2,j+1,k}\gets (t_0-j)dp_{i,j,k}$。也就是这两个选择类型一。
- 如果 $a_{i+1},a_{i+2}$ 有且仅有一个为 $0$，$dp_{i+2,j,k+1}\gets dp_{i,j,k}$。也就是这两个配成类型二。

现在直接上容斥就行了喵。

$$

ans=\sum_{i=0}^{t_0}\sum_{j=0}^{t_1}(-1)^{i+j}dp_{2n,i,j}\dfrac{(2(t_0-i)+t_1-j)!}{2^{t_0-i}}$$

:::info[这是个啥子]{open}

后面的意义是：一共还剩下 $2(t_0-i)+t_1-j$ 个是可以任意分配的（$t_0-i$ 个类型一和 $t_1-j$ 个类型二）。

但是类型一是每组互不区分的所有要除以 $2^{t_0-i}$。
:::

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define int long long
const int maxn = 210;
const int mod = 1e9 + 7, i2 = 500000004;
int a[maxn], n, ans = 0, pi2[maxn], dp[maxn][maxn >> 1][maxn >> 1], fac[maxn], t[maxn], t0, t1, t2;//dp[i][j][k]：选择前 i 个，两个 0 的配了 j 个，一个 0 的配了 k 个
/*
t0：两个0可以配。
t1：一个0一个1配了。
t2：已经被配了。
*/
int qpow(int a, int b){
	if(b <= 1) return b == 1 ? a : 1;
	int h = qpow(a, b >> 1);
	return h * h % mod * ((b & 1) ? a : 1) % mod;
}
void init(){
	fac[0] = 1;
	for(int i = 1; i < maxn; i++) fac[i] = fac[i - 1] * i % mod;
	pi2[0] = 1;
	for(int i = 1; i < maxn; i++) pi2[i] = pi2[i - 1] * i2 % mod;
}
void solve(){
	dp[0][0][0] = 1;
	for(int i = 0; i < n * 2; i++){
		for(int j = 0; j <= n; j++){
			for(int k = 0; k <= n; k++){
				if(i + 2 <= n * 2){
					if(a[i + 1] == 0 && a[i + 2] == 0){
						dp[i + 2][j + 1][k] += (t0 - j) * dp[i][j][k] % mod;
						dp[i + 2][j + 1][k] %= mod;
					}
					if((a[i + 1] && ! a[i + 2] && t[a[i + 1]] == 1) || (a[i + 2] && ! a[i + 1] && t[a[i + 2]] == 1)){
						dp[i + 2][j][k + 1] += dp[i][j][k];
						dp[i + 2][j][k + 1] %= mod;
					}
				}
				dp[i + 1][j][k] += dp[i][j][k];
				dp[i + 1][j][k] %= mod;
			}
		}
	}
	int ans = 0;
	for(int i = 0; i <= t0; i++){
		for(int j = 0; j <= t1; j++){
			int k = i + j & 1 ? mod - 1 : 1;
			// cout << k << endl;
			// cout << fac[2 * (t0 - i) + t1 - j] << endl;
			ans += k * dp[n * 2][i][j] % mod * fac[2 * (t0 - i) + t1 - j] % mod * pi2[t0 - i] % mod;
			ans %= mod;
		}
	}
	cout << ans << endl;
}
signed main(){
	// freopen("introversion.in", "r", stdin);
	// freopen("introversion.out", "w", stdout);
	int T;
	cin >> T;
	init();
	while(T--){
		cin >> n;
		bool pd = 1;
		for(int i = 0; i <= n * 2; i++){
			for(int j = 0; j <= n; j++){
				for(int k = 0; k <= n; k++) dp[i][j][k] = 0;
			}
		}
		for(int i = 1; i <= n; i++) t[i] = 0;
		t0 = t1 = t2 = 0;
		for(int i = 1; i <= n * 2; i++){
			cin >> a[i];
			if(a[i]) t[a[i]]++;
		}
		for(int i = 1; i <= n; i++){
			if(t[i] == 0) t0++;
			else if(t[i] == 1) t1++;
			else t2++;
		}
		solve();
	}
	return 0;
}
```
:::
