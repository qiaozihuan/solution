### P8859 冒泡排序

[$\text{Link}$](https://www.luogu.com.cn/problem/P8859)

哥们又来做拼好题了。

- $type=1$：

  考虑从大到小往序列里插数，一个数需要进行冒泡操作当且仅当它前面有比它大的数，那么设 $dp(i,j)$ 表示当前插到第 $i$ 大的数，需要的操作数为 $j$ 的序列数，转移为：
  $$
  dp(i,j)=dp(i-1,j)+dp(i-1,j-1)\times(i-1)
  $$
  直接 $O(n^2)$ 转移即可。

- $type=2$：

  事实上本题的难点在这。我们先转化一下，把需要操作的数改为不需要操作的数，此时会发现不需要操作的数就是前缀最大值所在位置。这启发我们建出笛卡尔树，而前缀最大值个数就是左链上的节点个数。

  考虑将一个数从开头放到结尾对笛卡尔树的影响是什么，事实上就是把左链最下面的节点放到根节点的右子树，然后把这个节点的右子树接到原来的父亲下面。所以实际上对于一棵笛卡尔树，其最多的不需要操作的数的个数就是走到某个节点过程中往左走的次数。

  那么我们考虑对笛卡尔树 dp，先钦定 $n$ 为根，且它只有左子树，这样圆排列就可以转化为排列了。设 $dp(i,j)$ 表示 $i$ 个点构成的笛卡尔树，最多的不需要操作的数的个数为 $j$ 的方案数。容易得到转移方程：
  $$
  dp(i,\max(p+1,q))=\sum_{j=0}^{i-1} \binom{i-1}{j}\times dp(j,p)\times dp(i-j-1,q)
  $$
  直接转移是 $O(n^4)$ 的，无法通过，不过容易用前缀和优化至 $O(n^3)$。

```cpp
#include <bits/stdc++.h>
#define il inline

using namespace std;

const int Maxn = 5e2 + 5;
const int Inf = 2e9;
const int Mod = 1e9 + 7;
il int Add(int x, int y) {return x + y >= Mod ? x + y - Mod: x + y;} il void pls(int &x, int y) {x = Add(x, y);}
il int Del(int x, int y) {return x - y < 0 ? x - y + Mod : x - y;} il void sub(int &x, int y) {x = Del(x, y);}
il int qpow(int a, int b) {int res = 1; for(; b; a = 1ll * a * a % Mod, b >>= 1) if(b & 1) res = 1ll * res * a % Mod; return res;}
il int Inv(int a) {return qpow(a, Mod - 2);}
template <typename T> il void chkmax(T &x, T y) {x = (x >= y ? x : y);}
template <typename T> il void chkmin(T &x, T y) {x = (x <= y ? x : y);}
template <typename T>
il void read(T &x) {
	x = 0; char ch = getchar(); bool flg = 0;
	for(; ch < '0' || ch > '9'; ch = getchar()) flg = (ch == '-');
	for(; ch >= '0' && ch <= '9'; ch = getchar()) x = (x << 1) + (x << 3) + (ch ^ 48);
	flg ? x = -x : 0;
}
template <typename T>
il void write(T x, bool typ = 1) {
	static short Stk[50], Top = 0;
	x < 0 ? putchar('-'), x = -x : 0;
	do Stk[++Top] = x % 10, x /= 10; while(x);
	while(Top) putchar(Stk[Top--] | 48);
	typ ? putchar('\n') : putchar(' ');
}
il void IOS() {ios::sync_with_stdio(0); cin.tie(0), cout.tie(0);}
il void File() {freopen("in.txt", "r", stdin); freopen("out.txt", "w", stdout);}
bool Beg;

int n, k, typ;

namespace S1 {
	int dp[Maxn][Maxn];
	void main() {
		dp[0][0] = 1;
		for(int i = 1; i <= n; i++) {
			for(int j = 0; j <= k; j++) {
				dp[i][j] = Add(dp[i - 1][j], 1ll * dp[i - 1][j - 1] * (i - 1) % Mod);
			}
		}
		write(dp[n][k]);
	}
}

namespace S2 {
	int dp[Maxn][Maxn];
	int fac[Maxn], inv[Maxn];
	void init() {
		fac[0] = 1; for(int i = 1; i <= n; i++) fac[i] = 1ll * fac[i - 1] * i % Mod;
		inv[n] = Inv(fac[n]); for(int i = n; i >= 1; i--) inv[i - 1] = 1ll * inv[i] * i % Mod;
	}
	int C(int n, int m) {
		if(n < 0 || m < 0 || n < m) return 0;
		return 1ll * fac[n] * inv[m] % Mod * inv[n - m] % Mod;
	}
	void main() {
		init();
		k = n - k - 1, n--;
		for(int i = 0; i <= n; i++) dp[0][i] = 1;
		for(int i = 1; i <= n; i++) {
			for(int j = 0; j < i; j++) {
				for(int p = 1; p <= k; p++) {
					pls(dp[i][p], 1ll * C(i - 1, j) * dp[j][p - 1] % Mod * dp[i - j - 1][p] % Mod);
				}
			}
		}
		write(Del(dp[n][k], dp[n][k - 1]));
	}
}

bool End;
il void Usd() {cerr << (&Beg - &End) / 1024.0 / 1024.0 << "MB " << (double)clock() * 1000.0 / CLOCKS_PER_SEC << "ms\n"; }
int main() {
	read(n), read(k), read(typ);
	if(typ == 1) S1::main();
	else S2::main();
    Usd();
	return 0;
}


```
