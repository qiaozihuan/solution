### Subtask 1

枚举所有可能的操作序列，按题意模拟，计算贡献。复杂度 $O(3^m \cdot m)$，期望得分 $12$。

### Subtask 2

先拆贡献，对 $A$ 中的每个元素，分别算它对答案的贡献，最后累加起来。那么只需算方案数，最后乘上 $a_i$ 即可。

直接做较为困难，考虑正难则反，转化为，被弹出 $A$ 的方案数，减掉被弹出 $A$ 并被压入 $B$ 但未被放入 $C$ 的方案数。

#### 被弹出 $\bm{A}$ 的方案数

要使 $a_t$ 被弹出 $A$，只需使执行的操作 1/2 不少于 $t$ 次。

据此，定义 $f_{i,j}$ 为，前 $i$ 次操作中，恰好执行了 $j$ 次操作 1/2 的方案数。转移是 trivial 的。方案数为 $\sum f_{m,i \sim m}$。

#### 被弹出 $\bm{A}$ 并被压入 $\bm{B}$ 但未被放入 $\bm{C}$ 的方案数

假设 $a_t$ 是在第 $s$ 次操作被压入 $B$ 的，则：

1. 前 $s-1$ 次操作中，恰好执行了 $t-1$ 次操作 1/2。
2. 第 $s$ 次操作，执行了操作 2。
3. 后 $m-s$ 次操作中，$a_t$ 未被放入 $C$。

据此，定义 $g_{i,j,k}$ 为，前 $i$ 次操作中，$A$ 已弹出了 $j$ 个元素，且 $B$ 中 $a_t$ 上方还有 $k$ 个元素的方案数。转移分三类：

1. 执行操作 1，有效则 $g_{i,j,k} \rightarrow g_{i+1,j+1,k}$，无效则 $g_{i,n,k} \rightarrow g_{i+1,n,k}$。
2. 执行操作 2，有效则 $g_{i,j,k} \rightarrow g_{i+1,j+1,k+1}$，无效则 $g_{i,n,k} \rightarrow g_{i+1,n,k}$。
3. 执行操作 3，则 $g_{i,j,k} \rightarrow g_{i+1,j,k-1}$。没有无效的分支，因为 $B$ 中至少有一个 $a_t$。

方案数为 $f_{s-1,t-1} \cdot \sum g_{m,1 \sim n,0 \sim n-1}$。

枚举每个元素，以及它入栈的时刻，分别跑一遍 $O(nm^2)$ 的 dp，复杂度 $O(n^2m^3)$，期望得分 $36$。

### Subtask 3

发现枚举每个元素是不必要的，只需把状态设计从方案数改为贡献和，即可做到 $O(nm^3)$。期望得分 $60$。

### Subtask 6

尝试把枚举入栈时刻去掉。容易发现，不管入栈时刻是多少，最终会产生贡献的状态都是一致的。先倒过来从终点往前做一遍，然后 $O(nm)$ 枚举元素和入栈时刻，统计贡献即可。复杂度 $O(nm^2)$，期望得分 $100$。

:::success[std (157 ms / 3.66 MB)]{open}

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int MOD = 998244353;
const int MAXN = 210, MAXM = 410;
int f[MAXN][MAXM], g[MAXN][MAXM], h[MAXM][MAXN], pre[MAXM][MAXM], suf[MAXM], a[MAXN], o[MAXM];
void solve(){
	int n, m;
	cin >> n >> m;
	for (int i = 1; i <= n; i++){
		cin >> a[i];
	}
	for (int i = 1; i <= m; i++){
		cin >> o[i];
	}
	for (int k = 0; k <= m; k++){
		for (int c = 0; c <= m; c++){
			pre[k][c] = 0;
		}
	}
	pre[0][0] = 1;
	for (int k = 1; k <= m; k++){
		int x = (o[k] == 1 || o[k] == 3 || o[k] == 5 || o[k] == 7) ? 1 : 0;
		int y = (o[k] == 2 || o[k] == 3 || o[k] == 6 || o[k] == 7) ? 1 : 0;
		int z = (o[k] == 4 || o[k] == 5 || o[k] == 6 || o[k] == 7) ? 1 : 0;
		for (int c = 0; c <= k; c++){
			if (z){
				pre[k][c] = (pre[k][c] + pre[k - 1][c]) % MOD;
			}
			if (x + y && c){
				pre[k][c] = (pre[k][c] + pre[k - 1][c - 1] * (x + y) % MOD) % MOD;
			}
		}
	}
	suf[m + 1] = 0;
	for (int c = m; c >= 0; c--){
		suf[c] = (suf[c + 1] + pre[m][c]) % MOD;
	}
	for (int i = 0; i <= n; i++){
		for (int d = 0; d <= m; d++){
			g[i][d] = 1;
		}
		h[m][i] = 1;
	}
	for (int k = m - 1; k >= 0; k--){
		int x = (o[k + 1] == 1 || o[k + 1] == 3 || o[k + 1] == 5 || o[k + 1] == 7) ? 1 : 0;
		int y = (o[k + 1] == 2 || o[k + 1] == 3 || o[k + 1] == 6 || o[k + 1] == 7) ? 1 : 0;
		int z = (o[k + 1] == 4 || o[k + 1] == 5 || o[k + 1] == 6 || o[k + 1] == 7) ? 1 : 0;
		for (int i = 0; i <= n; i++){
			for (int d = 0; d <= k; d++){
				f[i][d] = 0;
			}
		}
		if (x){
			for (int i = 0; i < n; i++){
				for (int d = 0; d <= k; d++){
					f[i][d] = (f[i][d] + g[i + 1][d]) % MOD;
				}
			}
			for (int d = 0; d <= k; d++){
				f[n][d] = (f[n][d] + g[n][d]) % MOD;
			}
		}
		if (y){
			for (int i = 0; i < n; i++){
				for (int d = 0; d <= k; d++){
					f[i][d] = (f[i][d] + g[i + 1][d + 1]) % MOD;
				}
			}
			for (int d = 0; d <= k; d++){
				f[n][d] = (f[n][d] + g[n][d]) % MOD;
			}
		}
		if (z){
			for (int i = 0; i <= n; i++){
				for (int d = 1; d <= k; d++){
					f[i][d] = (f[i][d] + g[i][d - 1]) % MOD;
				}
			}
		}
		for (int i = 0; i <= n; i++){
			h[k][i] = f[i][0];
			for (int d = 0; d <= k; d++){
				g[i][d] = f[i][d];
			}
		}
	}
	int ans = 0;
	for (int i = 1; i <= n; i++){
		int mul = suf[i], l = 0;
		for (int k = 1; k <= m; k++){
			int y = (o[k] == 2 || o[k] == 3 || o[k] == 6 || o[k] == 7) ? 1 : 0;
			if (y){
				l = (l + pre[k - 1][i - 1] * h[k][i] % MOD) % MOD;
			}
		}
		mul = (mul - l + MOD) % MOD;
		ans = (ans + a[i] * mul) % MOD;
	}
	cout << ans << "\n";
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int t, c;
	cin >> t >> c;
	while (t--){
		solve();
	}
	return 0;
}
```

:::
