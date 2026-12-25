两年前见的 trick，今天做的时候突然想起来了。

本题求的是质数出现次数的最大值，以及达到最大值的质数个数。

考虑分解这些数，直接上 Pollard-ρ 过不去。

先把 $10^6$ 内的质数分解掉，此时 $a_i$ 有以下几种情况：

- $a_i=p$，Miller-Rabin 判掉。
- $a_i=p^2$，简单判掉。
- $a_i=pq$，每个数和其他数求 $\gcd$，若找到非平凡因子则能分解。

第三种情况分解不了怎么办？此时 $a_i$ 一定有且仅有 $2$ 个不同的质因子，且 $a_i\ne a_j$ 时 $a_i,a_j$ 没有相同的质因子。把相同的 $a_i$ 放一块存起来即可。并不需要具体的分解，知道他有两个质因子即可。

注意 $a_i=p$ 或 $a_i=p^2$ 也需要和其他数求 $\gcd$，看能不能分解。

```cpp
namespace prchker {
    typedef __int128 big;
    const ll tester[] = {2, 325, 9375, 28178, 450775, 9780504, 1795265022};
    ll qpw(ll a, ll b, ll p) {
        ll R = 1;
        for (; b; b >>= 1) {
            if (b & 1) R = (big)R * a % p;
            a = (big)a * a % p;
        }
        return R;
    }
    int MR(ll n) {
        if (n <= 2 || !(n & 1)) return n == 2;
        ll d = n - 1; int r = 0;
        while (!(d & 1)) d >>= 1, r++;
        for (auto x : tester) {
            if (!(x % n)) continue;
            ll y = qpw(x, d, n);
            if (y == 1) continue;
            int flg = 1;
            repr(i, 0, r) {
                if (y == n - 1) { flg = 0; break; }
                y = (big)y * y % n;
            }
            if (flg) return 0;
        }
        return 1;
    }
} using prchker::MR;

int n;
ll a[605], b[605];
int p[1000005], pc, np[1000005];
map <ll, int> mp, mp2;
ull A[50000];

void sieve() {
	rep(i, 2, 1e6) {
		if (!np[i]) p[++pc] = i;
		for (int j = 1; i * p[j] <= 1e6; j++) {
			np[i * p[j]] = 1;
			if (i % p[j] == 0) break;
		}
	}
}
ll gcd(ll a, ll b) { return b ? gcd(b, a % b) : a; }
void wk(ll d) {
	if (d == 1) return;
	rep(i, 1, n) {
		while (a[i] % d == 0) mp[d]++, a[i] /= d;
	}
}
void solve() {
	sieve();
	cin >> n;
	rep(i, 1, n) {
		cin >> a[i];
		rep(j, 1, pc) while (a[i] % p[j] == 0) mp[p[j]]++, a[i] /= p[j];
	}
	rep(i, 1, n) {
		if (MR(a[i])) wk(a[i]);
		if (a[i] != 1) {
			ll x = sqrt(a[i]) - 1;
			while ((x + 1) * (x + 1) <= a[i]) x++;
			if (x * x == a[i]) wk(x);
		}
		b[i] = a[i];
	}
	rep(i, 1, n) {
		rep(j, 1, n) {
			if (b[i] == b[j]) continue;
			ll tmp = gcd(b[i], b[j]);
			if (tmp != 1) wk(tmp), wk(b[i] / tmp);
		}
	}
	rep(i, 1, n) if (MR(a[i])) wk(a[i]);
	rep(i, 1, n) if (a[i] != 1) mp2[a[i]]++;
	int mx = 0, ct = 0;
	for (auto [x, y] : mp2) {
		if (y == mx) ct += 2;
		else if (y > mx) mx = y, ct = 2;
	}
	for (auto [x, y] : mp) {
		if (y == mx) ct++;
		else if (y > mx) mx = y, ct = 1;
	}
	cout << mx << endl;
    A[1] = 1;
    int len = 1;
    while (ct) {
        int d = min(ct, 55);
        rep(i, 1, len) A[i] <<= d;
        repr(i, 1, len) {
            A[i + 1] += A[i] / 10, A[i] %= 10;
        }
        while (A[len] >= 10) {
            A[len + 1] = A[len] / 10;
            A[len++] %= 10;
        }
        ct -= d;
    }
    A[1]--;
    per(i, len, 1) cout << A[i];
}
```
