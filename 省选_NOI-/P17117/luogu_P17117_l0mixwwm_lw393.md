小清新。

这样思考：为什么 $x\in[-2^{63},2^{63})\cap\Z$？说明存在非常优良的将直接枚举的复杂度降到一个非常低、可以接受的程度。

Observation: $r\not= 1$ 或者 $-1$，当且仅当 $n\le 64$。

证明：一个数质因数分解后形如 $x = \prod p_i^{\alpha_i}$，$\alpha_i$ 应当是 $O(\log x)$ 级别的。此时我们假设 $r = \frac pq$，那么说明 $q^n\mid a_1$，$q^n\mid a_n$，$r\not=1$ 或是 $-1$，说明 $p,q$ 不同时为 $1$。所以 $n$ 被限制在了 $64$。

此时我们就可以直接枚举两个假设出现在答案中的数，假设其为 $a_i,a_j$，我们要求 $\frac{a_i}{a_j}$ 存在有理 $|i-j|$ 次方根。然后拿这个根，从 $i,j$ 出发扩展即可。

记得存在负数。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int __int128
const int inf = (int)1 << 63;
inline int ABS(int x) { return x < 0 ? -x : x; }
int read(){
	int x = 0, f = 1; char c = getchar();
	while(!isdigit(c)) { if(c == '-') f = -1; c = getchar(); }
	while(isdigit(c)) { x = x * 10 + c - '0'; c = getchar(); }
	return x * f;
}
void write(int x) {
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) write(x / 10);
	putchar(x % 10 + '0');
	return;
}

int root(int a, int d) {
	if(a == 0) return 0;
	if(d >= 63) return (a == 1 ? 1 : -1);
	int res = round(pow((long double)a, (long double)1. / d));
	for(int b = res - 2; b <= res + 2; b++) {
		if(b < 0) continue;
		int cur = 1;
		int flag = 1;
		for(int i = 0; i < d; i++) {
			cur *= b; if(cur > a) { flag = 0; break; }
		} if(cur == a && flag) return b;
	} return -1;
}

void solve() {
	int n = read();
	vector<int> a(n + 1);
	for(int i = 1; i <= n; i++) a[i] = read();
	int ans = n;
	map<int, int> mp;
	for(int i = 1; i <= n; i++)
		mp[a[i]]++, ans = min(ans, n - mp[a[i]]);
	map<int, int> mp2;
	for(int i = 1; i <= n; i++) {
		int val = (int)a[i] * (i % 2 == 0 ? 1 : -1);
		mp2[val]++; if(val != inf) ans = min(ans, n - mp2[val]);
	} mp2.clear();
	for(int i = 1; i <= n; i++) {
		int val = (int)a[i] * (i % 2 == 1 ? 1 : -1);
		mp2[val]++; if(val != inf) ans = min(ans, n - mp2[val]);
	}
	auto get = [&](int id, int p, int q, int sign) -> int {
		vector<int> res(n + 1);
		res[id] = a[id];
		for(int i = id; i >= 2; i--) {
			if((res[i] * q) % p != 0) return n;
			res[i - 1] = res[i] * q / p * sign;
			if(res[i - 1] < -inf || res[i - 1] >= inf || res[i - 1] == 0) return n;
		}
		for(int i = id; i < n; i++) {
			if((res[i] * p) % q != 0) return n;
			res[i + 1] = res[i] * p / q * sign;
			if(res[i + 1] < -inf || res[i + 1] >= inf || res[i + 1] == 0) return n;
		}
		int ans = n;
		for(int i = 1; i <= n; i++)
			ans -= (a[i] == res[i]);
		return ans;
	};
	if(n <= 64) {
		for(int i = 1; i <= n; i++)
			for(int j = i + 1; j <= n; j++) {
				int d = j - i;
				int g = __gcd(ABS(a[i]), ABS(a[j]));
				int q = root(ABS(a[i]) / g, d), p = root(ABS(a[j]) / g, d);
				if(p > 0 && q > 0) {
					ans = min(ans, get(i, p, q, -1));
					ans = min(ans, get(i, p, q, 1));
					ans = min(ans, get(j, p, q, 1));
					ans = min(ans, get(j, p, q, -1));
				}
			}
	} 
	write(ans); puts("");
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = read();
	while(t--) {
		solve();
	}
	return 0;
}
```
