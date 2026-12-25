不难推出大致的 dp 式：

$$dp_i=\max(dp_{i-1},dp_{i-m}+\frac{x!}{m^m})$$

其中 $x$ 是前一段 $0$ 的个数。那其实到这里难点就显现出来了，我们必然需要高精度来维护这个 dp，复杂度至少是 $\mathcal{O}(nm)$ 的。而其他做法看上去也没什么前途。

于是考虑使用变进制高精度维护。具体地，先整体乘 $m^m$，定义变进制高精度第 $i$ 位满 $i+1$ 进 $1$，那么阶乘只有一个数位为 $1$。但是用主席树的话空间又倒闭了。

不妨返璞归真，暴力维护所有有值位置。我们接下来证明这样干是对的。

#### 1. 每个数的有值数位数不超过 $m+\mathcal{O}(\log n/\log\log n)$。

在转移过程中，每次加的阶乘都不会超过 $m!$，这也就意味着，即使将 $n-m$ 次 $+1$ 全部加在第 $m$ 位上，也最多进 $\mathcal{O}(\log n/\log\log n)$ 位，得证。

#### 2. 每个数的有值数位数不超过 $n/m$。

不妨假设每次加阶乘都会加一个有值位，建图，那么 $dp_i$ 的有值数位数每次 $+1$，都会导致下标减去 $m$。得证。

#### 3. 每个数的有值数位数为 $\mathcal{O}(\sqrt n)$。

结合以上两个结论即可。

#### 4. 同一时刻所有数的有效数位数为 $\mathcal{O}(n)$。

考虑转移 $i$ 时只维护 $i-m,i-m+1,\cdots,i-1$ 的 dp 值，那么数位总数为 $\mathcal{O}(n/m\times m)=\mathcal{O}(n)$。

所有进位操作全都暴力实现，时间复杂度不会超过每个数的数位数。于是我们在 $\mathcal{O}(n\sqrt n)$ 的时间复杂度与 $\mathcal{O}(n)$ 的空间复杂度内解决了该问题。
:::info[std]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;
typedef vector<pair<int, int>> Int;

const int MAXN = 5e5 + 10;
const int mod = 998244353;

inline 
int qpow(int b, int p) {
	int res = 1;
	for (; p; p >>= 1, b = (ll)b * b % mod) if (p & 1) res = (ll)res * b % mod;
	return res;
}

inline 
void add(Int &x, int k) {
	if (x.empty() || x.back().first > k) {
		return x.emplace_back(k, 1), void();
	}
	for (int i = 0; i < x.size(); i++) {
		if (x[i].first > k) continue;
		if (x[i].first == k) {
			++x[i].second; int j = i;
			for (; ; ) {
				int y = x[j].second; if (x[j].first >= y) break;
				if (j && x[j - 1].first == y) ++x[--j].second;
				else { x.insert(x.begin() + j, make_pair(y, 1)), i++; break; }
			}
			if (j < i) x.erase(x.begin() + j + 1, x.begin() + i + 1);
		} else x.insert(x.begin() + i, make_pair(k, 1)); break;
	}
}

int n, m, a[MAXN]; Int dp[MAXN];

int c0, cnt, c[MAXN], f[MAXN], ans;

int main() {
	scanf("%d%d", &n, &m), *f = 1;
	for (int i = 1; i <= n; i++) f[i] = (ll)f[i - 1] * i % mod;
	for (int i = 1; i <= n; i++) scanf("%d", &a[i]);
	for (int i = 1; i <= n; i++) {
		if (!a[i]) ++c0;
		else if (++c[a[i]] == 2) ++cnt;
		if (i >= m) {
			if (!cnt) dp[i] = dp[i - m], add(dp[i], max(c0, 1));
			if (dp[i] < dp[i - 1]) dp[i] = dp[i - 1];
			if (!a[i - m + 1]) --c0;
			else if (--c[a[i - m + 1]] == 1) --cnt;
			Int().swap(dp[i - m]);
		}
	}
	for (auto _ : dp[n]) ans = (ans + (ll)f[_.first] * _.second) % mod;
	printf("%lld", (ll)ans * qpow(qpow(m, mod - 2), m) % mod);
}
```
:::
