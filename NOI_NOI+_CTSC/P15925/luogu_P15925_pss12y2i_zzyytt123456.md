思路来源于 dottle 大佬课上讲解。

### 题意

> 对于给定带有空缺数列，计数满足没有相邻相同数字且每个数字出现恰好两次的数组数量。

### 分析

我们发现**没有相邻相同数字**不是一个容易处理的限制，根据正难则反，我们考虑计数**有相同相邻数字**的数组。

发现有相邻相同数字的也不好 dp，于是考虑 dp 至少有 $x$ 对相邻相同数字的方案数，然后容斥。

这个问题形式是容斥的标准形式。

回顾一下公式。

$$
\left| \bigcup_{i=1}^{n} A_i \right| = \sum_{\emptyset \neq T \subseteq \{1,2,\dots,n\}} (-1)^{|T|-1} \left| \bigcap_{i \in T} A_i \right|
$$

现目标为 dp 求出至少有 $x$ 个相邻相同数字的数组数量。

我们将可能相邻相同数字的情况分类，有两种情况：

- 两处全部空缺，形如 `00`。
- 一处空缺，形如 `0X`。

这些都是相邻的，我们考虑对空隙 dp，则分为 `0_0` 和 `0_X`（也代表 `X_0`，没有区别）。

我们将数字分类，有三种情况：

- 出现零次，记其种类数为 $A$。
- 出现一次。
- 出现两次。

出现两次的可以不纳入考虑范围，出现一次的应对应 `0_X` 的情况，出现零次的应对应 `0_0` 的情况。

故设 dp 状态为 $f_{i,j,k}$ 表示处理完前 $i$ 个空隙，**只**填了 $j$ 个 `0_0`，$k$ 个 `0_X` 的方案数。

转移有三种：

- 转移 `0_0`：$f_{i,j,k} \rightarrow f_{i + 2,j + 1,k}$
- 转移 `0_X`：$f_{i,j,k} \rightarrow f_{i + 2,j,k + 1}$
- 平凡转移：$f_{i,j,k} \rightarrow f_{i + 1,j,k}$

其中，第一种转移可以选择所有未选的出现零次的数字种类，系数应为 $A - j$；第二种由于限定了必须与 `X` 相同，因此系数为 $1$。

对于每一个最终的 dp 状态，其剩余未填的部分我们可以随意填，即一个多重排列数，套用公式再相乘即可。

### 细节

- 做转移二时，要记得判一下 `0_X` 中 `X` 的类型。

- 取 dp 状态时，如果系数为负数，要提前取模，否则与排列数相乘可能是 $10^{18}$ 级别的。

### 代码

:::success[Code]
```cpp line-numbers
#include <bits/stdc++.h>
#define int long long
#define SZ(x) (int)(x).size()
using namespace std;
const int N = 205 + 100,mod = 1e9 + 7;
int read(){int res = 0;char c = getchar();while(c < '0' || c > '9') c = getchar();while(c >= '0' && c <= '9') {res = res * 10 + (c ^ 48);c = getchar();}return res;}
int qpow(int a,int p){int res = 1;while(p){if(p & 1) res = res * a % mod;a = a * a % mod;p >>= 1;}return res;}
void add(int &x,int y){x = (x + y) % mod;}
int n,m;
int fac[N],inv[N];
int C(int n,int m){
	if(n < 0 || m < 0 || n < m) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}
int a[N],cnta,cntb,cnt[N],ans,qp2 = 1;
// 注意：此处对空隙 dp  
int dp[N][N][N]; // 前i位，钦定了 j 个 0_0，k 个 0_X 
void solve(){
	ans = cnta = cntb = 0;
	cin >> n;
	for(int i = 0;i <= n;i ++) cnt[i] = 0;
	n <<= 1; 
	for(int i = 1;i <= n;i ++){
		a[i] = read();
		cnt[a[i]] ++;
		if(i > 1 && a[i] == a[i - 1] && a[i]) {
			cout << 0 << '\n';
			return;
		}
	} 
	for(int i = 1;i <= (n >> 1);i ++){
		if(!cnt[i]) cnta ++;
		if(cnt[i] == 1) cntb ++;
	}
	for(int i = 0;i <= n + 5;i ++)
		for(int j = 0;j <= cnta + 5;j ++)
			for(int k = 0;k <= cntb + 5;k ++)
				dp[i][j][k] = 0;
	dp[0][0][0] = 1;
	for(int i = 0;i <= n - 1;i ++){
		for(int j = 0;j <= cnta;j ++){
			for(int k = 0;k <= cntb;k ++){
				if(!dp[i][j][k]) continue;
				if(!a[i + 1] && !a[i + 2]) add(dp[i + 2][j + 1][k],(cnta - j) * dp[i][j][k]);
				else if(!(a[i + 1] && a[i + 2])) if(cnt[a[i + 1] | a[i + 2]] == 1) add(dp[i + 2][j][k + 1],dp[i][j][k]); // 要判一下cnt 
				add(dp[i + 1][j][k],dp[i][j][k]);
			}
		}
	}
	for(int j = 0;j <= cnta;j ++){
		for(int k = 0;k <= cntb;k ++){
			int pos = j + k; 
			int cur = (pos & 1) ? (mod - dp[n][j][k]) % mod : dp[n][j][k]; // 提前取模，cur * coe 是 1e18 量级的 
			int x = cnta - j,y = cntb - k;
			int coe = fac[2 * x + y] * inv[x] % mod;
			add(ans,coe * cur);
		}
	} 
	cout << ans << '\n';
}
signed main() {
	fac[0] = 1;
	for(int i = 1;i <= 200;i ++) fac[i] = fac[i - 1] * i % mod,qp2 = (qp2 << 1) % mod;
	inv[200] = qpow(qp2,mod - 2);
	for(int i = 199;i >= 0;i --) inv[i] = (inv[i + 1] << 1) % mod; 
	int T;
	cin >> T;
	while(T--) solve();
	return 0;
}

```
:::
