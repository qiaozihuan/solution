来补充一个 $\mathcal O(TV\log V)$ 题解。

考虑拆位。枚举 $k=0 \dots \log(V)$，然后计算有多少个六元组算出来的答案的第 $k$ 位为 $1$。

预处理 $cntI_{0/1,i}$ 表示有多少 $(I_0,I_1)$ 满足 $0 \le I_0 \le UI_0,0 \le I_1 \le UI_1$ 且 $|I_0-I_1|=i$ 且 $I_0 \oplus I_1$ 的第 $k$ 位为 $0/1$。$cntA,cntG$ 同理。显然这三个数组可以 $\mathcal O(V^2)$ 计算，这也原做法的瓶颈，我们一会把这个优化掉。

然后枚举这三个数组的第一维，总共 $8$ 种组合，然后要做的就是将三个数组做 max + 卷积。这部分显然可以通过前缀和优化至 $\mathcal O(V)$。

:::success[$\mathcal O(T V^2 \log V)$ 代码]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef unsigned long long ll;

const int N = 2048;

int A1, A2, B1, B2, C1, C2;
ll A[2][N], B[2][N], C[2][N];

ll solve() {
	cin >> A1 >> B1 >> C1 >> A2 >> B2 >> C2;
	ll res = 0;
	int n = max({A1, B1, C1, A2, B2, C2});
	int m = min({A1, B1, C1, A2, B2, C2});
	int K = log2(n) + 1;
	for (int k = 0; k < K; ++ k ) {
		memset(A, 0, sizeof A);
		memset(B, 0, sizeof B);
		memset(C, 0, sizeof C);
		
		for (int i = 0; i <= A1; ++ i )
			for (int j = 0; j <= A2; ++ j ) A[(i ^ j) >> k & 1][abs(i - j)] ++ ;
		for (int i = 0; i <= B1; ++ i )
			for (int j = 0; j <= B2; ++ j ) B[(i ^ j) >> k & 1][abs(i - j)] ++ ;
		for (int i = 0; i <= C1; ++ i )
			for (int j = 0; j <= C2; ++ j ) C[(i ^ j) >> k & 1][abs(i - j)] ++ ;
		
		ll ans = 0;
		for (bool a : {0, 1}) for (bool b : {0, 1}) for (bool c : {0, 1}) {
			ll suma = 0, sumb = 0, sumc = 0;
			for (int i = 0; i < 1 << K; ++ i ) {
				const bool o = a ^ b ^ c ^ (i >> k & 1);
				if (A[a][i]) {
					suma += A[a][i];
					if (o) ans += A[a][i] * sumb * sumc;
				}
				if (B[b][i]) {
					sumb += B[b][i];
					if (o) ans += B[b][i] * suma * sumc;
				}
				if (C[c][i]) {
					sumc += C[c][i];
					if (o) ans += C[c][i] * suma * sumb;
				}
			}
		}
		res += ans << k;
	}
	return res;
}

signed main() {
	int T;
	cin >> T;
	for (int i = 1; i <= T; ++ i ) cout << "Case #" << i << ": " << solve() << '\n';
	return 0;
}
```
:::

考虑如何 $\mathcal O(1)$ 计算这个东西的数量：

- $0 \le i \le n, 0 \le j \le m$；
- $|i-j|=d$；
- $i\oplus j$ 的第 $k$ 位为 $1$。

算出这个后，$i \oplus j$ 的第 $k$ 位为 $0$ 的用全集一减就出来了。

$i=j$ 的贡献是容易计算的，否则不妨假设 $i<j$，则 $j=i+d$。此时要求计算有多少 $i$ 满足：

- $0 \le i \le \min(n,m-d)$；
- $i \oplus (i+d)$ 第 $k$ 位为 $1$。

我们只需要关注二进制下第 $k$ 位。注意到，$i=0,1,\dots$ 的二进制下第 $k$ 位是 $2^k$ 个 $0$、$2^k$ 个 $1$、$2^k$ 个 $0$……交错出现的。手玩一下：

$$
\begin{matrix}
i: &000011110000111100001111\dots\\
i+d:& 111000011110000111100001\dots\\
i\oplus(i+d): &111011101110111011101110\dots
\end{matrix}
$$

注意到 $i \oplus (i+d)$ 存在一个 $2^k$ 的循环节！！想想为什么。首先 $i,i+d$ 都有一个 $2^{k+1}$ 的循环节，因此 $i \oplus (i+d)$ 也有 $2^{k+1}$ 的循环节。而在一段循环节中，$i$ 的后一半全是 $1$，因此异或相当于是把 $i+d$ 的后一半翻转。而 $i+d$ 的前一半与后一半完全相反，后一半翻转后就完全相同了。

因此可以直接计算出这一段长 $2^k$ 的循环节是什么，即它是由几个 $1$ + 几个 $0$ 构成，或者是由几个 $0$ + 几个 $1$ 构成。需要一点分讨，整个过程是 $\mathcal O(1)$ 的。然后计算前 $\min(n,m-d)$ 个数中有多少 $1$ 也是容易的。那么就做完了。

:::success[$\mathcal O(T V \log V)$ 代码]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef unsigned long long ll;

int A1, A2, B1, B2, C1, C2;

int calc(bool o, int k, int R, int d) {
	if (R < 0) return 0;
	R ++ ;
	int res = 0;
	
	int p = (1 << k) - d % (1 << k);
	int q = (1 << k) - p;
	if (d >> k & 1) {
		// 每段由 p 个 1 和 q 个 0 构成
		res = R / (1 << k) * p + min(R % (1 << k), p);
	} else {
		// 每段由 p 个 0 和 q 个 1 构成
		res = R / (1 << k) * q + (R % (1 << k) > p ? R % (1 << k) - p : 0);
	}
	
	if (!o) res = R - res;
	return res;
}

int calc(bool o, int k, int n, int m, int d) {
	int A = min(n, m - d);
	int B = min(m, n - d);
	if (d == 0) return o ? 0 : min(n, m) + 1;
	return calc(o, k, A, d) + calc(o, k, B, d);
}

ll solve() {
	cin >> A1 >> B1 >> C1 >> A2 >> B2 >> C2;
	ll res = 0;
	int n = max({A1, B1, C1, A2, B2, C2});
	int K = log2(n) + 1;
	for (int k = 0; k < K; ++ k ) {
		ll ans = 0;
		for (bool a : {0, 1}) for (bool b : {0, 1}) for (bool c : {0, 1}) {
			ll suma = 0, sumb = 0, sumc = 0;
			for (int i = 0; i < 1 << K; ++ i ) {
				const bool o = a ^ b ^ c ^ (i >> k & 1);
				int A = calc(a, k, A1, A2, i);
				int B = calc(b, k, B1, B2, i);
				int C = calc(c, k, C1, C2, i);
				if (A) {
					suma += A;
					if (o) ans += A * sumb * sumc;
				}
				if (B) {
					sumb += B;
					if (o) ans += B * suma * sumc;
				}
				if (C) {
					sumc += C;
					if (o) ans += C * suma * sumb;
				}
			}
		}
		res += ans << k;
	}
	return res;
}

signed main() {
	int T;
	cin >> T;
	for (int i = 1; i <= T; ++ i ) cout << "Case #" << i << ": " << solve() << '\n';
	return 0;
}
:::
