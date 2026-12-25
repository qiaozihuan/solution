宝宝构造。

考察 $k=1$ 的情况。此时 $a_i=b_i \oplus b_{i\bmod n+1}$，发现有解当且仅当 $a_i$ 异或和等于 $0$，或者说 $2 \mid \sum a_i$。必要性证明是简单的，$a_i$ 的异或和等价于每个 $b_i$ 异或了两次，相抵消故为 $0$。充分性可以通过构造证明，注意到一组合法方案的 $b_i$ 全部取反依然合法，所以我们钦定 $b_1=0$，那么直接递推求出 $b_i=b_{i-1}\oplus a_{i-1}$，由于 $a_i$ 异或和为 $0$，所以 $b_n \oplus a_n=b_1$ 总成立，方案合法。构造时间复杂度 $O(n)$。

对于一般情况，我们对二进制每一位分别考虑。记 $b_{p,i}$ 表示 $b_i$ 二进制下第 $p$ 位，$a_{p,i}$ 表示考察二进制下第 $p$ 位时 $\text{popcount}(b_{p,i}\oplus b_{p,i\bmod n+1})$ 的值，它直接等于 $b_{p,i}\oplus b_{p,i\bmod n+1}$。只要对于任意 $0\le p<k$，$\sum a_{p,i} \equiv 0\pmod 2$ 都成立，那么就能通过前文中 $k=1$ 的构造方式对每一位分别构造从而得到一组解。我们现在的目标变为找到一组合法的 $a_{p,i}$，使得对于任意 $0\le p<k$，$\sum a_{p,i}$ 是偶数并且对于任意 $1\le i\le n$，$\sum a_{p,i}=a_i$。

考虑 dp。记 $f_{i,j}$ 表示构造完前 $i$ 个数对应的 $a_{p,i}$，此时恰有 $j$ 个二进制位的 $a_{j,*}$ 之和是奇数，是否有方案。转移枚举当前 $a_i$ 个 $1$，有 $p$ 个加在了原来是和偶数的位上，有 $q=a_i-p$ 个加在原来和是奇数的位上，转移：
$$
f_{i,j}\to f_{i+1,j+p-q},p+q=a_i\wedge 0\le p\le k-j\wedge 0\le q\le j.
$$
直接转移需要枚举 $p$，时间复杂度 $O(nk^2)$。考虑优化。我们记 $d=p-q$，此时 $p=(a_i+d)/2,q=(a_i-d)/2$，可以列出两个不等式：$0\le (a_i+d)/2\le k-j,0\le (a_i-d)/2\le j$，化简之后得到 $\max(-a_i,a_i-2j)\le d\le \min(2(k-j)-a_i,a_i)$。发现是转移到的点是一个区间，所以用差分做区间加法，最后前缀和一遍查询这个位置是否被转移到过即可。注意这里 $(a_i+d)$ 需要是偶数，所以需要保证 $d$ 和 $a_i$ 的奇偶性相同，所以前缀和和差分需要对奇偶分开。复杂度 $O(nk)$。

根据 $f_{n,0}$ 即可判断有无解，构造只需要倒着做求出每个位置的有几个加在奇数上，几个加在偶数上即可，然后正着推出 $a_{p,i}$，用 $k=1$ 的方式直接构造方案。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 5e6 + 10;
int n, K, A[N], opt[N];

vector<int> F[N]; int res[N], sum[2][N], lst[N];

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	int _; cin >> _;
	while (_ --) {
		cin >> n >> K;
		for (int i = 1; i <= n; i ++) cin >> A[i];
		for (int i = 0; i <= n; i ++) F[i].resize(K + 3);
		F[0][0] = 1;
		for (int i = 1; i <= n; i ++) {
			for (int j = 0; j <= K; j ++) if (F[i - 1][j]) {
				int l = max(A[i] - 2 * j, -A[i]), r = min(2 * (K - j) - A[i], A[i]);
				l = max(j + l, 0), r = min(j + r, K);
				if (((l - j) & 1) != (A[i] & 1)) ++ l;
				if (((r - j) & 1) != (A[i] & 1)) -- r;
				if (l <= r) F[i][l] ++, F[i][r + 2] --;
			}
			for (int j = 2; j <= K + 2; j ++) F[i][j] += F[i][j - 2];
			for (int j = 0; j <= K; j ++) F[i][j] = (F[i][j] > 0);
		}
		if (F[n][0]) {
			cout << "YES\n";
			int cur = 0;
			for (int i = n; i >= 1; i --) {
				opt[i] = -1;
				for (int p = 0; p <= A[i]; p ++) {
					int q = A[i] - p, t = cur - p + q;
					if (t < 0 || t > K || !F[i - 1][t] || p > K - t || q > t) continue;
					opt[i] = p; cur = t; break;
				}
			}
			for (int i = 0; i < K; i ++) sum[0][i] = res[i] = 0;
			for (int i = 1; i <= n; i ++) {
				int p = opt[i], q = A[i] - opt[i];
				for (int j = 0; j < K; j ++) {
					sum[1][j] = sum[0][j];
					if (q && (sum[0][j] & 1)) -- q, ++ sum[1][j];
					else if (p && !(sum[0][j] & 1)) -- p, ++ sum[1][j];
				}
				if (i != 1) {
					for (int j = 0; j < K; j ++) res[j] ^= lst[j];
				}
				for (int j = 0; j < K; j ++) 
					lst[j] = sum[1][j] - sum[0][j], sum[0][j] = sum[1][j], sum[1][j] = 0,
					cout << res[j];
				cout << "\n";
			}
		} else cout << "NO\n";
		for (int i = 0; i <= n; i ++) F[i].clear();
	}
	return 0;
}
```
