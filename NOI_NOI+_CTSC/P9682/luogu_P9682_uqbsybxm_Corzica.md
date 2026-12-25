首先观察这种粒子碰撞的性质。

我们可以将向右侧的粒子当成一个序列，先后拿向左的粒子去撞击这个序列。

每次这样的撞击之后，原序列最左侧的粒子会向左移动离开这个序列，而新粒子会在原序列的最右侧加入。

我们还可以看到，粒子最终是 A 子还是 B 子，取决于所撞击序列中的电荷，而每一个粒子只会和序列中左侧和右侧的粒子进行若干次撞击，粒子的电荷又无法改变。

于是我们便可以枚举每一个粒子及其左右侧粒子的初始电荷，再预处理以下两个值：

**进序列前有 $x$ 个粒子的方案数**与**进序列后有 $x$ 个粒子前来撞击的方案数**。

于是我们就可以再枚举进序列前的电子个数，根据以上两个值计算出会有贡献的情况个数，即可完成本题。

时间复杂度 $O(n^2)$。

代码如下（很丑，常数很大）。
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
string s;
int n;
ll jie[2005], inv[2005], f[2005][2005], g[2005][2005];//f数组为预处理的第一个值,g数组为预处理的第二个值
const ll mod = 998244353;
ll ksm(ll p, ll q) {
	ll base = 1;
	while (q) {
		if (q & 1) base = base * p % mod;
		q >>= 1;
		p = p * p % mod;
	}
	return base;
}
inline vector<int> gs(char s) {
	if (s == '-') return vector<int> {0};
	if (s == '+') return vector<int> {1};
	return vector<int> {0, 1};
}
inline ll getf(int p, int q, int w) {
	if (p == 0) return f[p][q];
	if (s[p] == '?') {
		if (w == 0) {
			return f[p - 1][q - 1];
		} else {
			return f[p - 1][q];
		}
	} else {
		return f[p][q];
	}
}
inline ll getg(int p, int q, int w) {
	if (p == n + 1) return g[p][q];
	if (s[p] == '?') {
		if (w == 1) {
			return g[p + 1][q - 1];
		} else {
			return g[p + 1][q];
		}
	} else {
		return g[p][q];
	}
}//要注意这两个get处的细节
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> s;
	n = s.size();
	s = '+' + s;
	s = s + '+';
	jie[0] = 1;
	for (int i = 1; i <= n; i++) {
		jie[i] = jie[i - 1] * i % mod;
	}
	inv[n] = ksm(jie[n], mod - 2);
	for (int i = n - 1; i >= 0; i--) {
		inv[i] = (inv[i + 1] * (i + 1) % mod);
	}
	f[0][0] = g[n + 1][0] = 1;
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= i; j++) {
			if (s[i] == '?') {
				f[i][j] = f[i - 1][j];
				if (j) f[i][j] = (f[i][j] + f[i - 1][j - 1]) % mod;
			} else if (s[i] == '-') {
				if (j)f[i][j] = f[i - 1][j - 1];
			} else {
				f[i][j] = f[i - 1][j];
			}
		}
	}
	for (int i = n; i >= 1; i--) {
		for (int j = 0; j <= n - i + 1; j++) {
			if (s[i] == '?') {
				g[i][j] = g[i + 1][j];
				if (j) g[i][j] = (g[i][j] + g[i + 1][j - 1]) % mod;
			} else if (s[i] == '+') {
				if (j)g[i][j] = g[i + 1][j - 1];
			} else {
				g[i][j] = g[i + 1][j];
			}
		}
	}
	for (int i = n; i >= 1; i--) {
		for (int j = n; j >= 0; j--) {
			g[i][j] = (g[i][j] + g[i][j + 1]) % mod;
		}
	}
	ll ans = 0, p, q, x, y;
	for (int i = 1; i <= n; i++) {
		for (auto u : gs(s[i - 1])) {
			for (auto v : gs(s[i])) {
				for (auto w : gs(s[i + 1])) {
					p = (u != v), q = (v != w);
					for (int j = (u == 0); j < i; j++) {
						if ((j * p + (j + (v == 0)) * q) % 2 == 1) {
							ans += getf(i - 1, j, u) * getg(i + 1, j + (v == 0), w) % mod;
							ans %= mod;
						}
					}
				}
			}
		}
	}
	cout << ans;
}
```
