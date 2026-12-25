不会证复杂度，随便写个题解（悲（逃

先随一个大数据看看，

不难发现经过差不多两百次操作后，剩下的非零数会很少。

（感性理解一下）

后面可能是这种形式：$1,10^6,10^{12},10^{18}$。

这种时候在顺序不变的情况下可以执行很多轮操作。

在顺序不变的情况下，估计一个操作数下界：

$m=\min_{i=2}^{n} \left \lfloor \frac{a_i}{a_{i-1}} \right \rfloor  $

然后就求经过 $m$ 轮操作（不用排序），后面会变成什么，

随便推一下系数，$a_j$ 对 $a_i$ 的贡献为 $(-1)^{i-j}\binom{m+i-j-1}{i-j} $。

```cpp
const int N = 1e5 + 5;
const ll LNF = 1e18;
int n, m; ll a[N], k;
ll C(ll x, int y) {
	ll res = (y & 1) ? - 1 : 1;
	REP(i, y) res *= x + i;
	FOR(i, 1, y) res /= i;
	return res;
}
void shift() {
	int pos = 0;
	while(pos < m && ! a[pos + 1]) pos ++;
	if(! pos) return;
	m -= pos;
	FOR(i, 1, m) a[i] = a[i + pos];
}
void F() {
	sort(a + 1, a + m + 1); shift();
	FOR(i, 2, m) a[i] -= a[i - 1];
}
void print() {
	REP(_, n - m) cout << 0 << ' ';
	FOR(i, 1, m) cout << a[i] << ' '; cout << endl;
}
void solve() {
	cin >> n >> k;
	FOR(i, 1, n) cin >> a[i];
	m = n;
	while(m >= 10) {
		F(); k --;
		if(m <= 1 || ! k) { print(); return; }
	}
	while(k) {
		sort(a + 1, a + m + 1); shift();
		if(m <= 1) { print(); return; }
		ll res = LNF;
		FOR(i, 2, m) chmin(res, a[i] / a[i - 1]);
		chmin(res, k);
		ROF(i, m, 2) FOR(j, 1, i - 1) a[i] += a[j] * C(res, i - j);
		k -= res;
	}
	print();
}
```
