## 思路分析

~~都让你构造了干脆叫出签游戏得了~~。

我们思考每一次淘汰一个人的要求。假设从淘汰第 $i$ 个人到淘汰第 $i+1$ 个人中间要经过 $t$ 个人，那么因为此时剩下 $n-i$ 个人，所以 $k\equiv t\pmod {n-i}$。

然后就变成扩展中国剩余定理的板子题了。代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int __int128
signed n, a[25], lp; bool ext[25];
namespace excrt {
	int A, B, a, b, t1, t2, tmp, gc, md;
	long long t, a_, b_;
	vector<pair<signed, signed>>que;
	inline void exgcd(int a, int b, int& x, int& y) {
		if (!b) x = 1, y = 0, gc = a;
		else exgcd(b, a % b, y, x), y -= a / b * x;
	}
	inline void solve() {
		exgcd(A, a, t1, t2), tmp = b - B; a /= gc;
		if (tmp % gc) {
			cout << "NIE" << endl;
			exit(0);
		}
		t1 = (t1 * tmp / gc + a) % a;
		md = A * a;
		B = (A * t1 + B + md) % md, A = md;
	}
	void main() {
		ios::sync_with_stdio(0);
		A = que[0].first, B = que[0].second;
		for (int i = 1; i != que.size(); ++i)
			a_ = que[i].first, b_ = que[i].second,
			a = a_, b = b_, solve();
		if (!(B % A)) cout << (long long)A << endl;
		else cout << (long long)(B % A) << endl;
	}
}
inline void nxt(signed& p) {
	do p = p % n + 1; while (ext[p]);
}
signed main() {
	ios::sync_with_stdio(0); cin >> n;
	for (signed i = 1, p; i <= n; ++i) cin >> p, a[p] = i;
	for (signed i = 1; i <= n; ++i) {
		signed st = 0; while (lp != a[i]) nxt(lp), st++; ext[a[i]] = 1;
		excrt::que.emplace_back(make_pair(n - i + 1, st % (n - i + 1)));
	}
	excrt::main();
}
```
