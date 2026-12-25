你如果对每一个物品考虑用哪个优惠券，可能会不清楚用 $b_i-c_i$ 更大的优，还是用 $c_i$ 更加适配于 $a_i$ 的优。

所以反过来考虑每一个优惠券用在哪个物品上，这里为了简化问题，先不考虑优惠券买优惠券的情况。

那么很容易想到一个贪心，用当前没用的 $c_i$ 最大的优惠券，买当前没买的 $a_i$ 最大的物品。

这个东西其实是非常正确的。价值是 $b_i+\max(0,a_i-c_i)$，如果 $a_i>c_i$ 那么显然是目前最优的，如果 $a_i\le c_i$，那么你如果把 $c_i$ 用在后面 $a_i$ 更小的物品，能优惠到的价值更小。综上这个策略就是最优的。

剩下的问题是优惠券可以买优惠券。首先你可以把之前选最大的 $a_i$ 和选最大的 $c_i$ 用堆实现，然后在即将加入 $b_i+\max(0,a_i-c_i)$ 的贡献时，先不急着加 $b_i$，先把 $b_i$ 扔到之前存 $a_i$ 的那个堆里，之后就可以用别的优惠券来优惠它。

最后要把 $a_i$ 堆里没被优惠到的物品和优惠券的原价全加上。

```cpp
// Code By CommandSR (uid 844860)
#include <bits/stdc++.h>
#define int long long
#define pb push_back
#define sz(x) ((int)x.size())
#define F(i,a,b) for (int i=(a);i<=(b);++i)
#define D(i,a,b) for (int i=(a);i>=(b);--i)
#define FIO ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
using namespace std;
struct V {
	int x, y;
	friend bool operator < (V u, V v) {
		return u.y < v.y;
	}
};
priority_queue<V> q2;
priority_queue<int> q1;
const int N = 5e5 + 5;
int b[N], c[N];
void sol() {
	int n, m, ans = 0; cin >> n >> m;
	F(i, 1, n) {
		int x; cin >> x; q1.push(x);
	}
	F(i, 1, m) cin >> b[i];
	F(i, 1, m) cin >> c[i], q2.push({b[i], c[i]});
	while (!q2.empty()) {
		V u = q2.top(); q2.pop();
		int v = q1.top();
		int w = max(0ll, v - u.y) + u.x;
		if (w < v) ans += max(0ll, v - u.y), q1.pop(), q1.push(u.x);
	}
	while (!q1.empty()) ans += q1.top(), q1.pop();
	cout << ans << '\n';
}
signed main() {
	FIO int T = 1; cin >> T; F(_, 1, T) sol();
	return 0;
}
```
