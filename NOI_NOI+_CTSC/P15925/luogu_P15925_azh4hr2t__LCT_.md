容斥板子。（我赛时没切是不是废了）

这个题直接 DP 貌似不可做，DP 有相邻相等节点的方案数也很不可做。因此，考虑把答案给容斥出来，那么只需要 DP 出至少有 $k$ 对相等节点的方案数，然后套用容斥公式就可以了。

首先是 DP 部分。相邻且相等的有两种情况：两个都是没给定自己填上去的，或者一边给定，一边自己填上去的。于是设 $dp_{i,j,k}$ 表示前 $i$ 个数，出现 $j$ 次第一种情况，$k$ 次第二种情况的方案数。考虑转移。

记 $c_A$ 表示所有可以填两个位置的数，那么，对于后面是两个空闲位置的情况，有转移：

$$(c_A-j)dp_{i,j,k}\to dp_{i+2,j+1,k}$$

对于后面一个空闲一个不空闲的情况，由于数字已经给定了所以系数为 $1$。记住这种转移要判断是否这个空闲的可以再填一个。

$$dp_{i,j,k}\to dp_{i+2,j,k+1}$$

最后还有一个平凡的转移，继承前面的答案：

$$dp_{i,j,k}\to dp_{i+1,j,k}$$

那么我们现在已经转移出了所有配对的，如何凑出答案？套用容斥公式：

$$\left|\bigcup_{A\in S} A\right|=\sum_{\varnothing\neq T\subseteq S}(-1)^{|T|-1}\left|\bigcap_{A\in T} A\right|$$

我们现在已经求出来了所有大小的 $T$ 的答案。设我们当前枚举到的是 $dp_{2n,i,j}$，那剩下的菜的数量，有两个的是 $2(c_A-i)$ 个原数组没有的菜，有 $c_B-j$ 种原数组已经有一个的菜，要将它们插入 $2(c_A-i)+c_B-j$ 个空位中。由于原数组没有的菜中两个元素是不可区分的，所以还需要除以 $2^{c_A-i}$ 来排除交换两个同一类元素得到等价的情况。总而言之，答案就是下式：

$$\sum_{i=0}^{c_A}\sum_{j=0}^{c_B}(-1)^{i+j}dp_{2n,i,j}\frac{(2c_A-2i+c_B-j)!}{2^{c_A-i}}$$

DP 部分时间复杂度 $O(n^3)$，容斥部分需要快速幂和逆元，时间复杂度 $O(n^2\log n)$。因此总时间复杂度 $O(Tn^3)$。

```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for(int i = (l); i <= (r); i ++ )
#define per(i, l, r) for(int i = (l); i >= (r); i -- )
#define frein(s) freopen(s, "r", stdin)
#define freout(s) freopen(s, "w", stdout)
using namespace std;

template<typename T = int>
inline T chkmax(T& x, T y) { return x = x > y ? x : y; }
template<typename T = int>
inline T chkmin(T& x, T y) { return x = x < y ? x : y; }

const int N = 200 + 5;
const int MOD = 1e9 + 7; 
int T, n, a[N], dp[N][N][N], jc[N], ivjc[N], cnt[N], cnta, cntb;
void add(int &x, int y) { x += y; if(x >= MOD) x -= MOD; }

int qpow(int x, int b = MOD - 2) {
	int res = 1;
	for(; b; x = 1LL * x * x % MOD, b >>= 1)
		if(b & 1) res = 1LL * res * x % MOD;
	return res;
}

void init() {
	jc[0] = 1;
	rep(i, 1, N - 1) jc[i] = 1LL * jc[i - 1] * i % MOD;
}

int main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> T;
	init();
	while(T -- ) {
		cin >> n;
		memset(cnt, 0, sizeof cnt);
		rep(i, 1, n << 1) {
			cin >> a[i];
			cnt[a[i]] ++ ;
		}
		cnta = cntb = 0;
		rep(i, 1, n) {
			cnta += (cnt[i] == 0);
			cntb += (cnt[i] == 1);
		}
		memset(dp, 0, sizeof dp);
		dp[0][0][0] = 1;
		rep(i, 0, (n << 1) - 1) rep(j, 0, cnta) rep(k, 0, cntb) {
			if(!dp[i][j][k]) continue;
			if(!a[i + 1] && !a[i + 2])
				add(dp[i + 2][j + 1][k], 1LL * (cnta - j) * dp[i][j][k] % MOD);
			if((!a[i + 1] && a[i + 2] && cnt[a[i + 2]] == 1) ||
				(a[i + 1] && !a[i + 2] && cnt[a[i + 1]] == 1))
				add(dp[i + 2][j][k + 1], dp[i][j][k]);
			add(dp[i + 1][j][k], dp[i][j][k]);
		}
		int ans = 0;
		rep(i, 0, cnta) rep(j, 0, cntb) {
			int sum = i + j;
			int cur = (sum & 1) ? (MOD - dp[n << 1][i][j]) : dp[n << 1][i][j];
			int c1 = 1LL * jc[2 * (cnta - i) + cntb - j] * qpow(qpow(2, cnta - i)) % MOD;
			add(ans, 1LL * cur * c1 % MOD);
		}
		cout << ans << endl;
	}
	return 0;
}

```
