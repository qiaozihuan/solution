有点一些细节的宝宝题。

容易发现两个串的距离为他们按位异或的 popcount。

正难则反，考虑求出三个不等式都不成立的情况，用总数 $2^n$ 减去即为答案。发现每一位填的方案关于异或值的 popcount 只有四种情况：三个串这这一位都相等，三个串中第一/二/三个串这一位和另外两个不同。第一种情况，如果填入的数和三个串这一位相同那么对距离不贡献，否则到三个串的距离都贡献一；第二种情况，填入的数和不同的那个串的该位相同时会对另外两个串的距离贡献一，否则对不同的那个串的距离贡献一。我们记属于这一共四种情况的位置个数分别为 $c_0,c_1,c_2,c_3$。枚举 $c_0$ 这种情况下有 $i$ 位填的和三个串这一位都不同，枚举 $c_1$ 这种情况下有 $j$ 个位置填入的数和另外两个这一位相同的串的该位相同，$c_2,c_3$ 同理，对应枚举 $k,l$，此时到三个串的距离分别为 $i+j+(c_2-k)+(c_3-l)$，$i+(c_1-j)+k+(c_3-l)$，$i+(c_1-j)+(c_2-k)+l$。要求这三个距离分别大于 $r_1,r_2,r_3$，方案数贡献为 $\binom{c_0}{i}\binom{c_1}{j}\binom{c_2}{k}\binom{c_3}{l}$，暴力枚举 $i,j,k,l$ 可以做到 $O(n^4)$。

如果只枚举 $i,j$，列出上面三个不等式之后把 $k,l$ 移到一边，发现得到：$0\le k+l< i+j+c_2+c_3-r_1$，$r_2+j-i-c_1-c_3<k-l<c_1+c_2+i-j-r_3$，发现在 $k+l,k-l$ 两维上是一个矩形查询。枚举 $k,l$ 做二维前缀和即可。时间复杂度 $O(n^2)$。注意 $k-l$ 可能为负所以要下标加偏移量，细节有点但不多。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 1e4 + 10;
const ull MOD = 1e9 + 7;
ull Qpow(ull x, ull k, ull P) {
	ull res = 1, tmp = x;
	for (; k; k >>= 1, tmp = tmp * tmp % P) if (k & 1) res = res * tmp % P;
	return res;
}
int n, R1, R2, R3, C0, C1, C2, C3;
char S1[N], S2[N], S3[N];
ull fact[N], inv[N];
ull C(int n, int m) { return (n < m ? 0 : fact[n] * inv[m] % MOD * inv[n - m] % MOD); }
ull sum[N][N];
ull query(int x0, int x1, int y0, int y1) {
	x0 = max(x0, 0), x1 = min(x1, C2 + C3), y0 = max(y0, 0), y1 = min(y1, C2 + C3);
	if (x0 > x1 || y0 > y1) return 0;
	return ((ull)sum[x1 + 1][y1 + 1] + MOD + MOD + sum[x0][y0] - sum[x0][y1 + 1] - sum[x1 + 1][y0]) % MOD;
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n;
	cin >> R1; 
	for (int i = 1; i <= n; i ++) cin >> S1[i];
	cin >> R2; 
	for (int i = 1; i <= n; i ++) cin >> S2[i];
	cin >> R3; 
	for (int i = 1; i <= n; i ++) cin >> S3[i];
	for (int i = 1; i <= n; i ++) {
		C0 += (S1[i] == S2[i] && S1[i] == S3[i]);
		C1 += (S1[i] != S2[i] && S1[i] != S3[i]);
		C2 += (S2[i] != S1[i] && S2[i] != S3[i]);
		C3 += (S3[i] != S1[i] && S3[i] != S2[i]);
	}

	fact[0] = 1;
	for (int i = 1; i <= n; i ++) fact[i] = fact[i - 1] * i % MOD;
	inv[n] = Qpow(fact[n], MOD - 2, MOD);
	for (int i = n - 1; i >= 0; i --) inv[i] = (i + 1) * inv[i + 1] % MOD;
	ull Ans = 0;

	for (int k = 0; k <= C2; k ++) for (int l = 0; l <= C3; l ++)
		sum[k + l + 1][k - l + C3 + 1] = C(C2, k) * C(C3, l) % MOD;
	for (int k = 1; k <= C2 + C3 + 1; k ++) {
		for (int l = 1; l <= C2 + C3 + 1; l ++) (sum[k][l] += sum[k][l - 1]) %= MOD;
		for (int l = 1; l <= C2 + C3 + 1; l ++) (sum[k][l] += sum[k - 1][l]) %= MOD;
	}
	for (int i = 0; i <= C0; i ++) for (int j = 0; j <= C1; j ++) 
		Ans += query(0, C2 + C3 + i + j - R1 - 1, R2 - C1 + j - i + 1, i + C1 - j + C2 - R3 + C3 - 1)
			* C(C0, i) % MOD * C(C1, j) % MOD;

	cout << (Qpow(2, n, MOD) + MOD - Ans % MOD) % MOD << "\n";
	return 0;
}
```
