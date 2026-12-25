## 前言

和一位。建议降绿，难度虚高。

## 思路

考虑一个关键观察：我们不妨对于每一种面值，去枚举这种面值，三个人**最终**拥有多少，不妨设为 $a$，$b$，$c$。

设**原本**他们这种钞票的数量分别是 $x$，$y$，$z$。那么对应的需要的传递次数为 $\frac{|x - a| + |y - b| + |z - c|}{2}$。

于是，我们考虑 `dp`，设 $f_{i, a, b}$ 表示，$i \sim n$ 这些面值，第 $i$ 种面值分配完过后，第一个人还剩多少钱到最终的目标钱数，第二个人还剩多少钱到最终的目标钱数。

此时枚举第一个人和第二个人第 $i$ 种面值拿了多少，设为 $ca$ 和 $cb$，第 $i$ 种面值的价值是 $x$。于是有 $f_{i, a, b} \leftarrow \min \{ f_{i, a, b}, f_{i + 1, a - ca \times x, b - cb \times x} \}$。

这样就好了。

## code

实现方面，我使用了记忆化搜索。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define ll long long
#define pii pair<int, int>
#define piii pair<pii, int>
#define fi first
#define se second
const int N = 2e5 + 5, M = 1e6 + 5;
const int inf = 1e9, mod = 998244353;
const ll INF = 1e18;
const int num[6] = {100, 50, 20, 10, 5, 1};

namespace ARIS0_0{
	int hav[3][6], lst[3], dp[8][2005][2005];
	
	void init(){
	}
	int calc(int x){
		int ans = 0;
		for (int i = 0; i < 6; i ++ ) ans += num[i] * hav[x][i];
		return ans;
	}
	int dfs(int now, int a, int b, int c){
		if (a < 0 || b < 0 || c < 0) return inf;
		if (dp[now][a][b] != -1) return dp[now][a][b];
		if (now == 6) return (dp[now][a][b] = 0);
		dp[now][a][b] = inf; int x = num[now];
		for (int i = 0; i <= hav[0][now] + hav[1][now] + hav[2][now]; i ++ )
			for (int j = 0, k = hav[0][now] + hav[1][now] + hav[2][now] - i; k >= 0; j ++, k -- )
				dp[now][a][b] = min(dp[now][a][b], dfs(now + 1, a - i * x, b - j * x, c - k * x) + abs(hav[0][now] - i) + abs(hav[1][now] - j) + abs(hav[2][now] - k));
		return dp[now][a][b];
	}
	void solve(){
		int x[3]; cin >> x[0] >> x[1] >> x[2];
		for (int id = 0; id < 3; id ++ ) for (int i = 0; i < 6; i ++ ) cin >> hav[id][i];
		lst[0] = calc(0) - x[0] + x[2], lst[1] = calc(1) - x[1] + x[0], lst[2] = calc(2) - x[2] + x[1];
		memset(dp, -1, sizeof dp);
		
		int res = dfs(0, lst[0], lst[1], lst[2]);
		if (res == inf) cout << "impossible\n";
		else cout << res / 2 << "\n";
	}
	void single(){ init(), solve(); }
	void multi(){ init(); int T; cin >> T; while (T -- ) solve(); }
	void idmulti(){ init(); int id, T; cin >> id >> T; while (T -- ) solve(); }
};

signed main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	ARIS0_0::single();
}
// 过往和光阴都重叠，我用尽所有字眼去描写，无法留你片刻停歇
// ARIS0_0 - 35
```
