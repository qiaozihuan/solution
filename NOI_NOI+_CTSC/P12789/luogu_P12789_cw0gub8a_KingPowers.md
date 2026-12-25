？另一篇题解叽里咕噜说什么呢。

为了方便，下文中 $D,R$ 表示题面中的 $d,r$。

假设有一个总和为 $S$ 的区间，用区间内的数参加了 $c$ 次婚礼后被删空了，那么有 $S\equiv cR\pmod D$，同时这个区间的价值可以被确定为 $(S-cR)/D$。

显然为了使区间价值最大，$c$ 会取最小的满足条件的正整数。所以如果一个区间能被删空，它对答案的贡献就是确定的了。如果我们能做到判断一个区间是否可以被删空，整道题就是容易的了。

一个暴力的想法是，设 $f_{l,r,x}$ 表示区间 $[l,r]$ 剩下的数模 $D$ 是否可能为 $x$，这样如果 $f_{l,r,0}$ 为真则区间可以被删除。注意到这里的 $x$ 一定可以被表示为 $(S-cR)\bmod D$ 的形式，且我们同时有一个性质：如果 $x=(S-cR)\bmod D$ 可行，那么对于 $c'<c$，$x'=(S-c'R)\bmod D$ 也一定是可行的，因为你可以干脆舍弃掉后面的几次婚礼。

根据上面的性质，考虑将状态简化成设 $f_{l,r}$ 表示区间 $[l,r]$ 最多能参加几次婚礼。转移只需要先枚举断点 $mid$ 用 $f_{l,mid}+f_{mid+1,r}$ 更新，最后判断下能不能再多删一次即可。这样对每个区间，如果最小的满足 $S\equiv cR\pmod D$ 的 $c$ 不超过 $f_{l,r}$，区间 $[l,r]$ 就能被删空。

最后只需要重新做个线性 DP，设 $dp_i$ 表示 $[1,i]$ 的答案，可以直接转移到 $dp_{i+1}$，或者转移到 $j>i$ 且 $[i+1,j]$ 能被删空的 $dp_j$。

时间复杂度 $O(n^3)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define For(i, a, b) for(int i = (a); i <= (b); i++)
#define Rof(i, a, b) for(int i = (a); i >= (b); i--)
#define Debug(...) fprintf(stderr, __VA_ARGS__)
template<typename T>void cmax(T &x, T y){x = max(x, y);}
template<typename T>void cmin(T &x, T y){x = min(x, y);}
const int N = 505;
int n, d, R, a[N], s[N], f[N][N], w[N][N], dp[N];
bool ok[N][N]; unordered_map<int, int> mp;
void Solve(){
	cin >> n >> d >> R;
	For(i, 1, n) cin >> a[i], s[i] = s[i - 1] + a[i];
	Rof(i, n, 1) mp[i * R % d] = i;
	For(i, 1, n) if((a[i] - R) % d == 0) f[i][i] = 1, ok[i][i] = 1, w[i][i] = (a[i] - R) / d;
	For(len, 2, n) For(l, 1, n - len + 1){
		int r = l + len - 1, sum = s[r] - s[l - 1];
		For(mid, l, r - 1) cmax(f[l][r], f[l][mid] + f[mid + 1][r]);
		if((sum - (f[l][r] + 1) * R) % d == 0) f[l][r]++;
		if(mp.count(sum % d) && mp[sum % d] <= f[l][r]) w[l][r] = (sum - mp[sum % d] * R) / d, ok[l][r] = 1;
	}
	memset(dp, -0x3f, sizeof dp); dp[0] = 0;
	For(i, 0, n - 1){
		cmax(dp[i + 1], dp[i]);
		For(j, i + 1, n) if(ok[i + 1][j]) cmax(dp[j], dp[i] + w[i + 1][j]);
	}
	cout << dp[n] << '\n';
}
signed main(){
	cin.tie(nullptr)->sync_with_stdio(false);
	int T = 1; //cin >> T;
	while(T--) Solve();
	return 0;
}
```
