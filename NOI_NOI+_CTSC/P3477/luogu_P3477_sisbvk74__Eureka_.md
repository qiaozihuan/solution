# Solution

省流：多重集的排列康托展开。

我们还是与一般排列康托展开类似的考虑。依次考虑第 $i$ 位，将所有 $a_j < a_i (i \le j \le n)$ 的 $a_j$ 放到位置 $i$（同种只放一次），剩余的数直接多重集的排列。即。

$$ans = \sum\limits_{i = 1}^n\sum\limits_{j = 1}^{a_i - 1}\frac{(n - i)!}{(\frac{\prod_{k = 1}^Vc_k!}{c_j})}$$

$$\sum\limits_{i = 1}^n\sum\limits_{j = 1}^{a_i - 1}\frac{(n - i)!c_j}{\prod_{k = 1}^Vc_k!}$$

$$\sum\limits_{i = 1}^n\frac{(n - i)!\sum\limits_{j = 1}^{a_i - 1}c_j}{\prod_{k = 1}^Vc_k!}$$

其中 $c_j = \sum\limits_{k = i}^n[a_k = j]$，$V$ 为值域上限（其实可以先离散化，这样 $V$ 就是元素种类数）。

但是怎么算呢？

我们考虑从后往前枚举 $i$，那其中的 $\frac{(n - i)!}{\prod_{k = 1}^Vc_k!}$ 可以递推处理，而 $\sum\limits_{j = 1}^{a_i - 1}c_j$ 可用树状数组维护。

但还有一个问题：$ans \bmod m$。

这里有一个技巧。首先，我们可以把所有数都看作其各个质因子的乘积，数之间进行乘法运算相当于在质因子的指数上做加法，除法运算相当于做减法。于是，我们可以把和 $m$ 质因子相关的部分用质因子的指数表示，又因为 $\frac{(n - i)!\sum\limits_{j = 1}^{a_i - 1}c_j}{\prod_{k = 1}^Vc_k!}$ 一定是整数，我们可以用指数减法代替除法，做完除法后在还原为一般形式，而非 $m$ 质因数部分与 $m$ 互质，可以使用 exgcd。这样讲比较模糊，建议自行思考具体如何处理，或参考代码。

给一组 hack。

```
3 6
2 2 2
```

```
1
```

意思就是可能 $\sum\limits_{j = 1}^{a_i - 1}c_j = 0$，那么贡献应该为 $0$，但 $\frac{(n - i)!}{\prod_{k = 1}^Vc_k!}$ 可能不为 $0$（具体来说可能是一个小数），所以我的做法需要特判。

# Gain

- 用质因数质数减法处理模数不为 $0$ 时的除法。

# Code

最下面有数据生成器。

```cpp
// AC Code
#include<bits/stdc++.h>

using namespace std;
using ll = long long;

const int N = 3e5 + 5, _V = 3e5;

ll n, mod, ans = 1, cnt, tot, p = 1, q = 1; 
ll s[N], vis[N], prime[N], md[N], a[N], b[N], t[N], c[N];

void Init(const ll &m) {
	vis[0] = vis[1] = 1;
	for (int i = 2; i <= _V; i++) { 
		if (!vis[i]) {
			prime[++cnt] = i;
			if (m % i == 0) {
				md[++tot] = i;
			}
		}
		for (int j = 1; j <= cnt && (ll)prime[j] * i <= _V; j++) {
			int p = prime[j];
			vis[p * i] = 1;
			if (i % p == 0) break;
		}
	}
	return ;
}

ll Pow(ll a, ll b, const ll &m) {
	assert(b >= 0); 
	ll ans = 1;
	for (; b; b >>= 1ll, a = a * a % m) {
		if (b & 1ll) ans = ans * a % m;
	}
	return ans;
}

ll Exgcd(ll a, ll b, ll &x, ll &y) {
	if (!b) {
		x = 1, y = 0;
		return a;
	}
	ll _x = 0, _y = 0;
	ll d = Exgcd(b, a % b, _x, _y);
	x = _y;
	y = _x - (a / b) * _y;
	return d;
}

ll Inv(ll v, const ll &m) {
	ll x = 0, y = 0;
	ll d = Exgcd(v, m, x, y);
	if (d != 1) return 0;
	return (x % m + m) % m;
}

void Update(int x, int v) {
	for (; x <= _V; x += x & -x) t[x] += v;
	return ;
}

int Query(int x) {
	int ans = 0;
	for (; x; x -= x & -x) ans += t[x];
	return ans;
}

int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0); 
//	freopen("P3477.in", "r", stdin);
//	freopen("P3477.out", "w", stdout); 
	cin >> n >> mod;
	const ll m = mod;
	for (int i = 1; i <= n; i++) {
		cin >> s[i]; 
	}
	Init(m);
	for (int i = n; i >= 1; i--) {
		c[s[i]]++;
		Update(s[i], 1);
		
		ll val = 0, o = 1;
		
		if (i != n) {
			val = n - i; 
			for (int j = 1; j <= tot; j++) {
				for (; val && val % md[j] == 0; a[j]++, val /= md[j]) ;
			}
			p = p * val % m;
		} 
		
		val = c[s[i]];
		for (int j = 1; j <= tot; j++) {
			for (; val && val % md[j] == 0; a[j]--, val /= md[j]) ;
		}
		q = q * val % m;
		
		val = Query(s[i] - 1);
		for (int j = 1; j <= tot; j++) {
			b[j] = 0;
			for (; val && val % md[j] == 0; b[j]++, val /= md[j]) ; 
		}
		o = o * val % m;
		
		if (o && i != n)  {
			ll res = o * p % m * Inv(q, m) % m;
			for (int j = 1; j <= tot; j++) {
				res = res * Pow(md[j], a[j] + b[j], m) % m;
			}
			
			ans = (ans + res) % m;
		}
	} 
	cout << (ans % m + m) % m;
	return 0;
}
```

```cpp
#include<bits/stdc++.h>

using namespace std;
using ui = unsigned int;

int n = 3e3, m = 1e9;

ui Rand() {
	ui rd = rand();
	rd ^= rd << 9;
	rd ^= rd >> 6;
	return rd;
} 

int main() {
	freopen("P3477.in", "w", stdout); 
	srand(time(0)); 
	cout << n << ' ' << m << '\n';
	for (int i = 1; i <= n; i++) {
		cout << Rand() % n + 1 << ' ';
	}
	cout << '\n'; 
	return 0;
} 
```
