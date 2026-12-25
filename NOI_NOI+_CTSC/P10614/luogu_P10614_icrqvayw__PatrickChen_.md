提示：三倍经验为 P4590 和 P10614。核心算法为 dp 套 dp。  
另外，这篇题解跟前面投的[那篇](https://www.luogu.com.cn/article/f1xbg734)一模一样。

求 LCS 的值为 $k$ 的方案数，考虑设 $f_{i,j}$ 表示长度为 $i$ 时 LCS 为 $j$ 的方案数。

但是这样好像不能进行 dp，那么我们尝试更改状态设计，$f_{i,s}$ 表示长度为 $i$ 且 LCS 状态为 $s$ 的方案数。

然而我们仍然不知道这个状态 $s$ 如何设计使得它容易进行转移，并且容易进行统计答案。那么我们观察一下 LCS 是怎么 dp 的：

> $g_{i,j} = max\{g_{i-1,j},g_{i,j-1},g_{i-1,j-1}+[A_i=B_j]\}$

注意到 LCS 的 dp 数组有一个性质，就是 $g_{i,j-1}$ 与 $g_{i,j}$ 的差一定为 $1$ 或 $0$。  
我们还发现，如果我们要求 $g_i$ 那么我们就只需要知道 $g_{i-1}$、$A_i$ 和 $B$ 就可以求出了。

综合以上两点，我们可以对 $g$ 进行差分得到一个 01 串，然后对这个 01 串进行状压。  
我们发现，状压之后的这个东西似乎很好转移，非常适合作为上文提及状态 $s$。我们考虑枚举这个状态 $s$ 以及未知字符串下一个字符 $A_i$，然后进行一次 dp，我们就可以得到新状态 $s'$。  
最后在统计答案的时候，我们发现因为 $s$ 是 LCS 的 dp 数组的差分，所以状态为 $s$ 的 dp 数组的 LCS 值为 $popcount(s)$。于是 $ans_{poopcount(i)} =\sum f_{n,s}$ 即可。

综上，我们得到了一个神秘做法。不过如果每一次转移都进行一次 LCS 的 dp 的话，这道题会把这种做法[卡掉](https://www.luogu.com.cn/record/204465035)。

所以我们可以考虑建出一个 DFA，那么只需要在预处理 DFA 的时候进行 LCS 的 dp 即可。

最后给一下代码：

```cpp
#include <bits/stdc++.h>
#define endl '\n'

using namespace std;

using ll = long long;

const ll N = 35005, M = 105, P = 1e9 + 7;

int n, m, f[2][N], tmp1[M], tmp2[M];
ll ans[M], _next[N][26];
string s;

// 编码，对 dp 数组进行状压得到状态 s
ll encode(int a[]) {
	ll res = 0;
	for (int i = 0; i < m; ++i) res |= (a[i + 1] - a[i]) << i;
	return res;
}

// 解码，对状态 s 进行还原得到 dp 数组
void decode(int a[], ll res) {
	for (int i = 0; i < m; ++i) a[i + 1] = res >> i & 1;
	for (int i = 1; i <= m; ++i) a[i] += a[i - 1];
}

// LCS dp 预处理 DFA
ll calc(ll _hash, char ch) {
	decode(tmp1, _hash);
	for (int i = 1; i <= m; ++i) tmp2[i] = max({tmp2[i - 1], tmp1[i], tmp1[i - 1] + (ch == s[i])});
	_hash = encode(tmp2);
	return _hash;
}

void init() {}

void solve() {
	cin >> s >> n;
	m = s.size();
	s = " " + s;
	memset(ans, 0, sizeof ans);
	memset(f, 0, sizeof f);
	memset(_next, 0, sizeof _next);
	f[0][0] = 1;
	for (int i = 0; i < 1 << m; ++i) { // 枚举上一个状态
		// 枚举未知字符串的下一个字符 A_i，然后使用LCS dp 得到下一个状态 s' 并存入 DFA
		_next[i]['A' - 65] = calc(i, 'A');
		_next[i]['C' - 65] = calc(i, 'C');
		_next[i]['G' - 65] = calc(i, 'G');
		_next[i]['T' - 65] = calc(i, 'T');
	}
	for (int i = 1, now, last; i <= n; ++i) {
		now = i & 1, last = !now; // 滚动数组避免 MLE
		for (int j = 0; j < 1 << m; ++j) f[now][j] = 0; // 滚动数组初始化
		for (int j = 0; j < 1 << m; ++j) {
			// 枚举下一个字符 A_i，利用 DFA 进行转移
			(f[now][_next[j]['A' - 65]] += f[last][j]) %= P;
			(f[now][_next[j]['C' - 65]] += f[last][j]) %= P;
			(f[now][_next[j]['G' - 65]] += f[last][j]) %= P;
			(f[now][_next[j]['T' - 65]] += f[last][j]) %= P;
		}
	}
	for (int i = 0; i < 1 << m; ++i) (ans[__builtin_popcount(i)] += f[n & 1][i]) %= P; // 统计答案
	for (int i = 0; i <= m; ++i) cout << ans[i] << endl; // 输出
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	int _ = 1;
	cin >> _;
	init();
	while (_--) solve();
	return 0;
}
```
