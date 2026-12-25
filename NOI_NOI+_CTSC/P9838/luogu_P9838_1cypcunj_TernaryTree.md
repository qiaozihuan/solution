~~题目背景由真实事件改编，也可能未经改编，大家不妨猜一下小 R 和小 H 是谁~~

先来明确一点定义。定义一个排列为 $p$，其每个元素的优美度构成的序列为 $q$，定义 $q$ 中数字 $i$ 出现的次数为 $cnt_i$。

首先考虑一个 $q$ 序列可以被还原成几个 $p$ 序列。$q$ 中每个相同的数字都可以被替换为 $p$ 中未被选择过的优美度为其自身的数，所以方案数是

$$\prod cnt_i!$$

接下来解决 $cnt_i$ 的计算问题。若 $1+\operatorname{lowbit}(p_i)=q_i$，则有 $p_i=2^{q_i-1}\cdot (2k+1)$，其中 $k$ 为非负整数。通过解不等式，得到 $cnt_i=\left\lfloor\dfrac{n+2^{i-1}}{2^i}\right\rfloor$。

上面那个阶乘的柿子引导我们去思考，对于一个非常大的 $n$ 结果会如何。那么就是，当我们按总优美度最小的方案填入 $q$ 中，这个 $q$ 所对应的 $p$ 个数就足够多以至于远远大于我们的 $k$ 了。通过计算/打表可以得出，当 $n\gt 28$ 时，最小值的个数已经超过了 $10^{18}$。于是对于这种情况，我们只需要构造出其最小值即可。

进行一个套路式贡献的拆。一个数的优美度被计算到答案里，当且仅当选择的区间包含它；而包含它的区间是 $i\cdot (n-i+1)$ 个。这是一个单峰函数，越往中心的 $i$ 其值越大。而为了让答案最小，我们显然要把 $q$ 值最大的放在两边，把最小的放在中间。通过枚举 $\log V\to 1$ 的 $q$ 值，维护前面放了几个，计算出这一次选择的 $q$ 值放在哪两段区间（因为显然是一左一右，放在两边），推一小段柿子即可得到这个值的贡献。在代码中，这一部分实现了函数 `F` 和 `calc`。

接下来考虑如何解决 $n\le 28$ 的部分。这个时候只会有 $5$ 种 $q$ 值，即 $1\sim 5$。我们考虑一个 dp：令 $f_{i,j_1,j_2,j_3,j_4,j_5,z}$ 表示前 $i$ 个位置，填了 $j_1$ 个 $1$，$j_2$ 个 $2$，以此类推；并且所有位置上的数乘上其贡献（即 $i(n-i+1)$）的和是 $z$ 的 $q$ 个数。注意到 $j1$ 是没用的，因为 $j_1=i-j_2-j_3-j_4-j_5$；其次 $i$ 可以通过滚动数组滚掉。又 $28$ 以内 $cnt_2\le 7$，$cnt_3\le 4$，$cnt_4\le 2$，$cnt_5\le 1$，并且计算/打表出 $z$ 最大就 $6\times 10^3$，我们把 dp 数组压缩到了 $8\times5\times3\times2\times(6\times 10^3)$ 的大小。此处的转移是简单的。

最后计算答案时，从 $0\sim 6\times 10^3$ 枚举 $z$，查看 $f_{cnt_2,cnt_3,cnt_4,cnt_5,z}$ 乘上一个 $q$ 对应的方案数是否 $\le k$，若成立输出 $z$，否则将减去对应的个数即可。

最后是有趣的时间复杂度分析。对于 $n\gt 28$ 的部分，复杂度为 $\Theta(\log V)$；对于 $\le 28$ 的部分，我们有 $6$ 维的 dp，其中 $z$ 的理论上界甚至还是 $n^3$ 的。这就是高贵的 $\Theta(n^8)$ 吗？这个 $8$ 哪来的？这不是 $3+\log n$ 吗？更搞笑了，复杂度是高贵的 $\Theta(n^{3+\log n})$。然而实际上远远跑不满，因为 $j_k$ 带一个 $\dfrac{1}{2^k}$ 的常数，总共就是 $\dfrac{1}{2^{15}}$。再加上那个 $n^3$ 实际上只有 $6\times 10^3$，也让这个 dp 做法成为一道常数神题。

最后 Ri 好闪，拜谢 Ri。

代码及考场题解：

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int mod = 998244353;
const int inv2 = 499122177;
const int inv6 = 166374059;
const int maxn = 30;

int Q, n, k;

int F(int l, int r, int n) {
	int s1 = (n + 1) % mod * ((l % mod + r % mod) % mod) % mod * ((r % mod - l % mod + mod + 1) % mod) % mod * inv2 % mod;
	l--;
	int s2 = r % mod * ((r + 1) % mod) % mod * ((r * 2 % mod + 1) % mod) % mod * inv6 % mod;
	int s3 = l % mod * ((l + 1) % mod) % mod * ((l * 2 % mod + 1) % mod) % mod * inv6 % mod;
	return ((s1 - s2 + mod) % mod + s3) % mod;
}

