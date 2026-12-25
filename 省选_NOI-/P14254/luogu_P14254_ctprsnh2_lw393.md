写得有点丑。

确实有点难啊，其实更像 noip T2。

我们先思考关于 $S_1 = \bigcap_{i=2}^{k+1}S_i$ 的性质，这里需要用上题目中对于 $b_i$ 所给出的约束：它们在树上的深度要不降，这就很好，我们容易知道 $b_1,\cdots,b_k$ 在原树上的深度是一致的。

然后得到了这个我们就可以按照某高度节点其子树内的最大深度来排序，因为我们不关心是哪个节点，而关心到底有多少个节点子树内的最大深度相同（因为我们有排列组合这个工具来算出 $b$ 序列的数量）。

然后我们还有性质：$S_1 \sub S_i (2\le i\le k + 1)$，由于 $S$ 集合对于整数而言是连续的，所以就是只要存在 $i$ 使得 $S_i = S_1$ 就行。

然后枚举深度再枚举要的子树内最大深度，令 $a$ 为等于这个深度的节点数量，$b$ 为大于的数量。

就会有以这个最大深度为 $S_1$ 方案数为 $a \times ({{a + b - 1}\choose k - 1} - {b\choose k - 1} - [a + b = k]  + [b = k - 1]) \times (k-1)!$。

解释一下：

${{a + b - 1}\choose k - 1} - {b\choose k - 1}$ 这个是直接算 $S_2,\cdots,S_k$ 的交集为 $S_1$。

然后那个 $[a+b=k]$ 这个是判断是否给 $S_{k+1}$ 留出至少一个剩余，不然根本没有方案了。

最后就是那个 $[b = k - 1]$，这里是 $S_{k+1}=S_1$ 的情况。

至于那个系数就是固定前面第一个数后面去取全排列的系数。

最后放一下丑陋的代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
// warning! File IO!
#define int long long
const int N = 1e6 + 5, mod = 998244353;

int fac[N], inv[N];

int fast_power(int a, int b){
	int ans = 1;
	while(b){
		if(b & 1) ans = ans * a % mod;
		a = a * a % mod; b >>= 1;
	}
	return ans;
}

void init() {
	fac[0] = 1; for(int i = 1; i < N; i++) fac[i] = fac[i - 1] * i % mod;
	inv[N - 1] = fast_power(fac[N - 1], mod - 2); for(int i = N - 2; i >= 0; i--) inv[i] = inv[i + 1] * (i + 1) % mod;
}

int c(int a, int b) { // a choose b
	if(a < b || b < 0) return 0;
	return fac[a] * inv[b] % mod * inv[a - b] % mod;
}

vector<int> G[N];
int maxdep[N], dep[N];

void dfs(int u, int fa) {
	dep[u] = dep[fa] + 1; maxdep[u] = dep[u];
	for(auto v : G[u]) {
		if(v == fa) continue;
		dfs(v, u); maxdep[u] = max(maxdep[u], maxdep[v]);
	}
}

vector<int> v[N];

void solve(){
	int n, k, ans = 0; cin >> n >> k;
	for(int i = 2; i <= n; i++) {
		int p; cin >> p; 
		G[p].push_back(i), G[i].push_back(p);
	}
	dfs(1, 0);
	for(int i = 1; i <= n; i++) v[dep[i]].push_back(maxdep[i]);
	for(int i = 1; i <= maxdep[1]; i++) {
		sort(v[i].begin(), v[i].end(), less<int>()); int cnt = 1; 
		for(int j = 1; j < v[i].size(); j++) {
			if(v[i][j] != v[i][j - 1]) {
				if(cnt == 1) continue;
                // a = cnt, b = v[i].size() - j
				int temp = (c(cnt + v[i].size() - j - 1, k - 1) - c(v[i].size() - j, k - 1) - (cnt + v[i].size() - j == k) + (v[i].size() - j == k - 1) + mod) * cnt % mod * fac[k - 1] % mod;
				(ans += temp) %= mod;
				cnt = 1;
			} else cnt++;
		}
		if(cnt >= 2 && cnt >= k + 1) {
			(ans += cnt * c(cnt - 1, k - 1) % mod * fac[k - 1] % mod) %= mod;
		}
	}
	cout << ans << '\n';
}

signed main(){
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	init();
	int t = 1;
	// cin >> t;
	while(t--){
		solve();
	}
	return 0;
}
```
