[Blog](https://www.cnblogs.com/zhr0102/p/19963281)

之前 sdy 讲课的时候教过这个 trick，于是很自然地秒了。

先考虑暴力，首先 $O(n^4)$ 的区间 DP 是显然的，把当前区间的代表元融入 DP 状态，按长度从小到大确定每个区间的 DP 值，然后单次转移是 $O(n)$ 的。

正着不好考虑，思考能不能倒序进行操作。容易发现，从末态区间 $[1, n]$ 开始进行分裂，对于每个 $i\in [1, n)$，末态 $[1, n]$ 由 $[1, i], [i + 1, n]$ 合并而来的概率是均等的，都是 $\dfrac{1}{n - 1}$。原因在于都是钦定了一条边不能选，其他边提前合并完，根据对称性，概率自然是均等的。

容易证明这个结论拓展到任意一个区间 $[l, r]$ 都是成立的。

于是我们可以从末态开始 DP，逐步往单点的状态开始递推。具体而言，定义 $\mathrm{dp}_{i, j}$ 表示在末态 $[1, n]$ 中，代表元在区间 $[i, j]$ 里的概率。我们考虑枚举这个分裂点 $K$，当 $K$ 满足 $\sum_{i = l}^k a_i \le \sum_{i = k + 1}^r a_i$ 时，代表元会在右侧，反之则在左侧，据此转移即可。时间复杂度为 $O(n^3)$。

考虑优化转移。容易发现转移是具有分段性的，即我们可以找到一个分界点 $K'$，使得所有的 $K \le K$，代表元都在右侧，而所有的 $K > K'$，代表元都在左侧。可以二分求出这个分界点，也可以一开始双指针 $O(n^2)$ 预处理出来。

求得分界点 $K'$ 后，转移到的状态就形如 $\mathrm{dp}_{i, i\sim K'}, \mathrm{dp}_{K' + 1\sim j, j}$。其左端点或右端点是固定的。于是我们考虑建立两个前缀和差分数组来实现快速转移，并让这个数组按照区间长度分层。举个例子，对于 $\mathrm{dp}_{i, i\sim K'}$ 的转移，我们令 $f_{i, j}$ 表示 $\sum_{k \ge j}f_{i,k}$ 的值，就可以实现前缀和优化了。时间复杂度 $O(n^2)$。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
using pi = pair<int, int>;
const int N = 5e3 + 10;
const int mod = 1e9 + 7;
int n, a[N], inv[N], s[N], dp[N][N], f[N][N], g[N][N], Dot[N][N];

void init() {
	inv[1] = 1;
	for(int i = 2; i < N; i++) 
		inv[i] = 1ll * (mod - mod / i) * inv[mod % i] % mod;
		
	for(int i = 1; i <= n; i++) {
		int p = i - 1;
		for(int j = i; j <= n; j++) {
			while(p <= j && 2 * s[p + 1] <= s[i - 1] + s[j]) p++;
			Dot[i][j] = p;
		}
	}
}

void add(int &x, int val) {
	x += val;
	if(x >= mod) x -= mod;
	if(x < 0) x += mod;
}

int main()
{
//	freopen("P10141.in", "r", stdin);
//	freopen("P10141.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    
    // Input & Init
    cin >> n;
    for(int i = 1; i <= n; i++) {
    	cin >> a[i];
    	s[i] = s[i - 1] + a[i];
    }
    init();
    
    // DP
    dp[1][n] = 1;
    for(int len = n; len >= 1; len--) {
    	for(int i = 1; i + len - 1 <= n; i++) {
    		int j = i + len - 1;
    		
    		add(f[i][j], f[i][j + 1]);
    		add(g[i][j], g[i - 1][j]);
    		add(dp[i][j], f[i][j]);
    		add(dp[i][j], g[i][j]);
    		
    		if(len == 1) continue;
    		int K = Dot[i][j];
    		int val = 1ll * dp[i][j] * inv[len - 1] % mod;
    		
    		add(f[i][j - 1], val);
    		add(f[i][K], -val);
    		
    		add(g[i + 1][j], val);
    		add(g[K + 2][j], -val);
    	}
    }
    
    for(int i = 1; i <= n; i++)
    	cout << dp[i][i] << "\n";
    return 0;
}
```
