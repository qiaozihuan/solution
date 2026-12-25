这个做法做的稍复杂，稍后会添加更简单的做法。

在 $01$ 串的视角考虑操作。

$-\operatorname{lowbit}$ 的操作相当于把最后一个 $1$ 置为 $0$。

$+\operatorname{lowbit}$ 的操作相当于把最后一个 $1$ 对应的连续段置为 $0$，并在连续段之前的一个 $0$ 变为 $1$。

那么给定 $x$ 时最优策略为，假如 $\operatorname{lowbit}$ 的前一位为 $1$，那么使用 $+\operatorname{lowbit}$ 操作，否则使用 $-\operatorname{lowbit}$ 操作。注意在连续段包含 $\operatorname{lowbit}(y)$ 时，只能一直用 $-\operatorname{lowbit}$。若 $-\operatorname{lowbit}$ 后 $\operatorname{lowbit}(x)>\operatorname{lowbit}(y)$，也只能一直 $+\operatorname{lowbit}$。

令 $p$ 为 $\operatorname{lowbit}(x)$ 对应的位。

注意到上面的特判很不优美，所以考虑枚举 $[x,p]$，满足全 $0$ 或全 $1$，那么 $[1,x)$ 就要使得最高位为 $0$ 或者 $1$，且其他均为 $0$。

考虑通过 $x$ 的形态给出答案，注意到单个 $1$ 能造成 $1$ 的贡献，一个 $1$ 的连续段能造成 $2$ 的贡献。但是对于形如 $110111$ 的串 ，可以省 $1$ 的贡献。

考虑把这个贡献转为更容易计数的形式，注意到我们只用观察长度为 $3$ 的子串作为代表元即可。所以我们在状态中记录前 $2$ 位。

定义一个广义连续段为一些 $1$ 的连续段，中间只有一个 $0$ 隔开。

注意到这个连续段如果形如 $10101$ 那么代价为 $1$ 的个数，但如果出现了 $101011$ 那么有一次额外代价。

所以我们设 $f_{i,j,0/1/2/3,0/1}$ 表示：

- 当前填了前 $i$ 位。
- 算到了 $j$ 的操作次数。
- 前两位状态为 $00/01/10/11$。
- 当前这个广义连续段是否出现了 $11$。

转移直接枚举下一位即可。

注意到这个东西是可以预处理的，所以可以做到 $O(n^2+Tn)$。

code（by ToBeDetermined）：

```cpp
#include <bits/stdc++.h>

#define rep(i, s, e) for(int i = s; i <= (e); ++i)
#define fep(i, s, e) for(int i = s; i < (e); ++i)
#define _rep(i, s, e) for(int i = s; i >= (e); --i)
#define _fep(i, s, e) for(int i = s; i > (e); --i)

// #define int long long
#define pii pair<int, int>

using namespace std;

constexpr int inf = numeric_limits<int>::max() >> 1;
constexpr int ninf = numeric_limits<int>::min() >> 1;
constexpr int mod = 1000000007;
constexpr double eps = 1e-9;

void M(int &x) { x -= (x >= mod ? mod : 0); }

int n, k, val[8], f[3005][3005][5][2], z, ans;
string s;

void solve() {
	cin >> n >> k >> s, n = ans = 0;
	while(s.back() == '0') ++n, s.pop_back();
	k = min(n, k);
	rep(i, 0, k) {
		M(ans += f[n - i][k - i][0][0]);
		M(ans += f[n - i][k - i][2][0]);
		M(ans += f[n - i][k - i][2][1]);
		M(ans += f[n - i][k - i][1][0]);
		M(ans += f[n - i][k - i + 1][1][1]);
		M(ans += f[n - i][k - i + 1][3][1]);
	}
	cout << ans << '\n';
	return;
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	n = 3000;
	f[0][0][0][0] = 1;
	fep(i, 0, n) rep(j, 0, i) {
		M(f[i + 1][j][0][0] += f[i][j][0][0]);
		M(f[i + 1][j + 1][1][0] += f[i][j][0][0]);
		M(f[i + 1][j][2][0] += f[i][j][1][0]);
		M(f[i + 1][j + 1][3][1] += f[i][j][1][0]);
		M(f[i + 1][j][2][1] += f[i][j][1][1]);
		M(f[i + 1][j][3][1] += f[i][j][1][1]);
		M(f[i + 1][j][0][0] += f[i][j][2][0]);
		M(f[i + 1][j + 1][1][0] += f[i][j][2][0]);
		M(f[i + 1][j][0][0] += f[i][j][2][1]);
		M(f[i + 1][j + 1][1][1] += f[i][j][2][1]);
		M(f[i + 1][j][2][1] += f[i][j][3][1]);
		M(f[i + 1][j][3][1] += f[i][j][3][1]);
	}
	rep(i, 0, n) rep(j, 1, i + 1) rep(k, 0, 3) rep(x, 0, 1) M(f[i][j][k][x] += f[i][j - 1][k][x]);
	int T = 1; cin >> T;
	while(T--) solve();
	return 0;
}
```
