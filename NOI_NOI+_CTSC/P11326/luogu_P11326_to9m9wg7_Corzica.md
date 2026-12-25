感觉，不如 T3。

考虑一个状态最终的胜负情况。

二进制下的异或可以看做加法，我们能得到这个序列最后的加和。所以 Alice 的操作不会改变最终的答案。

Bob 的操作只有在相邻两数均为 0 的情况下不会改变，因为每一个人的操作次数固定，所以我们能够知道 Bob 操作奇数/偶数次的时候 Alice 获胜。

如果需要 Bob 操作奇数次 $(0,0)$，我们可以说这种情况下一定输。因为 Bob 可以一直不操作 $(0,0)$，而如果 Bob 不得不操作 $(0,0)$，那么此时序列全为 0，Bob 已经赢了。

考虑其他情况下，如何要让 Bob 操作偶数次 $(0,0)$，首先想到一定是操作了 0 次，否则操作1 次之后 Bob 可以直接执行上述策略。

把所有 0,1 缩成一段，Alice 能赢当且仅当序列中最多有一个长度等于 2 的 0 段，不存在长度大于 2 的零段。

我们这时可以 dp 解决，分别设上一个是什么，有没有出现过长度为 2 的 0 段和所有数的和。暴力矩阵快速幂复杂度为 $O(8^3\sum m\log n)$。

使用光速幂的思路，预处出 $1$ 到 $10^5$，$10^5 \times 1$ 到 $10^5 \times 10^5$，$10^{10} \times 1$ 到 $10^{10} \times 10^5$ 的值。可以在常数次合并下得到矩阵，复杂度为 $O(8^2\sum m+8^3 \times 10^5)$。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
long long t, n, m;
const int mod = 1000000007;
struct Matrix {
	int h, l, data[10][10];
	inline Matrix operator* (const Matrix& p)const {
		Matrix ans;
		ans.h = h, ans.l = p.l;
		static __int128 op;
		for (int i = 1; i <= h; i++) {
			for (int j = 1; j <= p.l; j++) {
				op = 0;
				for (int k = 1; k <= l; k++) {
					op = op + data[i][k] * 1ll * p.data[k][j];
				}
				ans.data[i][j] = op % mod;
			}
		}
		return ans;
	}
};
Matrix f[100005], ff[100005], fff[100005];
Matrix ans, aans;
long long p, q;
inline void solve(long long p) {
	if (p % 100000) ans = ans * f[p % 100000];
	if ((p / 100000) % 100000) ans = ans * ff[(p / 100000) % 100000];
	if ((p / 10000000000ll)) ans = ans * fff[p / 10000000000ll];
}
inline int ksm(int p, int q) {
	int base = 1;
	while (q) {
		if (q & 1)base = base * 1ll * p % mod;
		q >>= 1;
		p = p * 1ll * p % mod;
	}
	return base;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	f[1].h = f[1].l = 8;
	for (int i = 0; i <= 1; i++) {
		for (int j = 0; j <= 1; j++) {
			for (int k = 0; k <= 1; k++) {
				f[1].data[i * 4 + 2 * j + k + 1][1 * 4 + 2 * j + (k ^ 1) + 1]++;
				if (i == 0) {
					if (j == 0) {
						f[1].data[i * 4 + 2 * j + k + 1][2 * 1 + k + 1]++;
					}
				} else {
					f[1].data[i * 4 + 2 * j + k + 1][2 * j + k + 1]++;
				}
			}
		}
	}
	for (int i = 2; i <= 100000; i++) {
		f[i] = f[i - 1] * f[1];
	}
	ff[1] = f[100000];
	for (int i = 2; i <= 100000; i++) {
		ff[i] = ff[i - 1] * ff[1];
	}
	fff[1] = ff[100000];
	for (int i = 2; i <= 100000; i++) {
		fff[i] = fff[i - 1] * fff[1];
	}
	cin >> t;
	while (t--) {
		cin >> n >> m;
		memset(ans.data, 0, sizeof(ans.data));
		ans.h = 1, ans.l = 8;
		ans.data[1][5] = 1;
		long long lst = 0;
		for (int i = 1; i <= m; i++) {
			cin >> p >> q;
			solve(p - lst - 1);
			lst = p;
			aans = ans;
			memset(ans.data, 0, sizeof(ans.data));
			for (int j = 0; j <= 1; j++) {
				for (int u = 0; u <= 1; u++) {
					for (int v = 0; v <= 1; v++) {
						if (q) {
							ans.data[1][1 * 4 + 2 * u + (v ^ 1) + 1] = (ans.data[1][1 * 4 + 2 * u + ( v ^ 1) + 1] + aans.data[1][j * 4 + u * 2 + v + 1]) % mod;
						} else {
							if (j == 1) {
								ans.data[1][2 * u + v  + 1] = (ans.data[1][2 * u + v  + 1] + aans.data[1][j * 4 + u * 2 + v + 1]) % mod;
							} else if (u == 0) {
								ans.data[1][2 + v  + 1] = (ans.data[1][2 + v  + 1] + aans.data[1][j * 4 + u * 2 + v + 1]) % mod;
							}
						}
					}
				}
			}
		}
		solve(n - lst);
		long long cnt = 0, ct = 1 ^ (((n - 1) / 2) & 1);
		for (int j = 0; j <= 1; j++) {
			for (int k = 0; k <= 1; k++) {
				cnt = (cnt + ans.data[1][j * 4 + 2 * k + ct + 1]) % mod;
			}
		}
		cout << cnt * 1ll * ksm(2, m) % mod << "\n";
	}
}


```
