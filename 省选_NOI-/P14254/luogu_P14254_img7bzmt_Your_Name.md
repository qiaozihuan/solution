## 题解
手玩发现选的割点一定深度相同。

证明也是简单的。首先 $b_1$ 的深度一定是最小的，并且如果存在 $b_i$ 的深度大于他显然取不到深度 $d_{b_i}$，那么最后的交集也就取不到 $d_{b_i}$。

我们记 $a_i$ 为从 $i$ 往下的最大深度，那么显然以这个点为根时取到的深度集合即为 $[d_i,a_i]$。那么考虑枚举哪个数为 $b_1$，之后考虑两种情况能保证交集的最大值为 $S_1$。

我们下面记在深度与 $b_1$ 相同的点中 $a_i$ 和他相同的点数记为 $x$（不含他自己），$a_i$ 大于他的点数 $y$ 记为 $y$。

* $x$ 中选了一个，剩下的在 $x+y-1$ 个点里随便选。答案容斥一下即可：$A_{x+y}^{k-1}-A_y^{k-1}$
* 把 $a_i$ 大于他的 $y$ 个点割了，保留至少一个 $a_i$ 相同的在 $S_{k+1}$ 上。容易通过第三个样例注意到这种情况只有在 $k-1$ 等于 $y$ 时成立。方案数为 $y!$

最后把答案加起来即可，复杂度带了排序的 $\log$，但显然能过。
## AC_Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 1e6 + 10, mod = 998244353;
int n, k, d[N], a[N], jc[N], inv[N], ans;
vector<int> G[N], H[N];
void dfs(int x, int fa){
	d[x] = a[x] = d[fa] + 1;
	for(auto i : G[x]){
		dfs(i, x);
		a[x] = max(a[x], a[i]);
	}
}
int qp(int a, int b){
	int ans = 1;
	while(b){
		if(b & 1)ans = ans * a % mod;
		a = a * a % mod;
		b >>= 1;
	}
	return ans;
}
int A(int a, int b){
	if(a < 0 || b < 0 || a < b)return 0;
	return jc[a] * inv[a - b] % mod;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> k;
	jc[0] = inv[0] = 1;
	for(int i = 1; i <= n; i ++){
		jc[i] = jc[i - 1] * i % mod;
		inv[i] = inv[i - 1] * qp(i, mod - 2) % mod;
	}
	for(int i = 2; i <= n; i ++){
		int x;
		cin >> x;
		G[x].push_back(i);
	}
	dfs(1, 0);
	for(int i = 1; i <= n; i ++)H[d[i]].push_back(a[i]);
	for(int i = 1; i <= n; i ++)sort(H[i].begin(), H[i].end());
	for(int i = 2; i <= n; i ++){
		int x = lower_bound(H[d[i]].begin(), H[d[i]].end(), a[i]) - H[d[i]].begin(), sz = H[d[i]].size(), y = upper_bound(H[d[i]].begin(), H[d[i]].end(), a[i]) - H[d[i]].begin();
		if(sz - x <= k || x + 1 == y)continue;//没有与自己 a[i] 相等的
		ans += (A(sz - x - 1, k - 1) - A(sz - y, k - 1) + mod) % mod;
		if(sz - y == k - 1)ans += jc[sz - y];
		ans %= mod;
	}
	cout << ans;
	return 0;
}
```
