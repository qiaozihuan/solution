# 思路

一眼贪心，所以考虑邻项交换。

假设我们已经选了一部分人破财和一部分人发财，则在破财的人中任意挑选一个 $i$，在发财的人中任意挑选一个人 $j$，交换这两项更优的条件为 $m_i-p_j<m_j-p_i$，移项得 $m_i+p_i<m_j+p_j$，据此排序即可。

接下来我们考虑计算答案，假设我们偷窃了 $x$ 个人，则相应的需要给 $x$ 个人钱消除仇恨，显然这具有单调性，所以考虑二分 $x$，统计最多能偷多少钱和最少要交多少钱，然后判断一下偷的钱是否比交的钱多即可。

# AC代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const long long N = 1e5 + 5, inf = 4e18, mod = 998244353;

ll n, l, r, ans, pre[N], suf[N];

priority_queue<ll, vector<ll>, greater<ll> > qm;

priority_queue<ll> qp;

struct user {
	ll m, p;
}a[N];

bool cmp(user x, user y) {
	return x.m + x.p < y.m + y.p; 
}

bool check(ll x) {
	while (!qp.empty()) {
		qp.pop();
	}
	while (!qm.empty()) {
		qm.pop();
	}
	ll sum = 0;
	for (ll i = 1; i <= n; ++i) {
		qp.push(a[i].p);
		sum += a[i].p;
		if (qp.size() > x) {
			sum -= qp.top();
			qp.pop();
		}
		pre[i] = sum;
	}
	sum = 0;
	for (ll i = n; i >= 1; --i) {
		qm.push(a[i].m);
		sum += a[i].m;
		if (qm.size() > x) {
			sum -= qm.top();
			qm.pop();
		}
		suf[i] = sum;
	}
	for (ll i = x; i + x <= n; ++i) {
		if (pre[i] <= suf[i + 1]) {
			return 1;
		}
	}
	return 0;
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    for (ll i = 1; i <= n; ++i) {
    	cin >> a[i].m;
	}
	for (ll i = 1; i <= n; ++i) {
		cin >> a[i].p;
	}
	sort(a + 1, a + n + 1, cmp);
	l = 1, r = n / 2, ans = 0;
	while (l <= r) {
		ll mid = (l + r) >> 1;
		if (check(mid)) {
			l = mid + 1, ans = mid;
		} else {
			r = mid - 1;
		}
	}
	cout << ans;
	return 0;
}
```
