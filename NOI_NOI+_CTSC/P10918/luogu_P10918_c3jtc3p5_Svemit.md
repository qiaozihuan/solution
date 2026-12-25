考虑一个 $a_i$ 会向怎样的 $j$ 连边。

满足 $a_i \times x \equiv j \pmod m$，设 $a_i \times x = y \times m + j$，即 $a_i \times x - y \times m = j$ 有解。

根据裴蜀定理只需要 $\gcd(a_i, m) | j$ 就会有解。

于是我们得到 $a_i$ 连出去的边满足 $j$ 是 $\gcd(a_i, m)$ 的倍数。

把题目转换为给定一个数，他会向自己的倍数连边。

那么左部点成功被降到了 $d(m)$ 级别。

此时右部点 $m$ 的点数依旧不可接受，仍然考虑只保留 $m$ 的因数。

对于 $u | v,u | m$，可以推出 $u | \gcd(v, m)$，想到把所有连向右部点 $v$ 的边全都算在 $\gcd(v, m)$ 上，不难发现这样建图不影响答案。

计算有多少个点缩到当前点 $v$ 上，即 $\sum_{i = 1} ^ {m} [\gcd(i, m) = v]$，这个东西等于 $\sum_{i=1}^{\frac {m}{v}} [\gcd (\frac {m}{v}, i) = 1]$，也就是 $\phi (\frac{m}{v})$。

对于左部点向所有倍数连边，我们考虑类似狄利克雷前缀和去做，每个点向自己的质数倍数连边，注意到点数可能比较多，把左右部点缩起来，但是不缩应该也能过。

代码中删去了 flow 板子。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 7e3 + 5, M = N * 15;
const ll inf = 1ll << 60;

int n;
ll m;
vector<ll> factors, pri;
ll in[N], out[N];

void init() {
	for (ll i = 1; i <= m / i; i ++) {
		if (m % i == 0) {
			factors.push_back(i);
			if (i * i != m) factors.push_back(m / i);
		}
	}
	sort(factors.begin(), factors.end());
	ll x = m;
	for (ll i = 2; i <= x / i; i ++) {
		if (x % i == 0) {
			pri.push_back(i);
			while (x % i == 0) x /= i;
		}
	}
	if (x != 1) pri.push_back(x);
}

ll get_phi(ll x) {
	ll phi = x;
	for (auto p : pri) {
		if (x % p == 0) {
			phi /= p, phi *= p - 1;
			while (x % p == 0) x /= p;
		}
	}
	return phi;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr); cout.tie(nullptr);

    cin >> n >> m;
    init();
    for (int i = 1; i <= n; i ++) {
    	ll a, c;
    	cin >> a >> c;
    	a = __gcd(a, m);
    	int x = lower_bound(factors.begin(), factors.end(), a) - factors.begin();
    	in[x + 1] += c;
    }
    int S = factors.size() + 1, T = S + 2;
    for (int i = 0; i < factors.size(); i ++) out[i + 1] = get_phi(m / factors[i]);
    g.init(T + 1, S, T);
	for (int i = 1; i <= factors.size(); i ++) {
		g.addedge(S, i, in[i]);
		g.addedge(i, T, out[i]);
	}
	for (int i = 0; i < S; i ++) {
		ll x = factors[i];
		for (auto p : pri) {
			if (x % p == 0) {
				ll j = lower_bound(factors.begin(), factors.end(), x / p) - factors.begin();
				g.addedge(j + 1, i + 1, inf);
			}
		}
	}

	cout << g.dinic() << "\n";

    return 0;
}
```