int calc(int n) {
	int l = 0, r = n + 1, c = 0;
	for (int i = 62; i >= 1; i--) {
		int s = (n / (1ll << (i - 1)) + 1) / 2;
		if (!s) continue;
		if (l == n - r + 1) {
			(c += (F(l + 1, l + s / 2, n) + F(r - s + s / 2, r - 1, n)) % mod * i % mod) %= mod;
			l += s / 2;
			r -= s - s / 2;
		} else {
			(c += (F(l + 1, l + s - s / 2, n) + F(r - s / 2, r - 1, n)) % mod * i % mod) %= mod;
			l += s - s / 2;
			r -= s / 2;
		}
	}
	return c;
}

int f[8][5][3][2][6011];
int g[8][5][3][2][6011];

signed main() {
	freopen("npc.in", "r", stdin);
	freopen("npc.out", "w", stdout);
	cin >> Q;
	while (Q--) {
		cin >> n >> k;
		if (n > 28) {
			cout << calc(n) << endl;
		} else {
			int c1 = (n / 1 + 1) / 2;
			int c2 = (n / 2 + 1) / 2;
			int c3 = (n / 4 + 1) / 2;
			int c4 = (n / 8 + 1) / 2;
			int c5 = (n / 16 + 1) / 2;
			memset(f, 0, sizeof(f));
			f[0][0][0][0][0] = 1;
			for (int i = 1; i <= n; i++) {
				memset(g, 0, sizeof(g));
				for (int j2 = 0; j2 <= min(c2, i); j2++) {
					for (int j3 = 0; j3 <= min(c3, i - j2); j3++) {
						for (int j4 = 0; j4 <= min(c4, i - j2 - j3); j4++) {
							for (int j5 = 0; j5 <= min(c5, i - j2 - j3 - j4); j5++) {
								int j1 = i - j2 - j3 - j4 - j5; 
								for (int z = 0; z <= 6000; z++) {
									if (z >= 1 * i * (n - i + 1)) (g[j2][j3][j4][j5][z] += f[j2][j3][j4][j5][z - 1 * i * (n - i + 1)]) %= mod;
									if (z >= 2 * i * (n - i + 1)) (g[j2][j3][j4][j5][z] += f[j2 - 1][j3][j4][j5][z - 2 * i * (n - i + 1)]) %= mod;
									if (z >= 3 * i * (n - i + 1)) (g[j2][j3][j4][j5][z] += f[j2][j3 - 1][j4][j5][z - 3 * i * (n - i + 1)]) %= mod;
									if (z >= 4 * i * (n - i + 1)) (g[j2][j3][j4][j5][z] += f[j2][j3][j4 - 1][j5][z - 4 * i * (n - i + 1)]) %= mod;
									if (z >= 5 * i * (n - i + 1)) (g[j2][j3][j4][j5][z] += f[j2][j3][j4][j5 - 1][z - 5 * i * (n - i + 1)]) %= mod;
								}
							}
						}
					}
				}
				memcpy(f, g, sizeof(g));
			}
			int mul = 1;
			for (int i = 1; i <= c1; i++) mul = mul * i;
			for (int i = 1; i <= c2; i++) mul = mul * i;
			for (int i = 1; i <= c3; i++) mul = mul * i;
			for (int i = 1; i <= c4; i++) mul = mul * i;
			for (int i = 1; i <= c5; i++) mul = mul * i;
			for (int z = 0; z <= 6000; z++) {
				__int128 v = (__int128) f[c2][c3][c4][c5][z] * mul;
				if (k <= v) {
					cout << z << endl;
					break;
				} else {
					k -= v;
				}
			}
		}
	}
	return 0;
}
/*
首先进行一个贡献的拆：每个位置对排列的贡献是 (1 + log lowbit p_i) * i * (n - i + 1)
考虑对于一个 lowbit 序列，对应的排列有多少个。
这是某个经典的组合柿子：\prod (cnt_i)!$
其中 cnt_i 表示该序列中同样的数出现次数。
而 n > 28 时这个东西就 3e17 了，乘上方案数 > 1e18，所以直接求其最小值即可。具体地，从大到小两边填即可。
n <= 28 时就 dp。f[i][j1..j5][z] 表示前 i 个里面，有 j_k 个 1 + log lowbit 为 k，所有贡献为 z 的情况。
首先我们可以压掉 j1，因为 j1 可以通过 i, j2..j5 求出。
然后 i 可以滚动数组掉。
dp 数组变为 f[j2..j5][z]。更具体地，由于 28 以内 1 + log lowbit 为 2,3,4,5 的分别最多 7,4,2,1 个，并且打表发现 ans 大概不会超过 7e3，所以开 f[8][5][3][2][7e3] 即可。 
最后通过遍历最终 dp 数组计算第 k 名即可。
时间复杂度：
当 n > 28 时 O(log V)
当 n <= 28 时 O(n^5 ans)，ans 理论上界是 5n^3 实际上才 7e3，而且这个 n^5 带一个大概 1/2^15 的常数，非常的搞笑。 
哎呀，这个 5 是哪里来的呢，明明就是 logn 对吧。所以复杂度是 O(Qn^{logn + 3})，哈哈。 
*/
```
