### P9522 [JOISC 2022] 错误拼写

[$\text{Link}$](https://www.luogu.com.cn/problem/P9522)

分析一下题目中给出的条件 $T_{A_j}\le T_{B_j}$，我们先假设 $A_j< B_j$，那么这个条件的含义就是在区间 $[A_j,B_j]$ 中，第一个不满足 $s_i=s_{i+1}$ 的 $i$ 满足 $s_i>s_{i+1}$；否则的话就是反过来，表示在区间 $[B_j,A_j]$ 中第一个不满足的 $i$ 满足 $s_i<s_{i+1}$。

我们把两种约束条件分开看，分别叫第一类约束和第二类约束。接下来直接 dp，设 $dp(i,j)$ 表示枚举到第 $i$ 位，当前字符为 $j$ 的方案数。观察到上面的约束条件实际上只关注连续段的交界处的字符大小关系，所以转移的时候我们也只需要考虑连续段即可。接下来分类讨论：

- 当 $s_i=s_{i+1}$ 时，显然这样填不会影响任何约束条件，直接转移即可：$dp(i+1,j)\leftarrow dp(i,j)$。

- 当 $s_{i}> s_{i+1}$ 时，此时说明我们的一个连续段结束了，枚举上一个连续段的结尾 $k$，则当前连续段就是 $[k+1,i]$。由于 $s_{i}>s_{i+1}$，所以说明如果一个约束条件 $[l,r]$ 如果满足 $l\in [k+1,i],r\in [i+1,n]$，那么它必须是第一类约束。

  换句话来讲，对于所有满足 $r\ge i+1,l\le i$ 的第二类约束，$k+1$ 都要小于 $l$。那么不难发现所有合法的 $k$ 构成了一段区间，设其为 $[p,i-1]$，这个可以用 `set` 维护出来。

  然后考虑转移，由于 $s_i>s_{i+1}$，所以枚举 $s_{i+1}$ 为 $x$，那么转移就是 $dp(i+1,x)\leftarrow \sum dp(k+1,j)-dp(k,j)$。由于 $k$ 构成一段区间，所以中间的 dp 值应该全部消掉了，所以最后的转移就是 $dp(i+1,x)\leftarrow dp(i,j)-dp(p,j)$。再用后缀和优化一下就可以做到 $O(|\Sigma|)$ 转移了。

- 当 $s_i<s_{i+1}$ 时，与第二类情况类似，不再赘述。

于是我们可以在 $O(n|\Sigma|+n\log n)$ 的复杂度内完成这个 dp，可以通过。

```cpp
#include <bits/stdc++.h>
#define il inline

using namespace std;

const int Maxn = 5e5 + 5;
const int Inf = 2e9;
const int Mod = 1e9 + 7;
il int Add(int x, int y) {return x + y >= Mod ? x + y - Mod: x + y;} il void pls(int &x, int y) {x = Add(x, y);}
il int Del(int x, int y) {return x - y < 0 ? x - y + Mod : x - y;} il void sub(int &x, int y) {x = Del(x, y);}
il int max(int x, int y) {return x >= y ? x : y;} il void chkmax(int &x, int y) {x = (x >= y ? x : y);}
il int min(int x, int y) {return x <= y ? x : y;} il void chkmin(int &x, int y) {x = (x <= y ? x : y);}
il int qpow(int a, int b) {int res = 1; for(; b; a = 1ll * a * a % Mod, b >>= 1) if(b & 1) res = 1ll * res * a % Mod; return res;}
il int Inv(int a) {return qpow(a, Mod - 2);}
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

int n, m;
int dp[Maxn][26], g[26];
vector <int> l1[Maxn], l2[Maxn];
int sz1[Maxn], sz2[Maxn];
multiset <int> s1, s2;

bool End;
il void Usd() {cerr << (&Beg - &End) / 1024.0 / 1024.0 << "MB " << (double)clock() * 1000.0 / CLOCKS_PER_SEC << "ms\n"; }
int main() {
	read(n), read(m);
	for(int i = 1, a, b; i <= m; i++) {
		read(a), read(b);
		if(a < b) sz1[a]++, l1[b].push_back(a);
		else sz2[b]++, l2[a].push_back(b);
	}
	s1.insert(0), s2.insert(0);
	for(int i = 0; i < 26; i++) dp[1][i] = 1;
	for(int i = 1; i < n; i++) {
		for(int j = 1; j <= sz1[i]; j++) s1.insert(i);
		for(int j = 1; j <= sz2[i]; j++) s2.insert(i);
		int k = *(--s2.end()), sm = 0;
		for(int j = 0; j < 26; j++) g[j] = Del(dp[i][j], dp[k][j]);
		for(int j = 25; j >= 0; j--) pls(dp[i + 1][j], sm), pls(sm, g[j]);
		k = *(--s1.end()), sm = 0;
		for(int j = 0; j < 26; j++) g[j] = Del(dp[i][j], dp[k][j]);
		for(int j = 0; j < 26; j++) pls(dp[i + 1][j], sm), pls(sm, g[j]);
		for(int j = 0; j < 26; j++) pls(dp[i + 1][j], dp[i][j]);
		for(auto j : l1[i + 1]) s1.erase(s1.find(j));
		for(auto j : l2[i + 1]) s2.erase(s2.find(j));
	}
	int ans = 0;
	for(int i = 0; i < 26; i++) pls(ans, dp[n][i]);
	write(ans);
	Usd();
	return 0;
}
```
